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

## 2.1 Constants and Structures

### File system 확장을 위한 상수 수정
1. `FSSIZE` 수정
   ```c
   #define FSSIZE      200000  // size of file system in blocks
   ```
   - 변경: 2000 → 200000
   - 수정 방법: `param.h`에서 직접 값 변경
   - 목적: File system의 전체 크기를 100배 확장하여 대용량 파일 저장 지원

2. `NDIRECT` 수정
   ```c
   #define NDIRECT 11
   #define NINDIRECT (BSIZE / sizeof(uint))
   #define MAXFILE (NDIRECT + NINDIRECT + NINDIRECT * NINDIRECT)
   ```
   - 변경: 12 → 11
   - 수정 방법: `fs.h`에서 값 변경
   - 목적: Direct block pointer를 하나 줄여서 doubly-indirect block pointer를 위한 공간 확보

3. `MAXFILE` 계산식 업데이트
   ```c
   struct inode {
     // ...
     uint addrs[NDIRECT+2];   // Data block addresses
   };
   ```
   - Direct blocks: 11개 (각 block이 file data를 직접 가리킴)
   - Single indirect block: 1개 (256개의 data block 주소를 저장)
   - Doubly indirect block: 1개 (256 * 256개의 data block 주소를 저장)
   - 최종 크기 = (11 + 256 + 256*256) * BSIZE bytes

## 2.2 Core Functions

### 1. Copy-on-Write Fork 구현

#### 1) Reference Counting 시스템 추가
파일: `kalloc.c`
```c
struct {
  struct spinlock lock;
  int count[(PHYSTOP - KERNBASE) / PGSIZE];
} refcount;

void incref(void *pa) {
  int idx = pa2ref_index((uint64)pa);
  if(idx < 0)
    panic("incref");
  acquire(&refcount.lock);
  refcount.count[idx]++;
  release(&refcount.lock);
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
  // 실제 메모리 해제 로직
}
```
수정 내용: Reference count 관리를 위한 전역 구조체 추가
구현 방법:
- Physical page마다 reference count를 추적하는 배열 생성
- Spinlock으로 동시 접근 제어
- Reference count 관리 함수 구현
목적: Parent와 child process 간 page 공유 상태를 안전하게 추적

#### 2) Page Sharing 로직 수정
파일: `vm.c`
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
    
    flags &= ~PTE_W;  // Read-only로 설정
    *pte = PA2PTE(pa) | flags;
    
    if(mappages(new, i, PGSIZE, pa, flags) != 0)
      goto err;
    
    incref((void*)pa);  // Reference count 증가
  }
  return 0;

 err:
  uvmunmap(new, 0, i / PGSIZE, 1);
  return -1;
}
```
수정 내용: Fork 시 page 복사 대신 공유 방식으로 변경
구현 방법:
- Page를 read-only로 설정
- Child process와 page table entry 공유
- Reference count 증가로 공유 상태 기록
목적: Memory 사용량 절약 및 fork 성능 향상

#### 3) Page Fault Handler 추가
파일: `trap.c`
```c
void usertrap(void) {
  // ...
  if(r_scause() == 15) {  // Store/AMO page fault
    uint64 va = r_stval();
    if(va >= MAXVA)
      goto bad;
      
    pte_t *pte = walk(p->pagetable, va, 0);
    if(pte == 0 || (*pte & PTE_V) == 0 || (*pte & PTE_U) == 0)
      goto bad;
      
    if((*pte & PTE_W) == 0) {  // COW page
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
  // ...
}
```
수정 내용: COW page fault 처리 로직 추가
구현 방법:
- Write 시도 시 page fault 감지
- Read-only COW page 확인
- 새 page 할당 및 내용 복사
목적: 실제 write 발생 시에만 page 복사 수행

### 2. Large Files 지원 구현

#### 1) Block Mapping 확장
파일: `fs.c`
```c
static uint bmap(struct inode *ip, uint bn) {
  uint addr, *a;
  struct buf *bp;

  if(bn < NDIRECT) {
    if((addr = ip->addrs[bn]) == 0)
      ip->addrs[bn] = addr = balloc(ip->dev);
    return addr;
  }
  bn -= NDIRECT;

  if(bn < NINDIRECT) {
    // Single indirect block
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

  if(bn < NINDIRECT * NINDIRECT) {
    // Doubly indirect block
    if((addr = ip->addrs[NDIRECT+1]) == 0)
      ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    uint index1 = bn / NINDIRECT;
    
    if((addr = a[index1]) == 0) {
      addr = balloc(ip->dev);
      a[index1] = addr;
      log_write(bp);
    }
    brelse(bp);
    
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
수정 내용: Block 주소 지정 방식 확장
구현 방법:
- Direct block 처리 (0-10번)
- Single indirect block 처리 (11번)
- Doubly indirect block 처리 (12번)
목적: 더 큰 파일 크기 지원

### 3. Symbolic Link 구현

#### 1) 새로운 File Type 추가
파일: `stat.h`
```c
#define T_DIR     1   // Directory
#define T_FILE    2   // File
#define T_DEVICE  3   // Device
#define T_SYMLINK 4   // Symbolic link
```
수정 내용: Symbolic link를 위한 새로운 file type 정의
구현 방법:
- `stat.h`에 새로운 type 상수 추가
- File system이 symbolic link를 인식하도록 수정
목적: Symbolic link 타입 파일 지원

#### 2) System Call 구현
파일: `sysfile.c`
```c
uint64 sys_symlink(void) {
  char target[MAXPATH], path[MAXPATH];
  struct inode *ip;

  if(argstr(0, target, MAXPATH) < 0 || argstr(1, path, MAXPATH) < 0)
    return -1;

  begin_op();
  
  if((ip = create(path, T_SYMLINK, 0, 0)) == 0) {
    end_op();
    return -1;
  }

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
수정 내용: Symbolic link 생성을 위한 system call 추가
구현 방법:
- Target path를 data block에 저장
- 새로운 inode를 T_SYMLINK type으로 생성
- Directory entry에 등록
목적: Symbolic link 생성 기능 제공

#### 3) Path Resolution 개선
파일: `fs.c`
```c
static struct inode* namex(char *path, int nameiparent, char *name) {
  // ...
  struct inode *ip = iget(ROOTDEV, ROOTINO);
  int follow_count = 0;

  while((path = skipelem(path, name)) != 0) {
    // ...
    ip = dirlookup(ip, name, 0);
    if(ip == 0)
      return 0;
    
    if(ip->type == T_SYMLINK && follow_count++ < 10) {
      char target[MAXPATH];
      if(readi(ip, 0, (uint64)target, 0, MAXPATH) > 0) {
        iunlockput(ip);
        if((ip = namei(target)) == 0)
          return 0;
        ilock(ip);
      }
    }
    // ...
  }
  // ...
}
```
수정 내용: Path 탐색 시스템에 symbolic link 처리 추가
구현 방법:
- Symbolic link 감지 및 처리
- Recursive resolution 구현
- 순환 참조 방지 (최대 10번까지만 순회)
목적: Symbolic link의 안전한 처리 보장

# 3. Results

# 4. Troubleshooting 