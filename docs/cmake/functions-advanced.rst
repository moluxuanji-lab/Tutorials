CMake 函数进阶与运行控制
========================

.. meta::
   :group: 核心概念
   :summary: cmake_parse_arguments 解析关键字参数、cmake_language 动态调用与延迟执行、return(PROPAGATE)、block 作用域，把函数写到工程级水准。

基础章讲过 function 的位置参数。真实模块函数通常长这样：``add_demo_target(NAME hello VERSION 1.0 SOURCES a.cpp b.cpp)``——名字、版本、源文件一锅端进来。这一章补齐支撑这种写法的四件工具：``cmake_parse_arguments``、``cmake_language``、``return(PROPAGATE)``、``block()``。

一、cmake_parse_arguments：解析关键字参数
-----------------------------------------

把 ``${ARGN}`` 交给 ``cmake_parse_arguments``，它会按关键字归类并塞进 ``<前缀>_`` 开头的变量：

.. code-block:: cmake

   # cmake/MyFunc.cmake
   include_guard(GLOBAL)
   cmake_minimum_required(VERSION 3.20)

   function(my_add_demo)
       set(options)
       set(oneValueArgs NAME VERSION STD)
       set(multiValueArgs SOURCES DEPENDS)
       cmake_parse_arguments(DEMO "${options}" "${oneValueArgs}" "${multiValueArgs}" ${ARGN})

       add_executable(${DEMO_NAME} ${DEMO_SOURCES})
       set_target_properties(${DEMO_NAME} PROPERTIES CXX_STANDARD ${DEMO_STD})
       foreach(dep IN LISTS DEMO_DEPENDS)
           target_link_libraries(${DEMO_NAME} PRIVATE ${dep})
       endforeach()

       # 版本未传入时为空，给默认值
       if(NOT DEMO_VERSION)
           set(DEMO_VERSION 0.1.0)
       endif()
       message(STATUS "目标 ${DEMO_NAME} v${DEMO_VERSION}，源文件: ${DEMO_SOURCES}")
   endfunction()

调用与取值：

.. code-block:: cmake

   my_add_demo(NAME hello VERSION 1.0.0 STD 20
       SOURCES src/main.cpp src/util.cpp
       DEPENDS math Threads::Threads)

   # DEMO_NAME   = hello
   # DEMO_STD    = 20
   # DEMO_SOURCES = src/main.cpp;src/util.cpp
   # DEMO_DEPENDS = math;Threads::Threads

解析后所有前缀变量都已定义：没传的关键字是空串，可用 ``if(NOT DEMO_VERSION)`` 判断缺省；传了 ``DEMO_KEYWORDS_MISSING_VALUES`` 里的关键字则说明给了名字没给值。

.. note::

   4.4 起 ``cmake_parse_arguments`` 新增 ``PARSE_ARGN`` 签名，从函数最后一个具名参数之后开始解析，便于封装 "固定参数 + 关键字参数" 的混合接口。前一种 ``${ARGN}`` 写法仍是通用形态。

二、cmake_language：动态调用与延迟执行
--------------------------------------

``cmake_language(CALL ...)`` 把命令名当数据处理，适合把命令名存在变量里分派：

.. code-block:: cmake

   set(cmd "message")
   cmake_language(CALL ${cmd} STATUS "通过变量调用命令")   # 等价于 message(STATUS ...)

   # 调用自定义函数同样适用
   function(report name)
       message(STATUS "报告: ${name}")
   endfunction()
   set(fn "report")
   cmake_language(CALL ${fn} "编译统计")

``cmake_language(DEFER ...)`` 把调用推迟到 **当前目录处理结束** 时执行，常用于 "等所有目标定义完再统一检查"：

.. code-block:: cmake

   cmake_language(DEFER CALL message STATUS "目录处理完毕，共 ${all_targets} 个目标")
   # DEFER 后续行的调用发生在整个 CMakeLists.txt 跑完之后（return 之后也会执行）

三、return(PROPAGATE) 与 block 作用域
-------------------------------------

3.25 起，``block()`` 提供显式的局部作用域，``return(PROPAGATE ...)`` 把变量干净地穿透出去：

.. code-block:: cmake

   cmake_minimum_required(VERSION 3.25)
   project(block-demo LANGUAGES NONE)

   set(result "init")
   set(tmp "temp")

   block(PROPAGATE result)          # 只有 result 能穿出 block
       set(result "computed")
       set(tmp "internal")          # block 结束后消失
   endblock()

   message(STATUS "result=${result} tmp=${tmp}")   # result=computed tmp=

函数里同理：``return(PROPAGATE out)`` 会穿透函数内所有 ``block``，直接把值交给调用者，替代一长串 ``set(VAR ${out} PARENT_SCOPE)``：

.. code-block:: cmake

   function(find_tool out)
       find_program(TOOL_EXE clang-tidy)
       set(${out} "${TOOL_EXE}")
       return(PROPAGATE "${out}")   # 3.25+
   endfunction()

四、函数内的位置信息
--------------------

模块函数需要读取自己旁边的模板、脚本时，用 ``CMAKE_CURRENT_FUNCTION_LIST_DIR``（3.17+）定位函数定义所在的目录，不依赖调用方的 ``CMAKE_CURRENT_SOURCE_DIR``：

.. code-block:: cmake

   # cmake/MyFunc.cmake
   function(my_gen_version target)
       # 无论谁调用，模板永远在模块自己的目录里
       configure_file(
           "${CMAKE_CURRENT_FUNCTION_LIST_DIR}/version.h.in"
           "${CMAKE_CURRENT_BINARY_DIR}/version.h")
       target_include_directories(${target} PRIVATE ${CMAKE_CURRENT_BINARY_DIR})
   endfunction()

五、完整可构建示例
------------------

.. code-block:: cmake

   # CMakeLists.txt
   cmake_minimum_required(VERSION 3.25)
   project(func-demo LANGUAGES CXX)

   list(APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/cmake)
   include(MyFunc)

   add_library(math STATIC src/math.cpp)
   target_include_directories(math PUBLIC include)

   set(all_targets "")
   my_add_demo(NAME func-demo VERSION 1.2.0 STD 17
       SOURCES src/main.cpp DEPENDS math OUT_VAR all_targets)

   # 目录处理结束后统一汇报
   cmake_language(DEFER CALL message STATUS "配置完成：${all_targets}")

.. code-block:: cmake

   # cmake/MyFunc.cmake
   include_guard(GLOBAL)
   cmake_minimum_required(VERSION 3.20)

   function(my_add_demo)
       set(options)
       set(oneValueArgs NAME VERSION STD OUT_VAR)
       set(multiValueArgs SOURCES DEPENDS)
       cmake_parse_arguments(FD "${options}" "${oneValueArgs}" "${multiValueArgs}" ${ARGN})

       add_executable(${FD_NAME} ${FD_SOURCES})
       set_target_properties(${FD_NAME} PROPERTIES CXX_STANDARD ${FD_STD})
       foreach(dep IN LISTS FD_DEPENDS)
           target_link_libraries(${FD_NAME} PRIVATE ${dep})
       endforeach()
       message(STATUS "目标 ${FD_NAME} v${FD_VERSION}")

       if(FD_OUT_VAR)
           set(${FD_OUT_VAR} "${${FD_OUT_VAR}};${FD_NAME}" PARENT_SCOPE)
       endif()
   endfunction()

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
       std::cout << "add(20, 22) = " << add(20, 22) << std::endl;
       return 0;
   }

配置输出结果类似如下（``DEFER`` 的消息出现在所有常规输出之后）：

.. code-block:: text

   -- 目标 func-demo v1.2.0
   -- Configuring done (0.5s)
   -- Generating done (0.1s)
   -- 配置完成：;func-demo

六、练习任务
------------

任务 1：给 ``my_add_demo`` 增加布尔开关 ``WARN_STRICT``，用 ``options`` 解析并在传参时追加 ``-Wall -Wextra``

.. code-block:: cmake

   set(options WARN_STRICT)
   # 解析后 if(FD_WARN_STRICT) target_compile_options(${FD_NAME} PRIVATE -Wall -Wextra) endif()

任务 2：写一个 ``check_env()`` 函数，探测三个环境变量并用 ``return(PROPAGATE)`` 一次性带出结果

.. code-block:: cmake

   function(check_env)
       set(result "")
       foreach(v IN ITEMS HOME PATH SHELL)
           if(DEFINED ENV{${v}})
               string(APPEND result "${v}=set;")
           else()
               string(APPEND result "${v}=missing;")
           endif()
       endforeach()
       set(out "${result}")
       return(PROPAGATE out)
   endfunction()

任务 3：用 ``cmake_language(DEFER)`` 在目录结束时检查所有目标都设置了 ``CXX_STANDARD``，缺了就 ``message(WARNING ...)``
