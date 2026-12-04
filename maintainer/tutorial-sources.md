# 教程来源索引

此文件供仓库维护者核对课程资料。菜鸟教程只用于参考入门主题顺序，语言与工具的细节以列出的原始文档为准；课程示例各章注明实际验证范围。此文件不随站点部署。

## 嵌入式 C

### 1. 编译并运行第一个 C 程序

[章节源码](../docs/embedded-c/first-program.rst)

* [菜鸟教程：C 程序结构](https://www.runoob.com/cprogramming/c-program-structure.html)（入门顺序参考，示例重新编写）
* [WG14 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)（第 4 节、5.1.2 节、7.21 节）
* [GCC C 方言选项](https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html)
* [GCC 输出与编译阶段选项](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html)

### 2. 整数类型、范围与转换

[章节源码](../docs/embedded-c/integer-types.rst)

- [WG14 N1570：C11 公开草案](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)（6.2.5、6.3.1.1、6.3.1.3、6.5 第 5 段、7.20.1.1、7.21.6.1）。

### 3. 表达式、优先级与短路求值

[章节源码](../docs/embedded-c/expressions.rst)

- [WG14 N1570：C11 公开草案](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)（6.5 第 3 段、6.5.2.2 第 10 段、6.5.5 第 6 段、6.5.13 第 4 段）。

### 4. 控制流与函数

[章节源码](../docs/embedded-c/control-flow-functions.rst)

- [WG14 N1570：C11 公开草案](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)（6.2.5 第 9 段、6.5 第 5 段、6.7.6.3、6.8.5.3、6.8.6.4、6.9.1）。

### 5. 指针、空指针与对象生命周期

[章节源码](../docs/embedded-c/pointers.rst)

- [WG14 N1570：C11 公开草案](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)（6.2.4 第 2 段、6.3.2.3 第 3 段、6.5.2.2、6.5.3.2、6.9.1、7.21.6.1）。

### 6. 数组、字符串与生命周期

[章节源码](../docs/embedded-c/arrays-strings-lifetime.rst)

- 目录参照：[菜鸟教程：数组](https://www.runoob.com/cprogramming/c-arrays.html)、[字符串](https://www.runoob.com/cprogramming/c-strings.html)。
- 语言定义：[WG14 C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)，§6.2.4、§6.4.5、§6.7.6.3、§7.1.1、§7.24。
- 编译器诊断：[GCC 警告选项](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html) 中的 ``-Wsizeof-array-argument``。本例是主机上的内存实验，无硬件或字符编码转换。

### 7. 结构体、联合体与对齐

[章节源码](../docs/embedded-c/structures-unions-alignment.rst)

- 目录参照：[菜鸟教程：结构体](https://www.runoob.com/cprogramming/c-structures.html)、[共用体](https://www.runoob.com/cprogramming/c-unions.html)。
- 语言定义：[WG14 C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)，§6.2.8、§6.5.3.4、§6.7.2.1、§7.19、§7.20.1.1。
- 实现边界：[GCC 的结构体、联合体、枚举与位域说明](https://gcc.gnu.org/onlinedocs/gcc/Structures-unions-enumerations-and-bit-fields-implementation.html)。只验证了主机内存和输出，不宣称测试了目标 ABI。

### 8. 作用域、链接与头文件

[章节源码](../docs/embedded-c/scope-linkage-headers.rst)

- 目录参照：[菜鸟教程：作用域规则](https://m.runoob.com/cprogramming/c-scope-rules.html)、[头文件](https://www.runoob.com/cprogramming/c-header-files.html)。
- 语言定义：[WG14 C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)，§6.2.1、§6.2.2、§6.2.4、§6.9.2、§6.10.2。
- 工具说明：[GCC 头文件保护](https://gcc.gnu.org/onlinedocs/cpp/Once-Only-Headers.html)、[GCC 编译阶段选项](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html)。

### 9. 位运算与掩码

[章节源码](../docs/embedded-c/bits-and-masks.rst)

- 目录参照：[菜鸟教程：C 运算符](https://www.runoob.com/cprogramming/c-operators.html) 的位运算部分。
- 语言定义：[WG14 C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)，§5.2.4.2.1、§6.3.1.1、§6.5.3.3 第 4 段、§6.5.7、§6.5.10–6.5.12。
- 实现与标准的区别：[GCC 整数行为说明](https://gcc.gnu.org/onlinedocs/gcc/Integers-implementation.html)。这里只验证数据变换，不将普通变量读改写等同于外设寄存器操作。

### 10. 预处理、条件编译与宏

[章节源码](../docs/embedded-c/preprocessor-and-macros.rst)

- 目录参照：[菜鸟教程：C 预处理器](https://www.runoob.com/cprogramming/c-preprocessors.html)。
- 语言定义：[WG14 C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)，§6.7.4、§6.10.1、§6.10.3、§6.10.5。
- GCC 实务：[条件表达式](https://gcc.gnu.org/onlinedocs/cpp/If.html)、[宏的常见陷阱](https://gcc.gnu.org/onlinedocs/cpp/Macro-Pitfalls.html)。实验只比较主机生成的两个程序和一次预期诊断。

### 11. volatile 与内存映射 I/O

[章节源码](../docs/embedded-c/volatile-and-mmio.rst)

- [WG14 C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)，§5.1.2.3、§6.7.3。原子和中断边界在后续章节说明。
- [GCC：Volatiles](https://gcc.gnu.org/onlinedocs/gcc/Volatiles.html)，尤其是 volatile 不能排序普通内存访问的说明。

### 12. 字节序与定长帧编解码

[章节源码](../docs/embedded-c/byte-order-and-frames.rst)

- [WG14 C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)：§6.3.1.1、§6.3.1.3、§6.3.2.3 ¶7、§6.5 ¶7、§6.5.7、§7.20.1.1。

### 13. 独立执行环境、启动与 ELF

[章节源码](../docs/embedded-c/freestanding-startup-and-elf.rst)

- [WG14 C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)，§4、§5.1.2、§5.1.2.1、§6.7.9 ¶10。
- [GCC：Standards](https://gcc.gnu.org/onlinedocs/gcc/Standards.html)；GNU ld [Entry Point](https://sourceware.org/binutils/docs/ld/Entry-Point.html) 和 [Output Section LMA](https://sourceware.org/binutils/docs/ld/Output-Section-LMA.html)。

### 14. 中断、并发与原子交接

[章节源码](../docs/embedded-c/interrupts-and-atomics.rst)

- [WG14 C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)，§5.1.2.4、§6.2.4、§7.17.3、§7.17.5、§7.26.5。

### 15. 环形队列

[章节源码](../docs/embedded-c/bounded-rings.rst)

- 目录参照：[菜鸟教程：C 数组](https://m.runoob.com/cprogramming/c-arrays.html)。
- 语言定义：[WG14 C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)，§6.2.4（存储期）、§6.5.2.1（下标）、§6.5.5（取余）、§6.7.9（初始化）。

### 16. 定点量与回绕计时

[章节源码](../docs/embedded-c/fixed-point-and-ticks.rst)

- 目录参照：[菜鸟教程：C 运算符](https://m.runoob.com/cprogramming/c-operators.html)。
- 语言定义：[WG14 C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)，§6.2.5、§6.3.1.1、§6.3.1.3、§6.5.5、§7.8、§7.20.1.1。

### 17. 驱动接口与状态机

[章节源码](../docs/embedded-c/driver-callback-state-machine.rst)

- 目录参照：[菜鸟教程：C 函数指针与回调函数](https://m.runoob.com/cprogramming/c-fun-pointer-callback.html)。
- 语言定义：[WG14 C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)，§6.2.4、§6.3.2.3、§6.5.2.2、§6.8.4.2；这些条款说明生命周期、指针转换、调用和分支语义，状态转移规则是本例自己的设计。

### 18. 宿主测试与调试

[章节源码](../docs/embedded-c/host-tests-and-debugging.rst)

- [GNU binutils：nm](https://sourceware.org/binutils/docs/binutils/nm.html)、[addr2line](https://sourceware.org/binutils/docs/binutils/addr2line.html)；[GCC：Instrumentation Options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html)。

### 19. 综合项目：采样记录器

[章节源码](../docs/embedded-c/capstone-sample-recorder.rst)

本章综合同课程的帧编解码、定点与回绕计时、驱动状态机三个原创示例；技术依据见以上各章。

## Arm GNU 工具链

### 1. 生成 Cortex-M 目标文件

[章节源码](../docs/arm-gnu/first-object.rst)

* [Arm GNU Toolchain 安装指南](https://learn.arm.com/install-guides/gcc/arm-gnu/)
* [GCC ARM 选项](https://gcc.gnu.org/onlinedocs/gcc/ARM-Options.html)
* [GCC C 方言与独立环境选项](https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html)
* [GCC 编译阶段与输出](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html)
* [GNU readelf](https://sourceware.org/binutils/docs/binutils/readelf.html)、[GNU nm](https://sourceware.org/binutils/docs/binutils/nm.html)、[GNU objdump](https://sourceware.org/binutils/docs/binutils/objdump.html)

### 2. 预处理与头文件依赖

[章节源码](../docs/arm-gnu/preprocessing-dependencies.rst)

- C11 规则：[WG14 草案 N1570，6.10.1、6.10.2、6.10.3、6.10.5](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)。
- 选项语义：[GCC 14.2：预处理器选项](https://gcc.gnu.org/onlinedocs/gcc-14.2.0/gcc/Preprocessor-Options.html)；[GNU Make：代替执行的选项](https://www.gnu.org/software/make/manual/make.html#Instead-of-Execution)。
- 入门延伸：[菜鸟教程：C 预处理器](https://www.runoob.com/cprogramming/c-preprocessors.html)。这一章的配置和依赖实验是独立示例。

### 3. 编译、汇编与优化

[章节源码](../docs/arm-gnu/compiler-assembler-optimization.rst)

- 阶段和文件后缀：[GCC 14.2：Overall Options](https://gcc.gnu.org/onlinedocs/gcc-14.2.0/gcc/Overall-Options.html)；[Arm 目标选项](https://gcc.gnu.org/onlinedocs/gcc-14.2.0/gcc/ARM-Options.html)。
- 优化语义：[GCC 14.2：Optimize Options](https://gcc.gnu.org/onlinedocs/gcc-14.2.0/gcc/Optimize-Options.html)。
- 查证工具：[GNU nm](https://sourceware.org/binutils/docs/binutils/nm.html)；[GNU objdump 2.44](https://sourceware.org/binutils/docs-2.44/binutils/objdump.html)。

### 4. 符号、重定位与部分链接

[章节源码](../docs/arm-gnu/symbols-and-partial-link.rst)

- [GNU nm：符号字母和筛选选项](https://sourceware.org/binutils/docs/binutils/nm.html)；[GNU readelf 2.44](https://sourceware.org/binutils/docs-2.44/binutils/readelf.html)。
- [GNU ld 2.44：-r / --relocatable](https://sourceware.org/binutils/docs-2.44/ld/Options.html)；[Arm 官方 ELF32 ABI：重定位类型](https://github.com/ARM-software/abi-aa/blob/main/aaelf32/aaelf32.rst)。
- [WG14 草案 N1570：6.2.2 标识符的链接、6.2.7 兼容类型](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)。

### 5. 链接脚本与内存布局

[章节源码](../docs/arm-gnu/linker-script-memory-layout.rst)

* [GNU ld：MEMORY](https://sourceware.org/binutils/docs/ld/MEMORY.html)
* [GNU ld：Output Section LMA](https://sourceware.org/binutils/docs/ld/Output-Section-LMA.html)
* [GNU ld：KEEP](https://sourceware.org/binutils/docs/ld/Input-Section-Keep.html)

### 6. Cortex-M 复位与启动

[章节源码](../docs/arm-gnu/cortex-m-reset-startup.rst)

* [Arm CMSIS-Core：启动文件](https://arm-software.github.io/CMSIS_6/latest/Core/startup_c_pg.html)
* [GNU ld：ELF Entry Point](https://sourceware.org/binutils/docs/ld/Entry-Point.html)

### 7. 链接映射、ELF 与 BIN

[章节源码](../docs/arm-gnu/map-elf-binary.rst)

* [GNU ld：map 和内存用量选项](https://sourceware.org/binutils/docs/ld/Options.html)
* [GNU objcopy：原始二进制镜像](https://sourceware.org/binutils/docs/binutils/objcopy.html)
* [GNU readelf](https://sourceware.org/binutils/docs/binutils/readelf.html)

### 8. GNU Make 增量构建

[章节源码](../docs/arm-gnu/reproducible-make.rst)

* [GNU Make：分组目标](https://www.gnu.org/software/make/manual/html_node/Multiple-Targets.html)
* [GCC：依赖生成选项](https://gcc.gnu.org/onlinedocs/gcc/Preprocessor-Options.html)

### 9. ELF 符号与源码定位

[章节源码](../docs/arm-gnu/elf-dwarf-diagnostics.rst)

* [GNU addr2line](https://sourceware.org/binutils/docs/binutils/addr2line.html)
* [GNU objcopy](https://sourceware.org/binutils/docs/binutils/objcopy.html)
* [GCC：调试选项](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html)

### 10. 综合练习：构建与检查固件镜像

[章节源码](../docs/arm-gnu/capstone-build-acceptance.rst)

* [GNU ld：ASSERT 等脚本命令](https://sourceware.org/binutils/docs/ld/Miscellaneous-Commands.html)
* [Arm CMSIS-Core：设备启动](https://arm-software.github.io/CMSIS_6/latest/Core/startup_c_pg.html)

## GDB 调试

### 1. GDB 基本使用

[章节源码](../docs/gdb/first-session.rst)

- 入门延伸：[菜鸟教程：Linux gdb 命令](https://www.runoob.com/linux/linux-comm-gdb.html)；本课程的程序和步骤为独立示例。
- 官方依据：[GNU GDB：Starting your Program](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Starting.html)、[GNU GDB：Mode Options](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Mode-Options.html)、[GNU GDB 下载与当前稳定版](https://www.sourceware.org/gdb/download/)。

### 2. GDB 断点与单步

[章节源码](../docs/gdb/breakpoints-stepping.rst)

- [GNU GDB：Setting Breakpoints](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Set-Breaks.html)、[Break Conditions](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Conditions.html)、[Continuing and Stepping](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Continuing-and-Stepping.html)。

### 3. GDB 观察点

[章节源码](../docs/gdb/watchpoints.rst)

- [GNU GDB：Setting Watchpoints](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Set-Watchpoints.html)、[Convenience Variables](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Convenience-Vars.html)。

### 4. GDB 调用栈与变量

[章节源码](../docs/gdb/stack-variables.rst)

- [GNU GDB：Backtraces](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Backtrace.html)、[Information About a Frame](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Frame-Info.html)、[Examining Memory](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Memory.html)。

### 5. GDB 调试符号与编译优化

[章节源码](../docs/gdb/symbols-optimized.rst)

- [GNU GDB：Debugging Optimized Code](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Optimized-Code.html)、[Separate Debug Files](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Separate-Debug-Files.html)。
- [GCC 14.2：调试选项](https://gcc.gnu.org/onlinedocs/gcc-14.2.0/gcc/Debugging-Options.html)。

### 6. GDB 批处理

[章节源码](../docs/gdb/batch-checks.rst)

- [GNU GDB：Mode Options](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Mode-Options.html)、[Command Files](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Command-Files.html)、[Breakpoint Command Lists](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Break-Commands.html)。

### 7. GDB 源码路径映射

[章节源码](../docs/gdb/source-path-mapping.rst)

- [GNU GDB：Specifying Source Directories](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Source-Path.html)。
- [GCC 14.2：Debugging Options](https://gcc.gnu.org/onlinedocs/gcc-14.2.0/gcc/Debugging-Options.html)。
- [GNU GDB：Using the gdbserver Program](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Server.html)。

### 8. 综合练习：阈值判断错误

[章节源码](../docs/gdb/threshold-lab.rst)

- [GNU GDB：Break Conditions](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Conditions.html)、[Backtraces](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Backtrace.html)。
