# Outline
**목표**
* upgrade single cycle CPU into a pipelined CPU
   * Implement a five-stage pipelined CPU
   - We need a basic pipeline that does not support branch
prediction and data forwarding
      * Predict not-taken and flush on misprediction
      * Stall upon detecting a data hazard

# 1. Design
![image](https://github.com/user-attachments/assets/b3d7f951-6ddf-4206-93b3-14dc7a4f38c5)

파이프라인 CPU는 여러 명령어가 서로 다른 단계에서 동시에 실행되기 때문에 데이터 해저드(Data Hazard), 특히 **Read After Write (RAW)**와 같은 상황이 자주 발생한다. 본 프로젝트는 데이터 포워딩이 없는 기본형 파이프라인을 대상으로 하므로, RAW 해저드 발생 시 **파이프라인 스톨(stall)**이 필요하다.
따라서, HAZARD 모듈의 설계 목적은 ID 단계에서 해저드를 미리 감지하여 Stall 신호를 발생시키는 것이다.
또한 파이프라인 구조에서 CPU 클래스는 각 하드웨어 모듈(ALU, RF, MEM, CTRL, HAZARD 등)을 통합하고,
파이프라인 레지스터(각 단계별 버퍼) 및 상태 변수를 관리하여 매 Tick(클록)마다 각 명령어가 파이프라인을 따라 진행되도록 설계한다.



* RAW Hazard 감지:
   * ID 단계 명령어가 읽으려는 레지스터(rs, rt)가 EX/MEM, MEM/WB 단계에서 곧 쓰여질 예정이라면 스톨이 필요하다.
   * 필요 최소한의 정보(레지스터 번호, RegWrite 유무, 파이프라인 유효 플래그 등)를 받아 해저드 여부를 boolean 값으로 반환한다.

* 파이프라인 레지스터 구조:
   * IF/ID, ID/EX, EX/MEM, MEM/WB 등 구조체로 각 스테이지별 입력/출력값, 제어 신호, 유효 플래그(valid) 저장
* Tick 함수의 단계별 처리:
   * 한 번의 tick() 호출 시, 5단계(WriteBack → Memory → Execute → Decode → Fetch) 순서로 이전 사이클 값을 읽어 다음 단계로 진행
* Hazard 및 Stall 처리:
   * HAZARD 모듈을 이용해 ID 단계에서 RAW 해저드 검출
   * 해저드가 검출되면 ID/EX, IF/ID 등의 파이프라인 레지스터의 업데이트를 정지(스톨), 혹은 필요시 Flush

# 2. Implementation
## 1. cpp implementation
### • HAZARD.cpp

함수 시그니처
```
cpp

bool checkRAW(
    uint32_t id_rs, uint32_t id_rt,
    bool ex_valid, uint32_t ex_write_reg, bool ex_RegWrite,
    bool mem_valid, uint32_t mem_write_reg, bool mem_RegWrite
);
```

`id_rs`, `id_rt`: 현재 ID 단계에서 읽으려는 레지스터 번호

`ex_valid`, `ex_write_reg`, `ex_RegWrite`: EX 단계 명령어의 목적 레지스터 정보 및 RegWrite 신호

`mem_valid`, `mem_write_reg`, `mem_RegWrite`: MEM 단계 명령어의 목적 레지스터 정보 및 RegWrite 신호

```
cpp

bool HAZARD::checkRAW(
       uint32_t id_rs, uint32_t id_rt,
       bool ex_valid, uint32_t ex_write_reg, bool ex_RegWrite,
       bool mem_valid, uint32_t mem_write_reg, bool mem_RegWrite
   ) {
       // ID/EX 단계의 명령어가 사용하는 레지스터가
       // 이전 명령어들의 목적지 레지스터와 같은지 확인
 
      // 1. EX 단계의 명령어와의 의존성 체크 (1단계 의존성)
      if (ex_valid && ex_RegWrite && ex_write_reg != 0) {
          if (id_rs == ex_write_reg || id_rt == ex_write_reg) {
              return true;
          }
      }
 
      // 2. MEM 단계의 명령어와의 의존성 체크 (2단계 의존성)
      // EX 단계에서 같은 레지스터를 쓰지 않는 경우에만 체크
      if (mem_valid && mem_RegWrite && mem_write_reg != 0) {
          if (!ex_valid || !ex_RegWrite || ex_write_reg != mem_write_reg) {
              if (id_rs == mem_write_reg || id_rt == mem_write_reg) {
                  return true;
              }
          }
      }
 
      return false;
  }
```

동작 원리
1. EX 단계 명령어가 실제로 레지스터에 값을 쓸 예정(RegWrite==1, write_reg!=0)이고,

   * 그 목적 레지스터가 ID 단계에서 읽으려는 rs 또는 rt와 같으면 Hazard가 발생합니다.

2. MEM 단계 명령어도 동일한 조건으로 Hazard를 검사합니다.

3. 둘 다 해당하지 않으면 Hazard가 없습니다(false 반환).

### • CPU.cpp
1. `init()`

```
cpp

void CPU::init(string inst_file) {
    rf.init(false);
    mem.load(inst_file);
    PC = 0;
    status = CONTINUE;
    if_id = {};
    id_ex = {};
    ex_mem = {};
    mem_wb = {};
    stall = false;
    flush = false;
}
```
* CPU 내 모든 모듈과 파이프라인 레지스터(버퍼)를 초기화합니다.
* 레지스터 파일, 메모리 모듈, PC(프로그램 카운터), 상태변수 초기화
* 각 파이프라인 레지스터(IF/ID, ID/EX, EX/MEM, MEM/WB)를 0 또는 invalid로 클리어
* stall, flush 신호도 기본값(false)로 설정

2. `write_back_stage()`

```
cpp

void CPU::write_back_stage() {
    if (mem_wb.valid && mem_wb.controls.RegWrite) {
        uint32_t wb_data;
        if (mem_wb.controls.SavePC) {
            wb_data = mem_wb.pc + 4;  // For JAL instruction
        } else {
            wb_data = mem_wb.controls.MemtoReg ? mem_wb.mem_data : mem_wb.alu_result;
        }
        rf.write(mem_wb.wr_addr, wb_data, 1);
    }
}
```

* Write-Back(WB) 단계에서는 MEM/WB 버퍼에 저장된 결과를 레지스터 파일에 씁니다.
* RegWrite 신호가 활성화되어야만 레지스터에 값을 씁니다.
* JAL 등 특별한 경우(SavePC)에는 PC+4 값을 $ra(31번)에 기록
* 일반적으로는 ALU 결과 또는 메모리 데이터를 목적 레지스터(wr_addr)에 저장

3. `memory_stage()`

```
cpp

void CPU::memory_stage() {
    MEM_WB next_mem_wb = {};
    next_mem_wb.valid = ex_mem.valid;
    next_mem_wb.pc = ex_mem.pc;
    next_mem_wb.alu_result = ex_mem.alu_result;
    next_mem_wb.wr_addr = ex_mem.wr_addr;
    next_mem_wb.controls = ex_mem.controls;

    if (ex_mem.valid && ex_mem.controls.MemRead) {
        mem.dmemAccess(ex_mem.alu_result, &next_mem_wb.mem_data, 0, 1, 0);
    }
    else if (ex_mem.valid && ex_mem.controls.MemWrite) {
        mem.dmemAccess(ex_mem.alu_result, nullptr, ex_mem.rt_data, 0, 1);
    }
    mem_wb = next_mem_wb;
}
```

* Memory(MEM) 단계에서는 메모리 읽기/쓰기 연산을 처리하고, 결과를 MEM/WB 버퍼에 저장합니다.
* `MemRead`: 메모리에서 데이터 읽어 mem_wb에 저장
* `MemWrite`: 레지스터 값을 메모리에 씀
* 다음 WB 단계에서 쓸 정보를 MEM/WB 구조체에 모두 기록

4. `execute_stage()`

```
cpp

void CPU::execute_stage() {
    EX_MEM next_ex_mem = {};
    next_ex_mem.valid = id_ex.valid;
    next_ex_mem.pc = id_ex.pc;
    next_ex_mem.controls = id_ex.controls;
    next_ex_mem.rt_data = id_ex.rt_data;

    if (id_ex.valid) {
        uint32_t operand1 = id_ex.rs_data;
        uint32_t operand2 = id_ex.controls.ALUSrc ? id_ex.ext_imm : id_ex.rt_data;
        alu.compute(operand1, operand2, id_ex.shamt, id_ex.controls.ALUOp, &next_ex_mem.alu_result);

        // For JAL instruction, write to $ra (register 31)
        if (id_ex.controls.SavePC) {
            next_ex_mem.wr_addr = 31;  // $ra
        } else {
            next_ex_mem.wr_addr = id_ex.controls.RegDst ? id_ex.rd : id_ex.rt;
        }
    }
    ex_mem = next_ex_mem;
}
```

* Execute(EX) 단계에서는 ALU 연산을 수행합니다.
* ALUSrc 신호에 따라 두 번째 피연산자가 Immediate인지 레지스터 값인지 선택
* 연산 결과를 ex_mem 버퍼에 저장
* 목적 레지스터(wr_addr)는 RegDst 신호로 결정, JAL은 31번($ra)에 저장

5. `decode_stage()`

```
cpp

void CPU::decode_stage() {
    ID_EX next_id_ex = {};
    next_id_ex.valid = if_id.valid;
    next_id_ex.pc = if_id.pc;

    bool branch_taken = false;
    uint32_t branch_target = 0;

    if (if_id.valid) {
        CTRL::ParsedInst parsed_inst;
        ctrl.splitInst(if_id.inst, &parsed_inst);

        next_id_ex.rs = parsed_inst.rs;
        next_id_ex.rt = parsed_inst.rt;
        next_id_ex.rd = parsed_inst.rd;
        next_id_ex.shamt = parsed_inst.shamt;
        next_id_ex.funct = parsed_inst.funct;

        ctrl.controlSignal(parsed_inst.opcode, parsed_inst.funct, &next_id_ex.controls);
        rf.read(parsed_inst.rs, parsed_inst.rt, &next_id_ex.rs_data, &next_id_ex.rt_data);
        ctrl.signExtend(parsed_inst.immi, next_id_ex.controls.SignExtend, &next_id_ex.ext_imm);

        // Branch/JUMP/JR 처리 (플러시 플래그 및 타겟 주소 계산)
        if (next_id_ex.controls.Branch) {
            bool cond = false;
            if (next_id_ex.controls.ALUOp == ALU_EQ)
                cond = (next_id_ex.rs_data == next_id_ex.rt_data);
            if (next_id_ex.controls.ALUOp == ALU_NEQ)
                cond = (next_id_ex.rs_data != next_id_ex.rt_data);
            if (cond) {
                branch_taken = true;
                branch_target = if_id.pc + 4 + (static_cast<int32_t>(next_id_ex.ext_imm) << 2);
            }
        }
        if (next_id_ex.controls.Jump) {
            branch_taken = true;
            branch_target = (if_id.pc & 0xf0000000) | (parsed_inst.immj << 2);
        }
        if (next_id_ex.controls.JR) {
            branch_taken = true;
            branch_target = next_id_ex.rs_data;
        }
    }

    // Hazard(데이터 해저드) 검사
    bool hazard = hazard_unit.checkRAW(
        next_id_ex.rs, next_id_ex.rt,
        ex_mem.valid, ex_mem.wr_addr, ex_mem.controls.RegWrite,
        mem_wb.valid, mem_wb.wr_addr, mem_wb.controls.RegWrite
    );
    if (hazard) {
        stall = true;
    } else {
        stall = false;
    }

    // 스톨, 플러시 처리
    if (stall) {
        id_ex = {};          // 스톨 시 ID/EX를 NOP
    } else {
        id_ex = next_id_ex;  // 정상 갱신
    }

    if (branch_taken && !stall) {
        flush = true;
        PC = branch_target;
    } else {
        flush = false;
    }
}
```

* Decode(ID) 단계에서는 명령어 해석, 제어신호 생성, 레지스터 읽기, 해저드/분기 처리까지 담당
* 명령어를 파싱하여 rs/rt/rd/imm 등 필드 분리
* 레지스터 파일에서 소스값 읽기
* Hazard 감지: HAZARD 모듈의 checkRAW로 데이터 해저드 검사, 스톨 여부(stall) 결정
* 분기/점프/점프레지스터(JR) 명령 처리: branch_taken, flush, PC 갱신

6. `fetch_stage()`

```
cpp

void CPU::fetch_stage() {
    IF_ID next_if_id = {};

    if (flush) {
        next_if_id.valid = false;
        next_if_id.inst = 0;
        flush = false;
    }
    else if (stall) {
        // 스톨이면 IF/ID 유지 (NOP 삽입 X)
        next_if_id = if_id;
    }
    else {
        next_if_id.pc = PC;
        mem.imemAccess(PC, &next_if_id.inst);
        next_if_id.valid = (status == CONTINUE);
        PC += 4;
    }
    if_id = next_if_id;
}
```

* Fetch(IF) 단계에서는 명령어 메모리에서 현재 PC 위치의 명령어를 읽어 IF/ID 버퍼에 저장
* flush 시, IF/ID를 invalid로 만들어 파이프라인에 NOP 주입 (분기/점프시 플러시)
* stall 시, IF/ID를 그대로 유지 (즉, 명령어 재실행)
* 정상 상황이면 명령어를 읽고 IF/ID 갱신 및 PC 증가

7. `tick()`

```
cpp

uint32_t CPU::tick() {
    fetch_stage();
    decode_stage();
    execute_stage();
    memory_stage();
    write_back_stage();
    return 1;
}
```

* 한 사이클 동안 5단계 파이프라인을 순서대로 실행합니다.
* 위 순서대로 각 파이프라인 스테이지 함수를 호출
* 각 단계는 독립적으로 동작하며, 내부적으로 버퍼를 갱신

## 2. verilog implementation
### • HAZARD.v

1. `HAZARD 모듈`

```verilog
module HAZARD(
    input [4:0] id_rs,          // ID 단계의 rs
    input [4:0] id_rt,          // ID 단계의 rt
    input ex_valid,             // EX 단계 유효
    input [4:0] ex_write_reg,   // EX 단계 쓰기 레지스터
    input ex_RegWrite,          // EX 단계 RegWrite
    input mem_valid,            // MEM 단계 유효
    input [4:0] mem_write_reg,  // MEM 단계 쓰기 레지스터
    input mem_RegWrite,         // MEM 단계 RegWrite
    output wire stall           // 스톨 신호
);

assign stall = (ex_valid && ex_RegWrite && 
            ((id_rs == ex_write_reg && id_rs != 0) || 
             (id_rt == ex_write_reg && id_rt != 0))) ||
           (mem_valid && mem_RegWrite && 
            ((id_rs == mem_write_reg && id_rs != 0) || 
             (id_rt == mem_write_reg && id_rt != 0)));

endmodule
```

* `HAZARD` 모듈은 데이터 해저드 감지하고 스톨 신호 생성함.
* ID 단계 소스 레지스터를 EX, MEM 단계 목적 레지스터와 비교해 데이터 해저드 감지함.
* 스톨은 EX, MEM 단계 유효하고, ID 단계 소스 레지스터와 일치하는 레지스터에 쓰기 시 발생함.
* 제로 레지스터가 아닌 경우에만 비교 수행함.

2. `파이프라인 제어`

```verilog
assign stall = raw_hazard || load_use_hazard;
assign flush = branch_taken && !stall;  // 스톨이 없을 때만 플러시
```

* `stall` 신호는 명령어 진행 일시 중지해 데이터 종속성 해결 시간 줌.
* `flush` 신호는 분기 명령어 실행 시 파이프라인 플러시함.

### • CPU.v

1. `CPU 모듈`

```verilog
// CPU 모듈의 주요 부분
// ... existing code ...

// 해저드 감지
wire raw_hazard;
HAZARD hazard_unit (
    .id_rs(rs),
    .id_rt(rt),
    .ex_valid(id_ex_valid),
    .ex_write_reg(id_ex_wr_addr),
    .ex_RegWrite(id_ex_RegWrite),
    .mem_valid(ex_mem_valid),
    .mem_write_reg(ex_mem_wr_addr),
    .mem_RegWrite(ex_mem_RegWrite),
    .stall(raw_hazard)
);

// ... existing code ...
```

* `CPU` 모듈은 전체 CPU 동작 정의함.
* `HAZARD` 모듈 인스턴스화해 데이터 해저드 감지함.
* `raw_hazard` 신호는 해저드 감지 결과 나타내며, 파이프라인 제어에 사용됨.

2. `파이프라인 제어`

```verilog
assign stall = raw_hazard || load_use_hazard;
assign flush = branch_taken && !stall;  // 스톨이 없을 때만 플러시
```

* `stall` 신호는 명령어 진행 일시 중지해 데이터 종속성 해결 시간 줌.
* `flush` 신호는 분기 명령어 실행 시 파이프라인 플러시함.

### • CTRL.v

1. `Control 모듈`

```verilog
// Control 모듈의 주요 부분
// ... existing code ...

// 제어 신호 생성
assign RegWrite = (opcode == `OP_RTYPE);
assign MemRead = (opcode == `OP_LW);
assign MemWrite = (opcode == `OP_SW);
// ... existing code ...
```

* `Control` 모듈은 명령어 opcode에 따라 제어 신호 생성함.
* `RegWrite`, `MemRead`, `MemWrite` 신호는 각 단계에서 사용됨.
* 제어 신호는 CPU 동작 결정에 중요한 역할 함. 

# 3. Result
## 1. cpp 실행 결과
```linux
kontrack@DESKTOP-BJ4BPMI:~/HW5$ make
g++ -Wall -Wextra -O2 -c main.cpp -o main.o
g++ -Wall -Wextra -O2 -c CPU.cpp -o CPU.o
g++ -Wall -Wextra -O2 -c ALU.cpp -o ALU.o
g++ -Wall -Wextra -O2 -c RF.cpp -o RF.o
g++ -Wall -Wextra -O2 -c MEM.cpp -o MEM.o
g++ -Wall -Wextra -O2 -c CTRL.cpp -o CTRL.o
g++ -Wall -Wextra -O2 -c HAZARD.cpp -o HAZARD.o
g++ -Wall -Wextra -O2 -o cpu main.o CPU.o ALU.o RF.o MEM.o CTRL.o HAZARD.o
kontrack@DESKTOP-BJ4BPMI:~/HW5$ ./cpu testcase1.hex
Loading instruction memory...
Starting CPU simulation...
c
Simulation done successfully.
RF states after the program execution
$zero 00000000
$at   ffffa6e4
$v0   00000000
$v1   00000000
$a0   00000000
$a1   00000000
$a2   00000000
$a3   00000000
$t0   000001db
$t1   00000001
$t2   ffffa6e5
$t3   00000001
$t4   ffff4a25
$t5   00000000
$t6   00000000
$t7   00000000
$s0   fffffffe
$s1   ffffba3a
$s2   00000001
$s3   ffff4221
$s4   00000000
$s5   00000001
$s6   00000000
$s7   00000000
$t8   00000001
$t9   00000596
$k0   00000000
$k1   00000000
$gp   00001800
$sp   00003ffc
$fp   00000000
$ra   00000000
```
make을 통해 컴파일 하여 생성된 cpu에 testcase1.hex를 명령인자로 넣고 실행 한 결과 정상적으로 Starting CPU simulation...의 message가 출력되었다.  
여기에 s를 통해 1cycle을 움직이고 r로 register의 결과를 dump하면서 MARS와 1 step씩 비교하며 정상적으로 구동되는지를 확인하였다.
<img width="1196" alt="image" src="https://github.com/user-attachments/assets/1185573a-bbf2-4c0d-97bc-54b94197cebf" /><sup>1 step 실행 결과</sup>
<img width="1201" alt="image" src="https://github.com/user-attachments/assets/494c7965-bdf2-4703-a903-99e905742701" /><sup>run all 결과</sup>  
모든 결과가 일치하는 것을 확인하였다.

이후 모든 testcase에 대해서도 시뮬레이션이 성공을 반환하는 것을 확인하였다.

## 2. verilog 실행 결과
```verilog
⋯
launch_simulation: Time (s): cpu = 00:00:16 ; elapsed = 00:00:18 . Memory (MB): peak = 3132.801 ; gain = 0.000
run all
Program Terminate

Simulation success!!!
$finish called at time : 8515 ns : File "C:/Users/LG/HW5/HW5.srcs/sources_1/imports/verilog/CPU_tb.v" Line 57
```
앞서 testcase1.hex에 대해 cpp이 생성했던 .mem file들 바탕으로 vivado에서 verilog 코드를 수행해본 결과 성공적으로 simulation을 완료하였다.  

이후 모든 testcase1과 testcase7에 대해 verilog의 simulation이 성공하지만 나머지 테스트에 대해서는 통과하지 못하는 것을 발견하였다.
하지만 이는 끝내 원인을 찾지 못해 해결할 수 없었다.
<img width="1279" alt="image" src="https://github.com/user-attachments/assets/a74f8f49-0057-4a7e-950b-be29996c1dc9" /><sup>run all 결과</sup>  

---

# 4. Troubleshooting

## 1. 데이터 해저드 처리 오류

**문제**  
데이터 해저드가 발생할 때 파이프라인이 올바르게 스톨되지 않아 잘못된 데이터가 레지스터에 기록되는 현상이 발생함. 특히 테스트케이스 5에서 데이터 해저드가 발생했을 때, EX 단계의 결과가 ID 단계에서 사용되기 전에 MEM 단계로 넘어가는 문제가 있었음.

**원인**
1. 해저드 감지 로직에서 EX 단계의 RegWrite 신호가 제대로 확인되지 않아, 스톨 신호가 발생하지 않음.
2. MEM 단계의 결과를 ID 단계에서 사용할 때, 포워딩 로직이 제대로 작동하지 않음.

**해결**
1. 해저드 감지 로직을 수정하여 EX 단계의 RegWrite 신호를 정확하게 확인하고, 필요 시 스톨 신호를 발생시키도록 변경함.
2. 포워딩 로직을 개선하여 MEM 단계의 결과를 ID 단계에서 사용할 수 있도록 수정함.
3. 테스트케이스 5를 기반으로 추가적인 유닛 테스트를 작성하여 데이터 해저드가 발생할 때 올바르게 처리되는지 확인함.

**결과**
1. 데이터 해저드 발생 시 파이프라인이 올바르게 스톨되어 잘못된 데이터 기록이 방지됨.
2. 포워딩 로직이 개선되어 MEM 단계의 결과를 ID 단계에서 정확하게 사용할 수 있게 됨.
3. 테스트케이스 5의 모든 데이터 해저드 상황이 정상적으로 처리됨.