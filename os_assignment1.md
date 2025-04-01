# Outline
**목표** 
- XV6안에서 getppid() system call을 구현한다.
- 현재 process의 parent process에 대한 pid를 반환해주는 프로그램을 해당 system call을 호출하여 작성한다.<img width="197" alt="image" src="https://github.com/user-attachments/assets/158f3fd7-eaa4-4d7e-b2c7-ae4cc25e70d8" />

# Design
# 📌 xv6 시스템 콜(`getgpid`) 추가하기

본 문서는 xv6에서 새로운 시스템 콜을 추가하는 전체 흐름을 설명합니다. 예시는 `getgpid`를 사용합니다.

---

## 🖥️ 커널 영역 (Kernel Space)

### 1️⃣ 함수 정의
- **파일:** `ex_syscall.c`
- 시스템 콜이 호출할 실제 작업을 수행하는 함수 정의

```c
int getgpid(void) {
    // 원하는 작업 수행
}
```

### 2️⃣ Makefile에 파일 추가
- **파일:** `Makefile`
- 커널 컴파일 대상에 추가한 소스파일 포함

```makefile
OBJS = \
  ... \
  ex_syscall.o
```

### 3️⃣ defs.h에 함수 선언 추가
- **파일:** `defs.h`

```c
int getgpid(void);
uint64 sys_getgpid(void);
```

### 4️⃣ Wrapper 함수 구현
- **파일:** `ex_syscall.c`
- 사용자와 커널을 연결하는 wrapper 정의

```c
uint64
sys_getgpid(void) {
    return getgpid();
}
```

### 5️⃣ Wrapper를 시스템 콜로 등록
- **파일:** `syscall.h`

```c
#define SYS_getgpid 24  // 적절한 숫자로 지정
```

- **파일:** `syscall.c`

```c
extern uint64 sys_getgpid(void);

static uint64 (*syscalls[])(void) = {
  ...
  [SYS_getgpid] sys_getgpid,
};
```

---

## 🧑‍💻 유저 영역 (User Space)

### 1️⃣ 사용자 함수 선언 추가
- **파일:** `user.h`

```c
int getgpid(void);
```

### 2️⃣ 시스템 콜 매크로 처리
- **파일:** `usys.S`

```assembly
SYSCALL(getgpid)
```

---

## 🗺️ 전체 흐름 요약

```
ex_syscall.c에 실제 함수 정의
↓
Makefile에 ex_syscall.o 추가
↓
defs.h에 함수 선언
↓
ex_syscall.c에 Wrapper 함수 정의
↓
syscall.h, syscall.c에 시스템 콜 번호와 Wrapper 등록
↓
user.h에 사용자 함수 선언
↓
usys.S에 SYSCALL 매크로 추가
```

이 과정을 따르면 새로운 시스템 콜을 xv6에 성공적으로 추가할 수 있습니다.


