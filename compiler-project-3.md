# Outline
**목표** 
- Implement the C-Minus Parser using Bison (LALR parser generator)
- Construct Abstract Syntax Tree (AST) for C-Minus programs
- Output AST in a specified hierarchical format

**C-Minus Language Grammar**
- Program structure: declaration-list
- Declarations: variable declarations, function declarations
- Statements: compound, if-else, while, return, expression statements
- Expressions: assignment, relational, arithmetic, function call
- Type system: int, void, array support

---

# 1. Design

## 1. AST Node Type Definition
- C-Minus 프로그램의 구조를 표현하기 위한 AST 노드 타입 정의
- TINY 언어의 2가지 노드 타입 → C-Minus의 3가지 노드 타입으로 확장
- Declaration 노드 추가 (VarDeclK, FuncDeclK, ParamK)
- Statement 노드 수정 (CompoundK, IfK, WhileK, ReturnK)
- Expression 노드 확장 (AssignK, CallK 추가)

## 2. Grammar Rule Design
- C-Minus BNF 문법을 Bison 문법 규칙으로 변환
- 총 29개의 production rule 정의
- Left recursion 사용 (LALR parser가 효율적으로 처리)
- Dangling else 문제 해결을 위한 precedence 지시어 사용

## 3. AST Construction Strategy
- 각 production rule에서 AST 노드 생성
- Child 포인터로 하위 노드 연결 (최대 3개)
- Sibling 포인터로 같은 레벨의 노드 연결 (리스트 구조)
- Line number 정보 저장 (디버깅 및 에러 메시지용)

---

# 2. Implement

## 1. AST Node Type Definition
### • globals.h
```c
typedef enum {StmtK,ExpK,DeclK} NodeKind;
typedef enum {VarDeclK,FuncDeclK,ParamK} DeclKind;
typedef enum {CompoundK,IfK,WhileK,ReturnK} StmtKind;
typedef enum {OpK,ConstK,IdK,AssignK,CallK} ExpKind;

typedef struct treeNode {
    struct treeNode * child[MAXCHILDREN];
    struct treeNode * sibling;
    int lineno;
    NodeKind nodekind;
    union { StmtKind stmt; ExpKind exp; DeclKind decl; } kind;
    union { TokenType op; int val; char * name; } attr;
    ExpType type;
    int isArray;
    int arraySize;
} TreeNode;
```
- NodeKind 확장
  - DeclK 추가: Declaration 노드 (변수, 함수, 매개변수)
- DeclKind 정의
  - VarDeclK: 변수 선언
  - FuncDeclK: 함수 선언
  - ParamK: 함수 매개변수
- StmtKind 수정
  - TINY의 IfK, RepeatK, AssignK, ReadK, WriteK
  - → C-Minus의 CompoundK, IfK, WhileK, ReturnK
- ExpKind 확장
  - AssignK: 대입 표현식
  - CallK: 함수 호출
- TreeNode 필드 추가
  - isArray: 배열 변수 여부
  - arraySize: 배열 크기

## 2. Main Configuration
### • main.c
```c
/* set NO_PARSE to TRUE to get a scanner-only compiler */
#define NO_PARSE FALSE

/* set NO_ANALYZE to TRUE to get a parser-only compiler */
#define NO_ANALYZE TRUE

/* allocate and set tracing flags */
int EchoSource = FALSE;
int TraceScan = FALSE;
int TraceParse = TRUE;

/* ... */
fprintf(listing,"\nC-MINUS COMPILATION: %s\n",pgm);
```
- NO_PARSE 설정
  - TRUE → FALSE로 변경하여 파싱 활성화
- NO_ANALYZE 설정
  - FALSE → TRUE로 변경하여 의미 분석 비활성화 (Project 3)
- TraceScan 비활성화
  - TRUE → FALSE로 변경하여 토큰 출력 끄기
- TraceParse 활성화
  - FALSE → TRUE로 변경하여 AST 출력 활성화

## 3. AST Node Creation Functions
### • util.h & util.c
```c
// util.h
TreeNode * newDeclNode(DeclKind kind);

// util.c
TreeNode * newDeclNode(DeclKind kind) {
    TreeNode * t = (TreeNode *) malloc(sizeof(TreeNode));
    int i;
    if (t==NULL)
        fprintf(listing,"Out of memory error at line %d\n",lineno);
    else {
        for (i=0;i<MAXCHILDREN;i++) t->child[i] = NULL;
        t->sibling = NULL;
        t->nodekind = DeclK;
        t->kind.decl = kind;
        t->lineno = lineno;
        t->isArray = 0;
        t->arraySize = 0;
    }
    return t;
}
```
- newDeclNode() 함수 추가
  - Declaration 노드 생성용
  - 기존의 newStmtNode(), newExpNode()와 동일한 패턴
- 노드 초기화
  - child 배열 NULL 초기화
  - sibling NULL 초기화
  - isArray, arraySize 0으로 초기화

## 4. C-Minus Grammar Rules
### • cminus.y - Token Declaration
```yacc
%token IF ELSE WHILE RETURN INT VOID
%token ID NUM 
%token ASSIGN EQ NE LT LE GT GE PLUS MINUS TIMES OVER
%token LPAREN RPAREN LBRACE RBRACE LBRACKET RBRACKET SEMI COMMA
%token ERROR

%nonassoc RPAREN
%nonassoc ELSE
```
- 토큰 선언
  - C-Minus의 6개 예약어
  - 연산자 및 구분자 토큰
- Precedence 지시어
  - `%nonassoc ELSE`: dangling else 문제 해결
  - ELSE가 RPAREN보다 높은 우선순위

### • cminus.y - Program Structure
```yacc
program : declaration_list
             { savedTree = $1;} 
        ;

declaration_list : declaration_list declaration
                     { YYSTYPE t = $1;
                       if (t != NULL) {
                           while (t->sibling != NULL)
                               t = t->sibling;
                           t->sibling = $2;
                           $$ = $1;
                       } else $$ = $2;
                     }
                 | declaration  { $$ = $1; }
                 ;

declaration : var_declaration { $$ = $1; }
            | fun_declaration { $$ = $1; }
            ;
```
- program: 프로그램의 시작 규칙
  - declaration_list로 구성
  - savedTree에 AST 루트 저장
- declaration_list: 선언 리스트
  - sibling 포인터로 연결
  - 리스트 끝을 찾아 새 노드 추가
- declaration: 변수 또는 함수 선언

### • cminus.y - Variable Declaration
```yacc
var_declaration : type_specifier ID SEMI
                     { $$ = newDeclNode(VarDeclK);
                       $$->attr.name = savedName;
                       $$->type = $1->type;
                     }
                | type_specifier ID LBRACKET NUM RBRACKET SEMI
                     { $$ = newDeclNode(VarDeclK);
                       $$->attr.name = savedName;
                       $$->type = $1->type;
                       $$->isArray = 1;
                       $$->arraySize = savedNumber;
                       $$->child[0] = newExpNode(ConstK);
                       $$->child[0]->attr.val = savedNumber;
                     }
                ;

type_specifier : INT
                     { $$ = newExpNode(IdK);
                       $$->type = Integer;
                     }
               | VOID
                     { $$ = newExpNode(IdK);
                       $$->type = Void;
                     }
               ;
```
- 일반 변수 선언: `int x;`
  - VarDeclK 노드 생성
  - name과 type 저장
- 배열 변수 선언: `int x[10];`
  - isArray = 1 설정
  - arraySize 저장
  - child[0]에 배열 크기 상수 노드 연결
- type_specifier: int 또는 void
  - 임시 노드에 타입 정보 저장

### • cminus.y - Function Declaration
```yacc
fun_declaration : type_specifier ID LPAREN params RPAREN compound_stmt
                     { $$ = newDeclNode(FuncDeclK);
                       $$->attr.name = savedName;
                       $$->type = $1->type;
                       $$->child[0] = $5;  // parameters
                       $$->child[1] = $7;  // body
                     }
                ;

params : param_list { $$ = $1; }
       | VOID 
             { $$ = newDeclNode(ParamK);
               $$->type = Void;
               $$->attr.name = NULL;
             }
       ;

param : type_specifier ID
           { $$ = newDeclNode(ParamK);
             $$->attr.name = copyString(tokenString);
             $$->type = $1->type;
           }
      | type_specifier ID LBRACKET RBRACKET
           { $$ = newDeclNode(ParamK);
             $$->attr.name = copyString(tokenString);
             $$->type = $1->type;
             $$->isArray = 1;
           }
      ;
```
- 함수 선언: `int gcd(int u, int v) { ... }`
  - FuncDeclK 노드 생성
  - child[0]: 매개변수 리스트
  - child[1]: 함수 본문 (compound statement)
- params: 매개변수 리스트 또는 void
  - void인 경우 name이 NULL인 ParamK 노드
- param: 개별 매개변수
  - 일반 매개변수: `int u`
  - 배열 매개변수: `int x[]`

### • cminus.y - Statements
```yacc
compound_stmt : LBRACE local_declarations statement_list RBRACE
                   { $$ = newStmtNode(CompoundK);
                     $$->child[0] = $2;  // local declarations
                     $$->child[1] = $3;  // statements
                   }
              ;

selection_stmt : IF LPAREN expression RPAREN statement
                    { $$ = newStmtNode(IfK);
                      $$->child[0] = $3;  // condition
                      $$->child[1] = $5;  // then-statement
                    }
               | IF LPAREN expression RPAREN statement ELSE statement
                    { $$ = newStmtNode(IfK);
                      $$->child[0] = $3;  // condition
                      $$->child[1] = $5;  // then-statement
                      $$->child[2] = $7;  // else-statement
                    }
               ;

iteration_stmt : WHILE LPAREN expression RPAREN statement
                    { $$ = newStmtNode(WhileK);
                      $$->child[0] = $3;  // condition
                      $$->child[1] = $5;  // body
                    }
               ;

return_stmt : RETURN SEMI
                 { $$ = newStmtNode(ReturnK); }
            | RETURN expression SEMI
                 { $$ = newStmtNode(ReturnK);
                   $$->child[0] = $2;  // return value
                 }
            ;
```
- compound_stmt: 복합 문장 `{ ... }`
  - child[0]: 지역 변수 선언
  - child[1]: 문장 리스트
- selection_stmt: if 또는 if-else
  - child[0]: 조건 표현식
  - child[1]: then 문장
  - child[2]: else 문장 (if-else인 경우)
- iteration_stmt: while 반복문
  - child[0]: 조건 표현식
  - child[1]: 반복 본문
- return_stmt: 반환 문
  - 값 없는 return: child[0] = NULL
  - 값 있는 return: child[0] = 반환 표현식

### • cminus.y - Expressions
```yacc
expression : var ASSIGN expression
                { $$ = newExpNode(AssignK);
                  $$->child[0] = $1;  // variable
                  $$->child[1] = $3;  // value
                }
           | simple_expression { $$ = $1; }
           ;

var : ID
         { $$ = newExpNode(IdK);
           $$->attr.name = copyString(tokenString);
         }
    | ID LBRACKET expression RBRACKET
         { $$ = newExpNode(IdK);
           $$->attr.name = savedName;
           $$->child[0] = $4;  // index expression
         }
    ;

simple_expression : additive_expression relop additive_expression
                       { $$ = $2;  // relop node
                         $$->child[0] = $1;
                         $$->child[1] = $3;
                       }
                  | additive_expression { $$ = $1; }
                  ;

additive_expression : additive_expression addop term
                         { $$ = $2;  // addop node
                           $$->child[0] = $1;
                           $$->child[1] = $3;
                         }
                    | term { $$ = $1; }
                    ;

term : term mulop factor
          { $$ = $2;  // mulop node
            $$->child[0] = $1;
            $$->child[1] = $3;
          }
     | factor { $$ = $1; }
     ;

factor : LPAREN expression RPAREN { $$ = $2; }
       | var { $$ = $1; }
       | call { $$ = $1; }
       | NUM
           { $$ = newExpNode(ConstK);
             $$->attr.val = atoi(tokenString);
           }
       ;

call : ID LPAREN args RPAREN
          { $$ = newExpNode(CallK);
            $$->attr.name = savedName;
            $$->child[0] = $4;  // arguments
          }
     ;
```
- expression: 대입 또는 일반 표현식
  - 대입: child[0] = 변수, child[1] = 값
- var: 변수 참조
  - 일반 변수: `x`
  - 배열 변수: `x[i]`, child[0] = 인덱스 표현식
- simple_expression: 관계 연산
  - child[0] = 좌측 피연산자
  - child[1] = 우측 피연산자
- additive_expression: 덧셈/뺄셈
  - Left recursion으로 좌결합성 구현
- term: 곱셈/나눗셈
  - Left recursion으로 좌결합성 구현
- factor: 기본 표현식
  - 괄호, 변수, 함수 호출, 상수
- call: 함수 호출
  - child[0]: 인자 리스트

### • cminus.y - Operator Nodes
```yacc
relop : LE { $$ = newExpNode(OpK); $$->attr.op = LE; }
      | LT { $$ = newExpNode(OpK); $$->attr.op = LT; }
      | GT { $$ = newExpNode(OpK); $$->attr.op = GT; }
      | GE { $$ = newExpNode(OpK); $$->attr.op = GE; }
      | EQ { $$ = newExpNode(OpK); $$->attr.op = EQ; }
      | NE { $$ = newExpNode(OpK); $$->attr.op = NE; }
      ;

addop : PLUS  { $$ = newExpNode(OpK); $$->attr.op = PLUS; }
      | MINUS { $$ = newExpNode(OpK); $$->attr.op = MINUS; }
      ;

mulop : TIMES { $$ = newExpNode(OpK); $$->attr.op = TIMES; }
      | OVER  { $$ = newExpNode(OpK); $$->attr.op = OVER; }
      ;
```
- 연산자 노드 생성
  - OpK 노드 생성
  - attr.op에 연산자 타입 저장
- relop: 관계 연산자 (<=, <, >, >=, ==, !=)
- addop: 덧셈 연산자 (+, -)
- mulop: 곱셈 연산자 (*, /)

## 5. AST Output Format
### • util.c - printTree()
```c
void printTree(TreeNode * tree) {
    int i;
    INDENT;
    while (tree != NULL) {
        printSpaces();
        if (tree->nodekind==DeclK) {
            switch (tree->kind.decl) {
                case FuncDeclK:
                    fprintf(listing,"Function Declaration: name = %s, return type = ",
                            tree->attr.name);
                    printType(tree->type);
                    fprintf(listing,"\n");
                    break;
                case VarDeclK:
                    fprintf(listing,"Variable Declaration: name = %s, type = ",
                            tree->attr.name);
                    printType(tree->type);
                    if (tree->isArray)
                        fprintf(listing,"[]");
                    fprintf(listing,"\n");
                    break;
                case ParamK:
                    if (tree->type == Void && tree->attr.name == NULL)
                        fprintf(listing,"Void Parameter\n");
                    else {
                        fprintf(listing,"Parameter: name = %s, type = ",
                                tree->attr.name);
                        printType(tree->type);
                        if (tree->isArray)
                            fprintf(listing,"[]");
                        fprintf(listing,"\n");
                    }
                    break;
            }
        }
        else if (tree->nodekind==StmtK) {
            switch (tree->kind.stmt) {
                case IfK:
                    if (tree->child[2] != NULL)
                        fprintf(listing,"If-Else Statement:\n");
                    else
                        fprintf(listing,"If Statement:\n");
                    break;
                case WhileK:
                    fprintf(listing,"While Statement:\n");
                    break;
                case CompoundK:
                    fprintf(listing,"Compound Statement:\n");
                    break;
                case ReturnK:
                    if (tree->child[0] != NULL)
                        fprintf(listing,"Return Statement:\n");
                    else
                        fprintf(listing,"Non-value Return Statement\n");
                    break;
            }
        }
        else if (tree->nodekind==ExpK) {
            switch (tree->kind.exp) {
                case OpK:
                    fprintf(listing,"Op: ");
                    printOp(tree->attr.op);
                    fprintf(listing,"\n");
                    break;
                case ConstK:
                    fprintf(listing,"Const: %d\n",tree->attr.val);
                    break;
                case IdK:
                    fprintf(listing,"Variable: name = %s\n",tree->attr.name);
                    break;
                case AssignK:
                    fprintf(listing,"Assign:\n");
                    break;
                case CallK:
                    fprintf(listing,"Call: function name = %s\n",tree->attr.name);
                    break;
            }
        }
        // Print children and siblings
        for (i=0;i<MAXCHILDREN;i++)
            printTree(tree->child[i]);
        tree = tree->sibling;
    }
    UNINDENT;
}
```
- Declaration 노드 출력
  - Function Declaration: `Function Declaration: name = gcd, return type = int`
  - Variable Declaration: `Variable Declaration: name = x, type = int`
  - Parameter: `Parameter: name = u, type = int`
  - Void Parameter: `Void Parameter`
- Statement 노드 출력
  - If-Else Statement: `If-Else Statement:`
  - While Statement: `While Statement:`
  - Compound Statement: `Compound Statement:`
  - Return Statement: `Return Statement:` 또는 `Non-value Return Statement`
- Expression 노드 출력
  - Operator: `Op: +`, `Op: ==`
  - Constant: `Const: 0`
  - Variable: `Variable: name = x`
  - Assign: `Assign:`
  - Call: `Call: function name = gcd`
- 들여쓰기
  - child는 한 단계 들여쓰기
  - sibling은 같은 레벨

---

# 3. Result

## 1. Test Case 1: GCD Function

**Input** (test.1.txt):
```c
/* A program to perform Euclid's
   Algorithm to computer gcd */

int gcd (int u, int v)
{
	if (v == 0) return u;
	else return gcd(v,u-u/v*v);
	/* u-u/v*v == u mod v */
}

void main(void)
{
	int x; int y;
	x = input(); y = input();
	output(gcd(x,y));
}
```

**Output**:
```
C-MINUS COMPILATION: ./test.1.txt

Syntax tree:
  Function Declaration: name = gcd, return type = int
    Parameter: name = u, type = int
    Parameter: name = v, type = int
    Compound Statement:
      If-Else Statement:
        Op: ==
          Variable: name = v
          Const: 0
        Return Statement:
          Variable: name = u
        Return Statement:
          Call: function name = gcd
            Variable: name = v
            Op: -
              Variable: name = u
              Op: *
                Op: /
                  Variable: name = u
                  Variable: name = v
                Variable: name = v
  Function Declaration: name = main, return type = void
    Void Parameter
    Compound Statement:
      Variable Declaration: name = x, type = int
      Variable Declaration: name = y, type = int
      Assign:
        Variable: name = x
        Call: function name = input
      Assign:
        Variable: name = y
        Call: function name = input
      Call: function name = output
        Call: function name = gcd
          Variable: name = x
          Variable: name = y
```

정상적으로 AST가 출력되는 것을 확인할 수 있었다.  
이후 정답 레퍼런스 파일과 완전히 일치하는지 diff를 통해 비교해보았다.

```bash
# Test with provided test cases
./cminus_parser ./test.1.txt > my_result.1.txt
./cminus_parser ./test.2.txt > my_result.2.txt

# Compare with expected results
diff my_result.1.txt result.1.txt
diff my_result.2.txt result.2.txt
```
diff의 결과 정답 레퍼런스 파일과 일치하게 작동하는 것으로 나왔다.

## 2. Test Case 2: Array Operations

**Input** (test.2.txt):
```c
void main(void)
{
	int i; int x[5];
	
	i = 0;
	while( i < 5 )
	{
		x[i] = input();
		i = i + 1;
	}

	i = 0;
	while( i <= 4 )
	{
		if( x[i] != 0 )
		{
			output(x[i]);
		}
	}
}
```

**Output**:
```
C-MINUS COMPILATION: ./test.2.txt

Syntax tree:
  Function Declaration: name = main, return type = void
    Void Parameter
    Compound Statement:
      Variable Declaration: name = i, type = int
      Variable Declaration: name = x, type = int[]
        Const: 5
      Assign:
        Variable: name = i
        Const: 0
      While Statement:
        Op: <
          Variable: name = i
          Const: 5
        Compound Statement:
          Assign:
            Variable: name = x
              Variable: name = i
            Call: function name = input
          Assign:
            Variable: name = i
            Op: +
              Variable: name = i
              Const: 1
      Assign:
        Variable: name = i
        Const: 0
      While Statement:
        Op: <=
          Variable: name = i
          Const: 4
        Compound Statement:
          If Statement:
            Op: !=
              Variable: name = x
                Variable: name = i
              Const: 0
            Compound Statement:
              Call: function name = output
                Variable: name = x
                  Variable: name = i
```

배열 선언, 배열 인덱싱, 중첩된 제어문이 모두 정상적으로 파싱되고 AST로 표현되었다.

---