# Outline
**목표** 
- Implement the C-Minus Scanner using two methods
- Method #1: DFA-based implementation using custom C code
- Method #2: Lex (Flex) based automatic scanner generation

**C-Minus Language Specification**
- Reserved words (6): `int`, `void`, `if`, `else`, `while`, `return`
- Special symbols (19): `+`, `-`, `*`, `/`, `<`, `<=`, `>`, `>=`, `==`, `!=`, `=`, `;`, `,`, `(`, `)`, `[`, `]`, `{`, `}`
- Identifier: `letter(letter|digit)*`
- Number: `digit digit*` (at least one digit)
- Comments: `/* */` (C-style, no nesting)

---

# 1. Design

## 1. Token Type Definition
- C-Minus 언어의 모든 토큰 타입을 TokenType enum으로 정의
- TINY 언어의 8개 예약어 → C-Minus의 6개 예약어로 변경
- 2문자 연산자 지원을 위한 토큰 추가 (EQ, NE, LE, GE)
- 배열 및 블록을 위한 괄호 토큰 추가 (LBRACKET, RBRACKET, LBRACE, RBRACE)

## 2. DFA State Machine Design (Method #1)
- START: 초기 상태
- INNUM: 숫자 리터럴 인식 중
- INID: 식별자 인식 중
- INEQ: `=` 다음 문자 확인 (`=` 또는 `==`)
- INNE: `!` 다음 문자 확인 (`!=`)
- INLT: `<` 다음 문자 확인 (`<` 또는 `<=`)
- INGT: `>` 다음 문자 확인 (`>` 또는 `>=`)
- INOVER: `/` 다음 문자 확인 (`/` 또는 `/*`)
- INCOMMENT: 주석 처리 중
- DONE: 토큰 인식 완료

## 3. Lex Pattern Design (Method #2)
- 정규 표현식을 사용하여 토큰 패턴 정의
- 최장 일치 원칙을 활용하여 2문자 연산자를 1문자 연산자보다 먼저 배치
- `/* */` 스타일 주석 처리를 위한 상태 기반 로직 구현

---

# 2. Implement

## 1. Token Type Definition
### • globals.h
```c
/* MAXRESERVED = the number of reserved words */
#define MAXRESERVED 6

typedef enum 
    /* book-keeping tokens */
   {ENDFILE,ERROR,
    /* reserved words */
    IF,ELSE,WHILE,RETURN,INT,VOID,
    /* multicharacter tokens */
    ID,NUM,
    /* special symbols */
    ASSIGN,EQ,NE,LT,LE,GT,GE,PLUS,MINUS,TIMES,OVER,LPAREN,RPAREN,LBRACE,RBRACE,LBRACKET,RBRACKET,SEMI,COMMA
   } TokenType;
```
- MAXRESERVED 변경
  - TINY의 8개 예약어 → C-Minus의 6개 예약어
- TokenType enum 수정
  - 예약어: IF, ELSE, WHILE, RETURN, INT, VOID
  - 2문자 연산자 추가: EQ(==), NE(!=), LE(<=), GE(>=)
  - 대입 연산자: ASSIGN(=)
  - 괄호: LBRACE({), RBRACE(}), LBRACKET([), RBRACKET(])
  - 구분자: COMMA(,)

## 2. Main Configuration
### • main.c
```c
/* set NO_PARSE to TRUE to get a scanner-only compiler */
#define NO_PARSE TRUE

/* allocate and set tracing flags */
int EchoSource = FALSE;
int TraceScan = TRUE;

/* ... */
fprintf(listing,"\nC-MINUS COMPILATION: %s\n",pgm);
```
- NO_PARSE 설정
  - FALSE → TRUE로 변경하여 스캐너만 동작하도록 설정
- TraceScan 활성화
  - FALSE → TRUE로 변경하여 토큰 출력 활성화
- 출력 메시지
  - "TINY COMPILATION" → "C-MINUS COMPILATION"으로 변경

## 3. Token Output Format
### • util.c
```c
void printToken( TokenType token, const char* tokenString )
{ switch (token)
  { case IF:
    case ELSE:
    case WHILE:
    case RETURN:
    case INT:
    case VOID:
      fprintf(listing,
         "reserved word: %s\n",tokenString);
      break;
    case ASSIGN: fprintf(listing,"=\n"); break;
    case EQ: fprintf(listing,"==\n"); break;
    case NE: fprintf(listing,"!=\n"); break;
    case LT: fprintf(listing,"<\n"); break;
    case LE: fprintf(listing,"<=\n"); break;
    case GT: fprintf(listing,">\n"); break;
    case GE: fprintf(listing,">=\n"); break;
    case LBRACE: fprintf(listing,"{\n"); break;
    case RBRACE: fprintf(listing,"}\n"); break;
    case LBRACKET: fprintf(listing,"[\n"); break;
    case RBRACKET: fprintf(listing,"]\n"); break;
    case COMMA: fprintf(listing,",\n"); break;
    /* ... */
  }
}
```
- 예약어 출력
  - C-Minus의 6개 예약어에 대해 "reserved word: xxx" 형식으로 출력
- 연산자 출력
  - 대입 연산자 ASSIGN은 "="로 출력
  - 비교 연산자 EQ는 "=="로 출력
  - 부등호 연산자 NE는 "!="로 출력
  - 2문자 비교 연산자 LE, GE 추가
- 괄호 및 구분자
  - 중괄호, 대괄호, 콤마 출력 형식 추가

## 4. Method #1: DFA Implementation
### • scan.c - State Type
```c
/* states in scanner DFA */
typedef enum
   { START,INCOMMENT,INNUM,INID,INEQ,INNE,INLT,INGT,INOVER,DONE }
   StateType;
```
- 2문자 연산자를 처리하기 위한 중간 상태 추가
  - INEQ: `=` 또는 `==` 구분
  - INNE: `!=` 인식
  - INLT: `<` 또는 `<=` 구분
  - INGT: `>` 또는 `>=` 구분
  - INOVER: `/` 또는 `/*` (주석 시작) 구분

### • scan.c - Reserved Words Table
```c
static struct
    { char* str;
      TokenType tok;
    } reservedWords[MAXRESERVED]
   = {{"if",IF},{"else",ELSE},{"while",WHILE},
      {"return",RETURN},{"int",INT},{"void",VOID}};
```
- TINY의 8개 예약어 테이블을 C-Minus의 6개 예약어로 변경

### • scan.c - getToken() Function
```c
TokenType getToken(void)
{
   /* ... */
   while (state != DONE)
   { int c = getNextChar();
     save = TRUE;
     switch (state)
     { case START:
         if (isdigit(c))
           state = INNUM;
         else if (isalpha(c))
           state = INID;
         else if (c == '=')
           state = INEQ;
         else if (c == '!')
           state = INNE;
         else if (c == '<')
           state = INLT;
         else if (c == '>')
           state = INGT;
         else if (c == '/')
           state = INOVER;
         else
         { state = DONE;
           switch (c)
           { case '[':
               currentToken = LBRACKET;
               break;
             case ']':
               currentToken = RBRACKET;
               break;
             case '{':
               currentToken = LBRACE;
               break;
             case '}':
               currentToken = RBRACE;
               break;
             case ',':
               currentToken = COMMA;
               break;
             /* ... */
           }
         }
         break;
```
- START 상태에서의 문자 분기
  - `=`, `!`, `<`, `>`, `/` → 각각의 중간 상태로 이동
  - 괄호 및 구분자 → 즉시 토큰 인식 완료

```c
       case INEQ:
         state = DONE;
         if (c == '=')
           currentToken = EQ;
         else
         { ungetNextChar();
           save = FALSE;
           currentToken = ASSIGN;
         }
         break;
       case INNE:
         state = DONE;
         if (c == '=')
           currentToken = NE;
         else
         { ungetNextChar();
           save = FALSE;
           currentToken = ERROR;
         }
         break;
```
- 2문자 연산자 처리
  - INEQ: `==`이면 EQ 토큰, 아니면 ASSIGN 토큰
  - INNE: `!=`이면 NE 토큰, 아니면 ERROR (C-Minus에서 `!`는 단독으로 사용 불가)
  - INLT, INGT도 동일한 패턴으로 처리

```c
       case INOVER:
         if (c == '*')
         { save = FALSE;
           state = INCOMMENT;
         }
         else
         { ungetNextChar();
           save = FALSE;
           state = DONE;
           currentToken = OVER;
         }
         break;
       case INCOMMENT:
         save = FALSE;
         if (c == EOF)
         { state = DONE;
           currentToken = ENDFILE;
         }
         else if (c == '*')
         { int c2 = getNextChar();
           if (c2 == '/')
             state = START;
           else
             ungetNextChar();
         }
         break;
```
- 주석 처리
  - INOVER: `/` 다음 `*`이면 주석 시작, 아니면 나눗셈 연산자
  - INCOMMENT: `*/`를 찾을 때까지 모든 문자 무시

```c
       case INID:
         if (!isalnum(c))
         { ungetNextChar();
           save = FALSE;
           state = DONE;
           currentToken = ID;
         }
         break;
```
- 식별자 인식
  - isalpha → isalnum으로 변경하여 숫자 포함 가능하도록 수정
  - letter로 시작하지만 이후 letter|digit 가능

## 5. Method #2: Lex Implementation
### • lex/cminus.l - Definition Section
```lex
%{
#include "globals.h"
#include "util.h"
#include "scan.h"
char tokenString[MAXTOKENLEN+1];
%}

digit       [0-9]
number      {digit}+
letter      [a-zA-Z]
identifier  {letter}({letter}|{digit})*
newline     \n
whitespace  [ \t]+
```
- 정규 표현식 정의
  - identifier: letter로 시작, 이후 letter 또는 digit 가능

### • lex/cminus.l - Rule Section
```lex
"if"            {return IF;}
"else"          {return ELSE;}
"while"         {return WHILE;}
"return"        {return RETURN;}
"int"           {return INT;}
"void"          {return VOID;}
"="             {return ASSIGN;}
"=="            {return EQ;}
"!="            {return NE;}
"<"             {return LT;}
"<="            {return LE;}
">"             {return GT;}
">="            {return GE;}
"["             {return LBRACKET;}
"]"             {return RBRACKET;}
"{"             {return LBRACE;}
"}"             {return RBRACE;}
","             {return COMMA;}
{number}        {return NUM;}
{identifier}    {return ID;}
```
- 토큰 규칙
  - 예약어: 6개의 C-Minus 예약어
  - 2문자 연산자를 1문자 연산자보다 먼저 정의 (최장 일치 원칙)
  - 괄호 및 구분자 추가

```lex
"/*"            { char c;
                  char c_prev = ' ';
                  do
                  { c = input();
                    if (c == EOF) break;
                    if (c == '\n') lineno++;
                    if (c_prev == '*' && c == '/') break;
                    c_prev = c;
                  } while (1);
                }
```
- 주석 처리
  - `/*`를 만나면 `*/`를 찾을 때까지 모든 문자 무시
  - 줄바꿈 문자를 만나면 lineno 증가

---

# 3. Result

## 1. Expected Output Format
```
C-MINUS COMPILATION: test.cm
	4: reserved word: int
	4: ID, name= gcd
	4: (
	4: reserved word: int
	4: ID, name= u
	4: ,
	4: reserved word: int
	4: ID, name= v
	4: )
	5: {
	6: reserved word: if
	6: (
	6: ID, name= v
	6: ==
	6: NUM, val= 0
	6: )
	6: reserved word: return
	6: ID, name= u
	6: ;
	...
	17: EOF
```
- 출력 형식
  - 탭 문자로 들여쓰기
  - 줄 번호 출력
  - 예약어: "reserved word: xxx"
  - 식별자: "ID, name= xxx"
  - 숫자: "NUM, val= xxx"
  - 기호: 해당 기호 그대로 출력

## 2. Compilation Commands
### Method #1 (DFA Implementation)
```bash
# Compile C implementation
make cminus_cimpl

# Run scanner
./cminus_cimpl test.cm
```

### Method #2 (Lex Implementation)
```bash
# Compile Lex implementation
make cminus_lex

# Run scanner
./cminus_lex test.cm
```

## 3. Test Cases Verification
```bash
# Test with provided test cases
./cminus_cimpl test.1.txt > my_result.1.txt
./cminus_cimpl test.2.txt > my_result.2.txt

# Compare with expected results
diff my_result.1.txt result.1.txt
diff my_result.2.txt result.2.txt
```

---

# 4. Troubleshooting

## 1. Makefile Path Issue
**문제**: `make: *** No rule to make target 'cminus.l', needed by 'lex.yy.c'. Stop.`

**원인**: 
- Makefile은 현재 디렉토리에서 `cminus.l`을 찾는데, 실제로는 `lex/cminus.l` 경로에 있음

**해결 방법**:
```bash
# 방법 1: cminus.l을 현재 디렉토리로 복사
cp lex/cminus.l cminus.l

# 방법 2: Makefile 수정
# lex.yy.c: cminus.l → lex.yy.c: lex/cminus.l
```

## 2. Comment Handling
**문제**: C 스타일 주석(`/* */`)과 TINY 스타일 주석(`{}`)의 차이

**해결**: 
- DFA에서 `{`를 LBRACE 토큰으로 처리
- `/`를 만나면 다음 문자가 `*`인지 확인하여 주석 시작 여부 결정
- 주석 내부에서 `*/` 패턴을 찾아 주석 종료

## 3. Two-Character Operators
**문제**: `=`와 `==`, `<`와 `<=` 등 2문자 연산자 구분

**설계 고려사항**:
- DFA 방식: 중간 상태(INEQ, INLT 등)를 두어 다음 문자 확인
- Lex 방식: 2문자 연산자를 먼저 정의하여 최장 일치 원칙 활용

**구현**:
- 첫 번째 문자를 읽고 중간 상태로 이동
- 다음 문자를 확인하여 2문자 연산자인지 1문자 연산자인지 결정
- 2문자 연산자가 아니면 ungetNextChar()로 문자 반환

## 4. Identifier Pattern
**문제**: TINY는 letter만 가능했지만, C-Minus는 letter(letter|digit)* 패턴

**해결**:
- scan.c: INID 상태에서 `isalpha(c)` → `isalnum(c)`로 변경
- cminus.l: identifier 패턴을 `{letter}+` → `{letter}({letter}|{digit})*`로 수정

## 5. Output Format Consistency
**문제**: 탭과 스페이스를 혼용하면 채점 시 감점

**주의사항**:
- printToken() 함수에서 탭 문자(`\t`) 사용 확인
- 출력 형식이 요구사항과 정확히 일치하는지 검증
- diff 명령어로 예상 결과와 비교

## 6. Docker Environment Setup
**참고**: Docker 환경에서 테스트하는 경우

```bash
# Docker 이미지 빌드
docker build -t cminus-compiler .

# Docker 컨테이너 실행
docker run -it -v "${PWD}:/work" cminus-compiler bash

# 컨테이너 내부에서 컴파일 및 테스트
cd /work
make all
./cminus_cimpl test.cm
```