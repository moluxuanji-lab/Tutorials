CMake 开发工具链集成
====================

.. meta::
   :group: 进阶
   :summary: compile_commands.json、静态分析、ccache、Unity Build、预编译头与 LTO，让 CMake 项目接上现代 C++ 开发工具。

代码写完只是开始：编辑器要索引、静态分析要跑、增量编译要快。这一章把 CMake 与周边开发工具的官方集成点一次讲清，全部开关均有可构建示例。

一、compile_commands.json：编辑器索引
-------------------------------------

一条变量生成编译数据库（clangd、ccls、VS Code、Clion 都读它）：

.. code-block:: cmake

   set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

构建目录里出现 ``compile_commands.json``。clangd 会自动在构建目录中查找；不在根目录时复制或软链一份：

.. code-block:: bash

   ln -s build/compile_commands.json .    # Linux/macOS
   copy build\compile_commands.json .     # Windows

单配置生成器支持该开关；Visual Studio / Ninja Multi-Config 需要 ``CMAKE_EXPORT_COMPILE_COMMANDS`` 配合 ``cmake --build build --config ...`` 或用 ``file(GENERATE)`` 从 ``TARGET_COMPILE_COMMANDS`` 派生。

二、静态分析：clang-tidy 与 cppcheck
------------------------------------

Ninja / Makefile 生成器可在编译时顺带跑分析器（工具未安装时该属性静默跳过）：

.. code-block:: cmake

   # 全局
   set(CMAKE_CXX_CLANG_TIDY "clang-tidy;-checks=-*,readability-identifier-naming")

   # 或按目标
   set_target_properties(demo PROPERTIES
       CXX_CLANG_TIDY "clang-tidy;-checks=bugprone-*,performance-*")

.. csv-table::
   :header: "变量 / 属性", "作用"

   "CMAKE_CXX_CLANG_TIDY / <LANG>_CLANG_TIDY", "编译时并行运行 clang-tidy"
   "CMAKE_CXX_CPPCHECK / <LANG>_CPPCHECK", "编译时运行 cppcheck"
   "CMAKE_CXX_INCLUDE_WHAT_YOU_USE", "编译时运行 include-what-you-use"
   "SKIP_LINTING / CMAKE_SKIP_LINTING", "按目标/全局关闭 lint 工具"
   "CMAKE_<LANG>_COMPILER_LAUNCHER", "包装编译器，供 ccache 等使用（下一节）"

三、编译加速：ccache 与并行度
-----------------------------

ccache 通过编译器启动器接入，无需改动构建逻辑：

.. code-block:: cmake

   find_program(CCACHE ccache)
   if(CCACHE)
       set(CMAKE_CXX_COMPILER_LAUNCHER ${CCACHE})
       set(CMAKE_C_COMPILER_LAUNCHER ${CCACHE})
   endif()

.. code-block:: bash

   cmake --build build -j 8        # 并行度
   ccache --show-stats             # 命中率

四、Unity Build：合并编译单元
-----------------------------

把多个 ``.cpp`` 合成大文件一起编译，全量构建显著提速（牺牲一点增量粒度）：

.. code-block:: cmake

   set_target_properties(demo PROPERTIES
       UNITY_BUILD ON
       UNITY_BUILD_BATCH_SIZE 8)     # 每个合批文件的源码上限

合批的副作用：各文件的静态函数、匿名命名空间变量会进入同一个翻译单元，重名即冲突。逐个目标开启、冲突时对个别文件 ``SKIP_UNITY_BUILD_INCLUSION`` 属性排除。

五、预编译头
------------

把稳定的标准库头文件预编译，直接缩短每个文件的解析时间（3.16+）：

.. code-block:: cmake

   target_precompile_headers(demo PRIVATE
       <string>
       <vector>
       <iostream>
   )

生成器会创建 ``cmake_pch.hxx`` 并强制包含，源文件里原有的 ``#include`` 保留不动。第三方高频头、项目公共头都可以放进来；变动频繁的头不要放，否则全量重编。

六、链接期优化：LTO
-------------------

全程序优化需要编译器与链接器同时支持，开启前先探测：

.. code-block:: cmake

   include(CheckIPOSupported)
   check_ipo_supported(RESULT ipo_ok OUTPUT why)
   if(ipo_ok)
       set_target_properties(demo PROPERTIES INTERPROCEDURAL_OPTIMIZATION TRUE)
   endif()
   # 全局开关：-DCMAKE_INTERPROCEDURAL_OPTIMIZATION=TRUE

七、警告与错误策略
------------------

.. code-block:: cmake

   # 3.24+：把编译警告升级为错误（CI 与本地基线）
   set_property(TARGET demo PROPERTY COMPILE_WARNING_AS_ERROR ON)
   # 4.1+：链接警告同理
   set_property(TARGET demo PROPERTY LINK_WARNING_AS_ERROR ON)

.. code-block:: bash

   cmake --build build                       # 警告即错误生效
   cmake --build build --compile-no-warning-as-error   # 临时放开
   cmake -S . -B build -DCMAKE_COLOR_DIAGNOSTICS=ON    # 彩色诊断输出

八、完整可构建示例
------------------

组合以上开关的小工程：

.. code-block:: cmake

   # CMakeLists.txt
   cmake_minimum_required(VERSION 3.20)
   project(devtool LANGUAGES CXX)

   set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

   add_executable(devtool
       src/main.cpp src/util.cpp src/heavy1.cpp src/heavy2.cpp)
   target_include_directories(devtool PRIVATE include)

   target_precompile_headers(devtool PRIVATE
       <string> <vector> <iostream>)

   set_target_properties(devtool PROPERTIES
       UNITY_BUILD ON
       UNITY_BUILD_BATCH_SIZE 4
       COMPILE_WARNING_AS_ERROR ON)

   include(CheckIPOSupported)
   check_ipo_supported(RESULT ipo_ok)
   if(ipo_ok)
       set_property(TARGET devtool PROPERTY INTERPROCEDURAL_OPTIMIZATION TRUE)
   endif()

.. code-block:: cpp

   // include/util.h
   #pragma once
   #include <string>
   std::string tag(const std::string &name);

.. code-block:: cpp

   // src/util.cpp
   #include "util.h"
   std::string tag(const std::string &name) { return "[" + name + "]"; }

.. code-block:: cpp

   // src/heavy1.cpp
   #include <iostream>
   void heavy1() { std::cout << tag("heavy1") << " ok\n"; }

.. code-block:: cpp

   // src/heavy2.cpp
   #include <iostream>
   void heavy2() { std::cout << tag("heavy2") << " ok\n"; }

.. code-block:: cpp

   // src/main.cpp
   #include <iostream>
   void heavy1();
   void heavy2();
   int main() { heavy1(); heavy2(); return 0; }

构建并验证 ``compile_commands.json`` 已生成：

.. code-block:: bash

   cmake -S . -B build
   cmake --build build
   ./build/devtool.exe     # Linux/macOS：./build/devtool
   ls build/compile_commands.json

输出结果类似如下：

.. code-block:: text

   [1/3] Building CXX object CMakeFiles/devtool.dir/cmake_pch.hxx.gch
   [2/3] Building CXX object CMakeFiles/devtool.dir/unity_0_cxx.cxx.o
   [3/3] Linking CXX executable devtool.exe

   [heavy1] ok
   [heavy2] ok

``unity_0_cxx.cxx`` 就是合并后的编译单元（四个源文件按 ``UNITY_BUILD_BATCH_SIZE 4`` 合成一批），预编译头 ``cmake_pch.hxx.gch`` 先于它构建。

九、练习任务
------------

任务 1：开启 ``UNITY_BUILD`` 后故意在两个 ``.cpp`` 里定义同名静态函数，观察合批冲突报错，再用 ``SKIP_UNITY_BUILD_INCLUSION`` 排除其一

.. code-block:: cmake

   set_source_files_properties(src/conflict.cpp PROPERTIES
       SKIP_UNITY_BUILD_INCLUSION ON)

任务 2：用 ``target_precompile_headers`` 的 ``REUSE_FROM`` 让测试目标复用主目标已构建的预编译头

.. code-block:: cmake

   target_precompile_headers(math-test REUSE_FROM devtool)

任务 3：装上 ccache 后对比同一工程冷构建与热构建的耗时，并用 ``ccache --show-stats`` 查看命中率
