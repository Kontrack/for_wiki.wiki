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

#### 1.1 Reference Counting (kalloc.c)
```c
// Reference count array for physical pages
struct {
  struct spinlock lock;
  int count[(PHYSTOP - KERNBASE) / PGSIZE];
} refcount;
```
- 물리 페이지의 참조 횟수를 추적하기 위한 배열 구조체
- PHYSTOP - KERNBASE 크기만큼의 물리 메모리 공간을 페이지 단위로 관리
- spinlock으로 동시 접근 제어

```c
int pa2ref_index(uint64 pa) {
  if (pa < KERNBASE || pa >= PHYSTOP)
    return -1;
  return (pa - KERNBASE) / PGSIZE;
}
```
- 물리 주소를 refcount 배열의 인덱스로 변환
- KERNBASE 미만이거나 PHYSTOP 이상인 잘못된 주소 체크
- 페이지 크기(PGSIZE)로 나누어 인덱스 계산

```c
void incref(void *pa) {
  int idx = pa2ref_index((uint64)pa);
  if(idx < 0)
    panic("incref");
  
  acquire(&refcount.lock);
  refcount.count[idx]++;
  release(&refcount.lock);
}
```
- 페이지의 참조 카운트를 증가시키는 함수
- 잘못된 물리 주소에 대한 예외 처리
- 락 획득/해제를 통한 동시성 제어

#### 1.2 Modified Page Allocation (kalloc.c)
```c
void kfree(void *pa) {
  // ... 기존 검증 코드 ...

  int idx = pa2ref_index((uint64)pa);
  if(idx < 0)
    panic("kfree: invalid pa");

  acquire(&refcount.lock);
  if(refcount.count[idx] > 0) {
    refcount.count[idx]--;
    if(refcount.count[idx] > 0) {
      release(&refcount.lock);
      return;  // 아직 다른 프로세스가 사용 중
    }
  }
  release(&refcount.lock);

  // 실제 페이지 해제 로직
  memset(pa, 1, PGSIZE);  // 보안을 위해 메모리 내용 삭제
  struct run *r = (struct run*)pa;
  acquire(&kmem.lock);
  r->next = kmem.freelist;
  kmem.freelist = r;
  release(&kmem.lock);
}
```
- 페이지 해제 함수 수정
- 참조 카운트 확인 후 실제 해제 여부 결정
- 참조 카운트가 0이 될 때만 실제로 메모리 해제
- 메모리 내용을 1로 채워 보안 강화

```c
void* kalloc(void) {
  struct run *r;
  acquire(&kmem.lock);
  r = kmem.freelist;
  if(r)
    kmem.freelist = r->next;
  release(&kmem.lock);

  if(r) {
    memset((char*)r, 5, PGSIZE);  // 디버깅을 위해 5로 초기화
    int idx = pa2ref_index((uint64)r);
    if(idx < 0)
      panic("kalloc");
    acquire(&refcount.lock);
    refcount.count[idx] = 1;  // 새로 할당된 페이지의 참조 카운트 초기화
    release(&refcount.lock);
  }
  return (void*)r;
}
```
- 페이지 할당 함수 수정
- 새로 할당된 페이지의 참조 카운트를 1로 초기화
- 디버깅을 위해 메모리를 5로 초기화

#### 1.3 Modified Fork Implementation (vm.c)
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

    // 페이지를 읽기 전용으로 변경
    flags &= ~PTE_W;
    *pte = PA2PTE(pa) | flags;

    // 자식 프로세스에도 동일한 물리 페이지를 읽기 전용으로 매핑
    if(mappages(new, i, PGSIZE, pa, flags) != 0){
      goto err;
    }

    // 공유된 페이지의 참조 카운트 증가
    incref((void*)pa);
  }
  return 0;

 err:
  uvmunmap(new, 0, i / PGSIZE, 1);
  return -1;
}
```
- fork() 시 페이지 복사 대신 공유하도록 수정
- 부모 프로세스의 페이지를 읽기 전용으로 변경
- 자식 프로세스에 동일한 물리 페이지를 읽기 전용으로 매핑
- 각 공유 페이지의 참조 카운트 증가

### 2. Large Files 구현

#### 2.1 Modified Inode Structure (fs.h)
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
                          // NDIRECT개의 직접 블록
                          // 1개의 간접 블록
                          // 1개의 이중 간접 블록
};
```
- 아이노드 구조체에 이중 간접 블록 주소 추가
- NDIRECT개의 직접 블록 (0-10번 인덱스)
- 1개의 간접 블록 (11번 인덱스)
- 1개의 이중 간접 블록 (12번 인덱스)

#### 2.2 Block Allocation (fs.c)
```c
static uint bmap(struct inode *ip, uint bn) {
  uint addr, *a;
  struct buf *bp;

  // 직접 블록 처리
  if(bn < NDIRECT){
    if((addr = ip->addrs[bn]) == 0)
      ip->addrs[bn] = addr = balloc(ip->dev);
    return addr;
  }
  bn -= NDIRECT;

  // 간접 블록 처리
  if(bn < NINDIRECT){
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

  // 이중 간접 블록 처리
  if(bn < NDINDIRECT){
    // 첫 번째 레벨 간접 블록 로드
    if((addr = ip->addrs[NDIRECT+1]) == 0)
      ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    uint index1 = bn / NINDIRECT;
    
    // 두 번째 레벨 간접 블록 로드
    if((addr = a[index1]) == 0){
      addr = balloc(ip->dev);
      if(addr){
        a[index1] = addr;
        log_write(bp);
      }
    }
    brelse(bp);
    
    // 실제 데이터 블록 주소 로드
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
- 블록 번호(bn)에 따른 실제 디스크 블록 주소 매핑
- 직접 블록: 바로 접근
- 간접 블록: 한 번의 추가 디스크 접근
- 이중 간접 블록: 두 번의 추가 디스크 접근
- 필요한 경우 새로운 블록 할당

### 3. Symbolic Links 구현

#### 3.1 Symlink System Call (sysfile.c)
```c
uint64 sys_symlink(void) {
  char target[MAXPATH], path[MAXPATH];
  struct inode *ip;

  // 사용자 공간에서 경로 문자열 복사
  if(argstr(0, target, MAXPATH) < 0 || argstr(1, path, MAXPATH) < 0)
    return -1;

  begin_op();  // 파일 시스템 트랜잭션 시작

  // 심볼릭 링크용 새 아이노드 생성
  if((ip = create(path, T_SYMLINK, 0, 0)) == 0){
    end_op();
    return -1;
  }

  // 대상 경로를 아이노드의 데이터 블록에 저장
  if(writei(ip, 0, (uint64)target, 0, strlen(target)) != strlen(target)){
    iunlockput(ip);
    end_op();
    return -1;
  }

  iunlockput(ip);
  end_op();  // 파일 시스템 트랜잭션 종료
  return 0;
}
```
- 심볼릭 링크 생성을 위한 시스템 콜
- 대상 경로와 링크 경로를 인자로 받음
- T_SYMLINK 타입의 새로운 아이노드 생성
- 대상 경로를 아이노드의 데이터 블록에 저장
- 파일 시스템 트랜잭션으로 일관성 보장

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