# 一、ARM寄存器

## 1.什么是ARM

ARM架构，称进阶精简指令集机器（Advanced RISC Machine）更早称作Acorn RISC Machine，是一个32位精简指令集（RISC）处理器架构。

![img](images/1712218063905-c7a211ca-51ef-4516-bee7-b985e21b5f7f.png)

ARM大小端：

最高有效位MSB（Most Significant Bit）对应大端（Big-endian）

最低有效位LSB（Least Significant Bit）对应小端（Little-endian）

- armel：arm eabi little endian的缩写，软件浮点
- armhf：arm hard float的缩写，硬件浮点
- arm64：64位的arm默认就是硬件浮点，因此不需要hf的后缀

## 2.ARM应用领域

![img](images/1712218458513-dca3e072-6a4f-45ab-9fbf-cf964b0e7ee1.png)

## 3.ARM基础

ARM处理器运行模式：

![img](images/1712218715025-e184de68-c842-4ba4-bec6-69e5294f10f1.png)

ARM工作状态：

![img](images/1712218987190-ea391f70-be2a-41c6-bfb4-f04f75fbb917.png)

进入不同工作方式的方法：

![img](images/1712219121802-53f80fe8-2842-40bf-b82b-596cb959ccb0.png)

ARM工作状态寄存器：

![img](images/1712219217565-ca457c0a-4b18-4418-ac13-31e52610b325.png)

Thumb工作状态寄存器：

![img](images/1712219784073-d6fb594a-224b-494c-bc5c-949e030bb455.png)

Thumb状态与ARM状态寄存器对应关系：

![img](images/1712219912429-d26fe615-9c81-4c41-ae6d-bb195b79383e.png)

## 4.ARM流水线

- CPU流水线，把一条指令分为多个处理阶段
- ARM使用三级流水线，加速指令处理速度
- ARM的三级流水分别是：取址(fetch)、译码(decode)、执行(execute)，PC指向fetch的指令

![img](images/1723792987242-edbfa0f9-5cac-4eca-bf6e-92f05f6e561b.webp)

# 二、ARM汇编

## 1.ARM指令集

ARM状态：

- 指令集状态
- 安全状态
- 执行状态
- 调试状态

![img](images/1712384864677-1e4061f7-8221-4c48-acdc-c4d326e968a9.png)

在调试芯片启动代码或者分析ARM core运行流程的过程时，常常需要对照软件代码的反汇编文件进行分析，因此有必要掌握一些常用的arm汇编指令。

1. 数据传送指令

MOV

指令格式：MOV{条件}{S} 目的寄存器,源操作数

指令含义：将源操作数赋值给目的寄存器，源操作数可以是寄存器、立即数或带移位的寄存器。

指令实例：

```plain
mov r0,#15 ;将立即数15赋值给寄存器r0
mov r14,r0 ;将寄存器r0的值赋值给寄存器r14
```

1. 算数运算指令

ADD(不带进位加法指令)

ADD{条件}{S} 目的寄存器,操作数1,操作数2

指令含义：ADD指令实现两个寄存器或寄存机或寄存器与立即数的相加。

指令实例：

```plain
add r0,r1,r2 ;r0=r1+r2
add r3,r3,#1 ;r3=r3+1
add r0,r12,r2,lsl #3 ;r0=r12+(r2<<3)
```

SUB(不带进位减法指令)

指令格式：SUB{条件}{S} 目的寄存器,操作数1,操作数2

指令含义：SUB指令实现两个寄存器或寄存机或寄存器与立即数的相减。

指令实例：

```plain
sub r3,r3,r2 ;r3=r3-r2
sub r3,r5,#1 ;r3=r5-1
sub r0,r0,r13,lsl #14 ;r0=r0-(r13<<14)
```

MUL(32位乘法指令)

指令含义：实现两个寄存器的相乘。

指令实例：

```plain
mul r3,r2,r0 ;r3=r2*r0
```

1. 比较和跳转指令

CMP(直接比较指令)

指令格式：CMP{条件} 操作数1,操作数2

指令含义：将一个寄存器的内容与另一个寄存器或立即数进行比较，同时更新条件标志位CPSR的值。

BEQ

指令含义：跳转(如果比较结果相等)，通常和CMP搭配使用。

BNQ

指令含义：跳转(如果比较结果不相等)，通常和CMP搭配使用。

指令实例：

```plain
cmp r2,#0 ;比较r2寄存器是否等于立即数0
beq 10f ;比较相等就跳转到10f地址
```

B

指令格式：B{条件} 地址

指令含义：跳转指令，跳转至指定的地址执行程序。

指令实例：

```plain
b __main ;跳转到__main
b . ;原地跳转
```

BL

指令格式：BL{条件} 地址

指令含义：带链接的跳转指令，将下一条指令的地址拷贝到LR(链接寄存器)中，然后跳转到该地址。

指令实例：

```plain
bl GetCPUID ;跳转到GetCPUID执行程序
```

1. 加载存储指令

LDR

指令格式：LDR{条件} 目的寄存器,内存地址

指令含义：在内存地址中将一个32bit的数据加载到寄存器中。

指令实例：

```plain
ldr r0,[r1] ;将r1寄存器的值作为内存地址，把该地址的值加载到r0寄存器
ldr r1,=el1_vectors ;将el1_vectors的地址加载到r1寄存器
ldr r0,=Image$$ARM_LIB_STACK$$ZI$$Limit ;将栈顶地址加载到寄存器r0
```

STR

指令格式：STR{条件} 源寄存器,内存地址

指令含义：将源寄存器中一个32bit的数据存储到内存中。

指令实例：

```plain
str r0,[r1] ;将r0寄存器的内容存储到r1寄存器的值对应的内存地址空间
str r1,[r0],#8 ;将r1寄存器的内容存储到r0寄存器的值对应的内存地址空间，同时r0寄存器内容更新为r0+8
str r1,[r12,r2,lsl #3] ;将r1寄存器的内容存储到(r12+r2<<3)值对应的内存地址空间
```

1. 移位指令

LSL

指令含义：逻辑左移指令，实现将寄存器进行左移操作。

指令实例：

```plain
lsl r2,r1,#12 ;r2=r1<<12
```

LSR

指令含义：逻辑右移指令，实现将寄存器进行右移操作。

指令实例：

```plain
lsr r1,r1,#24 ;r1=r1>>24
```

1. 系统寄存器访问指令

MSR

指令格式：MSR{条件} 系统寄存器,操作数

指令含义：将操作数的内容传输到系统寄存器中，操作数可以是寄存器或立即数。

指令实例：

```plain
msr SCTLR_EL1,r1 ;将r1的值写入系统寄存器SCTLR_EL1
```

MRS

指令格式：MRS{条件} 通用寄存器,程序状态寄存器

指令含义：将程序状态寄存器的值读取到通用寄存器。

指令实例：

```plain
mrs r0,MPIDR_EL1 ;获取MPIDR_EL1的值，存放在r0中
```

1. 逻辑运算指令

AND(逻辑与指令)

指令格式：AND{条件}{S} 目的寄存器,操作数1,操作数2

指令含义：将两个操作数进行逻辑与操作，结果存放到目的寄存器，操作数1必须是寄存器，操作数2可以是寄存器、被移位的寄存器或立即数。常用于屏蔽操作数1的某些位。

指令实例：

```plain
and r0,r0,#3 ;保持r0寄存器的0或1位，其余位清零
```

EOR(逻辑或指令)

指令格式：EOR{条件}{S} 目的寄存器,操作数1,操作数2

指令含义：将两个操作数进行逻辑或操作，结果存放到目的寄存器，操作数1必须是寄存器，操作数2可以是寄存器、被移位的寄存器或立即数。常用于反转操作数1的某些位。

指令实例：

```plain
eor r0,r0,#3 ;该指令反转r0的0或1位，其余位保持不变
```

BIC(位清除指令)

指令格式：BIC{条件}{S} 目的寄存器,操作数1,操作数2

指令含义：实现清除操作数1的某些位，操作数1必须是寄存器，操作数2可以是寄存器、被移位的寄存器或立即数。操作数2是32bit的掩码，如果在掩码中设置了某一位，则清除这一位。未设置的掩码位保持不变。

指令实例：

```plain
bic r0,r0,#%1011 ;该指令清除r0中的位0、1和3，其余的位保持不变
```

1. 异常产生指令

SWI

指令格式：SWI{条件} 24位的立即数

指令含义：SWI指令用于产生软件中断，以便用户程序能调用操作系统的系统例程。操作系统在SWI的异常处理程序中提供相应的系统服务，指令中24位的立即数指定用户程序调用系统例程的类型，相关参数通过通用寄存器传递，当指令中24位的立即数被忽略时，用户程序调用系统例程的类型由通用寄存器R0的内容决定，同时参数通过其他通用寄存器传递。

指令实例：

```plain
swi 0x02 ;该指令调用操作系统编号位02的系统例程
```

## 2.ARM环境搭建

1. Keil uVersion编译工具安装

官网下载：https://www.keil.com/demo/eval/arm.htm

![img](images/1713173828274-792d77a0-6f58-47a6-95a0-888be29fdc10.png)

1. ARM交叉编译环境安装

交叉编译说明：在一个平台编译生成的程序可以在另一个平台上运行。

安装arm交叉编译链接工具arm-linux-gnueabi-gcc

```bash
sudo apt-get install gcc-arm-linux-gnueabi g++-arm-linux-gnueabi
```

安装arm交叉编译链接工具arm-linux-gnueabihf-gcc

```bash
sudo apt-get install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf
```

安装qemu模拟器

```bash
sudo apt-get install qemu
```

## 3.ARM运行实战

1. Keil编译器运行arm

创建项目，选择arm处理器版本：

![img](images/1713177785168-b01e7faf-f9fe-4015-8263-08a958714ef5.png)

选择运行支持驱动：

![img](images/1713178048748-e24993f5-f54a-4794-a68a-03f4994360be.png)

右击打开项目选项，设置Debug模式为Use Simulator打开：

![img](images/1713178841634-6d299b9e-df28-4ac4-a0dc-aeaefc179555.png)

在项目创建测试代码文件：

![img](images/1713261193038-f058b559-509f-4bd0-8555-9e594660eddb.png)

```c
    AREA Lab, CODE, READONLY
	ENTRY
	EXPORT main

main
	MOV R0,#0x1
	MOV R1,#0x2

	BL arm_func

	B final

arm_func
	ADD R2,R0,R1
	BX LR

final
	END
```

右击项目编译，打断点分析寄存器赋值过程：

执行程序后，首先将R0、R1分别初始化为0x01、0x02，之后调用ARM子程序arm_func，将R0跟R1的内容相加送到R2，此时可以看到R2的内容为0x03结果正确。

![img](images/1713261403806-adf51bc0-587c-4236-86b1-6f70c5facacf.png)

1. 交叉编译环境运行arm

创建测试代码文件：

![img](images/1714635930441-ec65f814-71cb-40c2-a7dd-c2fee817444f.png)

```c
#include <stdio.h>

int main()
{
    printf("hello world\n");
    return 0;
}
```

使用arm交叉编译工具编译成ARM架构的程序：

```c
arm-linux-gnueabi-gcc hello.c -o hello
```

![img](images/1714636178606-14c3e965-15dc-4fc1-b9d7-0a4a9017276b.png)

使用系统默认x86架构运行程序看到运行失败，使用qemu工具模拟arm架构看到运行成功：

```c
qemu-arm -L /usr/arm-linux-gnueabi/ ./hello
```

![img](images/1714636328841-874562e6-5955-437e-89c9-21449aecdc4b.png)

