# C-Minus Semantic Analyzer Implementation Report

**Student ID**: 2022086244  
**Project**: Semantic Analysis (Project 3)  
**Language**: C-Minus

---

## 1. Compilation Environment and Method

### 1.1 Development Environment
- **OS**: Ubuntu 22.04 (Docker Container)
- **Compiler**: GCC
- **Tools**: Flex (lexical analyzer), Bison (parser generator)
- **Build System**: Make

### 1.2 Docker Environment Setup
프로젝트는 Docker를 사용하여 일관된 compilation 환경을 제공한다.

**Docker Image Build**:
```bash
cd compiler2025_project
docker build -t cminus-compiler .
```

**Docker Container 실행**:
```powershell
# Windows PowerShell
docker run -it --rm -v ${PWD}/skeleton/compiler_project:/work cminus-compiler
```

Docker container는 Ubuntu 22.04 기반으로 다음 도구들이 설치되어 있다:
- GCC, G++, Make
- Flex, Bison
- GDB, Valgrind (debugging용)

### 1.3 Build Method
**Clean Build**:
```bash
make clean
make
```

**실행**:
```bash
./cminus_semantic <input_file.cm>
```

**Makefile 구조**:
```makefile
OBJS = main.o util.o lex.yy.o y.tab.o symtab.o analyze.o

cminus_semantic: $(OBJS)
	$(CC) $(CFLAGS) $(OBJS) -o $@ -lfl

lex.yy.c: cminus.l
	flex cminus.l

y.tab.c: cminus.y
	yacc -d -v cminus.y

symtab.o: symtab.c symtab.h
analyze.o: analyze.c analyze.h symtab.h
```

주요 module:
- `lex.yy.c`: Lexical analyzer (Flex로 생성)
- `y.tab.c`: Parser (Bison으로 생성)
- `symtab.c`: Symbol table 관리
- `analyze.c`: Semantic analysis (scope analysis, type checking)

---

## 2. Implementation

### 2.1 Overall Architecture

Semantic analyzer는 크게 두 단계로 구성된다:

1. **Symbol Table Building** (buildSymtab)
   - AST를 traversal하며 symbol table 구축
   - Scope 관리 (hierarchical scope)
   - Declaration과 redefinition 검사

2. **Type Checking** (typeCheck)
   - AST를 다시 traversal하며 type 검사
   - Expression type inference
   - Type compatibility 검사

### 2.2 Symbol Table Design

#### 2.2.1 Data Structure

**Symbol Entry**:
```c
typedef struct BucketListRec {
    char * name;              // Symbol name
    SymbolKind kind;          // Variable, Function, Parameter
    ExpType type;             // Integer, Void, IntegerArray, Undetermined
    int isArray;              // Array flag
    LineList lines;           // Line numbers (declaration + usage)
    int memloc;               // Memory location
    char * scope;             // Scope name
    ParamList params;         // Function parameters
    struct BucketListRec * next;
} * BucketList;
```

**Scope Structure**:
```c
typedef struct ScopeRec {
    char * name;              // Scope name (function name or "global")
    int nestedLevel;          // Nesting depth
    BucketList hashTable[211]; // Hash table for symbols
    struct ScopeRec * parent; // Parent scope (for lookup)
    struct ScopeRec * next;   // Linked list of all scopes
} * Scope;
```

#### 2.2.2 Scope Management

**Hierarchical Scope**:
- Global scope: function declarations
- Function scope: parameters and local variables
- Nested scope support through parent pointer

**Core Operations**:
```c
Scope sc_create(char * name);           // Create new scope
void sc_push(Scope scope);              // Enter scope
void sc_pop(void);                      // Exit scope
BucketList st_lookup(char * name);      // Lookup in hierarchy
BucketList st_lookup_current(char * name); // Lookup in current scope only
```

**Lookup Strategy**:
- `st_lookup()`: Current scope부터 parent로 거슬러 올라가며 검색
- `st_lookup_current()`: Current scope에서만 검색 (redefinition check용)

### 2.3 Symbol Table Building

#### 2.3.1 Built-in Functions

C-Minus는 두 개의 built-in function을 제공한다:
```c
int input(void);         // Line 0에 선언
void output(int value);  // Line 0에 선언
```

이들은 symbol table 초기화 시 자동으로 추가된다.

#### 2.3.2 Declaration Processing

**Function Declaration**:
```c
case FuncDeclK:
    // Check redefinition
    if (st_lookup_current(t->attr.name) != NULL) {
        // Error: redefinition
    } else {
        st_insert(t->attr.name, FunctionSym, t->type, t->lineno, location, 0);
        location++;
    }
    // Create and push function scope
    Scope funcScope = sc_create(t->attr.name);
    sc_push(funcScope);
    scopeLocation = 0;  // Reset for parameters/locals
```

**Variable Declaration**:
```c
case VarDeclK:
    // Check void type
    if (t->type == Void) {
        // Error: void-type variable
    }
    // Check redefinition
    if (st_lookup_current(t->attr.name) != NULL) {
        // Error: redefinition
    } else {
        st_insert(t->attr.name, VariableSym, t->type, t->lineno, scopeLocation, t->isArray);
        scopeLocation++;
    }
```

**Parameter Declaration**:
- Function scope 내에 parameter를 variable로 저장
- Function symbol의 parameter list에도 추가 (type checking용)

#### 2.3.3 Line Number Tracking

**Declaration**: 선언 line number 저장  
**Usage**: `insertNode()`에서 IdK, CallK 처리 시 line number 추가

```c
case IdK:
case CallK:
    BucketList sym = st_lookup(t->attr.name);
    if (sym != NULL) {
        st_add_lineno(t->attr.name, t->lineno);
    }
```

### 2.4 Type Checking

#### 2.4.1 Type System

**Type Definitions**:
```c
typedef enum {
    Void,           // void type
    Integer,        // int type
    IntegerArray,   // int[] type
    Undetermined    // Implicit declaration
} ExpType;
```

**Undetermined Type**:
- Undeclared variable/function 사용 시 implicit declaration
- Type이 `Undetermined`로 설정되어 후속 type checking에서 error 발생

#### 2.4.2 Type Checking Rules

**TODO #1: Scope Analysis**
- Undeclared variable: Implicit declaration with `Undetermined` type
- Undeclared function: Implicit declaration with `Undetermined` return type
- Redefinition: 같은 scope에서 중복 선언 금지

**TODO #2: Built-in Functions**
- `int input(void)`: Line 0에 선언
- `void output(int value)`: Line 0에 선언

**TODO #3: Type Checking**

1. **Void-type Variable**:
```c
if (t->type == Void) {
    fprintf(listing, "Error: The void-type variable is declared at line %d (name : \"%s\")\n",
            t->lineno, t->attr.name);
}
```

2. **Arithmetic/Logical Operations**:
```c
// Only Integer types are compatible
if (leftType != Integer || rightType != Integer) {
    fprintf(listing, "Error: invalid operation at line %d\n", t->lineno);
    t->type = Undetermined;
} else {
    t->type = Integer;
}
```

3. **Assignment**:
```c
// int[] to int[] assignment allowed (size doesn't matter)
if (leftType == Undetermined || rightType == Undetermined ||
    leftType != rightType || leftType == Void) {
    fprintf(listing, "Error: invalid assignment at line %d\n", lineno);
}
```

4. **Array Indexing**:
```c
// Check if variable is array
if (!sym->isArray) {
    fprintf(listing, "Error: Invalid array indexing at line %d (name : \"%s\"). "
            "indexing can only allowed for int[] variables\n", lineno, name);
}
// Check if index is integer
if (indexType != Integer) {
    fprintf(listing, "Error: Invalid array indexing at line %d (name : \"%s\"). "
            "indicies should be integer\n", lineno, name);
}
```

5. **Function Call**:
```c
// Check parameter count and types
int paramCount = 0, argCount = 0;
// Count parameters and arguments...
if (paramCount != argCount) {
    fprintf(listing, "Error: Invalid function call at line %d (name : \"%s\")\n",
            lineno, name);
}
// Check each parameter type...
```

6. **Condition (if/while)**:
```c
// Only Integer type allowed in conditions
if (condType != Integer) {
    fprintf(listing, "Error: invalid condition at line %d\n", lineno);
}
```

7. **Return Statement**:
```c
// Check return type matches function return type
if (func->type != returnType) {
    fprintf(listing, "Error: Invalid return at line %d\n", lineno);
}
```

#### 2.4.3 Error Recovery

**Invalid Operation Handling**:
- Operation이 실패해도 계속 type checking 진행
- Invalid operation의 result type: `Undetermined`
- 하나의 error가 연쇄적으로 다른 error를 발생시키는 것을 방지

**Function Call Error**:
```c
// Even if call is invalid, use function's return type
if (mismatch) {
    fprintf(listing, "Error: Invalid function call...");
}
// Always use function's return type
t->type = func->type;
```

이렇게 하면 invalid function call 이후에도 해당 return value의 type을 알 수 있어, 불필요한 추가 error를 방지한다.

### 2.5 Line Number Handling

**Line Number Rules**:
- **Declaration**: Identifier의 line number 사용
- **Expression**: Starting line 사용 (첫 토큰의 line)
- **Statement**: Ending line 사용 (마지막 토큰의 line)

**Implementation**:
```yacc
// Function declaration - capture identifier line
fun_declaration : type_specifier ID { savedFuncLineNo = lineno; } ...

// Variable reference - capture identifier line
var : ID { savedLineNo = lineno; }

// If statement - use ending line of statement
selection_stmt : IF LPAREN expression RPAREN statement
    { $$->lineno = $5->lineno; }
```

---

## 3. Examples and Results

### 3.1 Test Case 1: Valid Program (GCD)

**Input** (test_1.cm):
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
C-MINUS COMPILATION: test_1.cm

Building Symbol Table...

< Symbol Table >
 Symbol Name   Symbol Kind   Symbol Type    Scope Name   Location  Line Numbers
-------------  -----------  -------------  ------------  --------  ------------
main           Function     void           global        3           11
input          Function     int            global        0            0   14   14
output         Function     void           global        1            0   15
gcd            Function     int            global        2            4    7   15
value          Variable     int            output        0            0
u              Variable     int            gcd           0            4    6    7    7
v              Variable     int            gcd           1            4    6    7    7    7
x              Variable     int            main          0           13   14   15
y              Variable     int            main          1           13   14   15

< Functions >
Function Name   Return Type   Parameter Name  Parameter Type
-------------  -------------  --------------  --------------
main           void                           void
input          int                            void
output         void
-              -              value           int
gcd            int
-              -              u               int
-              -              v               int

< Global Symbols >
 Symbol Name   Symbol Kind   Symbol Type
-------------  -----------  -------------
main           Function     void
input          Function     int
output         Function     void
gcd            Function     int

< Scopes >
 Scope Name   Nested Level   Symbol Name   Symbol Type
------------  ------------  -------------  -----------
output        1             value          int

gcd           1             u              int
gcd           1             v              int

main          1             x              int
main          1             y              int

Checking Types...

Type Checking Finished
```

**실행 결과 비교 (diff)**:

<img width="1352" height="auto" alt="image" src="https://github.com/user-attachments/assets/cccac9f6-2d64-4e7e-b59c-e46630b753c3" />


- Built-in function `input()`, `output()`이 line 0에 정상 등록됨
- Function `gcd`: parameter `u`, `v`가 gcd scope에 location 0, 1로 등록
- Function `main`: local variable `x`, `y`가 main scope에 location 0, 1로 등록
- Line numbers: 선언 line(4, 13) + 사용된 모든 line들이 정확히 기록됨
  - `gcd`: 4 (선언), 7 (재귀 호출), 15 (main에서 호출)
  - `u`: 4 (선언), 6 (if 조건), 7 (return, 연산 2회)
- Type checking: 모든 expression의 type이 올바르게 inference되어 error 없음

---

### 3.2 Test Case 3: Invalid Function Call

**Input** (test_3.cm):
```c
int x(int y)
{
    return y + 1;
}

int main(void)
{
    int a;
    int b;
    int c;

    return x(a, b, c);
}
```

**Output**:
```
C-MINUS COMPILATION: test_3.cm

Building Symbol Table...

< Symbol Table >
 Symbol Name   Symbol Kind   Symbol Type    Scope Name   Location  Line Numbers
-------------  -----------  -------------  ------------  --------  ------------
main           Function     int            global        3            6
input          Function     int            global        0            0
output         Function     void           global        1            0
x              Function     int            global        2            1   12
value          Variable     int            output        0            0
y              Variable     int            x             0            1    3
a              Variable     int            main          0            8   12
b              Variable     int            main          1            9   12
c              Variable     int            main          2           10   12

< Functions >
Function Name   Return Type   Parameter Name  Parameter Type
-------------  -------------  --------------  --------------
main           int                            void
input          int                            void
output         void
-              -              value           int
x              int
-              -              y               int

< Global Symbols >
 Symbol Name   Symbol Kind   Symbol Type
-------------  -----------  -------------
main           Function     int
input          Function     int
output         Function     void
x              Function     int

< Scopes >
 Scope Name   Nested Level   Symbol Name   Symbol Type
------------  ------------  -------------  -----------
output        1             value          int

x             1             y              int

main          1             a              int
main          1             b              int
main          1             c              int

Checking Types...
Error: Invalid function call at line 12 (name : "x")

Type Checking Finished
```

**실행 결과 비교 (diff)**:

<img width="1344" height="auto" alt="image" src="https://github.com/user-attachments/assets/bdc7ee74-043c-4af7-8ddf-1c262e45cdf0" />

- Function `x`: parameter 1개 (int y)로 정의됨
- Function call `x(a, b, c)`: 3개의 argument 전달
- Parameter count mismatch (1 vs 3) 탐지
- Error message: "Invalid function call at line 12 (name : "x")"
- Return type은 function의 원래 type(int)을 유지하여 연쇄 error 방지

---