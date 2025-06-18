# Outline
**목표** 
1. Copy-on-Write Fork
   - XV6에서 Copy-on-Write (COW) fork 메커니즘을 구현
   - 메모리 효율성을 높이기 위해 fork() 시스템 콜에서 페이지를 즉시 복사하지 않고, 실제로 쓰기가 발생할 때 복사하도록 구현

2. Large Files
   - 파일 시스템을 확장하여 더 큰 파일 지원
   - Doubly-indirect block을 추가하여 파일 크기 제한 확장

3. Symbolic Links
   - 심볼릭 링크 기능 구현
   - 파일 시스템에 새로운 타입(T_SYMLINK)의 아이노드 추가

# 1. Design
## Overall structure

---

### 1. Copy-on-Write Fork

#### Memory Layout 변경사항

기존의 fork() 구현에서는 자식 프로세스가 생성될 때 부모 프로세스의 모든 메모리 페이지를 즉시 복사했습니다. 이는 다음과 같은 문제를 가지고 있었습니다:

1. 불필요한 메모리 사용: 많은 경우 fork() 후 exec()가 바로 호출되어 복사된 페이지들이 곧바로 폐기됨
2. 성능 저하: 모든 페이지를 복사하는 작업은 시간이 많이 소요됨

COW fork를 구현하면 다음과 같이 개선됩니다:

1. fork() 시점:
   - 물리 페이지를 복사하지 않음
   - 대신 부모와 자식이 같은 물리 페이지를 공유
   - 해당 페이지들을 read-only로 마크
   - 각 물리 페이지에 대한 참조 카운트 관리

2. 쓰기 시도 시점:
   - read-only 페이지에 쓰기 시도 시 page fault 발생
   - page fault handler에서:
     - 새로운 물리 페이지 할당
     - 기존 페이지 내용 복사
     - 페이지 테이블 엔트리 업데이트
     - 참조 카운트 조정

### 2. Large Files Support

#### File System 확장

기존 XV6의 파일 시스템은 직접 블록과 단일 간접 블록만을 지원했습니다. 이를 이중 간접 블록까지 확장하여 더 큰 파일을 지원하도록 구현했습니다:

1. 아이노드 구조:
   - 11개의 직접 블록 (NDIRECT)
   - 1개의 단일 간접 블록
   - 1개의 이중 간접 블록 추가

2. 블록 주소 지정:
   - 직접 블록: 0-10번 주소
   - 간접 블록: 11번 주소
   - 이중 간접 블록: 12번 주소

3. 최대 파일 크기:
   - 직접 블록: 11 * BSIZE
   - 간접 블록: NINDIRECT * BSIZE
   - 이중 간접 블록: NINDIRECT * NINDIRECT * BSIZE

### 3. Symbolic Links

#### 구현 방식

1. 새로운 파일 타입:
   - T_SYMLINK 타입 추가
   - 심볼릭 링크 파일의 데이터 블록에 대상 경로 저장

2. 경로 처리:
   - 심볼릭 링크 순회 시 최대 깊이 제한
   - 순환 참조 방지

# 2. Implementation

---

### 1. Copy-on-Write Fork 구현

#### 1.1 Core Functions 수정

1) uvmcopy() 함수 수정 - 페이지 공유 구현:
```c
int uvmcopy(pagetable_t old, pagetable_t new, uint64 sz) {
  pte_t *pte;
  uint64 pa, i;
  uint flags;

  for(i = 0; i < sz; i += PGSIZE) {
    if((pte = walk(old, i, 0)) == 0)
      panic("uvmcopy: pte should exist");
    if((*pte & PTE_V) == 0)
      panic("uvmcopy: page not present");
    
    pa = PTE2PA(*pte);
    flags = PTE_FLAGS(*pte);
    
    // 페이지를 읽기 전용으로 변경
    flags &= ~PTE_W;
    *pte = PA2PTE(pa) | flags;
    
    // 자식에게도 같은 페이지 매핑
    if(mappages(new, i, PGSIZE, pa, flags) != 0)
      goto err;
    
    // 참조 카운트 증가
    incref((void*)pa);
  }
  return 0;
}
```
- 기존 복사 대신 페이지 공유 방식으로 변경
- 부모/자식 모두 읽기 전용으로 설정
- 참조 카운트로 공유 페이지 관리

2) usertrap() 함수 수정 - COW 페이지 폴트 처리:
```c
void usertrap(void) {
  // ... 기존 코드 ...
  
  if(r_scause() == 15) { // store/AMO page fault
    uint64 va = r_stval();
    if(va >= MAXVA)
      goto bad;
      
    pte_t *pte = walk(p->pagetable, va, 0);
    if(pte == 0)
      goto bad;
      
    if((*pte & PTE_V) == 0 || (*pte & PTE_U) == 0)
      goto bad;
      
    // COW 페이지인 경우
    if((*pte & PTE_W) == 0) {
      uint64 pa = PTE2PA(*pte);
      char *mem = kalloc();
      if(mem == 0)
        goto bad;
        
      memmove(mem, (char*)pa, PGSIZE);
      uint flags = PTE_FLAGS(*pte);
      flags |= PTE_W;
      *pte = PA2PTE((uint64)mem) | flags;
      
      kfree((void*)pa);
      return;
    }
  }
  // ... 기존 코드 ...
}
```
- 쓰기 페이지 폴트 감지
- COW 페이지 확인 및 새 페이지 할당
- 내용 복사 후 쓰기 권한 부여

3) copyout() 함수 수정 - 커널 작업에 COW 로직 적용:
```c
int copyout(pagetable_t pagetable, uint64 dstva, char *src, uint64 len) {
  uint64 n, va0, pa0;

  while(len > 0) {
    va0 = PGROUNDDOWN(dstva);
    pa0 = walkaddr(pagetable, va0);
    
    // COW 페이지 처리
    pte_t *pte = walk(pagetable, va0, 0);
    if((*pte & PTE_W) == 0) {
      char *mem = kalloc();
      if(mem == 0)
        return -1;
      memmove(mem, (char*)pa0, PGSIZE);
      uint flags = PTE_FLAGS(*pte);
      flags |= PTE_W;
      *pte = PA2PTE((uint64)mem) | flags;
      kfree((void*)pa0);
      pa0 = (uint64)mem;
    }
    
    n = PGSIZE - (dstva - va0);
    if(n > len)
      n = len;
    memmove((void*)(pa0 + (dstva - va0)), src, n);
    len -= n;
    src += n;
    dstva = va0 + PGSIZE;
  }
  return 0;
}
```
- COW 페이지 확인
- 필요시 페이지 복사 및 쓰기 권한 부여
- 커널 연산 중 COW 처리

4) kalloc()/kfree() 함수 수정 - 참조 카운팅 구현:
```c
void* kalloc(void) {
  struct run *r;
  acquire(&kmem.lock);
  r = kmem.freelist;
  if(r)
    kmem.freelist = r->next;
  release(&kmem.lock);

  if(r) {
    memset((char*)r, 5, PGSIZE);
    int idx = pa2ref_index((uint64)r);
    acquire(&refcount.lock);
    refcount.count[idx] = 1;  // 초기 참조 카운트 설정
    release(&refcount.lock);
  }
  return (void*)r;
}

void kfree(void *pa) {
  int idx = pa2ref_index((uint64)pa);
  
  acquire(&refcount.lock);
  if(refcount.count[idx] > 0) {
    refcount.count[idx]--;
    if(refcount.count[idx] > 0) {
      release(&refcount.lock);
      return;
    }
  }
  release(&refcount.lock);
  
  memset(pa, 1, PGSIZE);
  struct run *r = (struct run*)pa;
  acquire(&kmem.lock);
  r->next = kmem.freelist;
  kmem.freelist = r;
  release(&kmem.lock);
}
```
- 페이지 할당시 참조 카운트 초기화
- 해제시 참조 카운트 감소
- 카운트가 0일 때만 실제 해제

### 2. Large Files 구현

#### 2.1 Constants and Structures 수정

1) 파일 시스템 상수 수정:
```c
#define FSSIZE      200000  // 파일 시스템 크기 증가
#define NDIRECT     11      // 직접 블록 수 조정
#define NINDIRECT   (BSIZE / sizeof(uint))
#define NDINDIRECT  (NINDIRECT * NINDIRECT)
#define MAXFILE     (NDIRECT + NINDIRECT + NDINDIRECT)
```

2) inode 구조체 수정:
```c
struct inode {
  // ... 기존 필드 ...
  uint addrs[NDIRECT+2];   // 11 직접 + 1 간접 + 1 이중간접
};
```

#### 2.2 Core Functions 수정

1) bmap() 함수 - 이중 간접 블록 구현:
```c
static uint bmap(struct inode *ip, uint bn) {
  uint addr, *a;
  struct buf *bp;

  // 직접 블록 (0-10)
  if(bn < NDIRECT) {
    if((addr = ip->addrs[bn]) == 0)
      ip->addrs[bn] = addr = balloc(ip->dev);
    return addr;
  }
  bn -= NDIRECT;

  // 단일 간접 블록 (11)
  if(bn < NINDIRECT) {
    if((addr = ip->addrs[NDIRECT]) == 0)
      ip->addrs[NDIRECT] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn]) == 0) {
      a[bn] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    return addr;
  }
  bn -= NINDIRECT;

  // 이중 간접 블록 (12)
  if(bn < NDINDIRECT) {
    // 1차 간접 블록
    if((addr = ip->addrs[NDIRECT+1]) == 0)
      ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    uint index1 = bn / NINDIRECT;
    
    // 2차 간접 블록
    if((addr = a[index1]) == 0) {
      addr = balloc(ip->dev);
      a[index1] = addr;
      log_write(bp);
    }
    brelse(bp);
    
    // 실제 데이터 블록
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    uint index2 = bn % NINDIRECT;
    if((addr = a[index2]) == 0) {
      addr = balloc(ip->dev);
      a[index2] = addr;
      log_write(bp);
    }
    brelse(bp);
    return addr;
  }

  panic("bmap: out of range");
}
```

2) itrunc() 함수 - 이중 간접 블록 해제:
```c
void itrunc(struct inode *ip) {
  // ... 직접 블록 해제 ...
  
  // 단일 간접 블록 해제
  if(ip->addrs[NDIRECT]) {
    bp = bread(ip->dev, ip->addrs[NDIRECT]);
    a = (uint*)bp->data;
    for(i = 0; i < NINDIRECT; i++) {
      if(a[i])
        bfree(ip->dev, a[i]);
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT]);
    ip->addrs[NDIRECT] = 0;
  }

  // 이중 간접 블록 해제
  if(ip->addrs[NDIRECT+1]) {
    bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
    a = (uint*)bp->data;
    for(i = 0; i < NINDIRECT; i++) {
      if(a[i]) {
        struct buf *bp2 = bread(ip->dev, a[i]);
        uint *a2 = (uint*)bp2->data;
        for(j = 0; j < NINDIRECT; j++) {
          if(a2[j])
            bfree(ip->dev, a2[j]);
        }
        brelse(bp2);
        bfree(ip->dev, a[i]);
      }
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT+1]);
    ip->addrs[NDIRECT+1] = 0;
  }
}
```

### 3. Symbolic Links 구현

#### 3.1 New Components 추가

1) 새로운 파일 타입 및 플래그 정의:
```c
// kernel/stat.h
#define T_SYMLINK 4  // 심볼릭 링크 타입

// kernel/fcntl.h
#define O_NOFOLLOW 0x800  // 심볼릭 링크를 따라가지 않음
```

2) symlink 시스템 콜 구현:
```c
uint64 sys_symlink(void) {
  char target[MAXPATH], path[MAXPATH];
  struct inode *ip;

  if(argstr(0, target, MAXPATH) < 0 || argstr(1, path, MAXPATH) < 0)
    return -1;

  begin_op();
  
  // 심볼릭 링크용 아이노드 생성
  if((ip = create(path, T_SYMLINK, 0, 0)) == 0) {
    end_op();
    return -1;
  }

  // 대상 경로 저장
  if(writei(ip, 0, (uint64)target, 0, strlen(target)) != strlen(target)) {
    iunlockput(ip);
    end_op();
    return -1;
  }

  iunlockput(ip);
  end_op();
  return 0;
}
```

#### 3.2 Modified Functions 수정

1) sys_open() 함수 - 링크 처리 로직 추가:
```c
uint64 sys_open(void) {
  char path[MAXPATH];
  int fd, omode;
  struct file *f;
  struct inode *ip;
  int n;

  if(argstr(0, path, MAXPATH) < 0 || argarg(1, &omode) < 0)
    return -1;

  begin_op();

  // 심볼릭 링크 처리
  if((ip = namei(path)) != 0) {
    ilock(ip);
    if(ip->type == T_SYMLINK && !(omode & O_NOFOLLOW)) {
      char target[MAXPATH];
      if(readi(ip, 0, (uint64)target, 0, MAXPATH) > 0) {
        iunlockput(ip);
        // 링크 대상을 재귀적으로 열기
        if((ip = namei(target)) == 0) {
          end_op();
          return -1;
        }
        ilock(ip);
      }
    }
  }

  // ... 기존 파일 열기 로직 ...
}
```

2) create() 함수 - 심볼릭 링크 지원:
```c
static struct inode* create(char *path, short type, short major, short minor) {
  // ... 기존 코드 ...
  
  // T_SYMLINK 타입도 처리
  if(type == T_SYMLINK)
    ip->type = T_SYMLINK;
    
  // ... 기존 코드 ...
}
```

# 3. Results

# 4. Troubleshooting 