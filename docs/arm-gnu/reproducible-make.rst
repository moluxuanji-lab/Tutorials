用 GNU Make 保存可复现构建
================================================================

.. meta::
   :summary: 把命令、依赖、链接映射搬进 Makefile，实测增量和重新生成。
   :group: 验证与交付

手动成功一次不代表下一次能复现。下面把前面命令固化到 GNU Make。示例需要 GNU Make 4.3 或以上（分组目标），配方行保留 Tab。

本章将学习：

* 用一个 Makefile 保存构建命令及依赖，再生成 ELF、map 和 BIN。
* 观察不改文件时的增量构建，并单独请求重建缺失的 map。

建立一次链接、两个产物的规则
----------------------------------------------------------------

文件 ``Makefile``：

.. code-block:: make

   CROSS ?= arm-none-eabi-
   CC := $(CROSS)gcc
   OBJCOPY := $(CROSS)objcopy
   ARCH := -mcpu=cortex-m4 -mthumb
   WARN := -Wall -Wextra -Werror
   CFLAGS := $(ARCH) -ffreestanding -fno-unwind-tables -fno-asynchronous-unwind-tables -ffunction-sections -fdata-sections -g -Og $(WARN)
   LDFLAGS := $(ARCH) -nostdlib -T layout.ld -Wl,--gc-sections,--build-id=none,-Map=build/demo.map,--print-memory-usage
   .DELETE_ON_ERROR:
   .PHONY: all
   all: build/demo.elf build/demo.bin
   build:
   	mkdir -p $@
   build/app.o: app.c | build
   	$(CC) $(CFLAGS) -MMD -MP -c $< -o $@
   build/startup.o: startup.S | build
   	$(CC) $(ARCH) -g -MMD -MP -c $< -o $@
   build/demo.elf build/demo.map &: build/startup.o build/app.o layout.ld
   	$(CC) $(LDFLAGS) build/startup.o build/app.o -o build/demo.elf
   build/demo.bin: build/demo.elf
   	$(OBJCOPY) -O binary $< $@
   -include build/app.d build/startup.d

依赖文件跟踪源文件包含项，链接脚本单独列为输入。ELF/map 是同一条命令生成的两个分组目标，恢复缺失 map 不要求人工删 ELF。当前项目为了观察结果，总是保留 ELF 的调试信息。

新目录重放、增量观察
----------------------------------------------------------------

.. code-block:: bash

   make -B -j4 all
   sha256sum build/demo.bin
   make -j4 all
   make -q all build/demo.map

首次应完成组装和链接，再次无改动应不重跑。若从确实为空的 ``build`` 开始，可以直接 ``make -j4 all``。要单独重建缺失的 map，明确请求 ``make build/demo.map``。

跨机器时固定边界
----------------------------------------------------------------

记录 GCC、Binutils、GNU Make 版本。这里核对同一路径下重复构建的 BIN 哈希，不承诺不同安装目录、版本或宿主机器的 ELF 哈希相同。调试信息可能保留构建路径；修改命令行参数后，应用独立构建目录或强制重建，不指望 Make 感知未列出的环境变化。

官方参考
----------------------------------------------------------------

* `GNU Make：分组目标 <https://www.gnu.org/software/make/manual/html_node/Multiple-Targets.html>`_
* `GCC：依赖生成选项 <https://gcc.gnu.org/onlinedocs/gcc/Preprocessor-Options.html>`_

