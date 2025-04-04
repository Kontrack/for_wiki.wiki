# Outline
**목표** 
- Implement the register file → asynchronous read and synchronous write
- Combine the RF implementation with the ALU implementation in HW1

<img width="603" alt="image" src="https://github.com/user-attachments/assets/e36a3bfc-ac1d-423c-8359-327da32b198d" />


# 1. Design

---

## 1. Asynchronous Read
- 읽기 작업은 비동기적으로 이루어지도록 설계하였음 → rd_addr1과 rd_addr2의 값이 바뀌는 즉시 rd_data1과 rd_data2가 변경됨
- 레지스터 파일에서 읽기는 clk 신호에 영향을 받지 않음 → 주소가 변경되는 대로, 레지스터에 저장된 데이터는 실시간으로 출력되도록 설계하였음

## 2. Synchronous Write
- 쓰기 작업은 동기식으로 이루어자도록 설계하였음 → positive edged에서만 write_data가 레지스터 파일에 쓰여짐
- 쓰기는 clk 신호에 의해 동기화되며, RegWrite 신호가 활성화되었을 때에만 수행됨

---

# 1. Implement

---

*본 프로젝트에서 ALU 관련 모듈은 HW1에서 구현한 모듈을 그대로 사용하였기 때문에 추가적으로 설명하지 않겠습니다.
## 1. cpp에서 구현
### • RF.cpp
```cpp
//RF.cpp
⋯
void RF::read(uint32_t rd_addr1, uint32_t rd_addr2, uint32_t* rd_data1, uint32_t* rd_data2) {
	if (rd_addr1 != 0) {
		*rd_data1 = register_files[rd_addr1];
	}
	else {
		*rd_data1 = 0;
	}

	if (rd_addr2 != 0) {
		*rd_data2 = register_files[rd_addr2];
	}
	else {
		*rd_data2 = 0;
	}
}

void RF::write(uint32_t wr_addr, uint32_t wr_data, uint32_t RegWrite) {
	if (RegWrite == 1 && wr_addr != 0) {
		register_files[wr_addr] = wr_data;
	}
}
```
- RF::read
  - rd_addr1과 rd_addr2: 읽고자 하는 레지스터의 주소
  - rd_addr1이 0이면 $zero 레지스터는 항상 0이므로 *rd_data1 = 0으로 설정
  - rd_addr1이 0이 아니면 register_files[rd_addr1]의 값을 *rd_data1에 저장, rd_addr2에 대해서도 동일
- RF::write
  - RegWrite가 1일 경우에만 데이터를 레지스터 파일에 write
  - wr_addr가 $zero인 경우에는 $zero 레지스터는 변경할 수 없으므로 아무 작업도 하지 않도록 설계함
  - wr_addr가 $zero가 아니면, register_files[wr_addr]에 wr_data 값을 저장

### • TOP.cpp
```cpp
//TOP.cpp
⋯
void TOP::tick(uint32_t rd_addr1, uint32_t rd_addr2,
    uint32_t wr_addr, uint32_t shamt, uint32_t aluop,
    uint32_t RegWrite, uint32_t* rd_data1, uint32_t* rd_data2,
    uint32_t* wr_data) {

    rf.read(rd_addr1, rd_addr2, rd_data1, rd_data2);

    alu.compute(*rd_data1, *rd_data2, shamt, aluop, wr_data);

    if (RegWrite == 1) {
        rf.write(wr_addr, *wr_data, RegWrite);
    }
}
```
- 레지스터 읽기
  - rd_addr1과 rd_addr2에 지정된 레지스터에서 데이터를 읽어 rd_data1과 rd_data2에 저장
- ALU 연산
  - ALU 클래스의 compute 메서드를 사용하여 두 레지스터의 데이터를 처리하고 연산 결과를 wr_data에 저장
  - ALU class의 compute 함수에 rd_data1, rd_data2, shamt, aluop 값을 전달하고, 결과는 wr_data에 담김
- 레지스터에 쓰기
  - RegWrite가 1로 활성화되면, 계산된 결과(*wr_data)를 wr_addr에 해당하는 레지스터에 write

## 2. verilog에서 구현
### • RF.v
```verilog
//RF.v
⋯
    always @(*) begin
        if (rd_addr1 != 0)  // $zero is always 0
            rd_data1 = register_file[rd_addr1];
        else
            rd_data1 = 0;
        
        if (rd_addr2 != 0)  // $zero is always 0
            rd_data2 = register_file[rd_addr2];
        else
            rd_data2 = 0;
    end
    
	always @(posedge clk) begin
		if (rst) begin
			$readmemh("initial_reg.mem", register_file);
        end else if (RegWrite && wr_addr != 0) begin  // If RegWrite is enabled, write to register
            register_file[wr_addr] = wr_data;
        end
		// FILL what happens synchronously
	end
```
- asynchronous read(always @(*) begin)
  - rd_addr1과 rd_addr2에 해당하는 주소를 통해 레지스터 파일에서 데이터를 read
  - **$zero**는 항상 0이므로, rd_addr1 또는 rd_addr2가 0일 경우 해당 값은 0으로 설정됨
- synchronous write(always @(posedge clk) begin)
  - **clk**의 positive edge에서 동작
  - **rst**이 활성화되면 레지스터 파일을 초기화하고, **RegWrite**가 1일 경우에만 데이터를 지정된 레지스터 주소에 write
  - else if 조건문의 **wr_addr != 0**은 $zero에 값을 쓰지 않기 위해 추가하였음

### • TOP.v
```verilog
//TOP.v
⋯
    wire [31:0] rf_rd_data1;
    wire [31:0] rf_rd_data2;

    RF rf_inst (
        .clk(clk),
        .rst(rst),
        .rd_addr1(rd_addr1),
        .rd_addr2(rd_addr2),
        .rd_data1(rf_rd_data1),
        .rd_data2(rf_rd_data2),
        .RegWrite(RegWrite),
        .wr_addr(wr_addr),
        .wr_data(wr_data)
    );

    // Instantiate ALU (Arithmetic Logic Unit)
    wire [31:0] alu_result;

    ALU alu_inst (
        .operand1(rf_rd_data1),
        .operand2(rf_rd_data2),
        .shamt(shamt),
        .funct(funct),
        .alu_result(alu_result)
    );

    // ALU result connects directly to the write data output
    assign wr_data = alu_result; // ALU result is written to the register file

    // Connect the read data outputs directly from RF
    assign rd_data1 = rf_rd_data1;
    assign rd_data2 = rf_rd_data2;
```
- RF 인스턴스화(RF rf_inst)
  - TOP 모듈에서 RF 모듈을 인스턴스화
  - rd_addr1과 rd_addr2로 레지스터에서 데이터를 읽고, wr_addr와 wr_data로 ALU 결과를 레지스터 파일에 씀
- ALU 인스턴스화(ALU alu_inst)
  - TOP 모듈에서 ALU 모듈을 인스턴스화
  - operand1과 operand2으로 rf_rd_data1, rf_rd_data2를 넣어줌
- Write
  - 연산 결과인 alu_result를 wr_data에 assign하여 레지스터 파일에 쓸 값으로 넘김
  - rd_data1, rd_data2 레지스터 파일에서 읽어온 값을 그대로 넘김

---

# 3. Result
## 1. cpp 실행 결과
```linux
kontrack@DESKTOP-BJ4BPMI:~/HW2$ make
g++ -Wall -Wextra -O2 -c main.cpp -o main.o
g++ -Wall -Wextra -O2 -c ALU.cpp -o ALU.o
g++ -Wall -Wextra -O2 -c RF.cpp -o RF.o
g++ -Wall -Wextra -O2 -c TOP.cpp -o TOP.o
g++ -Wall -Wextra -O2 -o top main.o ALU.o RF.o TOP.o
kontrack@DESKTOP-BJ4BPMI:~/HW2$ ./top
```
<img width="658" alt="image" src="https://github.com/user-attachments/assets/50b165d4-8363-4124-9d2d-a56002b4359b" />


make을 통해 컴파일 하여 생성된 top를 실행 한 결과 정상적으로 .mem 파일이 생성되었다. 이를 추후 verilog 테스트를 위해 vivado 프로젝트의 memory file에 넣어주었다.

## 2. verilog 실행 결과
```verilog
⋯
PASSED
PASSED
PASSED
PASSED = 10000, FAILED = 0
$finish called at time : 100035 ns : File "C:/Users/LG/HW2/HW2.srcs/sources_1/imports/verilog/TOP_tb.v" Line 124
```
모든 testline에 대해 성공을 반환하였다.

---

# 4. Troubleshooting
## 1. positive edge
- cpp의 skeleton code 상으로는 positive edge가 따로 구현된 부분이 보이지 않아 이를 구현해야 하는 것인지 고민하였다.
  - tick 함수에 대한 반복적인 호출이 clock cycle을 시뮬레이션하는 역할을 하며, 이를 positive edge라고 간주하면 된다는 것을 깨달았다.

## 2. RegWrite
TOP.cpp에서 RegWrite를 검사하고 1이면 RF.cpp의 write로 넘기는데 이때 또 RegWrite을 같이 넘겨 RF.cpp에서도 해당 값을 재차 확인한다. 이에 TOP.cpp과 RF.cpp 모두에서 RegWrite라는 변수가 필요한지 궁금해졌다.
```linux
kontrack@DESKTOP-BJ4BPMI:~/assignment-2022086244$ ppid
Command 'ppid' not found, did you mean:
  command 'ppit' from deb libconfig-pit-perl (0.04-3)
  command 'ppic' from deb pineapple-pictures (0.7.0-1)
  command 'pppd' from deb ppp (2.4.9-1+1.1ubuntu1)
  command 'ppmd' from deb python3-ppmd (0.3.3-4build1)
  command 'ppdi' from deb cups-ppdc (2.4.7-1.2ubuntu7.3)
  command 'ppdi' from deb libppd-utils (2:2.0.0-0ubuntu4.1)
Try: sudo apt install <deb name>
```
빌드를 위해 make이 아닌 make qemu를 사용해야 한다는 것을 깨달았고 이후 수정된 명령되는 것을 확인할 수 있었다.