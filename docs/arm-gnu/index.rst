Arm GNU 工具链教程
==================

.. meta::
   :summary: 从第一个 Cortex-M 目标文件，学到构建流程、符号与重定位。
   :group: 入门

这门课用 ``arm-none-eabi`` 工具链学习嵌入式构建。先看 C 源码如何变成
ARM 目标文件，再逐步读懂预处理、编译、汇编和链接的产物。

本期已整理前四章，覆盖预处理、依赖、优化观察与部分链接；完整链接、启动和调试章节仍在编写。
目标文件验证不等于完整固件构建或实板验证。

.. toctree::
   :maxdepth: 2

   first-object
   preprocessing-dependencies
   compiler-assembler-optimization
   symbols-and-partial-link
