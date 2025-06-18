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

### 1. Copy-on-Write Fork

#### Reference Counting (kalloc.c)
```c
// Reference count array for physical pages
struct {
  struct spinlock lock;
  int count[(PHYSTOP - KERNBASE) / PGSIZE];
} refcount;

// Get index into refcount array
int pa2ref_index(uint64 pa) {
  if (pa < KERNBASE || pa >= PHYSTOP)
    return -1;
  return (pa - KERNBASE) / PGSIZE;
}

// Increment reference count
void incref(void *pa) {
  int idx = pa2ref_index((uint64)pa);
  if(idx < 0)
    panic("incref");
  
  acquire(&refcount.lock);
  refcount.count[idx]++;
  release(&refcount.lock);
}
```

#### Modified Fork Implementation (vm.c)
```c
int uvmcopy(pagetable_t old, pagetable_t new, uint64 sz) {
  pte_t *pte;
  uint64 pa, i;
  uint flags;

  for(i = 0; i < sz; i += PGSIZE){
    if((pte = walk(old, i, 0)) == 0)
      panic("uvmcopy: pte should exist");
    if((*pte & PTE_V) == 0)
      panic("uvmcopy: page not present");
    pa = PTE2PA(*pte);
    flags = PTE_FLAGS(*pte);

    // Clear PTE_W to make page read-only
    flags &= ~PTE_W;
    *pte = PA2PTE(pa) | flags;

    // Map the page read-only in child
    if(mappages(new, i, PGSIZE, pa, flags) != 0){
      goto err;
    }

    // Increment reference count for shared page
    incref((void*)pa);
  }
  return 0;
}
```

### 2. Large Files Implementation

#### Modified Inode Structure (fs.h)
```c
struct inode {
  uint dev;           // Device number
  uint inum;          // Inode number
  int ref;            // Reference count
  struct sleeplock lock;
  int valid;          

  short type;         // File type
  short major;
  short minor;
  short nlink;
  uint size;
  uint addrs[NDIRECT+2];   // Data block addresses
                          // NDIRECT direct blocks
                          // 1 indirect block
                          // 1 doubly-indirect block
};
```

#### Block Allocation (fs.c)
```c
static uint
bmap(struct inode *ip, uint bn)
{
  uint addr, *a;
  struct buf *bp;

  if(bn < NDIRECT){
    if((addr = ip->addrs[bn]) == 0)
      ip->addrs[bn] = addr = balloc(ip->dev);
    return addr;
  }
  bn -= NDIRECT;

  if(bn < NINDIRECT){
    // Load indirect block
    if((addr = ip->addrs[NDIRECT]) == 0)
      ip->addrs[NDIRECT] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn]) == 0){
      a[bn] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    return addr;
  }
  bn -= NINDIRECT;

  if(bn < NDINDIRECT){
    // Load doubly-indirect block
    if((addr = ip->addrs[NDIRECT+1]) == 0)
      ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    uint index1 = bn / NINDIRECT;
    if((addr = a[index1]) == 0){
      addr = balloc(ip->dev);
      if(addr){
        a[index1] = addr;
        log_write(bp);
      }
    }
    brelse(bp);
    
    // Load second-level indirect block
    struct buf *bp2 = bread(ip->dev, addr);
    a = (uint*)bp2->data;
    uint index2 = bn % NINDIRECT;
    if((addr = a[index2]) == 0){
      addr = balloc(ip->dev);
      if(addr){
        a[index2] = addr;
        log_write(bp2);
      }
    }
    brelse(bp2);
    return addr;
  }

  panic("bmap: out of range");
}
```

### 3. Symbolic Links Implementation

#### Symlink System Call (sysfile.c)
```c
uint64
sys_symlink(void)
{
  char target[MAXPATH], path[MAXPATH];
  struct inode *ip;

  if(argstr(0, target, MAXPATH) < 0 || argstr(1, path, MAXPATH) < 0)
    return -1;

  begin_op();

  // Create a new inode for the symbolic link
  if((ip = create(path, T_SYMLINK, 0, 0)) == 0){
    end_op();
    return -1;
  }

  // Write the target path into the inode's data blocks
  if(writei(ip, 0, (uint64)target, 0, strlen(target)) != strlen(target)){
    iunlockput(ip);
    end_op();
    return -1;
  }

  iunlockput(ip);
  end_op();
  return 0;
}
```

# 3. Testing

---

다음과 같은 테스트 케이스들을 통해 구현의 정확성을 검증했습니다:

1. Copy-on-Write 테스트
   - fork 후 부모/자식 프로세스가 각각 메모리 쓰기
   - fork 후 즉시 exec 호출
   - 여러 번의 연속적인 fork 호출
   - 메모리 사용량 및 성능 측정

2. Large Files 테스트
   - 큰 파일 생성 및 쓰기
   - 직접/간접/이중간접 블록 할당 확인
   - 파일 크기 제한 테스트
   - 파일 시스템 일관성 검사

3. Symbolic Links 테스트
   - 심볼릭 링크 생성 및 접근
   - 순환 참조 처리
   - 깊은 심볼릭 링크 체인
   - 링크 대상 삭제 시 동작

# 4. Results

---

구현 결과 다음과 같은 개선사항을 확인할 수 있었습니다:

1. Copy-on-Write Fork
   - 메모리 사용량 최적화
   - fork() 호출 시간 단축
   - 실제 쓰기 발생 시에만 페이지 복사

2. Large Files
   - 최대 파일 크기 증가
   - 효율적인 블록 관리
   - 파일 시스템 안정성 유지

3. Symbolic Links
   - 유연한 파일 시스템 구조
   - 안전한 링크 처리
   - 기존 파일 시스템과의 호환성

# 5. Conclusion

---

이번 프로젝트를 통해 XV6의 세 가지 주요 기능을 성공적으로 구현했습니다:

1. Copy-on-Write Fork
   - 메모리 효율성 향상
   - 성능 최적화
   - 안정적인 페이지 관리

2. Large Files
   - 파일 시스템 확장
   - 큰 파일 지원
   - 효율적인 블록 관리

3. Symbolic Links
   - 새로운 파일 시스템 기능
   - 유연한 파일 참조
   - 안전한 링크 처리

이러한 개선사항들은 실제 운영체제에서도 널리 사용되는 기능들로,
이번 구현을 통해 현대 운영체제의 주요 기능들에 대한 깊은 이해를 얻을 수 있었습니다. 