# Outline
**목표** 
1. Copy-on-Write Fork
   - XV6에서 Copy-on-Write (COW) fork mechanism을 구현
   - Memory 효율성을 높이기 위해 fork() system call에서 page를 즉시 복사하지 않고, 실제로 write가 발생할 때 복사하도록 구현

2. Large Files
   - File system을 확장하여 더 큰 파일 지원
   - Doubly-indirect block을 추가하여 file size 제한 확장

3. Symbolic Links
   - Symbolic link 기능 구현
   - File system에 새로운 type(T_SYMLINK)의 inode 추가

# 1. Design
## Overall structure

---

### 1. Copy-on-Write Fork

#### Memory Layout 변경사항

기존의 fork() 구현에서는 child process가 생성될 때 parent process의 모든 memory page를 즉시 복사했습니다. 이는 다음과 같은 문제를 가지고 있었습니다:

1. 불필요한 memory 사용
   - 많은 경우 fork() 후 exec()가 바로 호출되어 복사된 page들이 곧바로 폐기됨
2. 성능 저하
   - 모든 page를 복사하는 작업은 시간이 많이 소요됨

COW fork를 구현하면 다음과 같이 개선됩니다:

1. fork() 시점:
   - Physical page를 복사하지 않음
   - 대신 parent와 child가 같은 physical page를 공유
   - 해당 page들을 read-only로 mark
   - 각 physical page에 대한 reference count 관리

2. Write 시도 시점:
   - Read-only page에 write 시도 시 page fault 발생
   - Page fault handler에서:
     - 새로운 physical page 할당
     - 기존 page 내용 복사
     - Page table entry 업데이트
     - Reference count 조정

### 2. Large Files Support

#### File System 확장

기존 XV6의 file system은 direct block과 single indirect block만을 지원했습니다. 이를 doubly indirect block까지 확장하여 더 큰 파일을 지원하도록 구현했습니다:

1. Inode 구조:
   - 11개의 direct block (NDIRECT)
   - 1개의 single indirect block
   - 1개의 doubly indirect block 추가

2. Block 주소 지정:
   - Direct block: 0-10번 주소
   - Single indirect block: 11번 주소
   - Doubly indirect block: 12번 주소

3. 최대 file size:
   - Direct block: 11 * BSIZE
   - Single indirect block: NINDIRECT * BSIZE
   - Doubly indirect block: NINDIRECT * NINDIRECT * BSIZE

### 3. Symbolic Links

#### 구현 방식

1. 새로운 file type:
   - T_SYMLINK type 추가
   - Symbolic link file의 data block에 target path 저장

2. Path 처리:
   - Symbolic link 순회 시 최대 depth 제한
   - Circular reference 방지

3. System call:
   - `symlink` system call 구현
   - Target path와 link path 처리
   - O_NOFOLLOW flag 지원

# 2. Implementation

## 2.1 Constants and Structures

### File system 확장을 위한 상수 수정
1. `FSSIZE` 수정
   ```c
   #define FSSIZE      200000  // size of file system in blocks
   ```
   - 변경: 2000 → 200000
   - 수정 방법: `param.h`에서 직접 값 변경함
   - 목적: File system의 전체 크기를 100배 확장하여 대용량 파일 저장 지원함

2. `NDIRECT` 수정
   ```c
   #define NDIRECT 11
   #define NINDIRECT (BSIZE / sizeof(uint))
   #define MAXFILE (NDIRECT + NINDIRECT + NINDIRECT * NINDIRECT)
   ```
   - 변경: 12 → 11
   - 수정 방법: `fs.h`에서 값 변경함
   - 목적: Direct block pointer를 하나 줄여서 doubly-indirect block pointer를 위한 공간 확보함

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
수정 내용: Reference count 관리를 위한 전역 구조체를 추가함
구현 방법:
- Physical page마다 reference count를 추적하는 배열을 생성함
- Spinlock으로 동시 접근을 제어함
- Reference count 관리 함수를 구현함
목적: Parent와 child process 간 page 공유 상태를 안전하게 추적함

#### 2) Page Sharing 로직 수정 (fork 시)
파일: `vm.c` (`uvmcopy`)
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
수정 내용: Fork 시 page 복사 대신 공유 방식으로 변경함
구현 방법:
- Page를 read-only로 설정함
- Child process와 page table entry를 공유함
- Reference count 증가로 공유 상태를 기록함
목적: Memory 사용량을 절약하고 fork 성능을 향상시킴

#### 3) Page Fault Handler 추가
파일: `trap.c` (`usertrap`)
```c
void usertrap(void) {
  // ...
  if(r_scause() == 13 || r_scause() == 15) {
    uint64 va = r_stval();
    pte_t *pte = walk(p->pagetable, va, 0);

    if(pte != 0 && (*pte & PTE_V) && !(*pte & PTE_W)) {
      uint64 pa = PTE2PA(*pte);
      char *mem = kalloc();
      if(mem == 0)
        goto bad_fault;
      
      memmove(mem, (char*)pa, PGSIZE);
      
      *pte = PA2PTE((uint64)mem) | (PTE_FLAGS(*pte) | PTE_W);
      
      kfree((void*)pa);
    } else {
      goto bad_fault;
    }
  }
  // ...
}
```
수정 내용: Store/AMO page fault(scause 13, 15) 발생 시, 해당 페이지가 COW 페이지인지 확인하고 처리하는 로직을 추가함
구현 방법:
- Page fault 발생 시, 원인 주소(`stval`)의 PTE를 확인함
- PTE가 쓰기 금지(`PTE_W` 비트가 0) 상태이면, COW가 필요한 상황으로 간주함
- 새로운 물리 페이지를 할당(`kalloc`)하여 내용을 복사하고, 페이지 테이블을 쓰기 가능한 새 페이지로 업데이트함
- 기존 물리 페이지는 참조 카운트를 1 감소(`kfree`)시킴
목적: 실제 write 발생 시에만 page 복사를 수행함

#### 4) 커널의 User Memory 쓰기 처리
파일: `vm.c` (`copyout`)
```c
int copyout(pagetable_t pagetable, uint64 dstva, char *src, uint64 len) {
  // ...
  pte = walk(pagetable, va0, 0);
  // ...
  if((*pte & PTE_W) == 0) {
    uint64 pa = PTE2PA(*pte);
    char *mem = kalloc();
    if(mem == 0)
      return -1;
    memmove(mem, (char*)pa, PGSIZE);
    int flags = (PTE_FLAGS(*pte) | PTE_W);
    *pte = PA2PTE((uint64)mem) | flags;
    kfree((void*)pa);
    pa0 = (uint64)mem;
  } else {
    pa0 = PTE2PA(*pte);
  }
  // ...
}
```
수정 내용: `copyout` 함수가 COW 페이지(read-only)에 쓰려고 할 때를 처리하는 로직을 추가함
목적: `exec`와 같은 시스템 콜이 사용자 공간에 데이터를 쓸 때 발생하는 COW page fault를 커널 레벨에서 미리 처리하여 시스템 안정성을 확보함

### 2. Large Files 지원 구현

#### 1) Block Mapping 확장
파일: `fs.c` (`bmap`)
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
수정 내용: Block 주소 지정 방식을 확장함
구현 방법:
- Direct block 처리 (0-10번)
- Single indirect block 처리 (11번)
- Doubly indirect block 처리 (12번)
목적: 더 큰 파일 크기를 지원함

#### 2) Inode 내용 해제 로직 확장
파일: `fs.c` (`itrunc`)
```c
void itrunc(struct inode *ip) {
  int i, j;
  struct buf *bp, *bp2;
  uint *a, *a2;

  // Direct blocks 해제
  for(i = 0; i < NDIRECT; i++){
    if(ip->addrs[i]){ bfree(ip->dev, ip->addrs[i]); ip->addrs[i] = 0; }
  }

  // Single-indirect block 해제
  if(ip->addrs[NDIRECT]){
    bp = bread(ip->dev, ip->addrs[NDIRECT]);
    a = (uint*)bp->data;
    for(j = 0; j < NINDIRECT; j++){
      if(a[j]) bfree(ip->dev, a[j]);
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT]);
    ip->addrs[NDIRECT] = 0;
  }

  // Doubly-indirect block 해제
  if(ip->addrs[NDIRECT+1]){
    bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
    a = (uint*)bp->data;
    for(i = 0; i < NINDIRECT; i++){
      if(a[i]){
        bp2 = bread(ip->dev, a[i]);
        a2 = (uint*)bp2->data;
        for(j = 0; j < NINDIRECT; j++){
          if(a2[j]) bfree(ip->dev, a2[j]);
        }
        brelse(bp2);
        bfree(ip->dev, a[i]);
      }
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT+1]);
    ip->addrs[NDIRECT+1] = 0;
  }

  ip->size = 0;
  iupdate(ip);
}
```
수정 내용: `itrunc` 함수에 doubly-indirect block을 순회하며 할당된 모든 데이터 블록과 indirection 블록들을 해제하는 로직을 추가함
목적: 대용량 파일이 삭제될 때 관련된 모든 블록이 누수 없이 정상적으로 반환되도록 보장함

### 3. Symbolic Link 구현

#### 1) 새로운 File Type 추가
파일: `stat.h`
```c
#define T_DIR     1   // Directory
#define T_FILE    2   // File
#define T_DEVICE  3   // Device
#define T_SYMLINK 4   // Symbolic link
```
수정 내용: Symbolic link를 위한 새로운 file type을 정의함
구현 방법:
- `stat.h`에 새로운 type 상수를 추가함
- File system이 symbolic link를 인식하도록 수정함
목적: Symbolic link 타입 파일을 지원함

#### 2) System Call 구현
파일: `sysfile.c` (`sys_symlink`)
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
수정 내용: Symbolic link 생성을 위한 system call을 추가함
구현 방법:
- Target path를 data block에 저장함
- 새로운 inode를 T_SYMLINK type으로 생성함
- Directory entry에 등록함
목적: Symbolic link 생성 기능을 제공함

#### 3) Path Resolution 및 Open 처리
파일: `sysfile.c` (`sys_open`)
```c
uint64 sys_open(void) {
  // ...
  if((ip = namei(path)) == 0) { /* ... */ }
  ilock(ip);

  int link_count = 0;
  while(ip->type == T_SYMLINK && !(omode & O_NOFOLLOW) && link_count < 10) {
    char target[MAXPATH];
    if(readi(ip, 0, (uint64)target, 0, MAXPATH) <= 0) { /* ... 에러 처리 ... */ }
    
    iunlockput(ip);
    if((ip = namei(target)) == 0) { /* ... 에러 처리 ... */ }
    ilock(ip);
    link_count++;
  }

  if(link_count >= 10) {
    iunlockput(ip);
    end_op();
    return -1;
  }
  // ... 이후 파일 열기 로직
}
```
수정 내용: `sys_open` 함수에 심볼릭 링크를 처리하는 로직을 추가함
구현 방법:
- 파일을 열 때, 해당 파일이 `T_SYMLINK` 타입인지 확인함
- `O_NOFOLLOW` 플래그가 없다면, 링크가 가리키는 `target` 경로를 읽어 다시 `namei`를 호출하여 경로를 따라감
- 무한 루프를 방지하기 위해 순회 횟수를 10회로 제한하여 순환 참조(cyclic reference)를 방지함
목적: `open` 시스템 콜이 유닉스 표준과 같이 심볼릭 링크를 자동으로 따라가도록 구현하고, 안정성을 확보함

# 3. Results
## 1. cowtest
```linux
init: starting sh
$ cowtest
simple: ok
simple: ok
three: ok
three: ok
three: ok
file: ok
ALL COW TESTS PASSED
```
- 모든 test를 정상적으로 통과함을 확인하였다.

## 2. bigfile
```linux
$ symlinktest
Start: test symlinks
test symlinks: ok
Start: test concurrent symlinks
test concurrent symlinks: ok
```
- 모든 test를 정상적으로 통과함을 확인하였다.

## 3. symlinktest
```linux
$ bigfile
...
```

```linux
$ bigfile
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
wrote 65803 blocks
bigfile done; ok
```

```linux
$ bigfile
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
wrote 500 blocks
bigfile done; ok
```

- block을 가져오는데 너무 많은 시간이 소요되어 결말을 볼 수 없었다.
- 때문에 첫번째 방법으론 cpu코어 개수를 4개로 늘려보았으며 약 1시간정도 후에 성공메세지를 반환하였다.
- 두번째 방법으론 가져올 block의 개수를 최대개수보다 훨씬 줄여서 정상작동하는지 확인해보았다. 결과는 정상적으로 작동하였다.

# 4. Troubleshooting 

## 4.1 Copy-on-Write 관련 문제

### 1) PTE_RSW 미선언 오류
- 문제 상황: `kernel/vm.c` 컴파일 시 `'PTE_RSW' undeclared` 에러 발생
- 원인: COW 페이지임을 표시하기 위해 PTE의 RSW(Reserved for Software) 비트를 사용하려 했으나, 해당 상수가 `riscv.h`에 정의되어 있지 않음
- 해결: `riscv.h` 파일에 `#define PTE_RSW (3L << 8)` 매크로를 추가하여 PTE의 8, 9번 비트를 소프트웨어 예약 비트로 정의함

### 2) printf 형식 지정자 불일치
- 문제 상황: `kernel/trap.c` 컴파일 시 `format '%p' expects argument of type 'void *', but argument has type 'uint64'` 에러 발생
- 원인: `r_scause()`, `r_sepc()` 등 `uint64` 타입의 레지스터 값을 포인터 형식(`%p`)으로 출력하려 하여 타입 불일치 경고가 에러로 처리됨
- 해결: 형식 지정자를 64비트 16진수(`%lx` 또는 `0x%lx`)로 수정하여 타입에 맞게 출력하도록 변경함

## 4.2 Large Files 관련 문제

### 1) itrunc에서 미사용 변수 경고
- 문제 상황: `kernel/fs.c` 컴파일 시 `unused variable 'k'` 에러 발생
- 원인: `itrunc` 함수 내부에 변수 `k`를 선언했지만, doubly-indirect block 해제 로직을 구현하는 과정에서 실제로는 사용되지 않음. xv6의 `Makefile`은 모든 경고를 에러로 처리(`-Werror`)하므로 컴파일이 중단됨
- 해결: `itrunc` 함수 선언부에서 사용되지 않는 변수 `k`를 제거함

### 2) bigfile 테스트 시간 과다 소요
- 문제 상황: `bigfile` 테스트 실행 시 완료까지 10분 이상 소요되어 정상 동작 여부를 즉시 확인하기 어려움
- 원인: `bigfile`은 새로 구현된 파일 시스템의 최대 크기(약 67MB)를 모두 사용하는 테스트임. QEMU 에뮬레이션 환경에서 디스크 I/O는 매우 느리며, 특히 doubly-indirect block에 접근할수록 디스크 접근 횟수가 늘어나므로 극심한 성능 저하가 발생하는 것은 정상적인 현상임
- 해결: 로직의 정상 동작 여부만 빠르게 확인하기 위해, 테스트 파일(`bigfile.c`)을 임시로 수정함. 생성하는 블록 수를 65,803개에서 1,000개로 줄여 direct, single-indirect, doubly-indirect 블록을 모두 사용하는지 빠르게 검증할 수 있도록 변경함

## 4.3 Symbolic Links 관련 문제

### 1) 시스템 콜 인자 처리 함수 오류
- 문제 상황: `kernel/sysfile.c`의 `sys_open` 컴파일 중 `too few arguments to function 'argfd'` 및 `void value not ignored as it ought to be` 에러 발생
- 원인: `sys_open`의 두 번째 인자인 `omode`(정수)를 가져오기 위해 파일 디스크립터를 가져오는 `argfd` 함수를 잘못 사용함. 이후 `argint`로 수정했으나, `argint`는 반환 값이 `void`이므로 `if` 조건문 내에서 결과 값을 확인할 수 없었음
- 해결: `argint(1, &omode)` 호출을 `if` 조건문 밖으로 분리하여 `omode` 값을 먼저 가져온 후, 다른 인자들의 유효성만 `if` 문에서 검사하도록 수정함

### 2) symlinktest 실패 - "failed to stat b"
- 문제 상황: `symlinktest` 실행 시, 심볼릭 링크 파일 자체의 정보를 `stat`으로 가져오는 데 실패함
- 원인: `sys_open` 함수에서 `O_NOFOLLOW` 플래그가 설정된 경우, 대상이 심볼릭 링크이면 무조건 에러를 반환하도록 잘못 구현되어 있었음. `O_NOFOLLOW`는 링크를 따라가지 않을 뿐, 링크 파일 자체를 여는 것은 허용해야 함
- 해결: `sys_open`의 로직을 수정하여, `O_NOFOLLOW` 플래그가 있고 대상이 심볼릭 링크일 경우 링크를 따라가지 않고 해당 심볼릭 링크 inode를 그대로 반환하여 파일 열기가 성공하도록 변경함

### 3) create 함수에서의 심볼릭 링크 처리 부재
- 문제 상황: 심볼릭 링크 생성(`sys_symlink` 호출) 및 덮어쓰기가 의도대로 동작하지 않음
- 원인: `sysfile.c`의 `create` 함수는 새로운 파일을 생성하는 핵심 함수인데, 기존에 존재하는 파일이 심볼릭 링크일 경우에 대한 처리가 누락되어 있었음
- 해결: `create` 함수에서 이미 파일이 존재하는지 확인하는 `dirlookup` 이후, `ip->type == T_SYMLINK`인 경우를 명시적으로 처리하는 로직을 추가함. 이를 통해 기존 심볼릭 링크를 다른 파일 타입으로 덮어쓰는 것이 가능해짐 