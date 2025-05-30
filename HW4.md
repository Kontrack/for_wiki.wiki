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

## 2. calculating address for jump
- 1. S0_IFETCH:
  - 동작: IR ← Memory[PC], PC ← PC + 4
  - 전이: 무조건 S1_IDECODE로
- 2. S1_IDECODE:
  - 동작: A ← Reg[rs], B ← Reg[rt]
  - 전이 조건: opcode에 따라 다른 상태로
    - R-type → S2_RTYPE_EXEC
    - I-type → S2_ITYPE_EXEC
    - BEQ/BNE → S2_BRANCH_COMP
    - JAL → S2_JAL_SAVE
    - JR → S2_JR
    - LW → S2_LW_ADDR
    - SW → S2_SW_ADDR
- 3. 각 실행 상태:
  - S2_RTYPE_EXEC: ALUOut ← ALU(A,B)
  - S2_ITYPE_EXEC: ALUOut ← ALU(A,imm)
  - S2_BRANCH_COMP: ALUOut ← ALU(A,B) (EQ/NEQ 비교)
  - S2_JAL_SAVE: Reg[31] ← PC + 4
  - S2_JR: PC ← A
- 4. 메모리 접근 상태:
  - S2_LW_ADDR: ALUOut ← A + SignExt(imm)
  - S3_LW_MEM: MDR ← Memory[ALUOut]
  - S2_SW_ADDR: ALUOut ← A + SignExt(imm)
  - S3_SW_MEM: Memory[ALUOut] ← B
- Write-Back 상태:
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
### • CTRL.cpp
```cpp
//CTRL.cpp
⋯
    switch (opcode) {
    case OP_RTYPE:
        controls->RegDst = 1;   // R-type: 목적 레지스터는 rd
        controls->ALUSrc = 0;
        controls->RegWrite = 1;
        controls->SignExtend = 0;  // R-type은 immediate 사용 안 함
        // R-type 내에서 funct 필드에 따라 ALU 연산 결정
        switch (funct) {
        case FUNCT_JR:
            controls->JR = 1;      // JR: Jump Register 신호 활성화
            controls->RegWrite = 0; // JR은 레지스터에 쓰지 않음
            break;
        case FUNCT_SLL:
            controls->ALUOp = ALU_SLL;
            break;
⋯
    case OP_J:
        controls->Jump = 1;  // 일반 Jump 명령어
        break;

    case OP_JAL:
        controls->Jump = 1;  // Jump and Link: 점프
        controls->SavePC = 1;  // PC+4 저장 (링크)
        controls->RegWrite = 1; // $ra에 저장하기 위해 쓰기 활성화
        break;
⋯
```
- switch-case 문을 통해 opcode를 읽어 각 operation에 맞는 control signal을 할당했다.
- R-type의 instruction은 case문 내부에서 다시 한번 switch-case을 통해 funct를 읽어 알맞은 control signal을 할당했다.  
   
```cpp
//CTRL.cpp
⋯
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

void CTRL::signExtend(uint32_t immi, uint32_t SignExtendFlag, uint32_t* ext_imm) {
    if (SignExtendFlag && (immi & 0x8000))
        *ext_imm = 0xFFFF0000 | immi;
    else
        *ext_imm = immi;
}
```
- instruction의 상위 n-bit만 남기기 위해 inst를 각 space의 end index 만큼 right shift하고 이를 n자리수의 1을 가지는 binary와 bitwise and로 masking하여 필요한 만큼의 자릿수만 만 남겼다.
- 부호 확장시 bitwise or연산을 통해 상위 16bit를 모두 1로 채워 음수를 유지하였고, 단순 비트수 확장인 경우 상위 16bit가 0으로 채워지도록 if문으로 상황을 구분하였다.

### • CPU.cpp
```cpp
//CPU.cpp
⋯
    // 1. Instruction Fetch
    mem.imemAccess(PC, &inst);
    if (status != CONTINUE) return 0;
#if VERBOSE
    cout << "Fetched instruction 0x" << hex << inst << " from address 0x" << PC << dec << endl;
#endif

    // 2. Instruction Decode & Control Signal 생성
    ctrl.splitInst(inst, &parsed_inst);
    ctrl.controlSignal(parsed_inst.opcode, parsed_inst.funct, &controls);
    ctrl.signExtend(parsed_inst.immi, 1, &ext_imm);
    if (status != CONTINUE) return 0;

    // 3. Register File Access
    rf.read(parsed_inst.rs, parsed_inst.rt, &rs_data, &rt_data);

    // 4. ALU Operand 선택: ALUSrc 신호에 따라 immediate와 register 값을 결정
    operand1 = rs_data;
    operand2 = (controls.ALUSrc) ? ext_imm : rt_data;
⋯
```

1. **Instruction Fetch (IF)**  
   - `mem.imemAccess(PC, &inst);`를 호출해서, 당시 PC가 가리키던 주소에서 명령어를 읽어왔다. 내부적으로는 `inst_addr >> 2` 인덱스를 사용해서 IMEM에서 32비트 명령어를 가져왔다.  
   - `if (status != CONTINUE) return 0;`로 메모리 오버플로우나 비정렬 접근 같은 오류가 감지되면 바로 함수를 빠져나가도록 했다.  
   - `VERBOSE` 모드가 활성화된 상태에서는, 읽어온 명령어와 PC 값을 로그에 출력했다.

2. **Instruction Decode (ID) 및 Control Signal 생성**  
   - `ctrl.splitInst(inst, &parsed_inst);`를 통해 32비트 `inst`를 opcode(31–26), rs(25–21), rt(20–16), rd(15–11), shamt(10–6), funct(5–0), immediate(15–0), jump address(25–0)로 분리했다.  
   - `ctrl.controlSignal(parsed_inst.opcode, parsed_inst.funct, &controls);`를 호출하여 opcode와 funct를 바탕으로 모든 제어 신호(RegDst, ALUSrc, MemRead, MemWrite, Branch, Jump, JR, SavePC, ALUOp, SignExtend, RegWrite, MemtoReg)를 설정했다.  
   - `ctrl.signExtend(parsed_inst.immi, 1, &ext_imm);`를 실행해 16비트 즉시값을 부호 확장(또는 zero‑extension)해서 32비트 `ext_imm`로 만들었다.  
   - 잘못된 opcode나 funct로 오류가 발생할 경우를 대비해, 다시 `status`를 확인해서 오류 시 즉시 반환하도록 했다.

3. **Register File Access**  
   - `rf.read(parsed_inst.rs, parsed_inst.rt, &rs_data, &rt_data);`를 호출해서, 두 개의 레지스터 주소(rs, rt)에 해당하는 값을 비동기적으로 읽어왔다.  
   - `$zero` 레지스터는 주소가 0이면 항상 0을 반환하도록 보호 로직을 구현했다.

4. **ALU Operand 선택 및 EX 준비**  
   - `operand1 = rs_data;`로 첫 번째 피연산자를 `rs_data`로 지정했다.  
   - `operand2 = (controls.ALUSrc) ? ext_imm : rt_data;`로 `ALUSrc` 신호에 따라 즉시값(`ext_imm`) 또는 두 번째 레지스터 값(`rt_data`)을 두 번째 피연산자로 선택했다.  

```cpp
//CPU.cpp
⋯
    // 5. ALU 연산 수행
    alu.compute(operand1, operand2, parsed_inst.shamt, controls.ALUOp, &alu_result);
    if (status != CONTINUE) return 0;

    // 6. Data Memory Access (메모리 읽기/쓰기)
    mem.dmemAccess(alu_result, &mem_data, rt_data, controls.MemRead, controls.MemWrite);
    if (status != CONTINUE) return 0;

    // 7. Write Back 단계: 목적 레지스터 주소 및 쓰일 데이터 선택
    wr_addr = (controls.RegDst) ? parsed_inst.rd : parsed_inst.rt;
    wr_data = (controls.MemtoReg) ? mem_data : alu_result;

    // JAL의 경우, 목적 레지스터 ($ra, 즉 31번)에 PC+4를 기록함
    if (parsed_inst.opcode == OP_JAL)
        wr_addr = 31;

    rf.write(wr_addr, wr_data, controls.RegWrite);

    // 8. PC 업데이트
    PC_next = PC + 4;
⋯
```

6. **Data Memory Access (MEM 단계)**  
   - `mem.dmemAccess(alu_result, &mem_data, rt_data, controls.MemRead, controls.MemWrite);`를 통해  
     - **메모리 읽기**(`MemRead == 1`): `alu_result`를 주소로 사용해 데이터를 읽어 `mem_data`에 저장했다.  
     - **메모리 쓰기**(`MemWrite == 1`): `rt_data`를 쓰기 데이터로 사용해 `alu_result` 주소에 기록했다.  
   - 메모리 오버플로우나 비정렬 접근 등 오류(`status != CONTINUE`) 시 즉시 반환했다.

7. **Write Back 단계 (WB)**  
   - 목적 레지스터 번호(`wr_addr`)를 `RegDst` 신호에 따라 R‑type(`rd`) 또는 I‑type(`rt`) 중 하나로 선택했다.  
   - 실제 쓸 데이터(`wr_data`)를 `MemtoReg` 신호에 따라 메모리에서 읽은 값(`mem_data`) 또는 ALU 연산 결과(`alu_result`) 중 하나로 결정했다.  
   - **JAL** 명령어(`opcode == OP_JAL`)일 때는 `$ra`(31번 레지스터)에 `PC+4`를 저장해야 하므로, `wr_addr`를 31로 덮어썼다.  
   - 마지막으로 `rf.write(wr_addr, wr_data, controls.RegWrite);`를 호출해, `RegWrite`가 활성화된 경우에만 레지스터 파일에 결과를 기록했다.

8. **PC 업데이트**  
   - 기본적으로 `PC_next = PC + 4;`로 다음 순차 명령어 주소를 계산했다.  
   - 이후 **Branch** 또는 **Jump** 신호에 따라 적절히 수정된 `PC_next`를 결정하고,  
   - 클럭 상승엣지에서 `PC <= PC_next;`로 PC를 갱신했다.

```cpp
//CPU.cpp
⋯
    if (controls.Jump) {
        // JR의 경우: R-type에서 funct가 JR이면, PC를 rs의 값으로 설정
        if ((parsed_inst.opcode == OP_RTYPE) && (parsed_inst.funct == FUNCT_JR))
            PC_next = rs_data;
        else
            PC_next = (PC_next & 0xF0000000) | (parsed_inst.immj << 2);
    }
    else if (controls.Branch) {
        // BEQ의 경우: ALU에서 빼기 연산 결과(alu_result)가 0이면 branch taken
        if (alu_result == 0)
            PC_next += (ext_imm << 2);
    }

    PC = PC_next;  // PC 업데이트

    return 1;  // 한 클럭 tick 완료
⋯
```

### Jump 처리
- `controls.Jump`가 활성화된 경우 무조건 JUMP를 수행하도록 했다.  
- **JR (Jump Register)**  
  - R-type 중 `funct == FUNCT_JR`일 때, 레지스터 `rs_data`를 그대로 `PC_next`로 설정했다.  
- **J, JAL**  
  - 나머지 JUMP 명령어에서는 상위 4비트 `PC[31:28]`을 보존하고, 26비트 즉시주소 `immj`를 2비트 왼쪽으로 쉬프트한 뒤(`immj << 2`) 하위 28비트로 결합하여 `{PC[31:28], immj, 2'b00}` 형식으로 계산된 주소로 JUMP했다.

### Branch 처리
- `controls.Jump`가 비활성화(`0`)이고 `controls.Branch`가 활성화(`1`)된 경우에만 branch를 수행했다.  
- **BEQ**  
  - ALU 연산 결과(`alu_result`)가 `0`일 때 분기 조건이 만족되어, 부호 확장된 오프셋 `ext_imm`을 2비트 왼쪽으로 쉬프트한 값(`ext_imm << 2`)을 `PC_next`에 더했다.

### PC 최종 갱신
- 위 과정을 통해 계산된 `PC_next` 값을 `PC` 레지스터에 기록했다.  
- `return 1;`을 통해 한 clock cycle이 정상적으로 완료되었음을 caller에게 알렸다.  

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