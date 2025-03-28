## HW1: ALU implementation

### 1. ALU.cpp

#### **함수 시그니처**
```cpp
void ALU::compute(uint32_t operand1, uint32_t operand2,
                  uint32_t shamt, uint32_t aluop, uint32_t *alu_result);
```
1. **operand1**: 사첫 번째 32비트 부호 없는 정수 operand
2. **operand2**: 두 번째 32비트 부호 없는 정수 operand
3. **shamt**: shift amount
4. **aluop**:  연산 제어 신호로, 어떤 연산을 수행할지를 결정하는 4비트 코드
5. **alu_result**: 연산 결과를 저장할 32비트 부호 없는 정수에 대한 포인터

### **내부 switch-case문 구현**

```cpp
    case ALU_ADDU: //오버플로우를 무시하는 부호 없는 덧셈을 수행
        *alu_result = operand1 + operand2;
        break;
    case ALU_AND: //두 operand의의 각 비트를 AND 연산하여 결과를 반환
        *alu_result = operand1 & operand2;
        break;
    case ALU_NOR: //두 operand의 OR 연산 결과에 대해 NOT 연산을 수행
        *alu_result = ~(operand1 | operand2);
        break;
    case ALU_OR: //두 operand의 각 비트를 OR 연산
        *alu_result = operand1 | operand2;
        break;
    case ALU_SLL: //두 번째 operand를 지정된 amount큼 왼쪽으로 logical shift
        *alu_result = operand2 << shamt;
        break;
    case ALU_SRA: //두 번째 operand를 부호를 유지하며 shift, 이때 operand2를 먼저 부호 있는 정수로 캐스팅하여 부호 비트가 유지되도록 함함
        *alu_result = static_cast<int32_t>(operand2) >> shamt;
        break;
    case ALU_SRL: //두 번째 operand를 오른쪽으로 logical shift함, 이때 상위 비트는 0으로 채워짐
        *alu_result = operand2 >> shamt;
        break;
    case ALU_SUBU: //오버플로우를 무시하는 부호 없는 뺄셈을 수행
        *alu_result = operand1 - operand2;
        break;
    case ALU_XOR: //두 operand의 각 비트에 대해 XOR 연산을 수행
        *alu_result = operand1 ^ operand2;
        break;
    case ALU_SLT: //부호 있는 비교를 수행하여, 만약 operand1이 operand2보다 작으면 1, 그렇지 않으면 0을 반환
        *alu_result = (static_cast<int32_t>(operand1) < static_cast<int32_t>(operand2)) ? 1 : 0;
        break;
    case ALU_SLTU: //부호 없는 비교를 수행하여, operand1이 operand2보다 작으면 1, 아니면 0을 반환
        *alu_result = (operand1 < operand2) ? 1 : 0;
        break;
    case ALU_EQ: //두 operand가 동일한지 비교하여, 같으면 1, 다르면 0을 반환
        *alu_result = (operand1 == operand2) ? 1 : 0;
        break;
    case ALU_NEQ: //두 operand가 다른지를 비교하여, 다르면 1, 같으면 0을 반환
        *alu_result = (operand1 != operand2) ? 1 : 0;
        break;
    case ALU_LUI: //두 번째 operand를 16비트 왼쪽 시프트하여 상위 16비트를 immediate 값으로 채움
        *alu_result = operand2 << 16;
        break;
```

### **출력 결과**
<img width="168" alt="image" src="https://github.com/user-attachments/assets/7fecb802-a4ce-43f4-bd75-c5bc455f1ef2" />

<sup>모두 성공</sup>

<img width="514" alt="image" src="https://github.com/user-attachments/assets/80c7b890-fd30-42ae-8aa6-a624605ef5a0" />

<sup>보이는 것과 같이 mem파일이 잘 생성된 것을 확인 할 수 있다</sup>

### 1. ALU.v

#### **모듈 선언**
```verilog
module ALU(
    input  [31:0] operand1,
    input  [31:0] operand2,
    input  [4:0]  shamt,
    input  [3:0]  funct,
    output reg [31:0] alu_result
);
```
각 변수의 역할은 ALU.cpp과 마찬가지

### **내부 case문 구현**

```verilog
always @(*) begin
    alu_result = 0;
    case (funct)
        `ALU_ADDU:   alu_result = operand1 + operand2;
        `ALU_AND:    alu_result = operand1 & operand2;
        `ALU_NOR:    alu_result = ~(operand1 | operand2);
        `ALU_OR:     alu_result = operand1 | operand2;
        `ALU_SLL:    alu_result = operand2 << shamt;
        `ALU_SRA:    alu_result = $signed(operand2) >>> shamt;
        `ALU_SRL:    alu_result = operand2 >> shamt;
        `ALU_SUBU:   alu_result = operand1 - operand2;
        `ALU_XOR:    alu_result = operand1 ^ operand2;
        `ALU_SLT:    alu_result = ($signed(operand1) < $signed(operand2)) ? 1 : 0;
        `ALU_SLTU:   alu_result = (operand1 < operand2) ? 1 : 0;
        `ALU_EQ:     alu_result = (operand1 == operand2) ? 1 : 0;
        `ALU_NEQ:    alu_result = (operand1 != operand2) ? 1 : 0;
        `ALU_LUI:    alu_result = operand2 << 16;
        default:     alu_result = 0;
    endcase
end
```
각 계산 방식 또한 ALU.cpp과 마찬가지

<img width="200" alt="image" src="https://github.com/user-attachments/assets/76750379-b790-44a3-9a28-efcd46e7d8d9" />
실행하기 전 ALU.cpp의 실행결과로 나온 mem 파일들을 vivado 프로젝트의 memory file로 옮겨줬다

### **출력 결과**
<img width="538" alt="image" src="https://github.com/user-attachments/assets/540456b5-afc8-4087-ba0e-f78d0dd22525" />

<sup>모두 성공</sup>

<img width="514" alt="image" src="https://github.com/user-attachments/assets/80c7b890-fd30-42ae-8aa6-a624605ef5a0" />

<sup>보이는 것과 같이 mem파일이 잘 생성된 것을 확인 할 수 있다</sup>