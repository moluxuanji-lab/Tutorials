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
* 目标端：独立执行环境、启动流程、寄存器映射、并发与中断、可移植性。
* 工程实践：宿主单测、调试、故障定位与综合项目。

本期已整理前十章，覆盖语言基础、数据组织和多文件构建；目标端与工程实践章节仍在编写。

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
