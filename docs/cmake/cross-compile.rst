CMake 跨平台与交叉编译
======================

.. meta::
   :group: 进阶
   :summary: 用同一份 CMakeLists 适配多平台，并通过工具链文件交叉编译到 ARM、嵌入式或 Windows 目标。

CMake 的跨平台能力分两个层次：**同一份代码在不同平台各自原生构建**（各选各的生成器与编译器），以及 **在一台机器上为另一个平台构建**（交叉编译，靠工具链文件）。本章覆盖这两个场景。

一、跨平台编写要点
------------------

条件分支集中处理平台差异，其余代码平台无关：

.. code-block:: cmake

   if(WIN32)
       target_compile_definitions(demo PRIVATE OS_WINDOWS=1)
   elseif(APPLE)
       target_compile_definitions(demo PRIVATE OS_MACOS=1)
   elseif(UNIX)
       target_compile_definitions(demo PRIVATE OS_LINUX=1)
   endif()

.. csv-table:: 平台与编译器判断变量
   :header: "变量", "含义"

   "WIN32", "Windows 平台（包括 64 位）"
   "UNIX", "UNIX 类平台（含 Linux 与 macOS）"
   "APPLE", "macOS（Darwin）"
   "MSVC", "编译器是 MSVC 及其兼容模拟器"
   "MINGW", "编译器是 MinGW GCC"
   "CMAKE_SYSTEM_NAME", "目标系统名：Windows / Linux / Darwin / Android …"
   "CMAKE_SYSTEM_PROCESSOR", "目标处理器架构：x86_64 / aarch64 / arm …"

注意事项：

* 路径统一使用正斜杠 ``/``，CMake 在 Windows 上会自动转换。
* 严格区分 ``CMAKE_SOURCE_DIR``（不随调用位置变化）与 ``CMAKE_CURRENT_SOURCE_DIR``。
* 不要硬编码可执行文件扩展名，用 ``$<TARGET_FILE:xxx>`` 取产物路径。

二、多平台构建实践
------------------

同一份 CMakeLists，在不同平台用不同生成器，命令保持一致：

.. code-block:: bash

   # Windows + MSVC
   cmake -S . -B build -G "Visual Studio 17 2022"
   cmake --build build --config Release

   # Windows + MinGW
   cmake -S . -B build -G Ninja
   cmake --build build

   # Linux / macOS
   cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
   cmake --build build

CI 里的推荐姿势：把平台差异收进 **预设**（见 “CMake 预设与工作流” 一章），CI 只需要 ``cmake --preset linux-release``。

三、工具链文件
--------------

交叉编译的核心是 **工具链文件**（``*.cmake``），在配置阶段通过 ``-DCMAKE_TOOLCHAIN_FILE`` 传入，它告诉 CMake “目标平台是什么、用哪个编译器”：

.. code-block:: cmake

   # toolchain-arm-linux.cmake —— 目标：Linux ARM64
   set(CMAKE_SYSTEM_NAME Linux)          # 必须最先设置
   set(CMAKE_SYSTEM_PROCESSOR aarch64)

   set(CMAKE_C_COMPILER   aarch64-linux-gnu-gcc)
   set(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++)

   set(CMAKE_FIND_ROOT_PATH /usr/aarch64-linux-gnu)
   set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)   # 不在目标根里找宿主工具
   set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)    # 只在目标根里找库
   set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
   set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)

.. csv-table:: 工具链文件核心变量
   :header: "变量", "作用"

   "CMAKE_SYSTEM_NAME", "目标系统，设置后进入交叉编译模式"
   "CMAKE_SYSTEM_PROCESSOR", "目标架构"
   "CMAKE_C_COMPILER / CMAKE_CXX_COMPILER", "交叉编译器可执行文件"
   "CMAKE_FIND_ROOT_PATH", "目标平台库与头文件的根目录列表"
   "CMAKE_FIND_ROOT_PATH_MODE_*", "控制 find_program/find_library/find_path 的搜索范围"

关键语义：设置 ``CMAKE_SYSTEM_NAME`` 后，``WIN32``/``UNIX``/``APPLE`` 等平台变量反映的是 **目标平台** 而非宿主机。

使用方式：

.. code-block:: bash

   cmake -S . -B build-arm \
       -DCMAKE_TOOLCHAIN_FILE=../toolchain-arm-linux.cmake \
       -DCMAKE_BUILD_TYPE=Release
   cmake --build build-arm

.. warning::

   工具链文件应在全新构建目录中使用；切换工具链必须换目录，否则缓存里的宿主编译器会继续生效。vcpkg、Qt 官方等发行的工具链文件也是通过同一个变量接入的。

四、常见交叉编译目标
--------------------

.. csv-table::
   :header: "目标", "工具链要点"

   "Linux ARM64", "aarch64-linux-gnu-gcc；Ubuntu 直接 apt 安装该包"
   "Linux ARM32", "arm-linux-gnueabihf-gcc；注意浮点 ABI 与目标一致性"
   "嵌入式 bare-metal", "CMAKE_SYSTEM_NAME Generic；指定 arm-none-eabi-gcc 与链接脚本"
   "Android", "Android NDK 自带 build/cmake/android.toolchain.cmake，配 ANDROID_ABI"
   "从 Linux 编 Windows", "mingw-w64 交叉套件；CMAKE_SYSTEM_NAME Windows"

Android 是典型的 “发行方提供工具链文件” 场景：

.. code-block:: bash

   cmake -S . -B build-android \
       -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake \
       -DANDROID_ABI=arm64-v8a \
       -DANDROID_PLATFORM=android-24
   cmake --build build-android

五、验证产物架构
----------------

交叉编译完成后确认产物架构是否符合预期：

.. code-block:: bash

   file build-arm/demo
   # demo: ELF 64-bit LSB executable, ARM aarch64, ... statically linked

Windows 上 MinGW 交叉产物可用 ``objdump -f`` 查看：

.. code-block:: bash

   objdump -f build-arm/demo | grep architecture

六、练习任务
------------

任务 1：为项目增加平台条件编译，输出平台标识

.. code-block:: cpp

   // src/main.cpp
   #include <iostream>
   int main() {
   #if defined(OS_WINDOWS)
       std::cout << "Windows" << std::endl;
   #elif defined(OS_LINUX)
       std::cout << "Linux" << std::endl;
   #else
       std::cout << "other" << std::endl;
   #endif
   }

任务 2：编写一个 ``toolchain-arm-linux.cmake`` 并在虚拟机或 CI 中实际交叉编译

任务 3：把两个平台的构建命令封装进 ``CMakePresets.json``，用 ``--preset`` 一键切换
