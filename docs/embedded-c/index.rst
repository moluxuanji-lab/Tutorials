嵌入式 C 语言教程
==================

.. meta::
   :summary: 用实测例子从 C11 基础过渡到 MCU 编程。
   :group: 入门

这门课从电脑上的 C 程序起步，再把语言知识迁移到 MCU。
电脑上能编译运行、生成了目标对象、通过了实板验证，是三个不同结论。

课程路线
--------

* 语言基础：类型与转换、表达式和未定义行为、控制流和函数、指针、数组与字符串。
* 数据和模块：结构体与对齐、存储期与链接、位操作、预处理、多文件构建。
* 目标端：寄存器语义、帧格式、独立执行环境与启动、并发和中断。
* 工程实践：有界内存、定点与计时、驱动回调和状态机、宿主测试、故障定位与综合项目。

全课共 19 章，先阅读第 1–10 章，再学目标端语义与工程实践。终章将前面的时序、队列和协议组合成一个可验收的采样记录器。

语言部分参照菜鸟教程的主题顺序组织，规则以 WG14 C11 草案和各章注明的工具链原始文档为准。源码与练习为本教程编写。示例注明实测的平台；主机运行、ELF 检查和实板结果各自记录。

.. toctree::
   :maxdepth: 2

   first-program
   integer-types
   expressions
   control-flow-functions
   pointers
   arrays-strings-lifetime
   structures-unions-alignment
   scope-linkage-headers
   bits-and-masks
   preprocessor-and-macros
   volatile-and-mmio
   byte-order-and-frames
   freestanding-startup-and-elf
   interrupts-and-atomics
   bounded-rings
   fixed-point-and-ticks
   driver-callback-state-machine
   host-tests-and-debugging
   capstone-sample-recorder
