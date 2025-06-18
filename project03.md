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

Copy-on-Write Fork를 구현하기 위해 다음과 같은 단계로 구현했습니다:

#### 1.1 Reference Counting 구현 (kalloc.c)

1) 참조 카운트 관리를 위한 전역 구조체 정의:
```c
struct {
  struct spinlock lock;  // 동시 접근 제어를 위한 스핀락
  int count[(PHYSTOP - KERNBASE) / PGSIZE];  // 각 물리 페이지별 참조 횟수 저장
} refcount;
```
- `lock`: 여러 프로세스가 동시에 참조 카운트를 수정하는 것을 방지
- `count[]`: 각 물리 페이지의 참조 횟수를 저장하는 배열
  - 배열 크기는 전체 물리 메모리를 페이지 크기로 나눈 값
  - 인덱스는 물리 주소를 PGSIZE로 나눈 값

2) 물리 주소를 배열 인덱스로 변환하는 함수:
```c
int pa2ref_index(uint64 pa) {
  if (pa < KERNBASE || pa >= PHYSTOP)
    return -1;
  return (pa - KERNBASE) / PGSIZE;
}
```
- `pa`: 변환할 물리 주소
- 유효성 검사: KERNBASE보다 작거나 PHYSTOP보다 크면 -1 반환
- 정상적인 경우: (물리주소 - KERNBASE) / PGSIZE 계산하여 인덱스 반환

3) 참조 카운트 증가 함수:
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
- 락 획득 → 카운트 증가 → 락 해제의 순서로 동작
- 잘못된 물리 주소에 대해서는 panic 호출

#### 1.2 페이지 할당/해제 수정 (kalloc.c)

1) 페이지 해제 함수 수정:
```c
void kfree(void *pa) {
  int idx = pa2ref_index((uint64)pa);
  if(idx < 0)
    panic("kfree: invalid pa");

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
실행 단계:
1. 물리 주소의 유효성 검사
2. 참조 카운트 확인 및 감소
3. 카운트가 0이 되면:
   - 페이지 내용을 1로 초기화 (보안)
   - 프리리스트에 페이지 추가
   - kmem 락을 통해 메모리 할당자 보호

2) 페이지 할당 함수 수정:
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
    if(idx < 0)
      panic("kalloc");
    acquire(&refcount.lock);
    refcount.count[idx] = 1;
    release(&refcount.lock);
  }
  return (void*)r;
}
```
실행 단계:
1. kmem 락 획득
2. 프리리스트에서 페이지 할당
3. 할당된 페이지가 있으면:
   - 페이지 내용을 5로 초기화 (디버깅용)
   - 참조 카운트를 1로 초기화
4. 할당된 페이지 주소 반환

#### 1.3 Fork 구현 수정 (vm.c)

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
    flags &= ~PTE_W;
    *pte = PA2PTE(pa) | flags;

    if(mappages(new, i, PGSIZE, pa, flags) != 0){
      goto err;
    }
    incref((void*)pa);
  }
  return 0;
}
```
실행 단계:
1. 부모 프로세스의 각 페이지에 대해:
   - `walk()`: 페이지 테이블 엔트리(PTE) 찾기
   - `PTE2PA()`: PTE에서 물리 주소 추출
   - `PTE_FLAGS()`: PTE의 플래그 비트들 추출
2. 페이지를 읽기 전용으로 변경:
   - `flags &= ~PTE_W`: 쓰기 권한 비트 제거
   - 수정된 플래그로 PTE 업데이트
3. 자식 프로세스에 매핑:
   - `mappages()`: 동일한 물리 페이지를 자식의 페이지 테이블에 매핑
   - 같은 플래그(읽기 전용)를 사용
4. 공유 설정:
   - `incref()`: 공유된 페이지의 참조 카운트 증가

### 2. Large Files 구현

#### 2.1 아이노드 구조체 수정 (fs.h)

```c
struct inode {
  uint addrs[NDIRECT+2];   // Data block addresses
}
```
구성 요소:
- `addrs[0..NDIRECT-1]`: 직접 블록 주소들 (0-10번 인덱스)
- `addrs[NDIRECT]`: 간접 블록 주소 (11번 인덱스)
- `addrs[NDIRECT+1]`: 이중 간접 블록 주소 (12번 인덱스)

#### 2.2 블록 할당 구현 (fs.c)

```c
static uint bmap(struct inode *ip, uint bn) {
  uint addr, *a;
  struct buf *bp;

  // 직접 블록 처리
  if(bn < NDIRECT) {
    if((addr = ip->addrs[bn]) == 0)
      ip->addrs[bn] = addr = balloc(ip->dev);
    return addr;
  }
  bn -= NDIRECT;

  // 간접 블록 처리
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

  // 이중 간접 블록 처리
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
}
```
실행 단계:
1. 직접 블록 (bn < NDIRECT):
   - 바로 `addrs[]` 배열에서 주소 반환
   - 없으면 새 블록 할당

2. 간접 블록 (bn < NINDIRECT):
   - 간접 블록 버퍼 읽기
   - 버퍼에서 블록 주소 찾기
   - 없으면 새 블록 할당
   - 버퍼 해제

3. 이중 간접 블록 (bn < NDINDIRECT):
   - 1차 간접 블록 처리:
     - 버퍼 읽기
     - index1 = bn / NINDIRECT로 엔트리 찾기
   - 2차 간접 블록 처리:
     - 버퍼 읽기
     - index2 = bn % NINDIRECT로 실제 블록 주소 찾기
   - 각 단계에서 필요시 새 블록 할당

### 3. Symbolic Links 구현

#### 3.1 Symlink 시스템 콜 구현 (sysfile.c)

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
실행 단계:
1. 인자 처리:
   - `target`: 심볼릭 링크가 가리킬 대상 경로
   - `path`: 생성할 심볼릭 링크의 경로
   - `argstr()`: 사용자 공간에서 문자열 복사

2. 파일 시스템 작업:
   - `begin_op()`: 트랜잭션 시작
   - `create()`: T_SYMLINK 타입의 새 아이노드 생성
   - `writei()`: 대상 경로를 아이노드 데이터에 저장
   - `iunlockput()`: 아이노드 잠금 해제 및 참조 감소
   - `end_op()`: 트랜잭션 종료

# 3. Results

# 4. Troubleshooting 