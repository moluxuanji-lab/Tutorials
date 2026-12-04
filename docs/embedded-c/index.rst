嵌入式 C 语言教程
==================

.. meta::
   :summary: 用实测例子从 C11 基础过渡到 MCU 编程。
   :group: 入门

想从 C 语言过渡到微控制器开发，先从电脑能运行的程序练起。本教程共 19 章，按「入门 → 语言基础 → 数据和模块 → 目标端 → 工程实践」组织。会跟着同一类采样例子练习数据组织、计时、队列和帧编解码，最后完成一个采样记录器。

课程路线
--------

* 语言基础：类型与转换、表达式和未定义行为、控制流和函数、指针、数组与字符串。
* 数据和模块：结构体与对齐、存储期与链接、位操作、预处理、多文件构建。
* 目标端：寄存器语义、帧格式、独立执行环境与启动、并发和中断。
* 工程实践：有界内存、定点与计时、驱动回调和状态机、宿主测试、故障定位与综合项目。

初学者从第 1 章顺序练；已经会用 C 写小程序，可先复习指针、数组和多文件构建，再从第 11 章进入嵌入式主题。

.. note::

   语言部分参考菜鸟教程的主题顺序，技术依据见 WG14 C11 草案及各章的工具链官方文档；源码与练习为原创。电脑上运行、交叉编译产物检查和实板验证是不同结果，每章会说明实际做过哪一项。查命令时可按 ``Ctrl + K`` 搜索，代码块可一键复制。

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
