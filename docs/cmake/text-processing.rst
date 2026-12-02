CMake 文本与文件工具箱
======================

.. meta::
   :group: 核心概念
   :summary: string、list、file、cmake_path 四大工具命令的常用子命令速成，能处理真实项目里的文本、列表、文件与路径。

``string``、``list``、``file``、``cmake_path`` 是 CMake 的四个 "标准库"：拼接版本号、过滤文件列表、批量改写文件、拼接跨平台路径全靠它们。本章按官方手册 ``cmake-commands(7)`` 整理高频子命令，全部示例均可直接运行。

一、string 文本处理
-------------------

.. code-block:: cmake

   set(s "  Hello, CMake!  ")

   string(STRIP "${s}" s)                      # 去首尾空白 -> "Hello, CMake!"
   string(TOUPPER "${s}" upper)                # "HELLO, CMAKE!"
   string(TOLOWER "${s}" lower)                # "hello, cmake!"
   string(LENGTH "${s}" len)                   # 13
   string(REPLACE "CMake" "CMAKE!" s2 "${s}")  # 子串替换
   string(FIND "${s}" "CMake" pos)             # 子串位置，找不到为 -1
   string(SUBSTRING "${s}" 2 5 part)           # 从下标 2 取 5 个字符
   string(REPLACE "," ";" parts "a,b,c")       # 分隔符转分号，得到列表 a;b;c
   string(JOIN "-" joined "x" "y" "z")         # 列表拼字符串 -> x-y-z

   string(APPEND s " 前端")                    # 追加（最常用的拼接方式）
   string(PREPEND s "【")                      # 头部插入
   string(CONCAT a "v" "1" "." "0")            # 直接拼接多个参数

正则族（CMake 正则与 PCRE 有差异，``*``/``+``/``()`` 不需要反斜杠转义）：

.. code-block:: cmake

   set(v "version 1.2.3")
   string(REGEX MATCH "[0-9.]+" num "${v}")            # 1.2.3（第一个匹配）
   string(REGEX MATCHALL "[0-9]+" nums "${v}")         # 1;2;3（全部匹配）
   string(REGEX REPLACE "version ([0-9.]+)" "v\\1" t "${v}")  # v1.2.3，\1 引用分组

时间戳生成版本后缀：

.. code-block:: cmake

   string(TIMESTAMP stamp "%Y%m%d-%H%M%S")     # 20261128-153001
   set(pkg_name "demo-${PROJECT_VERSION}-${stamp}")

JSON 一行流（3.19+，解析配置文件很顺手）：

.. code-block:: cmake

   set(cfg "{\"name\":\"math\",\"deps\":[\"zlib\",\"png\"]}")
   string(JSON name GET "${cfg}" name)          # math
   string(JSON n LENGTH "${cfg}" deps)          # 2
   string(JSON dep0 GET "${cfg}" deps 0)        # zlib
   string(JSON out SET "${cfg}" name "mathcore") # 替换字段

二、list 列表操作
-----------------

.. code-block:: cmake

   set(files src/main.cpp src/math.cpp src/util.cpp)

   list(PREPEND files src/common.cpp)           # 头部插入
   list(APPEND files src/extra.cpp)             # 尾部追加
   list(FIND files src/math.cpp idx)            # 查找，找不到为 -1
   list(REMOVE_ITEM files src/util.cpp)         # 按值删除
   list(REMOVE_DUPLICATES files)                # 去重
   list(REVERSE files)                          # 反转
   list(SORT files)                             # 排序（COMPARE NATURAL 支持 v2 与 v10 的自然序）
   list(POP_BACK files last)                    # 弹出尾部元素并保存

按正则过滤与逐元素变换：

.. code-block:: cmake

   list(FILTER files INCLUDE REGEX "\.cpp$")   # 只留 .cpp；EXCLUDE 反向
   list(TRANSFORM files TOUPPER)                # 逐元素大写（还有 TOLOWER/STRIP/APPEND/REPLACE）
   list(TRANSFORM files REPLACE "/src/" "/lib/" OUTPUT_VARIABLE lib_files)  # 变换另存
   list(JOIN files "," one_line)                # 拼成单字符串

三、file 文件操作
-----------------

.. code-block:: cmake

   # 读与写（WRITE 会截断，APPEND 追加）
   file(READ ${CMAKE_CURRENT_LIST_DIR}/data/license.txt text)
   file(WRITE ${CMAKE_CURRENT_BINARY_DIR}/out.txt "v1\n")
   file(APPEND ${CMAKE_CURRENT_BINARY_DIR}/out.txt "v2\n")

   # 目录枚举：GLOB 单层，GLOB_RECURSE 递归
   file(GLOB headers CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/include/*.h)
   file(GLOB_RECURSE all_sources ${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp)

   # 目录与文件维护
   file(MAKE_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/stage/bin)
   file(COPY assets/ DESTINATION ${CMAKE_CURRENT_BINARY_DIR}/assets)
   file(RENAME ${old} ${new})
   file(REMOVE ${tmp1} ${tmp2})                # 删文件
   file(REMOVE_RECURSE ${CMAKE_CURRENT_BINARY_DIR}/stage)  # 递归删目录
   file(SIZE ${f} bytes)

   # 压缩与解包（3.18+）
   file(ARCHIVE_CREATE ${CMAKE_CURRENT_SOURCE_DIR}/assets
       OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/assets.zip FORMAT zip)
   file(ARCHIVE_EXTRACT ${archive_file} DESTINATION ${CMAKE_CURRENT_BINARY_DIR}/unpacked)

``CONFIGURE_DEPENDS`` 让 GLOB 结果在每次重新构建时自动重新检查，代价是构建变慢；文件清单固定时不要加。

四、cmake_path 路径处理
-----------------------

3.20 起的标准路径工具，比 ``get_filename_component`` 直观得多：

.. code-block:: cmake

   cmake_path(SET p NORMALIZE "${CMAKE_CURRENT_SOURCE_DIR}/./include/../src/main.cpp")

   cmake_path(GET p FILENAME name)              # main.cpp
   cmake_path(GET p STEM stem)                  # main（去掉扩展名）
   cmake_path(GET p EXTENSION ext)              # .cpp
   cmake_path(GET p PARENT_PATH dir)            # .../src
   cmake_path(HAS_EXTENSION p has_ext)          # 1（GET/HAS 的参数也是变量名）
   cmake_path(REPLACE_EXTENSION p LAST_ONLY ".h" OUTPUT_VARIABLE p_h)   # .../src/main.h

   # 拼接：自动处理分隔符，右侧必须是相对路径
   cmake_path(APPEND p2 "${CMAKE_CURRENT_SOURCE_DIR}" "build" "bin")

   # 相对化与原生格式（给外部工具用）
   cmake_path(RELATIVE_PATH p BASE_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}" OUTPUT_VARIABLE rel)
   cmake_path(NATIVE_PATH p2 native)            # Windows 下得到反斜杠路径

   cmake_path(IS_ABSOLUTE src is_abs)          # 1
   cmake_path(HASH src hash)                   # 路径哈希，做缓存键（3.31+，参数是变量名）

五、脚本模式实战
----------------

把四个工具组合成一个构建辅助脚本 ``cmake/tools_report.cmake``，统计源码行数并产出 JSON 报告：

.. code-block:: cmake

   # cmake/tools_report.cmake
   # 脚本模式同样建议以 cmake_minimum_required 开头：没有它，策略停留在未设定状态，
   # list 遇到空元素等场景会弹出 CMP0007 之类的告警
   cmake_minimum_required(VERSION 3.20)
   include_guard(GLOBAL)

   # 用法：cmake -P cmake/tools_report.cmake
   # 不传 SRC_DIR 时默认统计脚本上一级目录（即项目根），锚点永远是脚本自己的位置，
   # 与在哪个目录里执行无关；SRC_DIR 是相对路径时也按这个基准换算
   if(NOT DEFINED SRC_DIR)
       set(SRC_DIR "${CMAKE_CURRENT_LIST_DIR}/..")
   endif()
   # 关键一步：把输入路径转成绝对路径。脚本模式没有 CMAKE_CURRENT_SOURCE_DIR，
   # 相对模式会让 file(GLOB_RECURSE) 以空前缀匹配到不可预期的位置
   cmake_path(SET src_dir NORMALIZE "${SRC_DIR}")
   cmake_path(ABSOLUTE_PATH src_dir BASE_DIRECTORY "${CMAKE_CURRENT_LIST_DIR}" NORMALIZE OUTPUT_VARIABLE src_dir)

   file(GLOB_RECURSE sources "${src_dir}/*.cpp" "${src_dir}/*.h")
   # 排除构建目录与依赖目录里的生成文件
   list(FILTER sources EXCLUDE REGEX "/(build[^/]*)/(_deps/)?")
   list(SORT sources COMPARE NATURAL)

   set(items "[")
   set(first TRUE)
   set(total_lines 0)
   foreach(f IN LISTS sources)
       file(SIZE ${f} bytes)
       file(READ ${f} content)
       string(REGEX MATCHALL "[^\n]+" lines "${content}")
       list(LENGTH lines n)
       math(EXPR total_lines "${total_lines} + ${n}")
       cmake_path(GET f FILENAME name)
       if(first)
           set(first FALSE)
       else()
           string(APPEND items ",")
       endif()
       string(APPEND items "\n  {\"file\": \"${name}\", \"lines\": ${n}, \"bytes\": ${bytes}}")
   endforeach()
   string(APPEND items "\n]")

   string(TIMESTAMP stamp "%Y-%m-%d %H:%M:%S")
   set(json "{\"generated\": \"${stamp}\", \"files\": ${items}, \"total_lines\": ${total_lines}}")
   file(WRITE "${src_dir}/report.json" "${json}\n")
   string(JSON reported GET "${json}" total_lines)
   message(STATUS "统计到 ${reported} 行源码，报告已写入 report.json")

.. code-block:: bash

   cmake -P cmake/tools_report.cmake

输出结果类似如下：

.. code-block:: text

   -- 统计到 15 行源码，报告已写入 report.json

``report.json`` 内容类似如下：

.. code-block:: json

   {
     "generated": "2026-11-29 13:20:51",
     "files": [
       {"file": "main.cpp", "lines": 15, "bytes": 269}
     ],
     "total_lines": 15
   }

.. note::

   脚本模式没有 ``CMakeLists.txt`` 上下文，``cmake_minimum_required`` 带来的策略设定也随之消失。实测不加时，``list`` 处理含空元素的列表会报 ``CMP0007`` 告警；脚本同样以 ``cmake_minimum_required(VERSION ...)`` 开头即可消除。

六、完整可构建示例
------------------

用 ``cmake_path`` 清洗资源路径、用 ``file(COPY)`` 布置运行资源的小工程：

.. code-block:: cmake

   # CMakeLists.txt
   cmake_minimum_required(VERSION 3.20)
   project(path-demo VERSION 1.4.0 LANGUAGES CXX)

   # 造一个临时资源目录（模拟真实项目里的 assets/），复制到构建目录
   cmake_path(APPEND assets_src "${CMAKE_CURRENT_BINARY_DIR}" "_assets_src")
   file(MAKE_DIRECTORY "${assets_src}")
   file(WRITE "${assets_src}/note.txt" "构建资源已就位\n")

   cmake_path(APPEND res_dst "${CMAKE_CURRENT_BINARY_DIR}" "assets")
   file(COPY "${assets_src}/" DESTINATION "${res_dst}")

   # “banner.h.in” 有两层扩展名：不带 LAST_ONLY 才会替换整个 “.h.in” 得到 banner.h
   # （LAST_ONLY 只换最后一层，写成 REPLACE_EXTENSION banner_in LAST_ONLY ".h" 会得到 banner.h.h）
   cmake_path(SET banner_in NORMALIZE "${CMAKE_CURRENT_SOURCE_DIR}/banner.h.in")
   cmake_path(REPLACE_EXTENSION banner_in ".h" OUTPUT_VARIABLE banner_h)
   cmake_path(GET banner_h FILENAME banner_name)
   configure_file("${banner_in}" "${CMAKE_CURRENT_BINARY_DIR}/${banner_name}")

   add_executable(path-demo src/main.cpp)
   target_include_directories(path-demo PRIVATE ${CMAKE_CURRENT_BINARY_DIR})

.. code-block:: cpp

   // src/main.cpp
   #include "banner.h"
   #include <fstream>
   #include <iostream>

   int main() {
       std::ifstream f("assets/note.txt");
       std::string line;
       if (std::getline(f, line)) std::cout << "note: " << line << std::endl;
       std::cout << banner_text << std::endl;
       return 0;
   }

.. code-block:: cpp

   // banner.h.in
   #pragma once
   inline const char* banner_text = "@PROJECT_NAME@ v@PROJECT_VERSION@";

配置并运行：

.. code-block:: bash

   cmake -S . -B build
   cmake --build build
   ./build/path-demo.exe     # Linux/macOS：./build/path-demo

输出结果类似如下：

.. code-block:: text

   note: 构建资源已就位
   path-demo v1.4.0

七、练习任务
------------

任务 1：写一个脚本把目录里所有 ``.jpeg`` 改名为 ``.jpg``（改名前先 ``cmake_path(HAS_EXTENSION ...)`` 判断）

.. code-block:: cmake

   # cmake/rename_jpeg.cmake
   file(GLOB photos "${PHOTO_DIR}/*.jpeg")
   foreach(f IN LISTS photos)
       cmake_path(REPLACE_EXTENSION f LAST_ONLY ".jpg" OUTPUT_VARIABLE newf)
       file(RENAME ${f} ${newf})
   endforeach()

任务 2：从 ``package.json`` 里读出 ``dependencies`` 数组并逐个打印

.. code-block:: cmake

   file(READ package.json text)
   string(JSON n LENGTH "${text}" dependencies)
   foreach(i RANGE 1 ${n})                      # LENGTH 是数量，下标从 0 开始
       math(EXPR i "${i} - 1")
       string(JSON dep GET "${text}" dependencies ${i})
       message(STATUS "依赖: ${dep}")
   endforeach()

任务 3：把 ``src`` 下所有 ``.cpp`` 的完整路径转成相对路径，逗号拼成一行写进 ``sources.txt``
