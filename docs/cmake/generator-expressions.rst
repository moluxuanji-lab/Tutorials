CMake 生成器表达式进阶
======================

.. meta::
   :group: 核心概念
   :summary: 布尔条件、目标产物查询、字符串列表路径转换与转义写法，把生成器表达式用到真实工程里。

上一章（编译与构建配置）已经用 ``$<CONFIG:Debug>`` 这类表达式按构建类型切换参数。这一章把生成器表达式按官方手册 ``cmake-generator-expressions(7)`` 的脉络补全：布尔组合、目标产物查询、字符串与路径转换、转义写法，以及最容易踩的两个坑。

一、布尔与条件组合
------------------

生成器表达式支持完整的布尔逻辑，嵌套时由内向外求值：

.. code-block:: cmake

   # AND / OR / NOT 组合多个条件
   target_compile_options(demo PRIVATE
       $<$<AND:$<CXX_COMPILER_ID:GNU>,$<CONFIG:Debug>>:-O0;-g3>
       $<$<OR:$<CXX_COMPILER_ID:MSVC>,$<CXX_COMPILER_ID:Clang>>:/Zi>
   )

   # IF(条件, 真值, 假值) 三元形式
   target_compile_definitions(demo PRIVATE
       MODE=$<IF:$<CONFIG:Debug>,debug,release>
   )

   # BOOL：字符串转布尔；NOT 取反
   $<BOOL:${ENABLE_LOGGING}>          # 空串/0/OFF 为假，其余为真
   $<NOT:$<CONFIG:Debug>>             # 非 Debug 时为 1

条件类表达式速查：

.. csv-table::
   :header: "表达式", "含义"

   "$<CONFIG:Debug>", "当前配置是 Debug（可多值 ``$<CONFIG:Debug,RelWithDebInfo>``）"
   "$<PLATFORM_ID:Windows>", "目标平台匹配"
   "$<CXX_COMPILER_ID:GNU,Clang>", "编译器匹配（多值）"
   "$<CXX_COMPILER_VERSION:>=13", "编译器版本比较"
   "$<COMPILE_LANGUAGE:CXX>", "当前编译的语言"
   "$<IN_LIST:item,list>", "元素是否在列表中"
   "$<STREQUAL:a,b>", "字符串相等"
   "$<VERSION_GREATER_EQUAL:a,b>", "版本号比较（另有 LESS / EQUAL 系列）"
   "$<TARGET_EXISTS:tgt>", "目标是否已定义（防止 ``$<TARGET_FILE:>`` 空目标报错）"

二、目标产物与属性查询
----------------------

产物查询是自定义命令、部署脚本里最常用的一族，**永远不要手写产物路径**：

.. code-block:: cmake

   add_library(math STATIC src/math.cpp)
   add_executable(app src/main.cpp)
   target_link_libraries(app PRIVATE math)

   add_custom_command(TARGET app POST_BUILD
       COMMAND ${CMAKE_COMMAND} -E echo "产物:   $<TARGET_FILE:app>"
       COMMAND ${CMAKE_COMMAND} -E echo "文件名: $<TARGET_FILE_NAME:app>"
       COMMAND ${CMAKE_COMMAND} -E echo "目录:   $<TARGET_FILE_DIR:app>"
       # 链接形态的库：Windows 下是 .lib 导入库，Linux 下是 .so
       COMMAND ${CMAKE_COMMAND} -E echo "链接库: $<TARGET_LINKER_FILE:math>"
       VERBATIM
   )

.. csv-table::
   :header: "表达式", "含义"

   "$<TARGET_FILE:tgt>", "主产物完整路径（exe / so / a）"
   "$<TARGET_FILE_NAME:tgt> / $<TARGET_FILE_BASE_NAME:tgt>", "文件名 / 去扩展名"
   "$<TARGET_FILE_DIR:tgt>", "产物所在目录"
   "$<TARGET_LINKER_FILE:tgt>", "链接时要用的文件（Windows 静态库的 .lib、动态库的导入库）"
   "$<TARGET_SONAME_FILE:tgt>", "共享库的 SONAME 文件（Linux）"
   "$<TARGET_PDB_FILE:tgt>", "MSVC 调试符号文件"
   "$<TARGET_BUNDLE_DIR:tgt>", "macOS bundle 目录"
   "$<TARGET_PROPERTY:tgt,prop>", "读取其他目标的属性（含 INTERFACE 传递）"
   "$<TARGET_OBJECTS:tgt>", "对象库产出的 .o 列表"

``$<TARGET_PROPERTY:math,OUTPUT_NAME>`` 的强大之处在于沿依赖链求值——4.1 起（CMP0189）读 ``LINK_LIBRARIES`` 相关属性时会逐层展开传递关系。

三、字符串、列表与路径转换
--------------------------

这族表达式在 ``OUTPUT``/``CONTENT``/安装重命名等位置做文本加工：

.. code-block:: cmake

   # 列表拼接与过滤
   file(GENERATE OUTPUT ${CMAKE_BINARY_DIR}/list.txt CONTENT
       "join: $<JOIN:a;b;c, +>\nfilter: $<FILTER:one;1;two;2,INCLUDE,^[0-9]+$>\n")

   # 大小写与字符串操作
   file(GENERATE OUTPUT ${CMAKE_BINARY_DIR}/str.txt CONTENT
       "lower: $<LOWER_CASE:HeLLo>\nupper: $<UPPER_CASE:hello>\n")

   # 路径转换：相对路径 / 原生分隔符
   file(GENERATE OUTPUT ${CMAKE_BINARY_DIR}/path.txt CONTENT
       "rel: $<PATH:RELATIVE_PATH:${CMAKE_BINARY_DIR},${CMAKE_SOURCE_DIR}>\n"
       "native: $<PATH:NATIVE_PATH:${CMAKE_SOURCE_DIR}>\n")

常用转换速查：

.. csv-table::
   :header: "表达式", "作用"

   "$<JOIN:list,sep>", "用分隔符拼接列表"
   "$<FILTER:list,INCLUDE|EXCLUDE,regex>", "按正则筛列表"
   "$<LIST:list,LENGTH|GET|FIND|REMOVE_DUPLICATES...>", "列表操作（3.30 起统一入口）"
   "$<LOWER_CASE:s> / $<UPPER_CASE:s>", "大小写转换"
   "$<MAKE_C_IDENTIFIER:s>", "转成合法 C 标识符（空格非法字符变下划线）"
   "$<PATH:op,path[,...]>", "路径分解/比较/转换（CMAKE_PATH、NATIVE_PATH、RELATIVE_PATH、GET_FILENAME 等）"
   "$<GENEX_EVAL:expr> / $<TARGET_GENEX_EVAL:tgt,expr>", "对字符串里的生成器表达式二次求值"

四、转义与字面量
----------------

生成器表达式内部要输出 ``<>``, ``,`` ``;`` 这些有语法含义的字符时，用专用转义：

.. code-block:: cmake

   add_custom_target(show_escape
       COMMAND ${CMAKE_COMMAND} -E echo
           "$<ANGLE-R>TARGET_FILE:demo$<ANGLE-R>, 分隔$<COMMA>分号$<SEMICOLON>end"
       VERBATIM
   )

.. csv-table::
   :header: "表达式", "展开为"

   "$<ANGLE-R>", "``>``"
   "$<COMMA>", "``,``"
   "$<SEMICOLON>", "``;``"
   "$<DOLLAR>", "``$``"

五、两个高频坑
--------------

**坑一：配置期读不到构建期的值。** ``message()`` 在配置阶段执行，此时 ``$<TARGET_FILE:...>`` 还没求值，拿到的是字面量或空串。要观察生成器表达式的结果，用 ``file(GENERATE)`` 写进文件，或挂到 ``POST_BUILD`` 命令上：

.. code-block:: cmake

   # 错误：message(STATUS "产物: $<TARGET_FILE:demo>")   # 原样打印 $<...>
   # 正确：
   file(GENERATE OUTPUT ${CMAKE_BINARY_DIR}/where.txt CONTENT
       "$<TARGET_FILE:demo>\n")

**坑二：空求值悄悄吃掉参数。** 条件不满足时表达式展开为空，比如 ``$<$<CONFIG:Release>:-O0;-g3>`` 在 Debug 下整个消失——这正是它的设计用途，但也会让 "我明明写了参数怎么没生效" 变得难查。怀疑此项时先 ``cmake --build build -v`` 看真实命令行。

**坑三：含生成器表达式的变量必须带引号展开。** ``$<JOIN:a;b;c>`` 这类表达式里的分号会留在变量文本里，未加引号的 ``${var}`` 按分号拆成多个参数，命令收到的就不再是原来的样子。含 ``;`` 的内容一律写成 ``"${var}"``。

.. code-block:: cmake

   set(_report "join: $<JOIN:a;b;c, ->\n")
   file(GENERATE OUTPUT report.txt CONTENT "${_report}")   # 必须带引号

**坑四：字符串值宏的引号要转义。** ``BUILD_MODE="$<CONFIG>"`` 经构建工具直接传参后引号会被吃掉，宏展开为空；要写成 ``BUILD_MODE=\"$<CONFIG>\"``，让编译器把 ``"Debug"`` 当作 C 字符串字面量。

六、完整可构建示例
------------------

.. code-block:: cmake

   # CMakeLists.txt
   cmake_minimum_required(VERSION 3.20)
   project(genex-demo LANGUAGES CXX)

   add_library(math STATIC src/math.cpp)
   target_include_directories(math PUBLIC include)
   set_target_properties(math PROPERTIES OUTPUT_NAME mathcore)

   add_executable(genex-demo src/main.cpp)
   target_link_libraries(genex-demo PRIVATE math)

   # 按配置与编译器组合注入定义；字符串值宏的引号要转义（见坑四）
   target_compile_definitions(genex-demo PRIVATE
       BUILD_MODE=\"$<CONFIG>\"
       $<$<CONFIG:Debug>:DEBUG_BUILD=1>
       $<$<AND:$<CXX_COMPILER_ID:GNU>,$<VERSION_GREATER_EQUAL:$<CXX_COMPILER_VERSION>,9>>:GNU_TOOLCHAIN=1>
   )

   # 配置期拼报告内容（含 \n 转义），构建期由 file(GENERATE) 写盘
   set(_report "exe: $<TARGET_FILE:genex-demo>\n")
   string(APPEND _report "name: $<TARGET_FILE_NAME:genex-demo>\n")
   string(APPEND _report "dir: $<TARGET_FILE_DIR:genex-demo>\n")
   string(APPEND _report "math lib: $<TARGET_LINKER_FILE:math>\n")
   string(APPEND _report "math output name: $<TARGET_PROPERTY:math,OUTPUT_NAME>\n")
   string(APPEND _report "join: $<JOIN:alpha;beta;gamma, ->\n")
   string(APPEND _report "filter: $<FILTER:step1;skip;step2,INCLUDE,^step>\n")
   string(APPEND _report "mode: $<IF:$<CONFIG:Debug>,调试版,发布版>\n")
   string(APPEND _report "rel: $<PATH:RELATIVE_PATH,$<TARGET_FILE_DIR:genex-demo>,${CMAKE_CURRENT_SOURCE_DIR}>\n")
   string(APPEND _report "ident: $<MAKE_C_IDENTIFIER:math lib v1>\n")
   file(GENERATE OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/genex-report.txt CONTENT "${_report}")

   add_custom_target(show_escape
       COMMAND ${CMAKE_COMMAND} -E echo "转义演示: $<ANGLE-R>TARGET_FILE:demo$<ANGLE-R>$<COMMA>分号$<SEMICOLON>ok"
       VERBATIM
   )

.. code-block:: cpp

   // include/math/math.h
   #pragma once
   int add(int a, int b);

.. code-block:: cpp

   // src/math.cpp
   #include "math/math.h"
   int add(int a, int b) { return a + b; }

.. code-block:: cpp

   // src/main.cpp
   #include "math/math.h"
   #include <iostream>

   int main() {
       std::cout << "add(1, 2) = " << add(1, 2) << std::endl;
       std::cout << "BUILD_MODE = " << BUILD_MODE << std::endl;
   #ifdef DEBUG_BUILD
       std::cout << "DEBUG_BUILD = 1" << std::endl;
   #endif
   #ifdef GNU_TOOLCHAIN
       std::cout << "GNU_TOOLCHAIN = 1" << std::endl;
   #endif
       return 0;
   }

配置并构建，看两处产物：

.. code-block:: bash

   cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
   cmake --build build
   cmake --build build --target show_escape
   cat build/genex-report.txt

``genex-report.txt`` 输出结果类似如下（路径因机器而异）：

.. code-block:: text

   exe: .../build/genex-demo.exe
   name: genex-demo.exe
   dir: .../build
math lib: .../build/libmathcore.a
math output name: mathcore
   join: alpha-beta-gamma
   filter: step1;step2
   mode: 调试版
   rel: build
   ident: math_lib_v1

程序输出结果：

.. code-block:: text

   add(1, 2) = 3
   BUILD_MODE = Debug
   DEBUG_BUILD = 1
   GNU_TOOLCHAIN = 1

.. note::

   ``$<TARGET_PROPERTY:math,OUTPUT_NAME>`` 直接读出属性值 ``mathcore``；而 ``$<TARGET_LINKER_FILE:math>`` 拿到带平台前缀后缀的完整文件名 ``libmathcore.a``。跨平台脚本一律用后者，不要手工拼 ``lib`` + ``.a``。

七、练习任务
------------

任务 1：给 Release 构建注入 ``NDEBUG=1``，给 MinSizeRel 注入 ``SMALL=1``，并用两个宏在程序里打印区分

.. code-block:: cmake

   target_compile_definitions(genex-demo PRIVATE
       $<$<CONFIG:Release>:NDEBUG=1>
       $<$<CONFIG:MinSizeRel>:SMALL=1>
   )

任务 2：用 ``$<FILTER>`` 与 ``$<JOIN>`` 把源文件列表变成一行逗号分隔的字符串写进报告

.. code-block:: cmake

   file(GENERATE OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/sources.txt CONTENT
       "$<JOIN:$<FILTER:${SOURCES},INCLUDE,\.cpp$>, ,>\n")

任务 3：把 ``$<TARGET_FILE_DIR:genex-demo>`` 与 ``$<PATH:NATIVE_PATH:...>`` 组合，用 ``cmake -E echo`` 打印 Windows 原生分隔符的产物目录
