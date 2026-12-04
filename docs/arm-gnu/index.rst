Arm GNU 工具链教程
==================

.. meta::
   :summary: 从第一个 Cortex-M 目标文件，学到构建流程、符号与重定位。
   :group: 入门

这门课用 ``arm-none-eabi`` 工具链学习嵌入式构建。先看 C 源码如何变成
ARM 目标文件，再逐步读懂预处理、编译、汇编和链接的产物。

全课共十章，从目标对象、预处理和部分链接出发，逐步完成链接布局、复位例程、镜像核对、增量构建和静态排障，最后在空目录重放综合实验。
示例验证覆盖交叉工具链和镜像静态检查，不代表仿真运行或实板验证。

.. toctree::
   :maxdepth: 2

   first-object
   preprocessing-dependencies
   compiler-assembler-optimization
   symbols-and-partial-link
   linker-script-memory-layout
   cortex-m-reset-startup
   map-elf-binary
   reproducible-make
   elf-dwarf-diagnostics
   capstone-build-acceptance
