# 一、gdb工具使用

## gdb工具说明

gdb工具包含在GNU的gcc开发套件中，是功能强大的程序调试器。gdb工具有命令很多，但我们只需掌握其中十几个命令就可以完成日常基本的程序调试工作，gdb常用的插件有peda、pwndbg和gef等。

## gdb远程调试

使用qemu模拟器运行程序，开启远程调试：

```bash
qemu-arm -L /usr/arm-linux-gnueabi/ -g 9999 ./arm
```

参数介绍：

+ -L：加载动态链接库
+ -g：开启远程调试端口

![](images/1721810023717-63f28682-0db2-43b0-a3a0-084b37bbc713.png)

gdb-multiarch工具连接远程调试：

```bash
gdb-multiarch ./arm
set architecture arm
set sysroot /usr/arm-linux-gnueabi/
target remote 127.0.0.1:9999
gef-remote --qemu-binary ./arm 127.0.0.1 9999
```

gdb-multiarch参数介绍：

+ -q：不载入提示消息
+ ./arm：要调试的程序名称
+ set architecture：设置程序架构
+ set sysroot：设置动态链接库路径
+ target remote：连接远程调试程序
+ gef-remote：gef插件连接远程调试

![](images/1721810108458-8c12d204-212a-4de9-9720-a0e2e0b7a6ba.png)

回车后进入远程调试界面：

+ registers：寄存器
+ stack：堆栈
+ code：反汇编代码
+ threads：线程
+ trace：跟踪记录

![](images/1721810256831-2e1e6c74-ab4f-4fb5-bcc0-be25d0ababef.png)

## gdb调试常用命令

1. 设置断点

```bash
b 函数名
b *内存地址
```

2. 查看断点

```bash
info b
```

3. 删除断点

```bash
d 断点号
```

4. 进入调试，到达第一个断点

```bash
r
```

5. 从一个断点跳到下一个断点

```bash
c
```

6. 单步步过，不进入函数体

```bash
n
```

7. 单步步入，进入函数体

```bash
s
```

8. 监视变量，变量发生变化就立即停止

```bash
watch 变量名
```

9. 查看变量值

```bash
p 变量名
```

10. 查看源代码，Ctrl+x+a打开/关闭代码框

```bash
layout src
```

11. 查看汇编代码，Ctrl+x+a打开/关闭代码框

```bash
layout asm
```

12. 查看mian函数到断点之间的函数

```bash
bt
```

13. 查看通用寄存器

```bash
regs
```

14. 查看所有寄存器

```bash
info r
```

15. 查看所有函数

```bash
info functions
```

16. 查看函数汇编代码

```bash
disassemble 函数名
```

17. 查看堆栈

```bash
stack
```

18. 查看内存布局

```bash
vmmap
```

19. 查看内存地址的值

```bash
x/10wx 内存地址  #显示10个该内存地址32位值
x/10gx 内存地址  #显示10个该内存地址64位值
x/20s 内存地址  #字符串显示20个该内存地址的值
```

20. 查看内存引用

```bash
tel 内存地址
tel 变量名
```

21. 字符串生成

```bash
cyclic 20  #生成20个字符串
cyclic -l agaa  #计算字符串偏移
```

22. 结束当前程序

```bash
k
```

23. 退出调试

```bash
quit
```

# 二、pwntools模块使用

## pwntools介绍

pwntools是一个非常著名的CTF框架和漏洞利用开发库，可以让使用者快速的编写exp。它拥有本地执行、远程连接读写、shellcode生成、ROP链构建、ELF解析、符号泄漏等众多强大的功能。

pwntools分为两个模块，一个是pwn，简单的用 from pwn import * 就能把所有子模块和一些常用的系统库导入当前命名空间中，是专门为了CTF比赛优化的。另外一个模块是pwnlib，它适合开发成产品，根据自己需要来导入不同的子模块。

## Tubes读写接口

对于一次攻击而言前提就是与目标服务器或者程序进行交互，这里就可以使用remote(address, port)产生一个远程的socket然后就可以读写交互了。

```python
# _*_ coding:utf-8 _*_
from pwn import *
conn = remote('ftp.debian.org',21)
conn.recvline() 
conn.send('USER anonymous\r\n')
conn.recvuntil(' ', drop=True)
conn.recvline()
conn.close()
```

同样地，使用process可以打开一个本地程序并进行交互：

```python
# _*_ coding:utf-8 _*_
from pwn import *
sh = process('/bin/sh')
sh.sendline(b'sleep 3;echo hello world')
sh.recvline(timeout=5)
sh.close()
```

同时，也可以使用listen来开启一个本地的监听端口：

```python
# _*_ coding:utf-8 _*_
from pwn import *
l = listen()
r = remote('localhost', l.lport)
c = l.wait_for_connection()
r.send(b'hello')
c.recv()
```

无论哪种PIPE都是继承tubes而来，可以用于读写函数主要有：

+ interactive() : 直接进行交互，相当于回到shell的模式，在取得shell之后使用
+ recv(numb=4096, timeout=default) : 接收指定字节
+ recvall() : 一直接收直到EOF
+ recvline(keepends=True) : 接收一行，keepends为是否保留行尾的\n符号
+ recvuntil(delims, drop=False) : 一直读到delims的pattern出现为止
+ recvrepeat(timeout=default) : 持续接受直到EOF或timeout
+ send(data) : 发送数据
+ sendline(data) : 发送一行数据，相当于在数据末尾加\n符号

## 汇编与反汇编

先使用context来指定cpu类型以及操作系统，再使用asm来进行汇编：

```python
# _*_ coding:utf-8 _*_
from pwn import *
context.arch      = 'i386'
context.os        = 'linux'
context.endian    = 'little'
context.word_size = 32
m = asm('mov eax, 1')
print(m)
```

先使用context来指定cpu类型以及操作系统，再使用disasm进行反汇编：

```python
# _*_ coding:utf-8 _*_
from pwn import *
context.arch      = 'i386'
context.os        = 'linux'
context.endian    = 'little'
context.word_size = 32
m = disasm(unhex('b801000000'))
print(m)
```

## Shellcode生成器

使用shellcraft可以生成对应的架构的shellcode代码，直接使用链式调用的方法就可以得到：

```python
# _*_ coding:utf-8 _*_
from pwn import *
#生成i386的Linux执行/bin/sh的shellcode
print(shellcraft.i386.linux.sh())
```

如果需要在64位的Linux上执行/bin/sh就可以使用shellcraft.amd64.linux.sh()，配合asm函数就能够得到最终的pyaload了。除了直接执行sh之外，还可以进行其它的一些常用操作例如提权、反向连接等。

## ELF文件操作

在进行elf文件逆向的时候，总是需要对各个符号的地址进行分析，elf模块提供了一种便捷的方法能够迅速的得到文件内函数的地址，plt位置以及got表的位置。

```python
# _*_ coding:utf-8 _*_
from pwn import *
e = ELF('/bin/cat')
#文件装载的基地址
print(hex(e.address))
#函数地址
print(hex(e.symbols['write']))
#GOT表的地址
print(hex(e.got['write']))
#PLT的地址
print(hex(e.plt['write']))
```

从源码中看到elf模块提供可用的函数：

+ asm(address, assembly) : 在指定地址进行汇编
+ bss(offset) : 返回bss段的位置，offset是偏移值
+ checksec() : 对elf进行一些安全保护检查，例如NX, PIE等。
+ disasm(address, n_bytes) : 在指定位置进行n_bytes个字节的反汇编
+ offset_to_vaddr(offset) : 将文件中的偏移offset转换成虚拟地址VMA
+ vaddr_to_offset(address) : 与上面的函数作用相反
+ read(address, count) : 在address(VMA)位置读取count个字节
+ write(address, data) : 在address(VMA)位置写入data
+ section(name) : dump出指定section的数据

## ROP链生成器

先简单回顾一下ROP的原理，由于NX开启不能在栈上执行shellcode，我们可以在栈上布置一系列的返回地址与参数，这样可以进行多次的函数调用，通过函数尾部的ret语句控制程序的流程，而用程序中的一些pop/ret的代码块(称之为gadget)来平衡堆栈。

其完成的事情无非就是放上/bin/sh，覆盖程序中某个函数的GOT为system的，然后ret到那个函数的plt就可以触发system('/bin/sh')。由于是利用ret指令的exploit，所以叫Return-Oriented Programming。

这种技术的难点自然就是如何在栈上布置返回地址以及函数参数了。而ROP模块的作用，就是自动地寻找程序里的gadget，自动在栈上部署对应的参数。

```python
# _*_ coding:utf-8 _*_
from pwn import *
elf = ELF('ropasaurusrex')
rop = ROP(elf)
rop.read(0, elf.bss(0x80))
print(rop.dump())
print(rop)
```

使用ROP(elf)来产生一个rop的对象，这时rop链还是空的，需要在其中添加函数。因为ROP对象实现了__getattr__的功能，可以直接通过func call的形式来添加函数，rop.read(0, elf.bss(0x80))实际相当于rop.call('read', (0, elf.bss(0x80)))。

通过多次添加函数调用，最后使用str将整个rop chain dump出来就可以了。

+ call(resolvable, arguments=()) : 添加一个调用，resolvable可以是一个符号，也可以是一个int型地址，注意后面的参数必须是元组否则会报错，即使只有一个参数也要写成元组的形式（在后面加上一个逗号）
+ chain() : 返回当前的字节序列，即payload
+ dump() : 直观地展示出当前的rop chain
+ raw() : 在rop chain中加上一个整数或字符串
+ search(move=0, regs=None, order='size') : 按特定条件搜索gadget
+ unresolve(value) : 给出一个地址，反解析出符号


