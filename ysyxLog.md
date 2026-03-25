



## 2025.9.29

### linux101
输入输出重定向
管道


grep 查找文本


sed 查找替换后输出（注意不更改文件）
替换支持正则表达式，例如 's/hello/HELLO/g'


bash支持alias对命令进行重命名
记录在 ~/.bashrc中，例如
alias vim = 'nvim'
使用alias命令查看所有的重命名命令


### C代码到二进制
编译工具预定义了一些特殊的宏，例如riscv gcc编译工具中的 __riscv


语法语义分析
clang
通过静态程序分析分析代码中的潜在问题的工具称为lint工具
``` bash
clang c.c --analyze -Xanalyzer -analyzer-output=text
```


## 2025.9.30
生成与本地环境不同的ISA汇编代码的编译过程称为交叉编译cross-compilation

目标代码生成 -S
生成汇编目标文件 -c

反汇编工具 objdump -d

链接是将多个目标文件合并成最终的可执行文件

加载器将程序从内存中加载出来

未定义行为，C标准中未规定的行为，例如同一个表达式中函数的执行顺序

应用程序二进制接口ABI

快速数列变换


## 2025.10.1
玩去了
编写sEMU，good


## 2025.10.16
666

## 2025.10.25
### 函数递归本质上是将要执行的状态压栈出栈的过程 <br>
可以用栈+状态将递归结构改成非递归 <br>
例如汉诺塔 <br>
状态可以表示为 [n, from, to, via] <br>
算法步骤：
1. 创建一个空栈
1. 将初始任务 (n, A, B, C)压入栈中
1. 当栈不为空时循环： <br>
a. 弹出栈顶任务 (n, src, aux, tgt)  <br>
b. 如果 n == 1：  <br>
直接移动：src → tgt  <br>
c. 如果 n > 1：  <br>
将三个子任务​​逆序​​压入栈中（保证执行顺序正确）：  <br>
移动 n-1 个盘子：(n-1, aux, src, tgt)  <br>
移动最底盘子：(1, src, aux, tgt)  <br>
移动 n-1 个盘子：(n-1, src, tgt, aux)  <br>



### .ld文件指导链接器如何将各代码段拼接成可执行文件 <br>
*am/scripts/linker.ld* <br>
中指定了程序的入口。ENTRY(_start) 并在.text段中通过将 *(entry) 放在首位确保执行 .text段程序时首先进入 _start (entry在 start.S中，将当前 section自定义为 entry，可通过在链接文件中 *(entry) 替换为 _start的内容) <br>

### AM Makefile阅读
#### $(AM_HOME)/scripts/platform/nemu.mk
* 对_pmem_start和_entry_offset进行命令行传参，指定入口为_start
```
LDFLAGS   += --defsym=_pmem_start=0x80000000 --defsym=_entry_offset=0x0
LDFLAGS   += --gc-sections -e _start

CFLAGS    += -fdata-sections -ffunction-sections // 给不同函数的.text .data段加上后缀，区分开 如 .text.hello
```

* 用户程序的传参机制
在am中用户程序执行时，不能像在GNU/Linux一样命令行传参。am使用了一种巧妙的机制： <br>
1. 在编译选项中添加宏定义，为mainargs预留一定的空间
1. 将用户程序编译成 .bin 文件
1. 将编译好的 .bin 文件中 mainargs预留空间的内容替换成make时输入的参数（例如 mainargs=mario）
1. 替换后的 .bin文件在执行到 main()函数时，mainargs会以参数形式传递给main()

预留空间并替换参数的过程在 $(AM_HOME)/scripts/platform/nemu.mk 中完成 <br>
``` Makefile
MAINARGS_MAX_LEN = 64
MAINARGS_PLACEHOLDER = the_insert-arg_rule_in_Makefile_will_insert_mainargs_here
CFLAGS += -DMAINARGS_MAX_LEN=$(MAINARGS_MAX_LEN) -DMAINARGS_PLACEHOLDER=$(MAINARGS_PLACEHOLDER)
# -D...=... 表示在编译中添加宏和它对应的值

# 通过python程序找到预留空间并替换
insert-arg: image
	@python $(AM_HOME)/tools/insert-arg.py $(IMAGE).bin $(MAINARGS_MAX_LEN) $(MAINARGS_PLACEHOLDER) "$(mainargs)"

# 编译出原始的文件
image: image-dep
	@$(OBJDUMP) -d $(IMAGE).elf > $(IMAGE).txt
	@echo + OBJCOPY "->" $(IMAGE_REL).bin
	@$(OBJCOPY) -S --set-section-flags .bss=alloc,contents -O binary $(IMAGE).elf $(IMAGE).bin

# 依赖于 insert-arg，nemu运行的是替换mainargs后的程序
run: insert-arg
	$(MAKE) -C $(NEMU_HOME) ISA=$(ISA) run ARGS="$(NEMUFLAGS)" IMG=$(IMAGE).bin

gdb: insert-arg
	$(MAKE) -C $(NEMU_HOME) ISA=$(ISA) gdb ARGS="$(NEMUFLAGS)" IMG=$(IMAGE).bin

.PHONY: insert-arg
```

mainargs预留空间的定义，以及向main()函数传入mainargs在 $(AM_HOME)/src/platform/nemu/trm.c 中完成
而 native 在执行make时从命令行中获取mainargs再传递给main()


## 2025.11.7
native如何再定义 __NATIVE_USE_KLIBB__ 的情况下SDL库仍然使用glibc中的memcpy等库函数？
在 am/src/native/platform.c中，将要使用的glibc库中库函数的地址记录下来，如下
``` c
// save the address of memcpy() in glibc, since it may be linked with klib
memcpy_libc = dlsym(RTLD_NEXT, "memcpy");
```


## 2025.11.14
32位处理器如何读取，64位外设寄存器
需要分两次读取对于计时器，在读取时，需要锁定数据

## 2025.11.15
备忘录：
Spike不支持不对齐访存，执行不对齐访存指令会将pc设为0，
出现这种问题可能是klib实现错误


## 2025.11.23
npc riscv32e
指令实现情况：
- [x] LUI
- [x] AUIPC
- [x] JAL
- [x] JALR  // nemu中的jalr指令实现不符合手册要求
- [x] BEQ
- [x] BNE
- [x] BLT
- [x] BGE
- [x] BLTU
- [x] BGEU
- [x] LB
- [x] LH
- [x] LW
- [x] LBU
- [x] LHU
- [x] SB
- [x] SH
- [x] SW
- [x] ADDI
- [x] SLTI
- [x] SLTIU
- [x] XORI
- [x] ORI
- [x] ANDI
- [x] SLLI
- [x] SRLI
- [x] SRAI
- [x] ADD
- [x] SUB
- [x] SLL
- [x] SLT
- [x] SLTU
- [x] XOR
- [x] SRL
- [x] SRA
- [x] OR
- [x] AND
- [ ] FENCE
- [ ] FENCE.TSO
- [ ] PAUSE
- [ ] ECALL
- [x] EBREAK


## 2025.12.2
elf文件和链接
objcopy 可以用于生成verilog $readmemh的标准输入


编译和汇编无法进行跨文件处理，需要链接
编译汇编阶段，会产生一些暂时无法确定的符号，例如调用另一个文件的函数


链接=符号解析+重定位
``` bash
readelf -s *.elf  # 查看符号表
readelf -r *.elf  # 查看重定位
```

## 2025.12.10
rtt创建线程的实现
包裹函数的实现：
包裹函数需要做两件事
1. 跳到真正的tentry运行，即tentry(param)
1. 如果从tentry返回，再调用texit()
所以包裹函数的参数需要包含三个信息
1. 真正的入口tentry的地址
1. tentry的参数
1. texit的地址
因为kcontext只接受一个参数，所有上面的三个信息需要打包成一个结构体，把它们存在kcontext的的栈中，再把指向这个结构体的指针作为参数传递给包裹函数

rtt上下文切换的实现
要实现不基于全局变量的上下文切换
需要把to和from存在当前线程的user_data里，在ev_handler里再取出来
需要注意switch_to没有from，但是from还是需要赋值，可以赋值为0（赋值为NULL会是一个不知道哪里的地址），便于在ev_handler中判断是否有from

rtt运行崩溃的可能原因
1. printf的实现有问题
1. malloc的实现有问题
1. 包裹函数的实现有问题
1. switch_to中from没有正确处理，赋值NULL，在ev_handler中用if(from)判断可能不是预期的效果

mcycle, mcycleh
每个posedge clk加1
可读可写
能够通过csrr, csrw 与通用寄存器数据交互
地址
mcycle: 0xB00
mcycleh: 0xB80


module CSR:

input：
clk，rst
op_sel
csr_addr
rs1_addr
rs1_data
rd_addr

output: 
csr_data



## 2026.1.14
PDK文件

.lib文件包含标准单元的时序和功耗信息
.v文件包含标准单元的逻辑功能信息
.lef文件包含标准单元的几何信息
.cdl文件包含标准单元的晶体管级构成信息


标准单元的命名
例如OAI22X1H7
OAI表示 Or-And-Invert，代表单元的功能，先或再与再取反
22表示有两组输入，每组含有两个输入
X1表示驱动能力

轨道数
标准单元高度通常取PITCH属性的整数倍，这个倍数就是轨道数

## 2025.1.16
复习代码准备ysyx入学考核

### 预学习
数电实验
选择器，译码器比较简单

加法器
减法的overflow，哪种实现正确？
方法一正确
考虑四位二进制补码，最小负数为 -8
计算 0 - (-8) = 8，是溢出的
-8补码为 1000
取反    0111，对应方法一的 t_no_Cin
取反加1 1000，对应方法二的 t_add_Cin
此时方法一能得出正确的溢出结果

### PA1
优美地退出
在nemu/src/utils/state.c
把nemu_state.state == NEMU_QUIT
改成nemu_state.state != NEMU_QUIT

简易调试器
表达式求值实现
1. make_token() 识别token
1. check_parentheses() 检查token[]从p到q的表达式括号是否匹配
1. find_main_op() 寻找主运算符
1. eval()根据不同情况进行表达式递归求值

监视点

### PA2
指令的实现
INSTPAT的工作原理
在nemu/include/cpu/decode.h中
INSTPAT先通过patter_decode()对pattern进行解析，求出这个pattern的key，mask，shift等
然后对指令进行mask, shift的操作，看看是否等于key，等于即匹配成功了
然后在INSTPAT_MATCH中进行decode_operand()译码
最后__VA_ARGS__执行相应的指令操作


运行时环境
阅读AM Makefile
批处理模式运行NEMU实现方式：
在nemu/src/monitor/monitor.c 的 parse_args()中有一个 -b选项，从main函数获取，而main函数的参数在 nemu/scripts/native.mk中通过ARGS以命令行传参的形式传递给main
在abstract-machine/scripts/platform/nemu.mk中通过 ARGS=$(NEMUFLAGS)来在am中运行make时把参数传递给nemu
因此可以在abstract-machine/scripts/platform/nemu.mk中给创建一个可选参数给ARGS传递 -b 选项来开启nemu的批处理模式


实现库函数



基础设施
trace
itrace：环形缓冲区
mtrace：通过链表结构实现

ftrace
主要目的是从elf文件中解析出类型为函数的字符串字段
需要找到符号表和字符串表
从符号表中找出类型为STT_FUNC的符号，把它对应的名称从字符串表中取出记录下来，对应在程序中的地址也记录下来，用于后续判断call和ret

然后实现两个函数 ftrace_find_call和 ftrace_find_ret 来判断call和ret的函数

call和ret的区分，通过jalr 的 rs1=ra来识别

最后，读入elf文件，同样通过abstract-machine/scripts/platform/nemu.mk中的NEMUFLAG来实现
然后在monitor.c 的parse_args()中添加一个 -f:选项，将elf文件传递给ftrace用于初始化



difftest


IOE
串口
时钟
AM_TIMER_UPTIME的坑
把地址offset==4改成offset==0

键盘
在nemu device  keyboard.c的实现中，键码在输送前用 KEYDOWN_MASK=0x8000进行或处理
可以看作把最高位作为KEYDOWN的标志，标志位后面的位作为键码值
在am input.c中恢复出来即可

VGA
重点在于理解往AM_GPU_FDRAW中写入内容的x, y, w, h的含义
每次写入都是在 (x, y)位置为左上顶点，画出向右w个像素，向下h个像素的一个方框，而其他位置不变


riscv32e-npc



## 2026.1.20
给riscv32e-npc添加vga功能，顺便把内存地址映射改成像nemu里那样，写成一堆if else太不好看了。(未完成)
学习设计模式，了解了单例模式和工厂模式





## 2026.1.23
给riscv32e-npc的仿真环境添加像nemu一样的mmio map功能，让调用设备更集中化，统一化
关键点有几个
1. mmio地址空间的创建：开辟一段用作设备寄存器的地址空间，随着mmio map的创建逐渐分给设备
1. add_mmio_map用于将虚拟地址和设备寄存器真实的物理内存地址绑定，并给map绑定一个回调函数，这个回调函数实现设备的主要功能
1. 由fetch_mmio_map通过虚拟地址识别需要访问什么设备
在pmem_read或者pmem_write中，不需要关心设备是什么，只需要提供需要访问的设备的地址，就能够执行对应设备的回调函数

使用verilator时遇到一个小问题，在riscv32e-npc的verilog代码中，pc在reset后才会变成0x80000000，复位前是0x00000000, 而通过pmem_read(pc)读指令是组合逻辑，一直进行的，这导致在复位前会出现pmem_read读取超出指定地址范围的情况。解决办法是在verilog代码中添加一个读使能，只有复位后才能通过pmem_read读指令


给riscv32e-npc添加vga功能
仿照nemu中的vga实现，先在npc中添加显示的代码。显示功能靠SDL2库实现
注意：要使用SDL2库需要在编译时添加链接选项 -lSDL2
还需要在am中添加运行时环境的支持，gpu.c和nemu的一样，直接复制粘贴即可
在编译运行vga显示的测试用例时遇到问题，am环境报错：访问了不存在的寄存器，猜测可能是io_read()读取AM_GPU_CONFIG等寄存器，但是这些寄存器还没有建立，于是查看代码发现ioe.c的lut还没有绑定GPU相关的寄存器和对应处理函数的联系，于是给lut加上对应寄存器和函数。再编译运行，报错无法链接到__am_gpu_init()等函数，我认为可能是因为没有声明这些函数，尝试后还是不行，问ai可能的原因，ai说其中一个原因可能是编译选项中没有把这个gpu.c这个源文件包含进来。按这个思路，应该去寻找npc编译相关的Makefile文件，果然在am/scripts/platform/npc.mk中有一个AM_SRCS变量，里面有timer.c trm.c等文件，但是没有gpu.c文件，把这个文件加上再编译就能够链接上了
此时再运行测试程序，能够出现窗口，但是不刷新，也不能正常关闭，这是因为还没有实现update功能
在仿真环境cpu运行指令的函数中调用device_update()。在device.c中实现更新画面的功能，同时还要用SDL2的event事件，来捕捉关闭窗口的动作，让程序能正常退出
这些都实现后，运行am_tests和slide等程序都能正常显示，但是奇卡无比


## 2026.1.25
用riscv32e-npc运行vga显示的mario，但是特别的卡，于是一直等游戏画面刷新等了好久，最后发现电脑崩了，重启发现原来是磁盘被占满了，只剩几MB的空间，原来是长时间生成波形导致的
但这也给了我一个启发，有没有可能是**波形记录导致cpu运行效率低下**。把verilator波形记录的功能关闭后，果然能够正常运行mario了。这也说明我对verilator的认识还不够，还需要再深入学习。


## 2026.1.27
给riscv32e-npc添加CSR：mvendorid, marchid，并通过内联汇编csrw, csrs指令读取它们的值
内联汇编还真是挺好用的，不用手动写机器码放进mem里

## 2026.1.28
给riscv32e-npc添加CSR： mtvec, mstatus, mcause, mepc。添加ecall和mret指令
ecall和mret都是一个指令完成多个操作，要同时读和写csr，目前的实现方法还是挺简陋的
实现后，通过内联汇编验证指令功能，ecall和mret都表现正常
然后运行 am-tests 的 intr 测试，检查yield能否触发自陷，要运行这个程序还需要在am中修改npc的 cte.c，给事件处理函数添加相应逻辑。
运行程序发现不输出内容（正常应该不断输出y），通过sdb和watchpoint检查发现程序并没有卡死，程序确实一直通过yield触发了ecall，也能够通过mret返回，但就是不输出内容。到这里怀疑是串口的实现问题，我的npc串口是通过putchar(ch)来输出字符的，不同于nemu中putc(ch, stderr)，改成nemu中的实现后，果然能够正常输出了。
查阅相关资料，发现putchar(ch)相当于putc(ch, stdout)，是向stdout输出内容。
向stdout和stderr输出内容都是在屏幕上呈现内容，但是它们的区别在于缓冲方式，stdout是行缓冲，输出会被暂存在缓冲区中，直到遇到'\n'才会输出，而stderr无缓冲，任何内容都会立即输出。
了解到这点后，我回去验证一下，把riscv32e-npc的串口实现改回putchar(ch)，然后在am-tests的intr.c中 putch('y')的后面添加 putch('\n')，然后重新运行程序，果然也能够输出。当然最后还是改为使用putc(ch, stderr)实现的串口



接下来运行yield-os程序。运行这个程序需要实现cte.c的kcontext程序，以及修改trap.S里的代码实现线程切换。修改完成后成功运行，AB来回切换输出

然后就是RTT了，RTT的代码不需要改，这就是am的好处。运行后发现出现链接问题。
``` bash
LD -> build/rtthread-riscv32e-npc.elf
riscv64-linux-gnu-ld: /home/xpj/ysyx2025/rt-thread-am/bsp/abstract-machine/build/riscv32e-npc/build/am-apps.o: in function .L0 ': am-apps.c:(.text.am_hello+0x10): undefined reference to __am_hello_main'
make: *** [/home/xpj/ysyx2025/ysyx-workbench/abstract-machine/Makefile:139: /home/xpj/ysyx2025/rt-thread-am/bsp/abstract-machine/build/rtthread-riscv32e-npc.elf] Error 1
``` 
无法找到 __am_hello_main 这个符号，这个问题发生在 am-apps.c中，查看这个文件，RTFSC后发现这个符号应该是用于在RTT中运行am-kernels中的程序，__am_hello_main以及 __am_typing_game_main等符号都指向具体程序的位置。
链接问题还是看Makefile，在bsp目录的Makefile中有提到
``` Makefile
AM_APPS_MK = build/${ARCH}/am-apps.mk
```
这应该就是指定需要链接的am-apps的文件，对比nemu和npc的am-apps.mk发现，npc的am-apps.mk唯独缺少了 SRCS += am-apps/hello/hello.o 这一项，这应该就是导致无法链接到 __am_hello_main的原因。但是am-apps.mk是自动生成的，什么原因导致漏了这一项呢。看了好一会都没看出问题，于是make clean后重新运行一下，发现成功运行了...

反正最后成功在riscv32e-npc中运行了RTT


## 2026.2.28


## 2026.3.6-2026.3.8
chisel编写npc。最近在思考怎么样重构能够实现讲义中所说的分布式架构，方便后面升级cpu。
比较困惑我的问题
1. pc_sel，wb_en等从后面阶段连接到前面阶段的信号要怎么处理
直接往前连，并且不需要valid, ready握手机制。
1. 有些模块如RegFile在decode阶段和writeback阶段都用到，应该放哪
RegFile一般方decode阶段
1. pc_sel，br_taken等信号应该在哪个阶段产生
在execute阶段，因为dnpc在execute阶段才计算出来，返回到instfetch阶段。pc_sel一般在decode阶段就计算出来，但此时dnpc还没算出来，需要传递到execute阶段配合dnpc。br_taken一般在execute阶段算出来。
1. valid，ready状态机要怎么设计能实现讲义中的效果：只要让valid，ready每个周期都有效就是单周期，正常的valid，ready握手是多周期，每个周期都读指令是流水线
目前还没有想到怎么解决



## 2026.3.12-3.15
想了一个方法用来统一几个架构
目前对于valid ready状态机的想法：
在每个Stage内部实现控制valid ready的状态机，并且这个状态机能够连续处理数据，即处于sValid状态时，如果此时下游准备好接收数据，并且上有的数据也有效，那下一个时钟周期还是处于sValid状态（这样需要假设Stage一个周期能够完成处理，目前只是考虑理想情况）
对于单周期，把每个模块的in.valid输入设置为true，out.ready输入设置为true，即每个模块每个时钟周期都能接收到的数据都是有效的，下游每个周期都准备好接受数据，这样在生成的verilog中控制握手的状态机是冗余电路，不会生成，即实现单周期的效果
对于多周期，每个模块之间握手连接，并且在关键位置不设数据寄存器（如if->id的inst, id->ex的rs1、rs2），当wb阶段处理完再取下一条指令，只要pc寄存器不改变，那等价于inst，rs1, rs2数据寄存器的效果。wb阶段处理完的信号返回到if阶段作为pc能够变化的使能信号
对于流水线，在StageConnect时在Stage间增加寄存器，通过握手实现传递

是不是应该这样设计，还是用if else语句对不同的arch生成不同的电路结构?

问题：
wb阶段的in.ready信号是不是恒为true，即每个周期都能完成写回

## 2026.3.18
将chisel-npc弄到npc测试框架中
目前chisel-npc还没有实现csr指令，先测试单周期有没有问题
chisel新的 ExtModule 默认 Resource Verilog文件模块端口需要有io_前缀

## 2026.3.19
修改npc测试框架，与verilator生成代码相关的内容都放在cpu-exec.c中
如 top->rootp->*** 等信号
问题：
1. 将chisel-npc接入框架后发现 pmem_read 读取了非法地址 0x00000000
原因在于复位前pc还未变成有效值，此时默认为 0x00000000，取值会导致错误，并且lsu中也会访问内存，此时译码的指令为0x00000000，并且读写使能译码为高（这是另一个问题），访问的地址也是0x00000000，会导致访存错误
解决方法：在rtl代码中添加一个使能信号，在复位后才允许访存

1. 部分控制信号不符合预期
例如 lui 指令译码后的 storeType 期望是 0，但是实际结果是 2。询问AI并结合 ysyx 王锐同学的分享(https://www.bilibili.com/video/BV1Ef421d78w/?spm_id_from=333.337.search-card.all.click&vd_source=0e442ca30168c77a270295eb637e658c)，发现原因是在译码时使用 ChiselEnum 需要指定其宽度，否则该译码值宽度会变为表示信号最少需要的宽度，为匹配其余译码值所添加的位会变为DonCare以供优化。
例如：
``` scala
object StoreTypeField extends DecodeField[InstPattern, UInt] {
  def name: String = "StoreType"
  def chiselType: UInt = UInt(StoreType.getWidth.W)
  def genTable(inst: InstPattern): BitPat = {
    inst match {
			// 错误实现
			// StoreType.SB为11，需要2位表示
			// StoreType.XXX为0，只需要1位就能表示，那么高位会被认为是DontCare, 
      // case SW  => BitPat(StoreType.SW)  // 实际 BitPat("b?1")
      // case SH  => BitPat(StoreType.SH)  // 实际 BitPat("b10")
      // case SB  => BitPat(StoreType.SB)  // 实际 BitPat("b11")
      // case _   => BitPat(StoreType.XXX) // 实际 BitPat("b?0")
 
			// 正确实现，给BitPat传递UInt类型，并指定宽度
      case SW  => BitPat(StoreType.SW.litValue.U(StoreType.getWidth.W))
      case SH  => BitPat(StoreType.SH.litValue.U(StoreType.getWidth.W))
      case SB  => BitPat(StoreType.SB.litValue.U(StoreType.getWidth.W))
      case _   => BitPat(StoreType.XXX.litValue.U(StoreType.getWidth.W))
    }
  }
}
```

1. 运行完ebreak指令后pc+4跳到一个没有指令的地方（指令为0x00000000）此时lsu的读写使能控制信号被译码为有效，这是对于DontCare优化的结果，指令0x00000000正常情况下不会出现
解决方法：在译码ebreak指令时，返回一个控制信号到IFU，让pc不要改变
这样在以riscv32-nemu作为difftest ref时，运行ebreak指令结果不同，nemu运行ebreak后pc会更新为pc+4
解决方法：把riscv32-nemu的ebreak指令行为修改为不改变pc，和npc一致


## 2026.3.21-2026.3.23
把chisel生成的verilog套进npc的测试框架里进行测试，在打开difftest的情况下运行 /am-kernels/test/cpu-tests 里的测试都pass，测试demo、typing game、slide等测试，串口，时钟，VGA都正常，但运行fc mario时无法正常显示画面，一直卡住。
最开始我以为这是一个很和棘手的问题，因为大部分的测试都通过了。但是因为相比于原来只更改了verilog代码，而原来手搓的verilog代码能够正常运行mario，这样的话也只可能是rtl部分而不是测试框架的问题。
接着测试发现microbench的test会HIT BAD TRAP，从这找到切入点，想用NEMU的作为difftest来查看运行到哪条指令出问题。但是发现在使用到外设的时候是不能使用difftest的，并且nemu作为difftest ref的时候 make menuconfig里的 Device 选项直接不见了。于是我修改Kconfig和difftest的代码，让nemu作为difftest ref时带着外设一起编译。接着再运行microbench发现对时钟外设读数据开始difftest就不通过了，我意识到这是因为两个系统使用的时钟是从系统开始运行时计时的，两个系统的计时肯定不同步。于是我想着修改difftest，不检查通用寄存器，只检查pc，看看什么时候pc跳转不同，然后捕捉到在一条bne指令处pc出现错误，两个比较的寄存器值为 0xffffff00和 zero，而ref的寄存器值为0x00000000和zero，再往前查看发现最新一次改变该寄存器是一条lb指令，那很可能就是lb的实现除了问题。
为了确定问题，在测试框架cpu-exec.c中记录每次执行指令的译码值，方便出错时打印，然后用watchpoint定位到那条lb指令处，查看此时的译码值，发现LSU的lb值正常应该是0x00000000却变成了0xffffff00，那基本确定是lb指令的实现问题。回到chisel源代码中，查看果然发现了这一段：
``` scala
val loadShifted = dmem.io.rData >> (io.in.bits.aluData(1, 0) << 3.U)
val loadData = MuxLookup(io.in.bits.loadType, dmem.io.rData)(Seq(
  LoadType.LW.asUInt  -> dmem.io.rData,
  LoadType.LH.asUInt  -> Cat(Fill(16, loadShifted(15)), loadShifted(15, 0)),
  LoadType.LB.asUInt  -> Cat(Fill(24, loadShifted(8)), loadShifted(7, 0)), // 符号位应该取loadShifted[7]才对
  LoadType.LHU.asUInt -> loadShifted(15, 0).asUInt,
  LoadType.LBU.asUInt -> loadShifted(7, 0).asUInt
))
```
解决这个问题后，继续运行microbench，发现difftest只检查pc还是会有问题，并且有时候HIT GOOD TRAP，有时候HIT BAD TRAP，我意识到这可能还是时钟的问题。把difftest关掉后终于能够正常运行了。这样让我意识到外部输入是能够改变CPU内部的状态跳转的，不只是通用寄存器的值，连pc的跳转情况也会发生变化。



## 2026.3.24
给npc添加menuconfig

