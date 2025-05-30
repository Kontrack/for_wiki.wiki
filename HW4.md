# Outline
**목표** 
- upgrade single cycle CPU into a multicycle CPU
  - Defining additional control signals for multi-cycle architecture
  - Building an FSM to control multi-cycle execution
  - Supporting jal and jr

<img width="629" alt="image" src="https://github.com/user-attachments/assets/b7ccb261-2329-4f52-b04c-c54c62117ca6" />


# 1. Design

## 1. additional control signals
![image](https://github.com/user-attachments/assets/6776052b-3ef1-43f7-be61-e5dda90bd8d7)

- branch를 위한 주소 계산시 PC+4의 값에 ShifLeft2(signExtend(offset))의 값을 더하여 사용하였다.
- I-format instruction에서 address는 16bit이기 때문에 부호를 유지한 채로 32bit로 확장해줄 필요가 있었다.

## 2. FSM
1. S0_IFETCH:
  - 동작: IR ← Memory[PC], PC ← PC + 4
  - 전이: 무조건 S1_IDECODE로
2. S1_IDECODE:
  - 동작: A ← Reg[rs], B ← Reg[rt]
  - 전이 조건: opcode에 따라 다른 상태로
    - R-type → S2_RTYPE_EXEC
    - I-type → S2_ITYPE_EXEC
    - BEQ/BNE → S2_BRANCH_COMP
    - JAL → S2_JAL_SAVE
    - JR → S2_JR
    - LW → S2_LW_ADDR
    - SW → S2_SW_ADDR
3. 각 실행 상태:
  - S2_RTYPE_EXEC: ALUOut ← ALU(A,B)
  - S2_ITYPE_EXEC: ALUOut ← ALU(A,imm)
  - S2_BRANCH_COMP: ALUOut ← ALU(A,B) (EQ/NEQ 비교)
  - S2_JAL_SAVE: Reg[31] ← PC + 4
  - S2_JR: PC ← A
4. 메모리 접근 상태:
  - S2_LW_ADDR: ALUOut ← A + SignExt(imm)
  - S3_LW_MEM: MDR ← Memory[ALUOut]
  - S2_SW_ADDR: ALUOut ← A + SignExt(imm)
  - S3_SW_MEM: Memory[ALUOut] ← B
5. Write-Back 상태:
  - S3_RTYPE_WB: Reg[rd] ← ALUOut
  - S3_ITYPE_WB: Reg[rt] ← ALUOut
  - S4_LW_WB: Reg[rt] ← MDR

## 3. control signal table
<img width="908" alt="image" src="https://github.com/user-attachments/assets/eb14f1fe-17d1-4f1e-b488-187456b4face" />

- 각 operation에 해당 control singal을 매칭해주었으며 dontcare에서는 해당 control sinal 변수에 어떠한 신호도 할당하지 않았다.
- 또한 ALUop에는 직접적인 값이 아닌 global파일에 정의되어 있는 enum 또는 marcro명을 사용하였다.

---

# 2. Implement

## 1. cpp에서 구현
### • CPU.cpp
1. CPU 초기화
```cpp
void CPU::init(string inst_file) {
    rf.init(false);
    mem.load(inst_file);
    PC = 0;
    state = S0_IFETCH;
    status = CONTINUE;
}
```
- 기본 생성자는 비어있음
- init 함수는 CPU의 초기 상태를 설정:
  - rf.init(false): 레지스터 파일 초기화
  - mem.load(inst_file): 메모리에 명령어 파일 로드
  - PC = 0: 프로그램 카운터 초기화
  - state = S0_IFETCH: 초기 상태를 명령어 페치로 설정
  - status = CONTINUE: CPU 실행 상태를 정상 실행으로 설정

2. Instruction Fetch
```cpp
case S0_IFETCH: {
    mem.memAccess(PC, &IR, 0, 1, 0); // MemRead
    if (status != CONTINUE) return 0;
    PC += 4;
    state = ctrl.nextState(state, parsed_inst);
    break;
}
```
- mem.memAccess: 메모리에서 명령어 읽기
  - PC: 읽을 메모리 주소
  - &IR: 읽은 데이터를 저장할 명령어 레지스터
  - 0: 쓰기 데이터 (읽기만 하므로 0)
  - 1: MemRead 신호
  - 0: MemWrite 신호
- PC를 4만큼 증가 (다음 명령어 주소)
- 다음 상태 결정

3. Instruction Decode
```cpp
case S1_IDECODE: {
    ctrl.splitInst(IR, &parsed_inst);
    uint32_t rs_data, rt_data;
    rf.read(parsed_inst.rs, parsed_inst.rt, &rs_data, &rt_data);
    A = rs_data;
    B = rt_data;
    state = ctrl.nextState(state, parsed_inst);
    break;
}
```
- ctrl.splitInst: 명령어(IR)를 각 필드로 분석
- rf.read: 레지스터 파일에서 rs와 rt 레지스터 값을 읽음
- A와 B 레지스터에 읽은 값 저장
- 다음 상태 결정

4. R-type Instruction 실행
```cpp
case S2_RTYPE_EXEC: {
    uint32_t result;
    alu.compute(A, B, parsed_inst.shamt, controls.ALUOp, &result);
    ALUOut = result;
    state = ctrl.nextState(state, parsed_inst);
    break;
}
```
- alu.compute: ALU 연산 수행
  - A: 첫 번째 피연산자
  - B: 두 번째 피연산자
  - shamt: shift amount (시프트 연산에 사용)
  - ALUOp: 수행할 연산 종류
  - result: 연산 결과
- ALUOut에 결과 저장
- 다음 상태 결정

5. R-type Instruction 쓰기
```cpp
    case S3_RTYPE_WB: {
        uint32_t dst = parsed_inst.rd;
        rf.write(dst, ALUOut, controls.RegWrite);
        state = S0_IFETCH;
        break;
    }
```
- rd 레지스터를 목적지로 설정
- rf.write: 레지스터 파일에 결과 쓰기
  - dst: 목적지 레지스터 번호
  - ALUOut: 쓸 데이터
  - RegWrite: 쓰기 제어 신호
- 다음 상태를 IFETCH로 설정

6. I-type Instruction 실행
```cpp
    case S2_ITYPE_EXEC: {
        uint32_t imm_ext;
        ctrl.signExtend(parsed_inst.immi, controls.SignExtend, &imm_ext);
        uint32_t result;
        alu.compute(A, imm_ext, 0, controls.ALUOp, &result);
        ALUOut = result;
        state = ctrl.nextState(state, parsed_inst);
        break;
    }
```
- ctrl.signExtend: immediate 값의 부호 확장
- ALU 연산 수행 (A와 확장된 immediate 값 사용)
- 결과를 ALUOut에 저장

7. I-type Instruction 쓰기
```cpp
    case S3_ITYPE_WB: {
        rf.write(parsed_inst.rt, ALUOut, controls.RegWrite);
        state = S0_IFETCH;
        break;
    }
```
- rt 레지스터에 결과 쓰기
- IFETCH 상태로 돌아가기

8. Load/Store 주소 계산
```cpp
    case S2_LW_ADDR:
    case S2_SW_ADDR: {
        uint32_t imm_ext;
        ctrl.signExtend(parsed_inst.immi, 1, &imm_ext);
        uint32_t result;
        alu.compute(A, imm_ext, 0, controls.ALUOp, &result);
        ALUOut = result;
        state = ctrl.nextState(state, parsed_inst);
        break;
    }
```
- Load와 Store 명령어의 메모리 주소 계산
- immediate 값을 부호 확장
- 베이스 주소(A)와 오프셋(imm_ext)을 더해 최종 주소 계산

9. Load memory access
```cpp
    case S3_LW_MEM: {
        cerr << "[CPU] ALUOut (byte addr): " << hex << ALUOut << endl;
        mem.memAccess(ALUOut, &MDR, 0, controls.MemRead, 0);
        if (status != CONTINUE) return 0;
        state = ctrl.nextState(state, parsed_inst);
        break;
    }
```
- 계산된 주소(ALUOut)에서 데이터 읽기
- 읽은 데이터를 MDR(Memory Data Register)에 저장

10. Load write
```cpp
    case S4_LW_WB: {
        rf.write(parsed_inst.rt, MDR, controls.RegWrite);
        state = S0_IFETCH;
        break;
    }
```
- MDR의 데이터를 rt 레지스터에 쓰기

11. Store memory access
```cpp
    case S3_SW_MEM: {
        mem.memAccess(ALUOut, nullptr, B, 0, controls.MemWrite);
        if (status != CONTINUE) return 0;
        state = S0_IFETCH;
        break;
    }
```
- 계산된 주소(ALUOut)에 데이터(B) 쓰기

12. branch 비교
```cpp
    case S2_BRANCH_COMP: {
        uint32_t result;
        alu.compute(A, B, 0, controls.ALUOp, &result);
        ALUOut = result;
        state = ctrl.nextState(state, parsed_inst);
        break;
    }
```
- 두 레지스터 값(A, B) 비교
- 비교 결과를 ALUOut에 저장

13. branch 결정
```cpp
    case S3_BRANCH_DECIDE: {
        if (ALUOut == 1) {
            uint32_t imm_ext;
            ctrl.signExtend(parsed_inst.immi, 1, &imm_ext);
            PC = PC + (static_cast<int32_t>(imm_ext) << 2);
        }
        state = S0_IFETCH;
        break;
    }
```
- 비교 결과가 참이면 분기 수행
- immediate 값을 부호 확장하고 4를 곱해 오프셋 계산
- PC에 오프셋 더하기

14. Jump
```cpp
    case S2_JUMP: {
        PC = (PC & 0xf0000000) | (parsed_inst.immj << 2);
        state = S0_IFETCH;
        break;
    }

    case S2_JAL_SAVE: {
        rf.write(31, PC, controls.RegWrite); // Save return address
        state = ctrl.nextState(state, parsed_inst);
        break;
    }

    case S3_JAL_JUMP: {
        PC = (PC & 0xf0000000) | (parsed_inst.immj << 2);
        state = S0_IFETCH;
        break;
    }

    case S2_JR: {
        PC = A;
        state = S0_IFETCH;
        break;
    }
```
- S2_JUMP: 직접 jump 수행
- PC의 상위 4비트 유지, 하위 28비트를 target 주소로 설정
- S2_JAL_SAVE: 리턴 주소를 $ra에 저장
- S3_JAL_JUMP: JAL의 jump 수행
- S2_JR: 레지스터에 저장된 주소로 jump

## 2. CTRL.cpp 분석
1. Instruction 분석
```cpp
void CTRL::splitInst(uint32_t inst, ParsedInst* parsed_inst) {
	parsed_inst->opcode = (inst >> 26) & 0x3F;
	parsed_inst->rs = (inst >> 21) & 0x1F;
	parsed_inst->rt = (inst >> 16) & 0x1F;
	parsed_inst->rd = (inst >> 11) & 0x1F;
	parsed_inst->shamt = (inst >> 6) & 0x1F;
	parsed_inst->funct = inst & 0x3F;
	parsed_inst->immi = inst & 0xFFFF;
	parsed_inst->immj = inst & 0x3FFFFFF;
}
```
- 32비트 MIPS 명령어를 각 필드로 분리
- opcode (31-26비트): 명령어 종류 식별 (6비트)
- rs (25-21비트): 첫 번째 소스 레지스터 (5비트)
- rt (20-16비트): 두 번째 소스 레지스터 또는 목적지 (5비트)
- rd (15-11비트): 목적지 레지스터 (R-type용, 5비트)
- shamt (10-6비트): 시프트 양 (5비트)
- funct (5-0비트): 함수 코드 (R-type용, 6비트)
- immi: I-type 명령어용 immediate 값 (16비트)
- immj: J-type 명령어용 jump target (26비트)

2. 다음 상태 결정
```cpp
State CTRL::nextState(State current, const ParsedInst& inst) {
	switch (current) {
	case S0_IFETCH:
		return S1_IDECODE;

	case S1_IDECODE:
		switch (inst.opcode) {
		case OP_RTYPE:
			if (inst.funct == FUNCT_JR) return S2_JR;
			else return S2_RTYPE_EXEC;
		case OP_LW: return S2_LW_ADDR;
		case OP_SW: return S2_SW_ADDR;
		case OP_BEQ:
		case OP_BNE: return S2_BRANCH_COMP;
		case OP_J: return S2_JUMP;
		case OP_JAL: return S2_JAL_SAVE;
		case OP_ADDIU:
		case OP_ANDI:
		case OP_ORI:
		case OP_XORI:
		case OP_SLTI:
		case OP_SLTIU:
		case OP_LUI: return S2_ITYPE_EXEC;
		default:
			cerr << "[CTRL] INVALID OPCODE: " << hex << inst.opcode << endl;
			status = INVALID_INST;
			return S0_IFETCH;
		}

```
- 현재 상태와 명령어를 기반으로 다음 상태 결정
- IFETCH 상태 다음은 항상 IDECODE
- IDECODE 상태에서는 opcode에 따라 다음 상태 결정:
  - R-type: JR이면 S2_JR, 아니면 S2_RTYPE_EXEC
  - Load/Store: 주소 계산 상태로
  - 분기: 비교 상태로
  - 점프: 각각의 점프 처리 상태로
  - I-type: 즉시 실행 상태로

```cpp
	case S2_RTYPE_EXEC: return S3_RTYPE_WB;
	case S2_ITYPE_EXEC: return S3_ITYPE_WB;
	case S2_LW_ADDR: return S3_LW_MEM;
	case S3_LW_MEM: return S4_LW_WB;
	case S2_SW_ADDR: return S3_SW_MEM;
	case S2_BRANCH_COMP: return S3_BRANCH_DECIDE;
	case S2_JAL_SAVE: return S3_JAL_JUMP;

	default:
		return S0_IFETCH;
	}
}
```
- 각 실행 단계 후의 다음 상태 정의
- 대부분의 명령어는 실행 후 쓰기 단계로
- 메모리 접근은 추가 단계 필요
- 기본적으로 IFETCH로 돌아감

3. control signal 설정
```cpp
void CTRL::setControlSignals(State state, const ParsedInst& inst, Controls* c) {
	c->ALUOp = 0;
	c->ALUSrc = 0;
	c->ALUSrcA = 0;
	c->ALUSrcB = 0;
	c->Branch = 0;
	c->IorD = 0;
	c->IRWrite = 0;
	c->JR = 0;
	c->Jump = 0;
	c->MemRead = 0;
	c->MemtoReg = 0;
	c->MemWrite = 0;
	c->PCSource = 0;
	c->PCWrite = 0;
	c->PCWriteCond = 0;
	c->RegDst = 0;
	c->RegWrite = 0;
	c->SavePC = 0;
	c->SignExtend = 0;
```
- ALUOp: ALU 연산 종류
- ALUSrc: ALU 입력 선택
- ALUSrcA/B: ALU 입력 소스 선택
- Branch: 분기 명령어 표시
- IorD: 메모리 주소 선택
- IRWrite: 명령어 레지스터 쓰기
- JR/Jump: 점프 관련 제어
- MemRead/Write: 메모리 접근 제어
- MemtoReg: 레지스터 쓰기 데이터 선택
- PCSource/Write: PC 제어
- RegDst/Write: 레지스터 파일 제어
- SignExtend: 부호 확장 제어

4. 각 상태별 control signal 설정
```cpp
	switch (state) {
	case S0_IFETCH:
		c->MemRead = 1;
		c->IRWrite = 1;
		c->PCWrite = 1;
		c->IorD = 0;
		c->ALUSrcA = 0;
		c->ALUSrcB = 1;
		c->ALUOp = ALU_ADDU;
		c->PCSource = 0;
		break;

	case S1_IDECODE:
		c->ALUSrcA = 0;
		c->ALUSrcB = 3;
		c->ALUOp = ALU_ADDU;
		break;
```
- IFETCH 상태:
  - 메모리 읽기, IR 쓰기, PC 갱신 활성화
  - ALU로 다음 PC 계산
- IDECODE 상태:
  - ALU 입력 설정 (branch 주소 계산용)

5. R-type instruction 실행 제어
```cpp
	case S2_RTYPE_EXEC:
		c->ALUSrcA = 1;
		c->ALUSrcB = 0;
		switch (inst.funct) {
		case FUNCT_ADDU: c->ALUOp = ALU_ADDU; break;
		case FUNCT_SUBU: c->ALUOp = ALU_SUBU; break;
		case FUNCT_AND:  c->ALUOp = ALU_AND;  break;
		case FUNCT_OR:   c->ALUOp = ALU_OR;   break;
		case FUNCT_XOR:  c->ALUOp = ALU_XOR;  break;
		case FUNCT_NOR:  c->ALUOp = ALU_NOR;  break;
		case FUNCT_SLT:  c->ALUOp = ALU_SLT;  break;
		case FUNCT_SLTU: c->ALUOp = ALU_SLTU; break;
		case FUNCT_SLL:  c->ALUOp = ALU_SLL;  break;
		case FUNCT_SRA:  c->ALUOp = ALU_SRA;  break;
		case FUNCT_SRL:  c->ALUOp = ALU_SRL;  break;
		default:
			status = UNSUPPORTED_ALU;
			break;
		}
		break;
```
- ALU 입력을 레지스터 값으로 설정
- funct 필드에 따라 ALU 연산 설정

6. 나머지 상태들 제어
```cpp
	case S3_RTYPE_WB:
		c->RegDst = 1;
		c->RegWrite = 1;
		c->MemtoReg = 0;
		break;

	case S2_ITYPE_EXEC:
		c->ALUSrcA = 1;
		c->ALUSrcB = 2;  // imm
		c->SignExtend = (inst.opcode != OP_ANDI && inst.opcode != OP_ORI && inst.opcode != OP_XORI);
		switch (inst.opcode) {
		case OP_ADDIU: c->ALUOp = ALU_ADDU; break;
		case OP_ANDI:  c->ALUOp = ALU_AND; break;
		case OP_ORI:   c->ALUOp = ALU_OR; break;
		case OP_XORI:  c->ALUOp = ALU_XOR; break;
		case OP_SLTI:  c->ALUOp = ALU_SLT; break;
		case OP_SLTIU: c->ALUOp = ALU_SLTU; break;
		case OP_LUI:   c->ALUOp = ALU_LUI; break;
		}
		break;

	case S3_ITYPE_WB:
		c->RegDst = 0;
		c->RegWrite = 1;
		c->MemtoReg = 0;
		break;

	case S2_LW_ADDR:
	case S2_SW_ADDR:
		c->ALUSrcA = 1;
		c->ALUSrcB = 2;
		c->ALUOp = ALU_ADDU;
		break;

	case S3_LW_MEM:
		c->MemRead = 1;
		c->IorD = 1;
		break;

	case S4_LW_WB:
		c->RegDst = 0;
		c->RegWrite = 1;
		c->MemtoReg = 1;
		break;

	case S3_SW_MEM:
		c->MemWrite = 1;
		c->IorD = 1;
		break;

	case S2_BRANCH_COMP:
		c->ALUSrcA = 1;
		c->ALUSrcB = 0;
		c->ALUOp = (inst.opcode == OP_BEQ) ? ALU_EQ : ALU_NEQ;
		break;

	case S3_BRANCH_DECIDE:
		c->PCWriteCond = 1;
		c->PCSource = 1;
		break;

	case S2_JUMP:
	case S3_JAL_JUMP:
		c->PCWrite = 1;
		c->PCSource = 2;
		break;

	case S2_JAL_SAVE:
		c->RegWrite = 1;
		c->SavePC = 1;
		break;

	case S2_JR:
		c->PCWrite = 1;
		c->PCSource = 3;
		c->JR = 1;
		break;
```
- R-type 쓰기: rd 레지스터에 ALU 결과 저장
- I-type 실행: immediate 값과 레지스터 연산
- Load/Store: 메모리 주소 계산과 접근
- 분기: 조건 비교와 PC 갱신
- 점프: PC 갱신과 리턴 주소 저장

## 2. verilog에서 구현
### • CTRL.v
```verilog
//CTRL.v
⋯
        case(opcode)
            `OP_RTYPE: begin
                RegDst     = 1'b1;
                ALUSrc     = 1'b0;
                RegWrite   = 1'b1;
                SignExtend = 1'b0;
                case(funct)
                    `FUNCT_JR: begin
                        JR       = 1'b1;  // JR: Jump Register
                        RegWrite = 1'b0;  // JR는 레지스터 쓰기 없음
                    end
                    `FUNCT_SLL:   ALUOp = `ALU_SLL;
                    `FUNCT_SRL:   ALUOp = `ALU_SRL;
                    `FUNCT_SRA:   ALUOp = `ALU_SRA;
                    `FUNCT_ADDU:  ALUOp = `ALU_ADDU;
                    `FUNCT_SUBU:  ALUOp = `ALU_SUBU;
                    `FUNCT_AND:   ALUOp = `ALU_AND;
                    `FUNCT_OR:    ALUOp = `ALU_OR;
                    `FUNCT_XOR:   ALUOp = `ALU_XOR;
                    `FUNCT_NOR:   ALUOp = `ALU_NOR;
                    `FUNCT_SLT:   ALUOp = `ALU_SLT;
                    `FUNCT_SLTU:  ALUOp = `ALU_SLTU;
                    default:      ALUOp = 4'bxxxx; // 미지원 funct
                endcase
            end

            `OP_J: begin
                Jump = 1'b1;
            end

            `OP_JAL: begin
                Jump    = 1'b1;
                SavePC  = 1'b1;
                RegWrite = 1'b1;
            end
⋯
```
- CTRL.cpp과 마찬가지로 case문을 통해 각 operation에 맞는 control singal을 할당해주었고, R-Type instruction은 nested case문을 통해 funct값을 읽어 알맞은 control singal을 할당해주었다.

### • CPU.v
```verilog
//CPU.v
⋯
module CPU(
    input        clk,
    input        rst,
    output       halt
    );
    
    // Instruction-related wires
    wire [31:0] inst;
    wire [5:0]  opcode;
    wire [4:0]  rs;
    wire [4:0]  rt;
    wire [4:0]  rd;
    wire [4:0]  shamt;
    wire [5:0]  funct;
    wire [15:0] immi;
    wire [25:0] immj;

    // Control-related wires
    wire        RegDst;
    wire        Jump;
    wire        Branch;
    wire        JR;
    wire        MemRead;
    wire        MemtoReg;
    wire        MemWrite;
    wire        ALUSrc;
    wire        SignExtend;
    wire        RegWrite;
    wire [3:0]  ALUOp;
    wire        SavePC;

    // Sign-extended immediate
    wire [31:0] ext_imm;
    
    // RF-related wires
    wire [4:0]  rd_addr1;
    wire [4:0]  rd_addr2;
    wire [31:0] rd_data1;
    wire [31:0] rd_data2;
    reg  [4:0]  wr_addr;
    reg  [31:0] wr_data;

    // MEM-related wires
    wire [31:0] mem_addr;
    wire [31:0] mem_write_data;
    wire [31:0] mem_read_data;

    // ALU-related wires
    wire [31:0] operand1;
    wire [31:0] operand2;
    wire [31:0] alu_result;

    // Program Counter
    reg [31:0] PC;
    reg [31:0] PC_next;
    
    // 하드웨어에 따라 halt 신호는 inst가 0인 경우로 정의
    assign halt = (inst == 32'b0);
    
    // instruction 필드 분리 (MIPS 명령어 형식)
    assign opcode = inst[31:26];
    assign rs     = inst[25:21];
    assign rt     = inst[20:16];
    assign rd     = inst[15:11];
    assign shamt  = inst[10:6];
    assign funct  = inst[5:0];
    assign immi   = inst[15:0];
    assign immj   = inst[25:0];
    
    // sign-extension (SignExtend 신호에 따라 immediate 부호 확장)
    assign ext_imm = (SignExtend && immi[15]) ? {16'hFFFF, immi} : {16'b0, immi};
    
    // RF: 읽기 포트는 rs, rt를 사용
    assign rd_addr1 = rs;
    assign rd_addr2 = rt;
    
    // ALU 입력 선택
    assign operand1 = rd_data1;
    assign operand2 = (ALUSrc) ? ext_imm : rd_data2;
    
    // 메모리 주소는 ALU 결과를 사용 (lw, sw 등)
    assign mem_addr = alu_result;
    assign mem_write_data = rd_data2; // 저장할 데이터
    
    // CTRL 모듈 인스턴스 (opcode, funct를 기반으로 제어 신호 생성)
    CTRL ctrl (
        .opcode(opcode),
        .funct(funct),
        .RegDst(RegDst),
        .Jump(Jump),
        .Branch(Branch),
        .JR(JR),
        .MemRead(MemRead),
        .MemtoReg(MemtoReg),
        .MemWrite(MemWrite),
        .ALUSrc(ALUSrc),
        .SignExtend(SignExtend),
        .RegWrite(RegWrite),
        .ALUOp(ALUOp),
        .SavePC(SavePC)
    );
    
    // RF 모듈 인스턴스
    RF rf (
        .clk(clk),
        .rst(rst),
        .rd_addr1(rd_addr1),
        .rd_addr2(rd_addr2),
        .rd_data1(rd_data1),
        .rd_data2(rd_data2),
        .RegWrite(RegWrite),
        .wr_addr(wr_addr),
        .wr_data(wr_data)
    );
    
    // MEM 모듈 인스턴스 (instruction 및 data memory)
    MEM mem (
        .clk(clk),
        .rst(rst),
        .inst_addr(PC),
        .inst(inst),
        .mem_addr(mem_addr),
        .MemWrite(MemWrite),
        .mem_write_data(mem_write_data),
        .mem_read_data(mem_read_data)
    );
    
    // ALU 모듈 인스턴스
    ALU alu (
        .operand1(operand1),
        .operand2(operand2),
        .shamt(shamt),
        .funct(ALUOp),
        .alu_result(alu_result)
    );
    
    // PC 업데이트 및 분기/점프 로직
    always @(*) begin
        // 기본적으로 PC + 4
        PC_next = PC + 4;
        // Branch (BEQ, BNE)일 경우: ALU 결과가 0이면 branch target 계산
        if (Branch && (alu_result == 32'b0)) begin
            // immediate를 좌측 2비트 쉬프트 후 더함 (offset)
            PC_next = PC + 4 + { {14{immi[15]}}, immi, 2'b00};
        end
        // Jump 명령 (J, JAL, JR)
        if (Jump) begin
            if (JR)
                PC_next = rd_data1;  // JR: rs 레지스터 값
            else
                PC_next = {PC[31:28], immj, 2'b00}; // 점프 주소 형식
        end
    end
    
    // Write-back: write address 및 data 결정
    always @(*) begin
        if (SavePC) begin
            wr_addr = 5'd31;        // JAL: $ra = 31
            wr_data = PC + 4;
        end else begin
            wr_addr = (RegDst) ? rd : rt;
            wr_data = (MemtoReg) ? mem_read_data : alu_result;
        end
    end

    // PC 레지스터 업데이트 (동기식)
    always @(posedge clk) begin
        if (rst)
            PC <= 32'b0;
        else
            PC <= PC_next;
    end

endmodule
```  
1. **instruction fetch**
   - PC register로 IMEM을 주소 지정해 32‑bit 명령어를 읽는다. 
   - slicing을 통해 opcode, rs, rt, rd, shamt, funct, I‑format 즉시값, J‑format 주소를 분리한다. 
   - halt 신호는 instruction word가 0일 때 1이 되어 시뮬레이션을 종료시킨다.

2. **control signal 생성**
   - opcode / funct를 CTRL 모듈에 전달하여 control signal을 return받는다.

3. **immediate값 처리**
   - SignExtend signal과 immediate값의 부호 비트를 조합하여 삼항 연산자로 부호‑/zero‑확장된 32‑bit ext_imm를 생성한다.

4. **RF**
   - read address는 rs와 rt를 그대로 사용해 asynchronous 읽기를 수행하고, 주소가 0이면 항상 0을 return한다.
   - write address/data는 Write‑Back block에서 계산 후 RegWrite가 활성화될 때만 기록한다.

5. **ALU**
   - 첫 번째 operand는 rs, 두 번째 operand는 ALUSrc 신호로 immediate값 또는 rt 데이터를 선택한다.

6. **MEM**
   - ALU의 결과를 주소로 사용한다.
   - MemRead / MemWrite signal에 따라 memory read/write를 수행한다.
   - sw operation은 rt data를 그대로 mem_write_data에 연결해 store한다.

7. **Write‑Back**
   - target reg 선택: RegDst=1이면 rd, 0이면 rt.
   - data to write 선택: MemtoReg=1이면 메모리를 읽은 값, 0이면 ALU의 결과.
   - SavePC=1인 경우 $ra(31) 에 PC+4를 저장하도록 주소와 데이터를 강제 지정한다.

8. **branch/jump 및 PC_next 계산**
   - 기본값으로 PC+4를 계산한다.
   - Branch가 1이고 alu_result가 0이면, signExtend된 offest을 shift left 2해서 더한다.
   - Jump가 1이면 JR 여부를 검사한다.
     - JR : rs 레지스터 값에 해당하는 주소로 jump
     - J/JAL : 상위 4bit는 현재 PC, 하위 28bit는 immj<<2를 concatenate한 주소로 jump

9. **PC 갱신**
   - always block에서 계산된 PC_next를 positive edge에서 PC에 적용한다.
   - rst가 1이면 PC를0으로 초기화한다.

---

# 3. Result
## 1. cpp 실행 결과
```linux
kontrack@DESKTOP-BJ4BPMI:~/HW3$ make
g++ -Wall -Wextra -O2 -c main.cpp -o main.o
g++ -Wall -Wextra -O2 -c CPU.cpp -o CPU.o
g++ -Wall -Wextra -O2 -c ALU.cpp -o ALU.o
g++ -Wall -Wextra -O2 -c RF.cpp -o RF.o
g++ -Wall -Wextra -O2 -c MEM.cpp -o MEM.o
g++ -Wall -Wextra -O2 -c CTRL.cpp -o CTRL.o
g++ -Wall -Wextra -O2 -o cpu main.o CPU.o ALU.o RF.o MEM.o CTRL.o
kontrack@DESKTOP-BJ4BPMI:~/HW3$ ./cpu testcase1.hex
Loading instruction memory...
Starting CPU simulation...
s
c
Simulation done successfully.
```

우선 MARS를 통해 testcase1.asm을 testcase1.hex의 hex file로 dump하였다.  
이후 make을 통해 컴파일 하여 생성된 cpu에 testcase1.hex를 명령인자로 넣고 실행 한 결과 정상적으로 Starting CPU simulation...의 message가 출력되었다.  
여기에 s를 통해 1cycle을 움직이고 r로 register의 결과를 dump하면서 MARS와 1 step씩 비교하며 정상적으로 구동되는지를 확인하였다.
<img width="1196" alt="image" src="https://github.com/user-attachments/assets/1185573a-bbf2-4c0d-97bc-54b94197cebf" /><sup>1 step 실행 결과</sup>
<img width="1201" alt="image" src="https://github.com/user-attachments/assets/494c7965-bdf2-4703-a903-99e905742701" /><sup>run all 결과</sup>  
모든 결과가 일치하는 것을 확인하였다.  
<img width="514" alt="image" src="https://github.com/user-attachments/assets/347aebd0-2028-47e1-b6c0-a3e10cb9cb48" />  
program이 종료된 후 verilog testbench를 위한 .mem파일이 정상적으로 생성되었다.

## 2. verilog 실행 결과
```verilog
⋯
run all
Program Terminate

Simulation success!!!
$finish called at time : 6225 ns : File "C:/Users/LG/HW3/HW3.srcs/sources_1/imports/verilog/CPU_tb.v" Line 56
```
앞서 testcase1.hex에 대해 cpp이 생성했던 .mem file들 바탕으로 vivado에서 verilog 코드를 수행해본 결과 성공적으로 simulation을 완료하였다.  
<img width="1279" alt="image" src="https://github.com/user-attachments/assets/a74f8f49-0057-4a7e-950b-be29996c1dc9" /><sup>run all 결과</sup>  

---

# 4. Troubleshooting
## 1. JR과 Jump 처리 충돌
**문제**  
Jump 명령어를 처리할 때, Jump signal이 활성화되면 JR과 J/JAL을 구분 없이 처리하여 예상치 못한 주소로 분기되는 현상이 발생했다.
  - Jump와 JR signal가 동시에 활성화될 수 있는 구조에서, 우선순위를 명확히 두지 않고 처리했기 때문이다. if (Jump) 조건문만 존재하고 내부에서 JR을 판단하게 되면, 두 control signal이 모두 1일 경우 제어 흐름이 명확하지 않게 된다.  
  
**해결**
- Jump 조건을 검사할 때, 먼저 JR singal을 분리해서 조건문의 우선순위를 명확히 조정했다. 즉, JR이 true면 Jump signal 여부에 관계없이 register 값으로 PC를 설정하고, 그렇지 않은 경우에만 J/JAL을 수행하도록 순서를 재정렬했다.
이로써 JR과 일반 Jump가 충돌하는 경우 올바른 주소로 분기되도록 처리할 수 있었다.