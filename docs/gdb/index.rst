GDB 调试教程
========================

.. meta::
   :group: 入门
   :summary: 围绕同一个自有 C11 程序练习断点、观察点、栈、优化调试、批处理和源码路径映射。

当程序输出不符合预期，可以用 GDB 停在一条语句或一次调用上，查看当时的参数与状态。本教程共 8 章，从本地的阈值统计程序起步，不需要连接 MCU 或附加到外部进程。

课程路线
--------

* 入门：构建一份带有调试信息的程序，建立第一次 GDB 会话。
* 现场观察：用断点、单步、观察点与调用栈缩小排查范围。
* 工程实践：区分优化与符号，保存可重放的命令，处理调试信息中的另一个源码路径。
* 综合练习：定位恰好等于阈值时漏计的一条数据，再用正常与边界输入验证修复。

刚接触 GDB，从第 1 章开始；已经会单步调试，可先看第 5 章的优化和符号，再进入批处理与源码路径映射。

.. note::

   Debian 13 的 GCC 14.2 / GDB 16.3 已验证示例和静态符号；Windows MinGW GCC 15.1 / GDB 16.2 已验证本机动态调试。Linux 云端不允许动态追踪自有程序，不能把 Windows 验证写成 Linux 验证；第 7 章源码路径映射不需要进程追踪，已在 Debian 实测。查命令时可按 ``Ctrl + K`` 搜索，代码块可一键复制。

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
