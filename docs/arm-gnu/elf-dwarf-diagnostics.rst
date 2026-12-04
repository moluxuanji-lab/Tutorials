ELF 排障：符号、反汇编与源码行
================================================================

.. meta::
   :summary: 给一个目标地址找回源码；区分剥离调试信息和代码内容变化。
   :group: 验证与交付

手上只有一个地址时，先找对构建产物，再谈源码。如果用昨天的 ELF 解今天的地址，有可能得到看起来很可信的错误行。本章只做静态定位，不连接调试器。

本章将学习：

* 用符号和地址找到匹配的源码行，再对照反汇编。
* 比较剥离调试信息前后，分清定位信息与实际镜像字节。

从符号找到一行
----------------------------------------------------------------

.. code-block:: bash

   addr=$(arm-none-eabi-nm -n build/demo.elf |
       awk '$3 == "demo_main" { print "0x" $1 }')
   test -n "$addr"
   arm-none-eabi-addr2line -e build/demo.elf -f "$addr"
   arm-none-eabi-objdump -d --disassemble=demo_main build/demo.elf

在同一目录按前章步骤构建，地址映射显示 ``demo_main`` 和本地的 ``app.c:8``。优化可能合并、内联或重排指令；源码行是调试信息映射，不是一条语句一条指令。

定位失败：先排除缺少调试信息
----------------------------------------------------------------

.. code-block:: bash

   arm-none-eabi-objcopy --strip-debug build/demo.elf build/demo-no-debug.elf
   arm-none-eabi-addr2line -e build/demo-no-debug.elf -f "$addr"
   arm-none-eabi-objcopy -O binary build/demo-no-debug.elf build/demo-no-debug.bin
   cmp build/demo.bin build/demo-no-debug.bin

该例剥离后仍能解析函数名，但源文件和行号变成 ``??:?``；BIN 仍完全相同。故障排查至少归档对应的原始 ELF、map 和 BIN 哈希。不要假定任何真实崩溃现场已有可直接传给 addr2line 的准确地址。

官方参考
----------------------------------------------------------------

* `GNU addr2line <https://sourceware.org/binutils/docs/binutils/addr2line.html>`_
* `GNU objcopy <https://sourceware.org/binutils/docs/binutils/objcopy.html>`_
* `GCC：调试选项 <https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html>`_

