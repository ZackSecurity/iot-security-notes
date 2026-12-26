# 物联网安全学习笔记

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)

面向物联网安全入门的系列学习笔记，覆盖 **逆向基础**、**PWN 基础**、**固件安全** 三大模块，共 7 篇课时。内容由浅入深：从 ARM / MIPS 汇编与 IDA 工具入手，过渡到栈溢出漏洞利用与 gdb / pwntools 工具链，最后落地到真实路由器固件的完整分析流程——固件提取、QEMU 仿真、gdbserver 远程调试、漏洞分析与复现、固件解密。

## 适合人群

- 想入门物联网安全 / 固件逆向的安全学习者
- 有 Linux 与 C 语言基础、准备学习 PWN 与固件的 CTF 选手
- 希望了解固件分析方法与仿真工具链的安全从业者

## 学习路线

1. **逆向基础** —— 掌握 ARM / MIPS 汇编与 IDA 工具，为固件逆向打基础
2. **PWN 基础** —— 理解内存布局与栈溢出利用，熟练使用 gdb、pwntools
3. **固件安全** —— 综合实战：固件获取 → 分析 → 仿真 → 调试 → 漏洞分析 → 解密

## 内容

### 逆向基础

![IDA 流程图视图](逆向基础/images/1720957133108-4a4837b2-e4e3-43cb-8b2a-75dd2fd0f7be.png)

- [课时一：ARM寄存器与汇编详解](逆向基础/课时一：ARM寄存器与汇编详解.md) —— ARM 工作模式、寄存器、三级流水线、ARM/Thumb 指令集，交叉编译 + QEMU 运行
- [课时二：MIPS寄存器与汇编详解](逆向基础/课时二：MIPS寄存器与汇编详解.md) —— MIPS 寄存器、寻址方式、指令格式与常用汇编指令，Mars / QEMU 实战
- [课时三：IDA工具使用详解](逆向基础/课时三：IDA工具使用详解.md) —— 编译与反编译基础、IDA 常用快捷键与窗口、远程调试与脚本

### PWN 基础

![Linux 内存布局](PWN基础/images/1721220999811-792d0d58-a614-4e73-a2b1-789b09073676.png)

- [课时一：PWN基础与环境搭建](PWN基础/课时一：PWN基础与环境搭建.md) —— 常见 PWN 漏洞、Linux 内存布局、经典栈溢出（ret2text / ret2shellcode / ret2syscall / ret2libc）、环境搭建
- [课时二：PWN常用工具详解](PWN基础/课时二：PWN常用工具详解.md) —— gdb / gdb-multiarch 远程调试（qemu + gef），pwntools 常用模块（tubes、asm、shellcraft、ELF、ROP）

### 固件安全

![QEMU 仿真运行 Tenda AC15 固件](固件安全/images/1723366584350-bf8c2e9d-50de-43b0-9f7e-b2aceadc84b4.png)

- [课时一：固件调试与漏洞分析](固件安全/课时一：固件调试与漏洞分析.md) —— Tenda AC15 固件提取、IDA Patch 修改 httpd、QEMU 系统仿真、gdbserver 远程调试、formsetUsbUnload 命令注入漏洞复现
- [课时二：固件安全研究总结](固件安全/课时二：固件安全研究总结.md) —— 固件获取（官网 / 调试接口 / Flash 等）→ 分析（binwalk / firmware-mod-kit / firmwalker / FirmAE）→ 仿真（QEMU / FirmAE / FAT）→ 漏洞分析与利用（Cisco CVE-2021-1414）→ 漏洞挖掘思路 → 固件解密（DIR-878 / Linksys EA6100）

## 仓库结构

```text
.
├── 逆向基础/     ARM / MIPS 汇编与 IDA 工具
├── PWN基础/      栈溢出利用、gdb 与 pwntools
├── 固件安全/     固件调试实战与固件安全研究总结
└── README.md
```

每个模块目录下为 `课时N：标题.md` 笔记文件及对应的 `images/` 截图目录。

## 涉及工具

| 方向 | 工具 |
| --- | --- |
| 逆向与调试 | IDA Pro、gdb、gdb-multiarch、pwndbg、gef、checksec |
| 汇编与仿真 | QEMU（user / system 模式）、Keil uVision、Mars、ARM / MIPS 交叉编译工具链 |
| 漏洞利用 | pwntools、ROPgadget、ropper |
| 固件分析 | binwalk、firmware-mod-kit、firmwalker、FirmAE、firmware-analysis-toolkit（FAT） |

## 环境准备

- **汇编与仿真**：QEMU 及 ARM / MIPS / MIPSel 交叉编译工具链（Keil uVision、Mars 可选），安装与使用见 [逆向基础 课时一](逆向基础/课时一：ARM寄存器与汇编详解.md)、[课时二](逆向基础/课时二：MIPS寄存器与汇编详解.md)
- **PWN 环境**：pwntools、gdb + gef、gdb-multiarch、ROPgadget、ropper，安装步骤见 [PWN基础/课时一：PWN基础与环境搭建](PWN基础/课时一：PWN基础与环境搭建.md)
- **固件分析**：binwalk、firmware-mod-kit、firmwalker、FirmAE、firmware-analysis-toolkit（FAT），安装与用法见 [固件安全/课时二：固件安全研究总结](固件安全/课时二：固件安全研究总结.md)

## 许可协议

本项目采用 [MITNC-1.1（MIT + No Capture License）](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE) 协议，全文见 [LICENSE](LICENSE)。

- 除“排除方”（Excluded Party）外，任何人都可以自由使用、修改、分发和商用本项目内容（NC = No Capture，并非 NonCommercial）。
- 协议按行为界定排除方：对公众限制 AI 研究却对内部模型不设限、或 VIP 门控前沿模型的 AI 机构；完整定义与例外条款见 LICENSE 第 2 条。
- 这是 source-available（源代码可用）协议而非 OSI 开源协议，GitHub 会显示为 `Other`，SPDX 标识为 `LicenseRef-MITNC-1.1`。

## 免责声明

本仓库内容仅供网络安全学习、CTF 竞赛与授权测试使用。请勿将其中技术用于任何未授权的真实设备或网络，由此产生的一切后果由使用者自行承担。
