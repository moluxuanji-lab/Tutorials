Arm GNU 工具链教程
==================

.. meta::
   :summary: 从第一个 Cortex-M 目标文件，学到构建流程、符号与重定位。
   :group: 入门

想弄清固件是怎样从 C 文件变成镜像的，可以先熟悉 Arm GNU 工具链。不要求有开发板：你会用一组小程序逐步生成目标文件、读链接布局、核对镜像，并找回地址对应的源码行。全课共 10 章。

课程路线
--------

* 入门与构建基础：用 GCC 从源码得到 Cortex-M 目标文件，检查预处理、依赖、汇编、符号和重定位。
* 链接与镜像：用链接脚本放置代码与数据，理解复位入口，结合 map、ELF 和 BIN 核对空间。
* 验证与交付：用 GNU Make 重放构建，用符号和行号排查问题，最后从空目录跑完一套验收。

第一次学习建议从第 1 章开始。第 5–10 章共用一个练习目录，顺序完成更容易对照产物。

.. note::

   示例使用 ``arm-none-eabi`` 交叉工具链，覆盖构建和镜像静态检查，没有进行仿真或实板验证。查命令时可按 ``Ctrl + K`` 搜索，代码块可一键复制。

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
