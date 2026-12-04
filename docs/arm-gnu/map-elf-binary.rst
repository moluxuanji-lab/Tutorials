用 map、ELF 与 BIN 交叉核对容量
================================================================

.. meta::
   :summary: 用三份产物回答段在哪里、占在哪里、最后有哪些字节被放进镜像。
   :group: 链接与镜像

别用 ELF 文件大小估计固件体积。ELF 可以存节表、符号表和调试信息；裸 BIN 只提供数据，没有 ELF 的入口、段表或装载地址元数据，不能凭文件猜从哪烧。

本章将学习：

* 对照链接 map、ELF 程序头和节表查找段的来源与地址。
* 解释为什么装载镜像、RAM 占用和 ELF 文件大小是三个数字。

四步验收
----------------------------------------------------------------

.. code-block:: bash

   grep -E '^\.(vectors|text|data|bss)[[:space:]]' build/demo.map
   arm-none-eabi-readelf -lW build/demo.elf
   arm-none-eabi-objdump -h build/demo.elf
   arm-none-eabi-objcopy -O binary build/demo.elf build/demo.bin
   wc -c < build/demo.bin

map 给出段、输入文件和部分装载地址；readelf 的程序头展示 ELF 装载段及文件大小和内存大小；objdump 的节表同时展示 VMA/LMA。不要混淆 ELF 的文件偏移和 BIN 偏移。

解释这次构建
----------------------------------------------------------------

该版本链接报告 Flash 96 B、RAM 8 B，BIN 正好 96 B。向量 8 B、代码和常量 84 B、初值 4 B；RAM 的 8 B 来自 DATA 和 BSS 各 4 B，不等于峰值 RAM，链接报告不计随后运行时栈。Flash 扣账包含 ``.data`` 的初值，RAM 扣账包含它的运行时空间。不同工具链、对象顺序、脚本空洞都可能改变数值。

练习：找回 seed
----------------------------------------------------------------

从 map 和符号表找 seed 的 RAM 地址，用 ``data LMA - BIN 起始 LMA + seed VMA - data VMA`` 算镜像偏移。参考偏移 92，结果是小端的 17。

官方参考
----------------------------------------------------------------

* `GNU ld：map 和内存用量选项 <https://sourceware.org/binutils/docs/ld/Options.html>`_
* `GNU objcopy：原始二进制镜像 <https://sourceware.org/binutils/docs/binutils/objcopy.html>`_
* `GNU readelf <https://sourceware.org/binutils/docs/binutils/readelf.html>`_

