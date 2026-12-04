链接映射、ELF 与 BIN
================================================================

.. meta::
   :summary: 用三份产物回答段在哪里、占在哪里、最后有哪些字节被放进镜像。
   :group: 链接与镜像

别用 ELF 文件大小估计固件体积。ELF 可以存节表、符号表和调试信息；裸 BIN 只提供数据，没有 ELF 的入口、段表或装载地址元数据，不能凭文件猜从哪烧。

查看链接与镜像产物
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

初值在镜像中的位置
----------------------------------------------------------------

本例的 BIN 从 ``.vectors`` 的 LMA 开始。因此 ``.data`` 的 LMA 减去该起点，
再加上 ``seed`` 在 ``.data`` 内的偏移，就是要读取的 BIN 位置：

.. code-block:: bash

   (
     set -euo pipefail
     sections=$(arm-none-eabi-objdump -h build/demo.elf)
     read -r data_vma data_lma < <(awk '$2 == ".data" {print $4, $5}' <<<"$sections")
     image_lma=$(awk '$2 == ".vectors" {print $5}' <<<"$sections")
     seed_vma=$(arm-none-eabi-nm --defined-only build/demo.elf | awk '$3 == "seed" {print $1}')
     offset=$((16#$data_lma - 16#$image_lma + 16#$seed_vma - 16#$data_vma))
     printf 'seed offset=%d\n' "$offset"
     od -An -v -tx1 -j "$offset" -N 4 build/demo.bin
   )

本例偏移为 92，四个字节是 ``11 00 00 00``，按小端解读等于 17。
换布局时重新计算，不把本例的偏移或起始 LMA 套到别的镜像上。
