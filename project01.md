# Outline
**목표** 
- XV6안에서 FCFS와 MLFQ 기반의 scheduler를 구현한다.
- user level에서 스케줄러의 모드 전환 또는 PCB의 필드 접근을 위한 getter와 setter를 system call로 구현한다.

<img width="254" alt="image" src="https://github.com/user-attachments/assets/e7d0d676-9995-43fc-853c-6708124d1009" />

<img width="244" alt="image" src="https://github.com/user-attachments/assets/0f4324e8-d1c4-472e-93b8-e84041ed2fea" />


# 1. Design
## Overall structure

---

![운체1](https://github.com/user-attachments/assets/a896874e-0259-4155-bcec-231f28d5f5dd)
### 1. scheduler
- **파일:** `proc.c`
- proc.c의 scheduler 함수를 수정하여 전체 스케줄러를 구현하였다.
- proc.c 내에는 scheduler mode switching을 위한 전역변수인 int FCFS가 있으며 FCFS=1이면 FCFS mode인 것이고 0이면 MLFQ mode인 것이다. 시작시 1로 초기화한다.
- scheduler내에는 priority boosting을 위한 int globaltick 변수가 있다.

### 2. FCFS mode
- default mode이며 creation time이 낮은 process를 우선적으로 처리한다. XV6의 process 생성 정책상 pid는 기존의 마지막 pid에 1을 더하여 정해지니 pid 더 낮은 pid를 가진 process가 더 이른 creation time 가진다고 판단하여 pid를 creation time 대신 사용하였다.
- timer interrupt의 영향을 받지 않고 한 번 수행한 일을 terminate 또는 자발적 yield/sleep 할 때 까지 처리한다.
- 여기서 자발적 yield같은 경우는 pid가 더 낮은 process들에게 우선적으로 CPU 점유 기회를 주도록 설계하였다. 이에 따라 자신이 가장 낮은 pid를 가지는데 자발적 yield를 하면 다시 자신이 그 기회를 잡게 된다.

### 3. MLFQ mode
- user가 mlfqmode()를 호출하여 FCFS=0이 되었을 경우 해당 스케줄러로 동작한다.
- 총 3단계로 구성된 multilevel queue를 가지며, L0, L1은 RR방식으로, L2는 priority scheduling 방식으로 동작한다.
- 모든 process는 최초에 L0단계의 queue로 들어간다.
- L0에서는 1tick의 time quantum이 주어져 해당 기회 안에 일을 처리하지 못하면 L1으로 강등된다.
- L1에서는 3tick의 time quantum이 주어져 해당 기회 안에 일을 처리하지 못하면 L2으로 강등된다.
- L2에서는 5tick의 time quantum이 주어지며 해당 기회 안에 일을 처리하지 못할 시 해당 process의 priority가 1감소한다. 이때 모든 process의 initial priority는 3이며 감소할 수 있는 priority의 최저는 0이다.
- 매 50tick의 globaltick마다 모든 process의 level, tq, priority가 초기화된다.

### 4. timer interrrupt
<img width="806" alt="image" src="https://github.com/user-attachments/assets/766f8fed-73c8-4546-990b-a1949dffccb5" />  

- trap.c에서 매 100ms마다 tick을 올려주며 yield를 통해 timer interrupt를 발생시키는 것을 확인했다.
- 이에 자발적 yield와 비자발적 yield(time out)을 구분짓기 위해 trap.c의 timer interrupt가 구현되어있는 부분에 PCB구조체의 yield라는 멤버변수 값을 1로 만들어주도록 코드를 수정하였다. PCB의 yield가 1이면 trap에서 yield를 호출한 것이므로 비자발적 yield이고 0이면 그 반대이다.
- 이후 time out에 의한 yield 발생시만 해당 PCB의 tq를 1증가시켰다.

```c
//trap.c
⋯
  // give up the CPU if this is a timer interrupt.
  if (which_dev == 2) {
    p->yield = 1;
    yield();
  }
⋯
```

### 5. print queue list
<img width="291" alt="image" src="https://github.com/user-attachments/assets/ece69f82-d968-4559-9495-55305cf1869e" /> 

- MLFQ에서 매 tick마다 각 level의 queue 상태를 확인하기 위해 mlfq_print_queues()라는 함수를 구현하여 runnable process가 있는 매 tick마다 모든 level의 queue를 print해 debugging시 올바른 스케줄링이 일어나고 있는지 쉽게 눈으로 확인할 수 있도록 하였다.

---

### 1. 구현된 getppid() 사용
- **파일:** `ppid.c`
- 시스템 콜이 호출할 실제 작업을 수행하는 함수 정의

```c
//ppid.c
#include "kernel/types.h"
#include "kernel/stat.h"
#include "user/user.h"

int main() {
    printf("My student ID is 2022086244\n");
    printf("My pid is %d\n", getpid());
    printf("My ppid is %d\n", getppid());
    exit(0);
}
```

---



# 2. Implement

---

### 1. PCB 구조체 멤버변수 추가
- MLFQ에서 feedback을 받고 process의 queue간 이동, 상태 변경 등을 처리하기 위해 proc 구조체에 tq, yield, priority, level이라는 멤버변수 4개를 새로 추가했다.
- proc.c의 allocproc() 함수에서 초기 process의 priority는 3, 나머지 변수들은 0으로 초기화되며 MLFQ mode에서 FCFS mode로 전환될 때는 yield를 제외한 모든 멤버변수가 -1로 초기화된다.

```c
//proc.c
⋯
static struct proc*
allocproc(void)
{
  struct proc *p;

  for(p = proc; p < &proc[NPROC]; p++) {
    acquire(&p->lock);
    if(p->state == UNUSED) {
      goto found;
    } else {
      release(&p->lock);
    }
  }
  return 0;

found:
  p->pid = allocpid();
  p->state = USED;

  // MLFQ 관련 필드 초기화
  p->level = 0;        // L0에 배치
  p->tq = 0;           // CPU 점유 tick 횟수 0
  p->priority = 3;     // L2 priority는 3부터 시작
  p->yield = 0;        // yield flag 초기화
⋯
```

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

  int tq;                      // tick for calculating time quantum in MLFQ
  int yield;                   // yield t/f
  int priority;	               // integer 0~10, default = 0
  int level;                   // queue level in MLFQ
⋯
```

sys_getpid()에서 myproc()을 호출하여 이 리턴값의 ->pid로 변수 값을 불러내는 것을 보고 myproc()의 반환값이  process와 관련된 구조체의 pointer이라는 것을 파악할 수 있었다.
이후 더 자세히 알아보기 위해 myproc()이 있는 proc.c 파일로 들어가 코드를 확인했다.

```c
//proc.c
⋯
// Return the current struct proc *, or zero if none.
struct proc*
myproc(void)
{
  push_off();
  struct cpu *c = mycpu();
  struct proc *p = c->proc;
  pop_off();
  return p;
}
```
myproc()은 역시 proc이라는 구조체 type에 대한 pointer를 반환하는 것을 볼 수 있었다.
이후 해당 구조체 type에 대해 자세히 알아보기 위해 proc.h 헤더파일을 들여다봤다.

```c
//proc.h
⋯
// Per-process state
struct proc {
  struct spinlock lock;

  // p->lock must be held when using these:
  enum procstate state;        // Process state
  void *chan;                  // If non-zero, sleeping on chan
  int killed;                  // If non-zero, have been killed
  int xstate;                  // Exit status to be returned to parent's wait
  int pid;                     // Process ID

  // wait_lock must be held when using this:
  struct proc *parent;         // Parent process

  // these are private to the process, so p->lock need not be held.
  uint64 kstack;               // Virtual address of kernel stack
  uint64 sz;                   // Size of process memory (bytes)
  pagetable_t pagetable;       // User page table
  struct trapframe *trapframe; // data page for trampoline.S
  struct context context;      // swtch() here to run process
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)
};
```
이를 통해 proc의 구조체 안에는 proc * type의 부모 process에 대한 구조체 pointer와 int type의 pid라는 멤버변수가 있는 것을 확인하였고, getppid()를 구현하기 위해 이 둘을 활용하게 되었다.

이를 바탕으로 구현한 getppid()함수는 다음과 같다.
```c
int getppid(void) {
    struct proc* p = myproc();
    struct proc* pp = p->parent;
    return pp->pid;
}
```
myproc() 호출을 통해 해당 프로세스에 대한 구조체 pointer를 가져와 ->를 통해 부모 프로세스의 구조체 pointer까지 가져와서 ->를 통해 해당 process의 pid까지 반환하도록 코드를 작성하였다.

### 2. system call 추가

#### 1. ./kernel/my_syscall.c 생성 및 해당 파일 안에 getppid()함수 정의
```c
//my_syscall.c
⋯
int getppid(void) {
    struct proc* p = myproc();
    struct proc* pp = p->parent;
    return pp->pid;
}
```

#### 2. Makefile에 my_syscall.o 추가
```c
//Makefile
⋯
OBJS = \
  $K/entry.o \
  $K/start.o \
  $K/console.o \
  $K/printf.o \
⋯
  $K/plic.o \
  $K/virtio_disk.o \
  $K/my_syscall.o
```

#### 3. defs.h에 getppid()함수 선언
```c
//defs.h
⋯
// virtio_disk.c
void            virtio_disk_init(void);
void            virtio_disk_rw(struct buf *, int);
void            virtio_disk_intr(void);

// my_syscall.c
int            getppid(void);
```

#### 4. my_syscall.c에 Wrapper 함수 정의
```c
//my_syscall.c
⋯
int sys_getppid(void){
 return getppid();
}
```

#### 5. syscall.h, syscall.c에 시스템 콜 번호와 Wrapper 등록
```c
//syscall.h
⋯
#define SYS_link   19
#define SYS_mkdir  20
#define SYS_close  21
#define SYS_getppid  22
```
```c
//syscall.c
⋯
extern uint64 sys_close(void);
extern uint64 sys_getppid(void);
⋯
[SYS_close]   sys_close,
[SYS_getppid]   sys_getppid,
```

#### 6. user.h에 사용자 함수 선언
```c
//user.h
⋯
int sleep(int);
int uptime(void);
int getppid(void);
```

#### 7. getppid()를 usys.pl에 엔트리
```c
//usys.pl
⋯
entry("sleep");
entry("uptime");
entry("getppid");
```

---

### 3. user program 작성
#### 1. ./user/ppid.c 생성 및 getppid() 사용하여 부모 process의 pid 반환하도록 main함수 작성
```c
//ppid.c
#include "kernel/types.h"
#include "user/user.h"

int main() {
    printf("My student ID is 2022086244\n");
    printf("My pid is %d\n", getpid());
    printf("My ppid is %d\n", getppid());
    exit(0);
}
```

#### 2. Makefile 수정
```c
//Makefile
⋯
UPROGS=\
	$U/_cat\
	$U/_echo\
	$U/_forktest\
⋯
	$U/_zombie\
	$U/_ppid\
```

---



# 3. Result
## 1. make
```linux
kontrack@DESKTOP-BJ4BPMI:~/assignment-2022086244$ make qemu
riscv64-linux-gnu-gcc    -c -o kernel/entry.o kernel/entry.S
riscv64-linux-gnu-gcc -Wall -Werror -O -fno-omit-frame-pointer -ggdb -gdwarf-2 -MD -mcmodel=medany -fno-common -nostdlib -fno-builtin-strncpy -fno-builtin-strncmp -fno-builtin-strlen -fno-builtin-memset -fno-builtin-memmove -fno-builtin-memcmp -fno-builtin-log -fno-builtin-bzero -fno-builtin-strchr -fno-builtin-exit -fno-builtin-malloc -fno-builtin-putc -fno-builtin-free -fno-builtin-memcpy -Wno-main -fno-builtin-printf -fno-builtin-fprintf -fno-builtin-vprintf -I. -fno-stack-protector -fno-pie -no-pie   -c -o kernel/start.o kernel/start.c
⋯
qemu-system-riscv64 -machine virt -bios none -kernel kernel/kernel -m 128M -smp 1  -nographic -global virtio-mmio.force-legacy=false -drive file=fs.img,if=none,format=raw,id=x0 -device virtio-blk-device,drive=x0,bus=virtio-mmio-bus.0

xv6 kernel is booting

init: starting sh
$ ls
.              1 1 1024
..             1 1 1024
README         2 2 2292
cat            2 3 34320
echo           2 4 33248
forktest       2 5 16248
grep           2 6 37584
init           2 7 33712
kill           2 8 33160
ln             2 9 32984
ls             2 10 36352
mkdir          2 11 33224
rm             2 12 33208
sh             2 13 54784
stressfs       2 14 34104
usertests      2 15 179408
grind          2 16 49456
wc             2 17 35280
zombie         2 18 32584
ppid           2 19 32704
console        3 20 0
```
build 자동화를 위해 Makefile에 명시해뒀던 my_syscall.c와 ppid.c 모두 정상적으로 빌드되었다.

## 2. ppid 실행 결과
```linux
$ ppid
My student ID is 2022086244
My pid is 3
My ppid is 2
$ ppid
My student ID is 2022086244
My pid is 4
My ppid is 2
$ ppid
My student ID is 2022086244
My pid is 5
My ppid is 2
$ QEMU: Terminated
```
kernel process의 pid가 2인 것을 고려하면 정상적으로 child process의 pid가 반환되는 것을 볼 수 있다.

---

# 4. Troubleshooting
## 1. 빌드 오류

처음 파일을 빌드할 때 make qemu가 아닌 make명령어만을 사용해서 해당 파일들이 제대로 빌드되지 않았고 적절한 실행 환경이 갖춰지지 않아 ppid라는 명령어를 입력해도 계속 command not found라는 오류가 발생했다.
```linux
kontrack@DESKTOP-BJ4BPMI:~/assignment-2022086244$ ppid
Command 'ppid' not found, did you mean:
  command 'ppit' from deb libconfig-pit-perl (0.04-3)
  command 'ppic' from deb pineapple-pictures (0.7.0-1)
  command 'pppd' from deb ppp (2.4.9-1+1.1ubuntu1)
  command 'ppmd' from deb python3-ppmd (0.3.3-4build1)
  command 'ppdi' from deb cups-ppdc (2.4.7-1.2ubuntu7.3)
  command 'ppdi' from deb libppd-utils (2:2.0.0-0ubuntu4.1)
Try: sudo apt install <deb name>
```
빌드를 위해 make이 아닌 make qemu를 사용해야 한다는 것을 깨달았고 이후 수정된 명령어로 입력한 결과 정상적으로 실행되는 것을 확인할 수 있었다.