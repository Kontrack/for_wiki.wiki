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
<sup>모두 성</sup>   
<img width="514" alt="image" src="https://github.com/user-attachments/assets/80c7b890-fd30-42ae-8aa6-a624605ef5a0" />   
<sup>보이는 것과 같이 mem파일이 잘 생성된 것을 확인 할 수 있다</sup>   
