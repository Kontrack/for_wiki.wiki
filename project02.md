# Outline
**목표** 
- XV6안에서 간소화된 kernel-level의 thread를 구현한다.
- user level에서 thread의 생성과 종료 및 자원회수를 제어할 수 있도록 clone과 join에 대한 systemcall을 구현한다.

<img width="717" alt="image" src="https://github.com/user-attachments/assets/1ac7ebbe-c0aa-45ba-8c73-142fc0092fe3" />


# 1. Design
## Overall structure

---

![image](https://github.com/user-attachments/assets/2cfd902c-27a9-4550-93a3-03fe42c44037)
xv6에서의 기본적인 memory layout은 위 그림과 같이 text, data, guard page, stack, heap 영역으로 구성되어 있다. 이를 커널 수준 스레드를 지원하도록 다음과 같이 수정해야 한다.
- 공유 영역:
  - text, data, heap 영역은 모든 스레드가 공유하도록 유지
  - 프로세스의 페이지 테이블도 모든 스레드가 공유
- 스레드별 독립 영역:
  - 각 스레드는 독립적인 스택 영역 필요
  - 메인 스레드는 기존 스택 영역 사용
  - 각 스레드들에게 PAGESIZE 크기의 새로운 스택 할당
  - 각 스레드 스택은 guard page로 보호되어야 함
- 메모리 관리:
  - 스레드 생성 시 stack 영역에 새로운 스택 공간 할당
  - 스레드 종료 시 할당된 스택 메모리 회수 가능하도록 구현
  - 프로세스의 전체 메모리 크기(sz)는 모든 스레드가 공유하며 관리

해당 조건에 맞게 수정하고 나면 thread를 포함하는 memory layout은 다음과 같아진다.
```text
KERNBASE -->  +----------------------------------------+
              |                                        |
              |                heap                    |
              |          (shared by threads)           |
              |                                        |
              |                                        |
              +----------------------------------------+
              |                                        |
              |          Thread 2 Stack (PAGESIZE)     |
              |                                        |
              +----------------------------------------+
              |            Guard Page 2                |
              +----------------------------------------+
              |                                        |
              |          Thread 1 Stack (PAGESIZE)     |
              |                                        |
              +----------------------------------------+
              |            Guard Page 1                |
              +----------------------------------------+
              |                                        |
              |         Main Thread Stack              |
              |            (PAGESIZE)                  |
              |                                        |
              +----------------------------------------+
              |            Guard Page 0                |
              +----------------------------------------+
              |                                        |
              |              Data                      |
              |        (shared by threads)             |
              |                                        |
              +----------------------------------------+
              |                                        |
              |              Text                      |
              |        (shared by threads)             |
              |                                        |
0 --------->  +----------------------------------------+
```
각 스레드는 독립적인 실행을 위해 자신만의 스택 영역을 가지며, 이는 guard page로 보호된다. 메인 스레드는 기존의 스택 영역을 사용하고, 추가로 생성되는 스레드들은 각각 PAGESIZE 크기의 새로운 스택 영역을 할당받는다. text, data, heap 영역은 모든 스레드가 공유하여 사용하며, 이를 통해 효율적인 메모리 관리와 스레드 간 통신이 가능해진다. 각 스레드의 스택은 스택 오버플로우를 방지하기 위해 guard page로 분리되어 있으며, 이는 스레드 간의 스택 침범을 막아준다.

### 1. Thread 구조
- 파일: **proc.h**, **proc.c**
- 프로세스 구조체(struct proc)에 스레드 관련 필드를 추가하여 구현하였다.
- is_thread: 해당 프로세스가 스레드인지 표시, **해당 변수는 thread가 main thread인지 아닌지 파악할 때도 사용된다.**
- userStack: 스레드의 사용자 스택 주소를 저장
- 스레드는 부모 프로세스의 자원을 공유하므로 pagetable, sz 등을 공유하도록 설계하였다.

### 2. clone
부모 process로부터 새로운 스레드를 생성한다.
- 부모 프로세스의 페이지 테이블을 공유
- 독립적인 trapframe 할당
- 사용자 스택은 인자로 받은 주소 사용
- 시작 함수(fcn)와 인자(arg1, arg2)를 trapframe에 설정

### 3. join
스레드의 종료를 기다리고 자원을 회수한다.
- 부모 프로세스는 자식 스레드가 ZOMBIE 상태가 될 때까지 대기
- 종료된 스레드의 스택 주소를 반환하여 사용자가 해제할 수 있도록 함
- 스레드 종료 시 공유 자원(페이지 테이블 등)은 마지막 스레드/프로세스가 정리

### 4. 메모리 관리
- growproc(): 메모리 크기 변경 시 모든 스레드가 공유하도록 수정
- freeproc(): 스레드 종료 시 공유 자원은 보존하도록 수정

---

# 2. Implement

---

### 1. PCB 구조체 멤버변수 추가
```c
//proc.h
⋯
struct proc {
  struct spinlock lock;

  // p->lock must be held when using these:
  enum procstate state;        // Process state
  void *chan;                  // If non-zero, sleeping on chan
  int killed;                  // If non-zero, have been killed
  int xstate;                  // Exit status to be returned to parent's wait
  int pid;                     // Process ID

  int is_thread;           // thread인지 여부를 나타내는 플래그
  void* userStack;         // thread의 user stack 포인터
}
⋯
```
- is_thread: 해당 프로세스가 thread인지 일반 프로세스인지 구분하기 위한 플래그
- userStack: thread의 user stack 주소를 저장하는 포인터입니다. join() 시에 stack 반환에 사용

### 2. clone()
```c
//proc.c
⋯
int clone(void(*fcn)(void*, void*), void* arg1, void* arg2, void* stack) {
  struct proc* p = myproc();
  struct proc* np;
  
  // 새로운 프로세스 할당
  if ((np = allocproc()) == 0) {
    return -1;
  }
  
  // thread 관련 설정
  np->userStack = stack;
  np->is_thread = 1;
  
  // 부모 프로세스 설정
  acquire(&wait_lock);
  np->parent = p;
  np->sz = p->sz;
  release(&wait_lock);
  
  // 페이지 테이블 공유
  np->pagetable = p->pagetable;
  
  // trapframe 설정 - thread 시작점과 인자 설정
  np->trapframe->sp = (uint64)stack + PGSIZE;
  np->trapframe->epc = (uint64)fcn;
  np->trapframe->a0 = (uint64)arg1;
  np->trapframe->a1 = (uint64)arg2;
  
  np->state = RUNNABLE;
  return np->pid;
}
⋯
```

1. 현재 실행 중인 프로세스 가져오기
```c
struct proc* p = myproc();
```
- 현재 실행 중인 프로세스(= thread의 부모)를 가져옴

2. 새로운 프로세스 구조체 할당
```c
struct proc* np;
if ((np = allocproc()) == 0) return -1;
```
- allocproc()을 통해 새로운 proc 구조체를 할당
- 실패 시 -1 반환

3. Thread 전용 정보 설정
```c
np->userStack = stack;
np->is_thread = 1;
```
- 이 thread가 사용할 user stack 포인터를 저장
- is_thread == 1로 설정하여 일반 프로세스와 구분

4. 부모 프로세스 지정 및 크기 공유
```c
acquire(&wait_lock);
np->parent = p;
np->sz = p->sz;
release(&wait_lock);
```
- 부모 프로세스를 p(현재 프로세스)로 설정
- sz는 프로세스 전체 가상 주소 크기 → 모든 thread가 공유해야 하므로 복사

5. 페이지 테이블 공유
```c
np->pagetable = p->pagetable;
```
- 모든 thread가 같은 memory layout (text, data, heap)을 보게 됨

6. Trapframe 설정 (user → kernel context)
```c
np->trapframe->sp = (uint64)stack + PGSIZE;
np->trapframe->epc = (uint64)fcn;
np->trapframe->a0 = (uint64)arg1;
np->trapframe->a1 = (uint64)arg2;
```
- sp: user stack의 top부터 시작
- epc: thread의 진입점 함수 (fcn) 주소
- a0, a1: 해당 함수에 전달될 두 개의 인자

7. 스케줄러 준비
```c
np->state = RUNNABLE;
```
- 해당 스레드를 RUNNABLE 상태로 설정해 다음 스케줄링에서 선택될 수 있도록 함

### 3. join()
```c
//proc.c
⋯
int join(void** stack) {
  struct proc* current = myproc();
  int havekids;
  
  while(1) {
    havekids = 0;
    acquire(&wait_lock);
    
    // thread 테이블 검색
    for(thread = proc; thread < &proc[NPROC]; thread++) {
      if(thread->parent == current && thread->is_thread) {
        havekids = 1;
        
        // thread가 종료되었는지 확인
        if(thread->state == ZOMBIE) {
          *stack = thread->userStack;  // 스택 포인터 반환
          int thread_id = thread->pid;
          freeproc(thread);
          return thread_id;
        }
        
        sleep(current, &wait_lock);
      }
    }
    
    if(!havekids) return -1;
  }
}
```
메인 로직:
- 현재 프로세스의 자식 스레드 중 하나가 종료될 때까지 기다림
- 종료된 스레드의 userStack 포인터를 반환하여 free() 등의 처리를 가능하게 함
- 종료된 스레드의 pid를 반환
- 종료된 스레드가 없다면 계속 sleep
- 스레드가 없다면 -1 반환

1. 현재 실행 중인 프로세스 가져오기
```c=
struct proc* current = myproc();
int havekids;
```
- current: 현재 실행 중인 thread의 main thread
- havekids: 자식 스레드가 존재하는지 확인하기 위한 flag

2. 무한 루프 내부에서 스레드 검색
```c
while(1) {
  havekids = 0;
  acquire(&wait_lock);
```
- 모든 스레드를 탐색하면서 자식 thread가 있는지 검사
- wait_lock을 잡아 동시에 다른 프로세스가 접근하지 못하도록 함

3. 자식 스레드인지 확인
```c
for(thread = proc; thread < &proc[NPROC]; thread++) {
  if(thread->parent == current && thread->is_thread) {
    havekids = 1;
```
- thread->parent == current: 이 스레드는 현재 프로세스의 자식
- thread->is_thread: 일반 자식 프로세스가 아니라 thread임을 확인

4. 자식 스레드가 종료되었는지 확인
```c
if(thread->state == ZOMBIE) {
  *stack = thread->userStack;
  int thread_id = thread->pid;
  freeproc(thread);
  return thread_id;
}
```
- ZOMBIE: 스레드 종료 상태
- 종료된 경우:
  - 해당 스레드가 사용한 userStack 포인터를 넘김 → 호출자가 해제 가능
  - thread->pid를 반환 → 어떤 스레드가 종료되었는지 알 수 있음
  - freeproc()을 통해 커널 구조체 정리

5. 아직 종료되지 않았으면 sleep
```c
sleep(current, &wait_lock);
```
- 해당 스레드가 아직 종료되지 않았다면 현재 프로세스는 sleep
- 종료 시 wakeup()에 의해 다시 실행됨

6. 자식 스레드가 하나도 없으면 -1 반환
```c
if(!havekids) return -1;
```
- havekids가 0으로 유지되었다면 자식 스레드가 없는 경우 → 더 이상 기다릴 대상 없으니 -1 반환

### 4. growproc() 수정
```c
//proc.c
⋯
int growproc(int n) {
  uint64 sz;
  struct proc* p = myproc();
  
  // thread인 경우 부모 프로세스의 크기를 사용
  if (p->is_thread) {
    sz = p->parent->sz;
  } else {
    sz = p->sz;
  }
  
  // ... memory allocation logic ...
  
  // thread인 경우 부모 프로세스의 크기도 업데이트
  if (p->is_thread) {
    p->parent->sz = sz;
  }
  p->sz = sz;
  return 0;
}
⋯
```
스레드를 도입했기 때문에 sz 값은 모든 스레드와 공유되는 하나의 논리적 주소 공간을 의미해야 한다.
따라서 p->sz뿐 아니라 p->parent->sz를 참조 및 업데이트하는 코드를 추가하였다.

```c
if (p->is_thread) {
  sz = p->parent->sz;
} else {
  sz = p->sz;
}
```
- 스레드(is_thread == 1)인 경우, 메모리 공간은 부모와 공유
- parent->sz를 기준으로 uvmalloc() 등 수행

```c
if (p->is_thread)
  p->parent->sz = sz;
p->sz = sz;
```
- 메모리 확장 후 sz는 모든 스레드가 공유해야 하므로 부모 프로세스의 sz도 업데이트
- p->sz도 같이 갱신 (consistency 유지)

### 5. freeproc() 수정
```c
//proc.c
⋯
static void freeproc(struct proc* p) {
  if (p->trapframe)
    kfree((void*)p->trapframe);
  if (p->pagetable && !p->is_thread) {
    proc_freepagetable(p->pagetable, p->sz);
  }
  // ... rest of cleanup ...
}
⋯
```
thread는 부모 프로세스와 pagetable을 공유하기 때문에, thread가 종료되더라도 pagetable을 해제하지 않도록 조건을 추가
- p->is_thread == 1인 경우 → pagetable 공유 중이므로 해제 금지
- p->is_thread == 0인 경우만 → 정상적으로 pagetable 해제

### 6. scheduler() 수정
```c
//proc.c
⋯
void scheduler(void) {
  // ... existing code ...
  if (p->state == RUNNABLE) {
    uvmunmap(p->pagetable, TRAPFRAME, 1, 0);
    mappages(p->pagetable, TRAPFRAME, PGSIZE, (uint64)p->trapframe, PTE_R | PTE_W);
    // ... rest of scheduling ...
  }
}
⋯
```
각 thread는 자신만의 trapframe을 가지므로, context switch 시 uvmunmap과 mappages을 통해 trapframe 매핑을 업데이트하였다.

### 7. exit()/kill() 수정
```c
//proc.c
⋯
void exit(int status) {
  struct proc* p = myproc();
  
  // 모든 child thread 종료
  for (struct proc* t = proc; t < &proc[NPROC]; t++) {
    if (t != p && t->is_thread && t->parent == p) {
      acquire(&t->lock);
      t->killed = 1;
      if (t->state == SLEEPING)
        t->state = RUNNABLE;
      release(&t->lock);
    }
  }
  // ... rest of exit logic ...
}
⋯
int kill(int pid) {
  // ... existing code ...
  if(!p->is_thread) {
    // 메인 thread인 경우 모든 child thread도 종료
    for(tp = proc; tp < &proc[NPROC]; tp++) {
      if(tp != p && tp->parent == p && tp->is_thread) {
        tp->killed = 1;
      }
    }
  } else {
    // 일반 thread인 경우 해당 thread만 종료
    p->killed = 1;
  }
  // ... rest of kill logic ...
}
⋯
```
main thread를 exit/kill하면 모든 child thread도 함께 종료되며 일반 thread를 exit/kill하면 해당 thread만 종료되도록 종료 전에 main thread인지 확인 후 main thread라면 모든 child를 찾아 killed를 1로 만든다.

### 8. exec() 수정
```c
//exec.c
⋯
int exec(char *path, char **argv) {
  // ... existing declarations ...
  struct proc *p = myproc();
  
  // thread인 경우 exec을 허용하지 않음
  if(p->is_thread) {
    return -1;
  }
  
  // 현재 프로세스의 모든 thread 종료
  for(struct proc *t = proc; t < &proc[NPROC]; t++) {
    if(t != p && t->parent == p && t->is_thread) {
      acquire(&t->lock);
      t->killed = 1;
      if(t->state == SLEEPING)
        t->state = RUNNABLE;
      release(&t->lock);
    }
  }
⋯
```
exec() 실행 전에 현재 프로세스의 모든 thread들을 종료시키도록 수정

### 9. thread_create() / thread_join()
- thread_create()
  - 페이지 정렬 및 guard page를 위해 스택 2 페이지를 할당
  - 페이지 경계에 맞게 stack을 정렬하여 clone()에 넘김 → 커널에서 sp로 사용됨
  - 나중에 스택을 해제하기 위해 tid 기반으로 배열에 저장 *여기서 tid가 배열 인덱스로 쓰이기 때문에 clone이 반환하는 pid가 0 이상 100 미만이라는 보장이 있어야 함

---

# 3. Result
## 0. 기존 scheduler
```linux
xv6 kernel is booting

init: starting sh
$ test
FCFS & MLFQ test start

[Test 1] FCFS Queue Execution Order
Process 4 is running
Process 5 is running
Process 6 is running
Process 7 is running
Process 4 finished (total = 100000)
Process 6 finished (total = 100000)
ProcesProcess 5 finished (total = 100000)
s 7 finished (total = 100000)
[Test 1] FCFS Test Finished
```
- process가 switch되면 그때 CPU를 잡게된 process의 pid를 출력하도록 testc code를 설계했다.
- RR방식이라 time quantum에 영향을 받는다. 한 process가 자신의 일을 끝마칠 때까지 CPU를 점유하고 있는 것이 아니라 번갈아가며 일을 수행하고 있는 것을 볼 수 있다.

## 1. [Test 1] FCFS Test
```linux
init: starting sh
$ test
FCFS & MLFQ test start

[Test 1] FCFS Queue Execution Order
Process 4 is running
Process 4 finished (total = 100000)
Process 5 is running
Process 5 finished (total = 100000)
Process 6 is running
Process 6 finished (total = 100000)
Process 7 is running
Process 7 finished (total = 100000)
[Test 1] FCFS Test Finished

nothing has been changed *FCFC->FCFS
successfully changed to MLFQ mode! *FCFC->MLFQ
```
- 한 process가 일을 다 끝마치고 나서야 process간 switch가 일어나는 것을 볼 수 있다.
- 이후 있을 test를 위한 mlfqmode로의 switch도 정상작동한다.

## 2. [Test 2] MLFQ Test
```linux
[Test 2] MLFQ Scheduling

=== MLFQ Queue List ===
Global tick: 0

--- Level 0 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|     1 | SLEEPING   |        3 |   0 |
|     2 | SLEEPING   |        3 |   0 |
|     3 | SLEEPING   |        3 |   0 |
|     8 | RUNNABLE   |        3 |   0 |
|     9 | RUNNABLE   |        3 |   0 |
|    10 | RUNNABLE   |        3 |   0 |
|    11 | RUNNABLE   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 1 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+

--- Level 2 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+
⋯
=== MLFQ Queue List ===
Global tick: 49

--- Level 0 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|     1 | SLEEPING   |        3 |   0 |
|     2 | SLEEPING   |        3 |   0 |
|     3 | SLEEPING   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 1 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+

--- Level 2 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|     8 | RUNNABLE   |        1 |   0 |
|     9 | RUNNABLE   |        1 |   0 |
|    10 | RUNNABLE   |        2 |   3 |
|    11 | RUNNABLE   |        2 |   0 |
+-------+------------+----------+-----+


=== MLFQ Queue List === *priority boosting 발생
Global tick: 50

--- Level 0 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|     1 | SLEEPING   |        3 |   0 |
|     2 | SLEEPING   |        3 |   0 |
|     3 | SLEEPING   |        3 |   0 |
|     8 | RUNNABLE   |        3 |   0 |
|     9 | RUNNABLE   |        3 |   0 |
|    10 | RUNNABLE   |        3 |   0 |
|    11 | RUNNABLE   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 1 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+

--- Level 2 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+
⋯
Process 9 (MLFQ L0-L2 hit count):
L0: 10278
L1: 25365
L2: 64357
⋯
Process 10 (MLFQ L0-L2 hit count):
L0: 8689
L1: 29805
L2: 61506
⋯
Process 8 (MLFQ L0-L2 hit count):
L0: 9088
L1: 18868
L2: 72044
⋯
Process 11 (MLFQ L0-L2 hit count):
L0: 7495
L1: 24477
L2: 68028

=== MLFQ Queue List ===
Global tick: 195

--- Level 0 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|     1 | SLEEPING   |        3 |   0 |
|     2 | SLEEPING   |        3 |   0 |
|     3 | RUNNABLE   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 1 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+

--- Level 2 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+

[Test 2] MLFQ Test Finished

nothing has been changed *MLFQ->MLFQ
successfully changed to FCFS mode! *MLFQ->FCFS
```
- 확실히 process의 작업 종료 순서가 불규칙해졌다.
- 처음에 모든 process가 정상적으로 L0으로 진입하였다.
- 이후 자신의 tick을 모두 소진할 때마다 정상적으로 level이 내려가고 L2에서는 priority가 감소하는 것을 볼 수 있었다.
- globaltick%50 = 0이 되자 priority boosting이 정상적으로 일어나는 것을 볼 수 있었다.
- 최종적 queue상태는 모체 process(pid 3)만 runnable로 남아있는 것을 볼 수 있었다.
- 모든 작업을 마치고 MLFQ->FCFS mode전환 test를 하기 위한 mode switching도 정상적으로 동작하였다.

## 3. [Test 3] FCFS Test after mode switching
```linux
[Test 3] FCFS Queue Execution Order
Process 12 is running
Process 12 finished (total = 20000)
Process 13 is running
Process 13 finished (total = 20000)
Process 14 is running
Process 14 finished (total = 20000)
Process 15 is running
Process 15 finished (total = 20000)
[Test 3] FCFS Test Finished
successfully changed to MLFQ mode! *FCFS->MLFQ
```
- mode switching 후에도 FCFS 스케줄러는 정상적으로 작동하였다.

## 4. [Test 4] voluntarilly yield/sleep & getlev
```linux
⋯
=== MLFQ Queue List ===
Global tick: 21

--- Level 0 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|     1 | SLEEPING   |        3 |   0 |
|     2 | SLEEPING   |        3 |   0 |
|     3 | SLEEPING   |        3 |   0 |
|    18 | SLEEPING   |        3 |   0 |
|    16 | SLEEPING   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 1 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|    17 | RUNNABLE   |        3 |   0 |
|    19 | RUNNABLE   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 2 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+

pid 17 yield
level of process 17 before yield is 1

=== MLFQ Queue List ===
Global tick: 22

--- Level 0 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|     1 | SLEEPING   |        3 |   0 |
|     2 | SLEEPING   |        3 |   0 |
|     3 | SLEEPING   |        3 |   0 |
|    18 | SLEEPING   |        3 |   0 |
|    16 | SLEEPING   |        3 |   0 |
|    17 | RUNNABLE   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 1 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|    19 | RUNNABLE   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 2 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+
⋯
=== MLFQ Queue List ===
Global tick: 41

--- Level 0 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|     1 | SLEEPING   |        3 |   0 |
|     2 | SLEEPING   |        3 |   0 |
|     3 | SLEEPING   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 1 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|    18 | RUNNABLE   |        3 |   0 |
|    16 | RUNNABLE   |        3 |   1 |
|    19 | RUNNABLE   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 2 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+

pid 16 sleep
level of process 16 before sleep is 1

=== MLFQ Queue List ===
Global tick: 42

--- Level 0 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|     1 | SLEEPING   |        3 |   0 |
|     2 | SLEEPING   |        3 |   0 |
|     3 | SLEEPING   |        3 |   0 |
|    16 | SLEEPING   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 1 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|    18 | RUNNABLE   |        3 |   0 |
|    19 | RUNNABLE   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 2 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+
⋯
```
- pid 17이 자발적 yield를 하자 priority, tq가 초기화되고 다시 L0에 들어가 스케줄링 대상이 되는 것을 확인할 수 있었다. 이때 yield 전의 level을 getlev system call로 출력해보았을때도 1로 정상적으로 출력되었다.
- pid 16이 sleep에 들어갔을 때도 정상적으로 PCB가 초기화되고 L0으로 들어가는 것을 볼 수 있었다.

## 5. [Test 5] setpriority
```linux
⋯
=== MLFQ Queue List ===
Global tick: 188

--- Level 0 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|     1 | SLEEPING   |        3 |   0 |
|     2 | SLEEPING   |        3 |   0 |
|     3 | SLEEPING   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 1 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+

--- Level 2 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|    20 | RUNNABLE   |        0 |   1 |
|    21 | RUNNABLE   |        2 |   0 |
|    22 | RUNNABLE   |        0 |   0 |
|    23 | RUNNABLE   |        3 |   2 |
+-------+------------+----------+-----+

pid 23 priority changed to 3

=== MLFQ Queue List ===
Global tick: 189

--- Level 0 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|     1 | SLEEPING   |        3 |   0 |
|     2 | SLEEPING   |        3 |   0 |
|     3 | SLEEPING   |        3 |   0 |
+-------+------------+----------+-----+

--- Level 1 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
| -     | -          | -        | -   |
+-------+------------+----------+-----+

--- Level 2 ---
+-------+------------+----------+-----+
| PID   | State      | Priority | TQ  |
+-------+------------+----------+-----+
|    20 | RUNNABLE   |        0 |   1 |
|    21 | RUNNABLE   |        2 |   0 |
|    22 | RUNNABLE   |        0 |   0 |
|    23 | RUNNABLE   |        3 |   3 |
+-------+------------+----------+-----+
⋯
```
- pid 23의 priority가 setpriority 이후 정상적으로 3으로 변경된 것을 확인하였다.

---

# 4. Troubleshooting
## 1. panic: acquire
- 처음 스케줄러 코드를 수정하고 make qemu로 실행해보았을 때 panic: acquire가 발생했다. 이건 이미 락을 잡고 있는 상태에서 다시 acquire를 시도했거나, 락이 초기화되지 않았거나 손상된 상태에서 잡으려고 할 때 발생한다. 알고보니 내가 release되지 않은 lock을 잡으려 했기 때문에 이런 상황이 발생했다. release문을 조건문 안에 넣어 처리했기 때문에 일부 process에서는 해당 조건을 만족하지 못해 release문을 거치지 못한채 다시 lock을 acquire하려 했던 것이다. 이에 모든 process에서 한번 잡은 lock은 다시 해제할 수 있도록 코드를 수정해주었다.