ELF 符号与源码定位
================================================================

.. meta::
   :summary: 给一个目标地址找回源码；区分剥离调试信息和代码内容变化。
   :group: 验证与交付

用 ELF 中的符号和调试信息可以将指令地址对应到源码行。先核对 ELF 与被分析程序是否来自同一次构建；用错版本也可能返回行号。本章只做静态分析，不连接调试器。

从符号找到一行
----------------------------------------------------------------

.. code-block:: bash

   addr=$(arm-none-eabi-nm -n build/demo.elf |
       awk '$3 == "demo_main" { print "0x" $1 }')
   test -n "$addr"
   arm-none-eabi-addr2line -e build/demo.elf -f "$addr"
   arm-none-eabi-objdump -d --disassemble=demo_main build/demo.elf

在同一目录按前章步骤构建，地址映射显示 ``demo_main`` 和本地的 ``app.c:8``。优化可能合并、内联或重排指令；源码行是调试信息映射，不是一条语句一条指令。

缺少调试信息时的定位结果
----------------------------------------------------------------

.. code-block:: bash

   arm-none-eabi-objcopy --strip-debug build/demo.elf build/demo-no-debug.elf
   arm-none-eabi-addr2line -e build/demo-no-debug.elf -f "$addr"
   arm-none-eabi-objcopy -O binary build/demo-no-debug.elf build/demo-no-debug.bin
   cmp build/demo.bin build/demo-no-debug.bin

该例剥离后仍能解析函数名，但源文件和行号变成 ``??:?``；BIN 仍完全相同。故障排查至少归档对应的原始 ELF、map 和 BIN 哈希。不要假定任何真实崩溃现场已有可直接传给 addr2line 的准确地址。
