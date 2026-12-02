CMake 特性探测
==============

.. meta::
   :group: 工程化
   :summary: 用 try_compile、try_run 与 Check* 模块探测编译器能力与平台特性，把结果写成 config.h 供代码分支使用。

跨编译器交付时，“这段代码能不能编译”“这个函数存不存在”不该靠猜。CMake 提供两层探测工具：底层的 ``try_compile`` / ``try_run``，以及封装好的 ``Check*`` 模块家族。探测结果写成 ``HAVE_*`` 变量，再经 ``configure_file`` 变成 ``config.h`` 里的 ``#define``，源代码就能安全分支。

一、try_compile 与 try_run
--------------------------

``try_compile`` 把一段源码当成微型项目编译，看是否成功；``try_run`` 进一步执行它，用退出码给出答案：

.. code-block:: cmake

   include(CheckCXXSourceCompiles)
   include(CheckCXXSourceRuns)

   # 编译期探测：编译成功则 HAVE_CPP17 为 TRUE
   check_cxx_source_compiles([[
       int main() { return __cplusplus >= 201703L ? 0 : 1; }
   ]] HAVE_CPP17)

   # 运行期探测：编译并执行，退出码 0 则为 TRUE
   check_cxx_source_runs([[
       #include <cstdlib>
       int main() { std::exit(0); }
   ]] HAVE_SANDBOX_RUNS)

   # 3.25+ 的 try_compile 支持内联源码，无需临时目录
   try_compile(HAVE_CXX20
       SOURCE_FROM_CONTENT "probe.cpp" "int main() { return __cplusplus >= 202002L ? 0 : 1; }")

方括号 ``[[...]]`` 是括号参数（3.25 起也可用于普通参数），内部不用转义引号，写多行 C++ 片段最方便。

二、Check 模块家族
------------------

.. csv-table:: 常用探测模块
   :header: "模块", "用途", "结果变量"

   "CheckCXXSourceCompiles", "片段能否编译", "<var> = TRUE/FALSE"
   "CheckCXXSourceRuns", "片段能否编译并正确运行", "<var>"
   "CheckCXXCompilerFlag", "某个编译选项是否被支持", "<var>"
   "CheckCXXSymbolExists", "某符号（函数/宏）是否在头文件里声明", "<var>"
   "CheckIncludeFileCXX", "某头文件能否包含", "HAVE_<头文件名>"
   "CheckLibraryExists", "某库是否提供某函数", "<var>"
   "CheckTypeSize", "某类型的字节大小", "SIZEOF_<类型>（需 C 语言工程）"
   "CheckIPOSupported", "链接期优化（LTO）是否可用", "<var>"

三个高频场景：

.. code-block:: cmake

   include(CheckCXXCompilerFlag)
   include(CheckCXXSymbolExists)
   include(CheckIPOSupported)

   # 1) 编译选项探测：-march=native 并非所有平台都接受
   check_cxx_compiler_flag("-march=native" HAVE_MARCH_NATIVE)
   if(HAVE_MARCH_NATIVE)
       target_compile_options(demo PRIVATE $<$<CONFIG:Release>:-march=native>)
   endif()

   # 2) 符号探测：函数在哪个头文件、是否存在
   check_cxx_symbol_exists("std::thread::hardware_concurrency" "<thread>" HAVE_HW_CONCURRENCY)

   # 3) LTO 支持：开启前先确认
   check_ipo_supported(RESULT ipo_ok OUTPUT ipo_msg)
   if(ipo_ok)
       set_target_properties(demo PROPERTIES INTERPROCEDURAL_OPTIMIZATION TRUE)
   else()
       message(STATUS "本环境不支持 LTO: ${ipo_msg}")
   endif()

三、控制探测环境
----------------

探测默认用当前编译器与空参数。需要追加依赖库、头文件路径或编译参数时，设置 ``CMAKE_REQUIRED_*`` 前缀变量；``CMakePushCheckState`` 模块帮你安全地保存与恢复：

.. code-block:: cmake

   include(CMakePushCheckState)
   include(CheckCXXSourceCompiles)

   cmake_push_check_state(RESET)             # 清空并保存当前状态
   set(CMAKE_REQUIRED_LIBRARIES pthread)
   set(CMAKE_REQUIRED_FLAGS "-Werror")
   check_cxx_source_compiles("..." HAVE_X)
   cmake_pop_check_state()                   # 恢复，不影响后续探测

.. csv-table::
   :header: "变量", "作用"

   "CMAKE_REQUIRED_FLAGS", "探测时追加的编译参数"
   "CMAKE_REQUIRED_LIBRARIES", "探测时追加的链接库"
   "CMAKE_REQUIRED_INCLUDES", "探测时追加的头文件目录"
   "CMAKE_REQUIRED_DEFINITIONS", "探测时追加的宏定义"
   "CMAKE_REQUIRED_LINK_OPTIONS", "探测时追加的链接选项（3.14+）"

.. warning::

   ``CMAKE_REQUIRED_*`` 是全局状态，改完必须恢复，否则后面的探测全都带着你的参数。优先 ``cmake_push_check_state(RESET)`` / ``cmake_pop_check_state()`` 成对使用。

四、完整可构建示例
------------------

探测编译器能力，把结果写进 ``config.h``，程序按探测结果分支输出：

.. code-block:: cmake

   # CMakeLists.txt
   cmake_minimum_required(VERSION 3.25)
   project(probe-demo LANGUAGES CXX)

   include(CheckCXXSourceCompiles)
   include(CheckCXXCompilerFlag)
   include(CheckIPOSupported)

   check_cxx_source_compiles([[
       #include <string_view>
       int main() { std::string_view sv = "ok"; return sv.empty() ? 1 : 0; }
   ]] HAVE_STRING_VIEW)

   check_cxx_compiler_flag("-march=native" HAVE_MARCH_NATIVE)
   check_ipo_supported(RESULT HAVE_IPO OUTPUT IPO_MSG)

   configure_file(config.h.in ${CMAKE_CURRENT_BINARY_DIR}/config.h)

   add_executable(probe-demo src/main.cpp)
   target_include_directories(probe-demo PRIVATE ${CMAKE_CURRENT_BINARY_DIR})

   if(HAVE_MARCH_NATIVE)
       target_compile_options(probe-demo PRIVATE $<$<CONFIG:Release>:-march=native>)
   endif()
   if(HAVE_IPO)
       set_target_properties(probe-demo PROPERTIES INTERPROCEDURAL_OPTIMIZATION TRUE)
   endif()

.. code-block:: cpp

   // config.h.in
   #pragma once
   #cmakedefine HAVE_STRING_VIEW
   #cmakedefine HAVE_MARCH_NATIVE
   #cmakedefine HAVE_IPO

.. code-block:: cpp

   // src/main.cpp
   #include "config.h"
   #include <iostream>

   int main() {
       std::cout << "探测结果：" << std::endl;
   #ifdef HAVE_STRING_VIEW
       std::cout << "  string_view 可用" << std::endl;
   #else
       std::cout << "  string_view 不可用" << std::endl;
   #endif
   #ifdef HAVE_MARCH_NATIVE
       std::cout << "  -march=native 可用" << std::endl;
   #endif
   #ifdef HAVE_IPO
       std::cout << "  LTO 可用" << std::endl;
   #endif
       return 0;
   }

配置并运行（探测结果随编译器变化，GCC 15 + MinGW 环境输出如下）：

.. code-block:: bash

   cmake -S . -B build
   cmake --build build
   ./build/probe-demo.exe     # Linux/macOS：./build/probe-demo

输出结果类似如下：

.. code-block:: text

   -- Detecting CXX compile features - done
   -- Performing Test HAVE_STRING_VIEW - Success
   -- Performing Test HAVE_MARCH_NATIVE - Success
   -- Detecting C/CXX Interrupt support - skipped
   -- Performing Test HAVE_IPO - Success

   探测结果：
     string_view 可用
     -march=native 可用
     LTO 可用

.. note::

   探测结果会写入构建目录的 ``CMakeCache.txt``，探测源码或参数变化后，旧结果不会自动失效——调试探测逻辑时换个全新的构建目录最省心。

五、练习任务
------------

任务 1：探测 ``<filesystem>`` 头文件，失败时改用 ``<experimental/filesystem>``

.. code-block:: cmake

   include(CheckIncludeFileCXX)
   check_include_file_cxx("<filesystem>" HAVE_FILESYSTEM)
   if(NOT HAVE_FILESYSTEM)
       check_include_file_cxx("<experimental/filesystem>" HAVE_EXPERIMENTAL_FS)
   endif()

任务 2：用 ``check_cxx_symbol_exists`` 验证 ``std::to_chars`` 是否可用

.. code-block:: cmake

   check_cxx_symbol_exists("std::to_chars" "<charconv>" HAVE_TO_CHARS)

任务 3：给探测加运行期检查——``try_run`` 探测 ``malloc(0)`` 返回是否可 ``free``

.. code-block:: cmake

   try_run(RUN_RESULT COMPILE_RESULT
       SOURCE_FROM_CONTENT "probe.c" [=[
           #include <cstdlib>
           int main() { void* p = malloc(0); free(p); return 0; }
       ]=])
   # RUN_RESULT 为 0 表示运行通过；COMPILE_RESULT 表示编译是否成功
