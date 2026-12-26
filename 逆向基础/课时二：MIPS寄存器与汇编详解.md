# 一、MIPS寄存器

## 1.什么是MIPS

MIPS（无互锁流水线微处理器）是一种精简（RISC）指令集体系结构（ISA），起源于Stanford大学John Hennessy教授的研究成果。

精简指令与复杂指令：

- CISC（Complex Instruction Set Computer）复杂指令集计算机。Intel的X86，AMD的K5、K6为该类型。
- RISC（Reduced Instruction Set Computer）精简指令集计算机。Acorn公司的ARM，IBM的PowerPC，MIPS公司的MIPS为该类型。

精简指令集特点：

1. 更少的指令和寻址模式
2. 只有寄存器对寄存器操作
3. 加载和存储指令
4. 高速的
5. 控制信号由外部硬件电路产生
6. 指令在一个时钟内执行

复杂指令集特点：

1. 更多的指令和寻址方式
2. 寄存器到寄存器/内存/输入/输出
3. 加载、存储等指令
4. 低速行驶
5. 控制信号由内部硬件电路产生

MIPS的大小端：

- mips：big-endian大端序的mips架构
- mipsel：little-endian小端序的mips架构

假如有一个4字节的数据为 0x12 34 56 78（十进制：305419896，0x12为高字节，0x78为低字节)，若将其存放于地址 0x4000 8000 中，大端模式会从高字节开始存，小端模式会从低字节开始存。

![img](images/1714898503424-47ee7144-2f04-4077-997c-b2c98c61fb72.png)

## 2.MIPS应用领域

![img](images/1714898704938-94af09f8-f5ba-442b-b927-49f83fa24013.png)

## 3.MIPS寄存器

MIPS有32个寄存器。32位处理器中每个寄存器的大小是32位，即4字节。

![img](images/1714898876511-19be8507-fce4-4944-9e50-af4e94f14e56.png)

## 4.MIPS流水线

1. 取指令：将指令从指令Cache中取出，并计算下一条指令的地址
2. 读操作数及转移：根据指令从寄存器中读出操作数，同时若为转移类指令，满足转移条件时设置PC
3. 执行：根据指令进行计算，若为存取类指令，则计算地址
4. 访问存储器：若为存取类指令，对数据Cache进行读写
5. 写结果：将执行或存取的结果写回寄存器

![img](images/1723794073563-2b99e487-30c1-48ad-989c-ab34a3772742.png)

# 二、MIPS汇编

## 1.MIPS寻址方式

1.立即数寻址

操作数是位于指令自身中的常数。

![img](images/1720860453564-e557b6f7-68d9-49a7-982f-80b927913be0.png)

2.寄存器寻址

操作数是寄存器。

![img](images/1720860541922-6eff45c9-e974-4c1c-90af-b0f4b780eb7d.png)

3.基址寻址或偏移寻址

操作数在内存中，其地址是指令中基址寄存器和常数的和，如Iw与sw指令。

![img](images/1720860638003-8e123f1f-681d-4347-affd-27fe7944ba60.png)

4.PC相对寻址

地址是PC和指令中常数的和。

![img](images/1720860702499-4a7c15f4-d26f-4e30-9ee0-4aef1d4acc4b.png)

5.伪直接寻址

跳转地址由指令中26位字段和PC高位相连而成。

![img](images/1720860775021-4c62b73e-d714-48c3-b704-a7328fab18c2.png)

## 2.MIPS指令格式

1.R格式指令为纯寄存器指令，所有的操作数(除移位外)均保存在寄存器中，Op字段均为0，使用funct字段区分指令。

2.I格式指令为带立即数的指令，最多使用两个寄存器，同时包括了load/store指令，使用Op字段区分指令。

3.J格式指令为长跳转指令，仅有一个立即数操作数，使用Op字段区分指令。

![img](images/1720861174212-bfd8c1ce-0ed2-4bce-8d06-f967f1b9223f.png)

## 3.MIPS汇编指令

1.算术运算

add（加法）

将寄存器 `$t1` 和 `$t2` 中的值相加，结果存储在寄存器 `$t0` 中。

```plain
add $t0, $t1, $t2
```

sub（减法）

将寄存器 `$t1` 中的值减去 `$t2` 中的值，结果存储在寄存器 `$t0` 中。

```plain
sub $t0, $t1, $t2
```

mul（乘法）

将寄存器 `$t1` 和 `$t2` 中的值相乘，结果的低32位存储在寄存器 `$t0` 中。

```plain
mul $t0, $t1, $t2
```

div（除法）

将寄存器 `$t1` 与 `$t0` 中值相除，并将商存储到 `$t0` 中，余数存储到 `$t1` 中。

```plain
div $t0, $t1
```

2.移位运算

sll（左移）

将寄存器 `$s0` 中的值左移两位，并将结果存储到寄存器 `$t0` 中。

```plain
sll $t0, $s0, 2
```

srl（右移）

将寄存器 `$s0` 中的值右移三位，并将结果存储到寄存器 `$t0` 中。

```plain
srl $t0, $s0, 3
```

3.逻辑运算

beq（相等）

如果寄存器 `$t0` 和 `$t1` 中的值相等，则跳转到 `label` 处执行。

```plain
beq $t0, $t1, label
```

bne（不相等）

如果 `$s0` 和 `$s1` 不相等，则跳转到标签 `label` 处执行。

```plain
bne $s0, $s1, label
```

slt（小于）

如果寄存器 `$t1` 中的值小于 `$t2` 中的值，则将寄存器 `$t0` 设置为1；否则设置为0。

```plain
slt $t0, $t1, $t2
```

andi（逻辑与）

将寄存器 `$s0` 中的值与立即数 `0xFF` 进行逻辑与操作，并将结果存储到寄存器 `$t0` 中。

```plain
andi $t0, $s0, 0xFF
```

ori（逻辑或）

将寄存器 `$s0` 中的值与立即数 `0xFF` 进行逻辑或操作，并将结果存储到寄存器 `$t0` 中。

```plain
ori $t0, $s0, 0xFF
```

4.跳转指令

j

无条件跳转到标签 `label` 处执行。

```plain
j label
```

jr

无条件跳转到寄存器 `$ra` 中保存的地址处。

```plain
jr $ra
```

5.载入指令

lw

从内存地址 `$t1 + 4` 处加载一个字（32位数据），并将其存储在寄存器 `$t0` 中。

```plain
lw $t0, 4($t1)
```

li

将常数42加载到寄存器 `$t0` 中。

```plain
li $t0, 42
```

sw

将寄存器 `$t0` 中的值存储到内存地址 `$t1 + 8` 处。

```plain
sw $t0, 8($t1)
```

## 4.MIPS环境搭建

1. MIPS在线编译运行

https://rivoire.cs.sonoma.edu/cs351/wemips/

![img](images/1720879783421-8d2f1999-af32-45bb-a43e-141072c631e6.png)

1. Mars IDE编译器安装

工具下载链接：

https://courses.missouristate.edu/kenvollmar/mars/download.htm

![img](images/1720880180491-135e9977-e1c8-459d-9323-e0146a6e7196.png)

1. QEMU交叉编译器安装

交叉编译说明：在一个平台编译生成的程序可以在另一个平台上运行。

QEMU是一套由Fabrice Bellard所编写的模拟处理器的自由软件。它与Bochs，PearPC近似，但其具有某些后两者所不具备的特性，如高速度及跨平台的特性。经由kgemu这个开源的加速器，QEMU能模拟至接近真实电脑的速度。

qemu两种模拟模式：User mode（用户模式）、System mode（系统模式）。

安装用户模式：

```plain
sudo apt-get install qemu-user-static
```

安装mips交叉编译链接工具 gcc-mips-linux-gnu：

```plain
sudo apt-get install linux-libc-dev-mips-cross
sudo apt-get install libc6-mips-cross libc6-dev-mips-cross
sudo apt-get install binutils-mips-linux-gnu gcc-mips-linux-gnu
sudo apt-get install g++-mips-linux-gnu
```

安装mipsel交叉编译链接工具 gcc-mipsel-linux-gnu：

```plain
sudo apt-get install linux-libc-dev-mipsel-cross
sudo apt-get install libc6-mipsel-cross libc6-dev-mipsel-cross
sudo apt-get install binutils-mipsel-linux-gnu gcc-mipsel-linux-gnu
sudo apt-get install g++-mipsel-linux-gnu
```

## 5.MIPS汇编实战

1. 使用Mars IDE编译器运行mips

cmd运行Mars编译器：

java -jar Mars4_5.jar

创建测试汇编代码文件，输入以下代码：

![img](images/1720883100269-d963a4a9-2188-44d2-9864-73fdf2fe17ae.png)

```plain
.text
.globl main

main:
    li $t0, 10      # 加数1放在寄存器$t0中
    li $t1, 20      # 加数2放在寄存器$t1中
    add $t2, $t0, $t1  # 将$t0和$t1中的值相加，结果放在$t2中
    
    li $v0, 1       # 系统调用号1表示打印整数
    move $a0, $t2   # 将结果放入系统调用的参数寄存器$a0中
    syscall         # 执行系统调用
    
    li $v0, 10      # 系统调用号10表示退出程序
    syscall         # 执行系统调用
```

这段代码首先定义了两个加数，并使用`add`指令将它们相加，结果存储在`$t2`寄存器中。然后，它使用系统调用`$v0 = 1`来打印结果，最后通过设置`$v0 = 10`来退出程序。

![img](images/1720883395868-f0ec9dda-9089-41a1-a46a-034b553cdf1d.png)

1. qemu交叉编译环境运行mips

- 动态链接编译

创建动态链接编译C语言代码：

```c
#include <stdio.h>
int main(void){
    printf("hello mipsel dym!\n");
    return 0;
}
```

动态链接编译mips，查看编译生成文件为mips架构，运行需要使用qemu模拟mips环境且指定mips动态链接库路径，运行成功看到输出打印：

```bash
mipsel-linux-gnu-gcc mipsel-dym.c -o mipsel-dym
qemu-mipsel -L /usr/mipsel-linux-gnu/ mipsel-dym
```

![img](images/1720885464748-7b026d3c-8296-47cf-bc7d-71504662d4df.png)

- 静态链接编译

创建静态链接编译C语言代码：

```c
#include <stdio.h>
int main(void){
    printf("hello mipsel static!\n");
    return 0;
}
```

静态链接编译mips，查看编译生成文件为mips架构，运行需要使用qemu模拟mips环境，运行成功看到输出打印：

```bash
mipsel-linux-gnu-gcc mipsel-static.c -o mipsel-static -static
qemu-mipsel mipsel-static
```

![img](images/1720886260385-423502fb-46da-4fd3-aa66-cd0f8b469de9.png)

