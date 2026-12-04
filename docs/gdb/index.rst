GDB 调试教程
========================

.. meta::
   :group: 入门
   :summary: 围绕同一个自有 C11 程序练习断点、观察点、栈、优化调试、批处理和源码路径映射。

这门课回答“程序这一次实际走到哪、参数和变量是什么”。Arm GNU 工具链教程侧重怎样构建和检查目标文件；这里从已有的可执行程序出发，不需要接触 MCU 或外部进程。路线由一个阈值统计例子串起来，最后独立诊断一次常见的边界计算偏差。

.. note::

   Debian 13 的 GCC 14.2 / GDB 16.3 已验证示例和静态符号；Windows MinGW GCC 15.1 / GDB 16.2 已验证本机动态调试。Linux 云端不允许动态追踪自有程序，不能把 Windows 验证写成 Linux 验证；第 7 章源码路径映射不需要进程追踪，已在 Debian 实测。

.. toctree::
   :maxdepth: 1

   first-session
   breakpoints-stepping
   watchpoints
   stack-variables
   symbols-optimized
   batch-checks
   source-path-mapping
   threshold-lab
