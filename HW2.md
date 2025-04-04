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
  - 연산 결과인 alu_result를 wr_data에 assign하여 레지스터 파일에 쓸 값으로 연결
  - rd_data1, rd_data2 레지스터 파일에서 읽어온 값을 그대로 넘김

---

# 3. Result
## 1. make
```linux
kontrack@DESKTOP-BJ4BPMI:~/assignment-2022086244$ make qemu
riscv64-linux-gnu-gcc    -c -o kernel/entry.o kernel/entry.S
riscv64-linux-gnu-gcc -Wall -Werror -O -fno-omit-frame-pointer -ggdb -gdwarf-2 -MD -mcmodel=medany -fno-common -nostdlib -fno-builtin-strncpy -fno-builtin-strncmp -fno-builtin-strlen -fno-builtin-memset -fno-builtin-memmove -fno-builtin-memcmp -fno-builtin-log -fno-builtin-bzero -fno-builtin-strchr -fno-builtin-exit -fno-builtin-malloc -fno-builtin-putc -fno-builtin-free -fno-builtin-memcpy -Wno-main -fno-builtin-printf -fno-builtin-fprintf -fno-builtin-vprintf -I. -fno-stack-protector -fno-pie -no-pie   -c -o kernel/start.o kernel/start.c
⋯
qemu-system-riscv64 -machine virt -bios none -kernel kernel/kernel -m 128M -smp 1  -nographic -global virtio-mmio.force-legacy=false -drive file=fs.img,if=none,format=raw,id=x0 -device virtio-blk-device,drive=x0,bus=virtio-mmio-bus.0

xv6 kernel is booting

init: starting sh
$ ls
.              1 1 1024
..             1 1 1024
README         2 2 2292
cat            2 3 34320
echo           2 4 33248
forktest       2 5 16248
grep           2 6 37584
init           2 7 33712
kill           2 8 33160
ln             2 9 32984
ls             2 10 36352
mkdir          2 11 33224
rm             2 12 33208
sh             2 13 54784
stressfs       2 14 34104
usertests      2 15 179408
grind          2 16 49456
wc             2 17 35280
zombie         2 18 32584
ppid           2 19 32704
console        3 20 0
```
build 자동화를 위해 Makefile에 명시해뒀던 my_syscall.c와 ppid.c 모두 정상적으로 빌드되었다.

## 2. ppid 실행 결과
```linux
$ ppid
My student ID is 2022086244
My pid is 3
My ppid is 2
$ ppid
My student ID is 2022086244
My pid is 4
My ppid is 2
$ ppid
My student ID is 2022086244
My pid is 5
My ppid is 2
$ QEMU: Terminated
```
kernel process의 pid가 2인 것을 고려하면 정상적으로 child process의 pid가 반환되는 것을 볼 수 있다.

---

# 4. Troubleshooting
## 1. cpp에서 clk을 어떻게 구현해야 하는 것인지를 고민함, regwrite 둘 다 필요 여부

처음 파일을 빌드할 때 make qemu가 아닌 make명령어만을 사용해서 해당 파일들이 제대로 빌드되지 않았고 적절한 실행 환경이 갖춰지지 않아 ppid라는 명령어를 입력해도 계속 command not found라는 오류가 발생했다.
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