# Outline
**목표** 
- Assignment 3에서 구현한 disk-based B+ tree를 기반으로 Natural Join operation을 구현한다.
- 두 개의 .db 파일을 동시에 open하여 사용할 수 있도록 코드를 수정한다.
- 두 테이블의 공통 key를 기준으로 Natural Join을 수행하고 결과를 출력한다.
- Sort-Merge Join 알고리즘을 사용하여 메모리 효율적이고 빠른 join을 구현한다.


# 1. Design
## Overall structure

---

### 1. 두 개의 테이블 지원
- **기존 문제점:** Assignment 3에서는 `fd`, `rt`, `hp`가 전역 변수로 선언되어 하나의 .db 파일만 관리 가능
- **해결 방안:** 전역 변수를 배열로 확장하여 두 개의 테이블을 동시에 관리
  - `fds[MAX_TABLES]`: 파일 디스크립터 배열
  - `rts[MAX_TABLES]`: 루트 페이지 포인터 배열
  - `hps[MAX_TABLES]`: 헤더 페이지 포인터 배열
- **매크로 정의:** `TABLE1 = 0`, `TABLE2 = 1`, `MAX_TABLES = 2`

### 2. Natural Join 구현 전략
- **입력:** table1.db (key, value1)와 table2.db (key, value2)
- **출력:** 공통 key에 대해 `key,value1,value2` 형식으로 출력
- **알고리즘:** Sort-Merge Join
  - B+ tree의 leaf page는 이미 key 순서로 정렬되어 있음
  - 양쪽 테이블의 leaf sibling chain을 순차적으로 스캔
  - 두 포인터를 비교하며 매칭되는 key를 찾아 출력

### 3. Sort-Merge Join의 장점
- **시간 복잡도:** O(N + M) (N, M은 각 테이블의 record 수)
- **메모리 효율:** 한 번에 하나의 leaf page만 메모리에 로드 (약 4KB × 2 = 8KB)
- **I/O 효율:** leaf sibling chain을 따라 순차적 읽기로 disk seek 최소화
- **메모리 제한 4MiB 충족:** 알고리즘 자체는 약 8KB만 사용

### 4. 프로그램 흐름
1. `open_table_id("table1.db", TABLE1)` - 첫 번째 테이블 열기
2. `open_table_id("table2.db", TABLE2)` - 두 번째 테이블 열기
3. 사용자 입력 대기
4. `j` 입력 시 `db_join()` 호출하여 Natural Join 수행
5. 실행 시간 출력

---

# 2. Implement

---

### 1. bpt.h 수정 - 전역 변수 배열화
```c
//bpt.h
⋯
// 두 개의 테이블을 지원하기 위한 매크로
#define TABLE1 0
#define TABLE2 1
#define MAX_TABLES 2

⋯

// 두 개의 테이블을 지원하기 위한 전역 변수 배열
extern int fds[MAX_TABLES];       // 파일 디스크립터 배열
extern page * rts[MAX_TABLES];    // 루트 페이지 배열
extern H_P * hps[MAX_TABLES];     // 헤더 페이지 배열

// 기존 단일 테이블용 전역 변수 (호환성 유지)
extern int fd;
extern page * rt;
extern H_P * hp;

⋯

// Assignment 4 - 두 테이블 지원 함수
int open_table_id(char * pathname, int table_id);  // 테이블 ID 지정하여 열기
page * load_page_id(off_t off, int table_id);      // 특정 테이블에서 페이지 로드
H_P * load_header_id(off_t off, int table_id);     // 특정 테이블에서 헤더 로드
off_t find_first_leaf(int table_id);               // 첫 번째 leaf 페이지 찾기
void db_join();
⋯
```
- **TABLE1, TABLE2 매크로:** 테이블 인덱스를 명시적으로 정의하여 가독성 향상
- **전역 변수 배열:** `fds`, `rts`, `hps`를 배열로 선언하여 두 테이블 동시 관리
- **기존 전역 변수 유지:** `fd`, `rt`, `hp`는 기존 함수들과의 호환성을 위해 유지
- **새 함수 프로토타입:** 테이블 ID를 인자로 받는 함수들 추가

### 2. open_table_id - 테이블 ID 지정 열기
```c
//bpt.c
⋯
int open_table_id(char * pathname, int table_id) {
    if (table_id < 0 || table_id >= MAX_TABLES) return -1;
    
    fds[table_id] = open(pathname, O_RDWR | O_CREAT | O_EXCL | O_SYNC, 0775);
    hps[table_id] = (H_P *)calloc(1, sizeof(H_P));
    
    if (fds[table_id] > 0) {
        // 새 파일 생성
        hps[table_id]->fpo = 0;
        hps[table_id]->num_of_pages = 1;
        hps[table_id]->rpo = 0;
        pwrite(fds[table_id], hps[table_id], sizeof(H_P), 0);
        free(hps[table_id]);
        hps[table_id] = load_header_id(0, table_id);
        return 0;
    }
    
    fds[table_id] = open(pathname, O_RDWR | O_SYNC);
    if (fds[table_id] > 0) {
        // 기존 파일 읽기
        if (sizeof(H_P) > pread(fds[table_id], hps[table_id], sizeof(H_P), 0)) {
            return -1;
        }
        off_t r_o = hps[table_id]->rpo;
        if (r_o != 0) {
            rts[table_id] = load_page_id(r_o, table_id);
        }
        return 0;
    }
    return -1;
}
⋯
```
- 기존 `open_table()` 함수와 동일한 로직이지만, 테이블 ID를 인자로 받아 해당 배열 인덱스에 저장
- **table_id 유효성 검사:** 0 이상 MAX_TABLES 미만인지 확인
- 파일이 존재하지 않으면 새로 생성, 존재하면 기존 파일 열기
- root page offset이 0이 아닌 경우에만 root page 로드 (빈 테이블 처리)

### 3. load_page_id, load_header_id - 테이블별 페이지 로드
```c
//bpt.c
⋯
H_P * load_header_id(off_t off, int table_id) {
    H_P * newhp = (H_P*)calloc(1, sizeof(H_P));
    if (sizeof(H_P) > pread(fds[table_id], newhp, sizeof(H_P), 0)) {
        free(newhp);
        return NULL;
    }
    return newhp;
}

page * load_page_id(off_t off, int table_id) {
    page* load = (page*)calloc(1, sizeof(page));
    if (sizeof(page) > pread(fds[table_id], load, sizeof(page), off)) {
        free(load);
        return NULL;
    }
    return load;
}
⋯
```
- 기존 `load_header()`, `load_page()` 함수와 동일한 로직
- **차이점:** 전역 `fd` 대신 `fds[table_id]`를 사용하여 특정 테이블에서 읽기
- 에러 발생 시 메모리 해제 후 NULL 반환

### 4. find_first_leaf - 첫 번째 leaf 페이지 찾기
```c
//bpt.c
⋯
off_t find_first_leaf(int table_id) {
    if (rts[table_id] == NULL) return 0;
    
    off_t loc = hps[table_id]->rpo;
    page * p = load_page_id(loc, table_id);
    
    // leaf가 아닌 동안 가장 왼쪽 자식으로 이동
    while (!p->is_leaf) {
        loc = p->next_offset;  // 가장 왼쪽 자식
        free(p);
        p = load_page_id(loc, table_id);
    }
    
    free(p);
    return loc;
}
⋯
```
- B+ tree에서 가장 작은 key를 가진 leaf page를 찾는 함수
- Root에서 시작하여 계속 leftmost child (`next_offset`)을 따라 내려감
- Leaf page에 도달하면 해당 offset 반환
- **용도:** Sort-Merge Join의 시작점 결정

### 5. db_join - Natural Join 구현 (Sort-Merge Join)
```c
//bpt.c
⋯
void db_join()
{
    // 두 테이블이 비어있는지 확인
    if (rts[TABLE1] == NULL || rts[TABLE2] == NULL) {
        return;
    }
    
    // 각 테이블의 첫 번째 leaf 페이지 찾기
    off_t off1 = find_first_leaf(TABLE1);
    off_t off2 = find_first_leaf(TABLE2);
    
    if (off1 == 0 || off2 == 0) return;
    
    // 현재 페이지와 인덱스
    page * p1 = load_page_id(off1, TABLE1);
    page * p2 = load_page_id(off2, TABLE2);
    int idx1 = 0, idx2 = 0;
    
    // Sort-Merge Join: 두 정렬된 리스트를 순회하며 매칭
    while (p1 != NULL && p2 != NULL) {
        // 현재 페이지에서 비교할 레코드가 없으면 다음 페이지로
        if (idx1 >= p1->num_of_keys) {
            off_t next = p1->next_offset;
            free(p1);
            if (next == 0) {
                p1 = NULL;
                break;
            }
            p1 = load_page_id(next, TABLE1);
            idx1 = 0;
            continue;
        }
        
        if (idx2 >= p2->num_of_keys) {
            off_t next = p2->next_offset;
            free(p2);
            if (next == 0) {
                p2 = NULL;
                break;
            }
            p2 = load_page_id(next, TABLE2);
            idx2 = 0;
            continue;
        }
        
        int64_t key1 = p1->records[idx1].key;
        int64_t key2 = p2->records[idx2].key;
        
        if (key1 < key2) {
            // table1의 키가 더 작으면 table1 포인터 이동
            idx1++;
        } else if (key1 > key2) {
            // table2의 키가 더 작으면 table2 포인터 이동
            idx2++;
        } else {
            // 키가 같으면 join 결과 출력: key,value1,value2
            printf("%ld,%s,%s\n", key1, p1->records[idx1].value, p2->records[idx2].value);
            idx1++;
            idx2++;
        }
    }
    
    // 메모리 해제
    if (p1 != NULL) free(p1);
    if (p2 != NULL) free(p2);
}
⋯
```
- **Sort-Merge Join 알고리즘:**
  1. 두 테이블의 첫 번째 leaf page를 로드
  2. 두 포인터(idx1, idx2)를 사용하여 record 순회
  3. key1 < key2: table1 포인터만 전진
  4. key1 > key2: table2 포인터만 전진
  5. key1 == key2: join 결과 출력 후 양쪽 모두 전진
  6. 한 페이지의 모든 record를 처리하면 sibling chain을 따라 다음 page 로드
  7. 둘 중 하나라도 끝에 도달하면 종료
- **메모리 효율:** 한 번에 각 테이블에서 1개의 page만 로드 (총 약 8KB)
- **출력 형식:** `key,value1,value2` (쉼표로 구분)

### 6. main.c 수정 - 두 테이블 열기 및 join 명령
```c
//main.c
#include "bpt.h"
#include <sys/time.h>

int main(){
    int64_t input;
    char instruction;
    char buf[120];
    char *result;

    // Assignment 4 - 두 개의 테이블 열기
    open_table_id("table1.db", TABLE1);
    open_table_id("table2.db", TABLE2);
    
    while(scanf("%c", &instruction) != EOF){
        switch(instruction){
            ⋯
            
            // Assignment 4
            case 'j':
                struct timeval start, end;
                double diff_time;
                gettimeofday(&start, NULL);
            
                    db_join();
            
                gettimeofday(&end, NULL);
                diff_time = (end.tv_sec - start.tv_sec) + ((end.tv_usec - start.tv_usec) / 1000000.0);
                
                printf("Join execution time: %lf sec\n", diff_time);
                break;
            ⋯
        }
        ⋯
    }
    ⋯
}
```
- 프로그램 시작 시 `table1.db`와 `table2.db`를 각각 TABLE1, TABLE2로 열기
- `j` 명령 입력 시 `db_join()` 호출
- `gettimeofday()`를 사용하여 join 실행 시간 측정 및 출력
- 기존 insert, find, delete 명령은 그대로 유지 (기존 전역 변수 사용)

---

# 3. Result

## 1. [Test] Natural Join 수행

### Test Configuration
- **테스트 데이터 생성 (Python):**
```python
import random
import string

# 1~20000 사이에서 10000개 무작위 추출 (중복 없음)
nums = random.sample(range(1, 20001), 10000)

def random_string(n=5):
    return ''.join(random.choices(string.ascii_letters + string.digits, k=n))

with open("testcase.txt", "w") as f:
    for n in nums:
        s = random_string()
        f.write(f"i {n} {s}\n")
```
- **table1.db:** 1~20000 범위에서 무작위로 선택된 10,000개의 key-value 쌍
- **table2.db:** 1~20000 범위에서 무작위로 선택된 10,000개의 key-value 쌍
- **예상 join 결과:** 약 5,000개 (확률적으로 약 50% 중복)

### Execution Result
```bash
kontrack@OMEN:~/Assignment4-2022086244$ /usr/bin/time -v ./main
j
3,2zYql,s20J4
7,mscTv,yJc80
8,dHBjU,OS8QB
9,8rBjw,FiD9K
11,s0J9Z,n7Rwd
20,9iQ7k,rfFiF
22,RGIEH,sKJ8l
⋯
19962,BE7EB,WKNNu
19965,Himkg,dXKxG
19972,QuThy,E33Fe
19978,fljPd,ocoD8
19981,3WEUY,b43cL
19989,gBmZ5,9HGlO
19990,hxrk9,kuBOG
19996,65lsX,jCkJU
19999,WMTNE,OIsW8
20000,Gd9xe,Y5DbU
Join execution time: 0.009434 sec
q
        Command being timed: "./main"
        User time (seconds): 0.00
        System time (seconds): 0.00
        Percent of CPU this job got: 0%
        Elapsed (wall clock) time (h:mm:ss or m:ss): 0:10.42
        Average shared text size (kbytes): 0
        Average unshared data size (kbytes): 0
        Average stack size (kbytes): 0
        Average total size (kbytes): 0
        Maximum resident set size (kbytes): 1664
        Average resident set size (kbytes): 0
        Major (requiring I/O) page faults: 0
        Minor (reclaiming a frame) page faults: 81
        Voluntary context switches: 3
        Involuntary context switches: 0
        Swaps: 0
        File system inputs: 0
        File system outputs: 0
        Socket messages sent: 0
        Socket messages received: 0
        Signals delivered: 0
        Page size (bytes): 4096
        Exit status: 0
```
- **결과:** 약 5,000개의 join 결과 출력
- **출력 형식:** `key,value1,value2` (key 오름차순 정렬)
- **실행 시간:** 0.009434 sec (약 9ms)
- **성능:** 20,000개의 record를 약 9ms 만에 join 완료
- **메모리 사용량:** Maximum resident set size 1664 KB (**4MiB 제한 충족**)

### 결과 분석
- B+ tree의 leaf sibling chain이 key 순서로 정렬되어 있으므로 별도의 정렬 없이 Sort-Merge Join 수행
- 각 테이블을 한 번씩만 순차 스캔하므로 O(N + M) 시간 복잡도
- Disk I/O는 leaf page 수만큼만 발생 (약 10,000 / 31 ≈ 323개 page × 2)
- 메모리 사용량: 1664 KB (약 1.6 MB)로 4MiB 제한을 여유 있게 충족
- User/System time이 거의 0에 가까운 것은 대부분의 시간이 disk I/O 대기에 소요됨을 의미

---

# 4. Troubleshooting

## 1. 전역 변수 관리 문제
- 처음에는 기존 `fd`, `rt`, `hp` 전역 변수를 그대로 두고 배열만 추가했는데, 기존 함수들이 여전히 단일 전역 변수를 사용하여 혼란이 발생했다.
- 해결: join에 필요한 함수들만 `_id` suffix가 붙은 새 함수를 만들어 배열 기반으로 동작하도록 하고, 기존 함수들은 호환성을 위해 그대로 유지했다.

## 2. 빈 테이블 처리
- 한쪽 테이블이 비어있을 때 `rts[table_id]`가 NULL이 되어 segmentation fault가 발생했다.
- 해결: `db_join()` 시작 부분에서 두 테이블의 root가 NULL인지 확인하고, NULL이면 바로 return하도록 수정했다.

## 3. Leaf page 끝 처리
- leaf page의 마지막 record를 처리한 후 다음 page로 이동할 때, `next_offset`이 0인 경우 (마지막 leaf)를 처리하지 않아 무한 루프가 발생했다.
- 해결: `next_offset`이 0이면 해당 테이블의 포인터를 NULL로 설정하고 while 루프를 break하도록 수정했다.

---

# 5. Sort-Merge Join 알고리즘에 대한 고찰

## 1. B+ Tree와 Sort-Merge Join의 시너지

### B+ Tree의 구조적 특성
B+ tree는 Natural Join 수행에 매우 적합한 구조를 가지고 있다:
- **Leaf level 정렬:** 모든 record가 key 순서로 정렬되어 leaf page에 저장
- **Sibling chain:** leaf page들이 `next_offset`으로 연결되어 순차 접근 가능
- **Random access 불필요:** 가장 작은 key부터 가장 큰 key까지 순차적으로 접근 가능

### Sort-Merge Join 복잡도 분석
일반적인 Sort-Merge Join:
```
총 비용 = 정렬 비용 + 병합 비용
정렬 비용: O(N log N) + O(M log M)
병합 비용: O(N + M)
```

B+ tree 기반 Sort-Merge Join:
```
총 비용 = 병합 비용만
병합 비용: O(N + M)
```

**이유:** B+ tree의 leaf page가 이미 정렬되어 있으므로 정렬 단계가 불필요하다.

## 2. 메모리 효율성

### 기존 Hash Join vs Sort-Merge Join
- **Hash Join:**
  - 한쪽 테이블 전체를 hash table로 메모리에 로드
  - 메모리 사용량: O(min(N, M)) × record 크기
  - 10,000 records × 128 bytes ≈ 1.28MB
  
- **Sort-Merge Join (본 구현):**
  - 한 번에 2개의 page만 메모리에 로드
  - 메모리 사용량: 2 × 4KB = 8KB
  - **4MiB 제한을 여유 있게 충족**

### Streaming 방식의 장점
```c
while (p1 != NULL && p2 != NULL) {
    // 현재 page 처리
    if (idx1 >= p1->num_of_keys) {
        // 다음 page 로드 (이전 page 해제)
        free(p1);
        p1 = load_page_id(next, TABLE1);
    }
    // ...
}
```
- 이전 page를 해제하고 다음 page를 로드하는 방식
- 항상 일정한 메모리 사용량 유지
- Record 수에 관계없이 메모리 사용량 고정

## 3. I/O 효율성

### Disk I/O 패턴
- **Random I/O:** B+ tree traversal (root → leaf 경로)
  - 발생 횟수: 2회 (각 테이블에서 첫 leaf 찾기)
  - tree height: h ≈ 2~3
  
- **Sequential I/O:** Leaf sibling chain 순회
  - 발생 횟수: leaf page 수 × 2
  - 10,000 records / 31 records per page ≈ 323 pages per table
  - 총 약 646개의 순차 page read

### 순차 I/O의 이점
- Disk는 순차 읽기가 random 읽기보다 훨씬 빠름
- OS의 read-ahead 기능 활용 가능
- SSD에서도 순차 접근이 더 효율적

## 4. 확장 가능성

### 현재 구현의 한계
- 두 테이블에 동일한 key가 여러 개 있는 경우 처리 불가 (1:1 매칭만 지원)
- Duplicate key가 있으면 양쪽 모두 전진하여 일부 결과 누락 가능

### 개선 방안 (향후)
```c
// Duplicate key 처리를 위한 수정안
if (key1 == key2) {
    // 현재 key와 같은 모든 record 찾기
    int start1 = idx1, start2 = idx2;
    while (idx1 < p1->num_of_keys && p1->records[idx1].key == key1) idx1++;
    while (idx2 < p2->num_of_keys && p2->records[idx2].key == key2) idx2++;
    
    // Cartesian product 출력
    for (int i = start1; i < idx1; i++) {
        for (int j = start2; j < idx2; j++) {
            printf(...);
        }
    }
}
```
- 동일 key를 가진 record 그룹을 찾아 Cartesian product 출력
- 메모리 사용량 증가 가능성 있음 (worst case)

이 설계는 B+ tree의 구조적 특성을 최대한 활용하여 메모리 제약(4MiB)을 충족하면서도 빠른 join 성능을 달성하는 실용적인 해법이다.