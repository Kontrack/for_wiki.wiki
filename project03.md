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

### File System 확장을 위한 상수 수정
1. `FSSIZE` 수정
   - 변경: 2000 → 200000
   - 목적: File system의 전체 크기를 100배 확장하여 대용량 파일 저장 지원

2. `NDIRECT` 수정
   - 변경: 12 → 11
   - 목적: Direct block pointer를 하나 줄여서 doubly-indirect block pointer를 위한 공간 확보

3. `MAXFILE` 계산식 업데이트
   - Direct blocks: 11개 (각 block은 file data를 직접 가리킴)
   - Single indirect block: 1개 (256개의 data block 주소를 저장)
   - Doubly indirect block: 1개 (256 * 256개의 data block 주소를 저장)
   - 최종 크기 = (11 + 256 + 256*256) * BSIZE bytes

4. `addrs[]` 배열 구조 수정
   - `dinode`와 `inode` 구조체의 address array 재구성
   - `addrs[0-10]`: Direct block pointers
   - `addrs[11]`: Single indirect block pointer
   - `addrs[12]`: Doubly indirect block pointer

## 2.2 Core Functions

### 1. Copy-on-Write Fork 구현

#### 1) Reference Counting (`kalloc.c`)
```c
struct {
  struct spinlock lock;
  int count[(PHYSTOP - KERNBASE) / PGSIZE];
} refcount;
```
- Physical page마다 reference count를 관리하는 전역 구조체
- `spinlock`으로 동시 접근 제어하여 race condition 방지
- `count` 배열: 각 physical page의 공유 횟수를 추적
- `incref()`: Page 공유 시 reference count를 atomic하게 증가
- `getref()`: 현재 reference count를 안전하게 조회
- `kfree()`: Reference count 감소 후, 0이 되면 page를 실제로 free pool에 반환

#### 2) Page Sharing (`uvmcopy()`)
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
- Parent process의 page table entry에서 write permission bit(PTE_W)를 clear
- 같은 physical page를 child process의 page table에도 mapping
- Physical page의 reference count를 증가시켜 공유 상태 기록
- 실제 page copy 없이 virtual memory mapping만 수행하여 memory와 CPU 사용 효율화

#### 3) Page Fault Handler (`usertrap()`)
```c
void usertrap(void) {
  if(r_scause() == 15) {  // store/AMO page fault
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
}
```
- 쓰기 시도 시 page fault 감지
- COW 페이지 확인 및 새 페이지 할당
- 페이지 내용 복사 후 쓰기 권한 부여

### 2. Large Files Support

#### 1) Block Mapping (`bmap()`)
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
- 3단계 블록 주소 지정 구현
- 직접 블록 (0-10)
- 단일 간접 블록 (11번)
- 이중 간접 블록 (12번)

#### 2) File Truncation (`itrunc()`)
```c
void itrunc(struct inode *ip) {
  // 직접 블록 해제
  // 단일 간접 블록 해제
  // 이중 간접 블록 해제
}
```
- 파일 크기 변경/삭제 시 모든 블록 정리
- 이중 간접 블록의 경우 2단계 해제 필요

### 3. Symbolic Links

#### 1) New File Type
```c
#define T_SYMLINK 4  // symlink
```
- `stat.h`에 symbolic link를 위한 새로운 file type 정의
- `T_SYMLINK`을 4번 type으로 할당 (기존: 1=directory, 2=file, 3=device)
- File system이 symlink를 특별한 type으로 인식하도록 함

#### 2) System Call Implementation
```c
uint64 sys_symlink(void) {
  char target[MAXPATH];
  char path[MAXPATH];
  // Create symlink and store target path
}
```
- `target`: Symbolic link가 가리킬 대상 경로 저장
- `path`: Symbolic link 자체의 경로
- Link 생성 과정:
  1. 새 inode를 T_SYMLINK type으로 할당
  2. Target path를 inode의 data block에 저장
  3. Directory entry에 symlink 등록

#### 3) Path Resolution
```c
static struct inode* namex(...) {
  // Symlink traversal with depth limit
  // Prevent circular references
}
```
- Path lookup 시 symbolic link 처리:
  1. Inode type이 T_SYMLINK인지 확인
  2. Link의 target path를 read
  3. Target path에 대해 재귀적으로 lookup 수행
  4. 최대 traverse 깊이(예: 10) 제한으로 순환 참조 방지
  5. O_NOFOLLOW flag 지원으로 선택적 link 추적

# 3. Results

# 4. Troubleshooting 