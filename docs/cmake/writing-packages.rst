CMake 编写自己的包
==================

.. meta::
   :group: 进阶
   :summary: 用 CMakePackageConfigHelpers 生成 Config.cmake 与版本文件，用 find_dependency 传递依赖，让下游一句 find_package 就能用上你的库。

“安装与导出”一章用 ``install(EXPORT)`` 生成了目标说明文件（``mathTargets.cmake``）。工业级发布还差三样：``<包名>Config.cmake``（包的入口）、``<包名>-version.cmake``（版本协商）、对传递依赖的 ``find_dependency``。这三样由 ``CMakePackageConfigHelpers`` 模块负责生成。

一、一个包由哪些文件构成
------------------------

下游 ``find_package(math CONFIG REQUIRED)`` 时，CMake 在 ``<前缀>/lib/cmake/math/`` 里找入口文件。完整发布布局：

.. code-block:: text

   <prefix>/
   ├── lib/
   │   ├── libmath.a
   │   └── cmake/math/
   │       ├── mathConfig.cmake          # 入口：定义 imported targets
   │       ├── mathConfigVersion.cmake   # 版本协商（find_package(math 1.2) 用）
   │       └── mathTargets.cmake         # install(EXPORT) 生成
   └── include/
       └── math/math.h

二、Config.cmake.in 与版本文件
------------------------------

模板里 ``@PACKAGE_INIT@`` 会被替换成相对路径计算代码，后续写 ``check_required_components`` 与依赖：

.. code-block:: cmake

   # cmake/mathConfig.cmake.in
   @PACKAGE_INIT@

   include("${CMAKE_CURRENT_LIST_DIR}/mathTargets.cmake")

   check_required_components(math)

版本文件一行命令生成，``SameMajorVersion`` 表示 “主版本号相同即兼容”：

.. code-block:: cmake

   include(CMakePackageConfigHelpers)
   configure_package_config_file(
       "${CMAKE_CURRENT_SOURCE_DIR}/cmake/mathConfig.cmake.in"
       "${CMAKE_CURRENT_BINARY_DIR}/mathConfig.cmake"
       INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/math)

   write_basic_package_version_file(
       "${CMAKE_CURRENT_BINARY_DIR}/mathConfigVersion.cmake"
       VERSION ${PROJECT_VERSION}
       COMPATIBILITY SameMajorVersion)

.. csv-table:: COMPATIBILITY 取值
   :header: "模式", "兼容规则"

   "AnyNewerVersion", "包版本 ≥ 请求版本即兼容（最宽松）"
   "SameMajorVersion", "主版本号一致且 ≥ 请求版本"
   "SameMinorVersion", "主、次版本号一致（4.4 起还提供 SamePatchVersion / SemanticVersion）"
   "ExactVersion", "完全相等"

三、find_dependency：传递依赖
-----------------------------

如果你的库公开头文件里用了第三方库，下游链接时也需要它。在 ``Config.cmake.in`` 里用 ``find_dependency``（由 ``CMakeFindDependencyMacro`` 提供）代替裸 ``find_package``——找不到时它会把 “包不完整” 的错误正确上抛，而不是半途静默失败：

.. code-block:: cmake

   # cmake/mathConfig.cmake.in
   @PACKAGE_INIT@

   include(CMakeFindDependencyMacro)
   find_dependency(Threads)

   include("${CMAKE_CURRENT_LIST_DIR}/mathTargets.cmake")
   check_required_components(math)

四、完整示例：发布 math 包
--------------------------

.. code-block:: cmake

   # CMakeLists.txt
   cmake_minimum_required(VERSION 3.20)
   project(math VERSION 1.2.0 LANGUAGES CXX)

   include(GNUInstallDirs)
   include(CMakePackageConfigHelpers)

   add_library(math STATIC src/math.cpp)
   add_library(math::math ALIAS math)
   target_include_directories(math PUBLIC
       $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
       $<INSTALL_INTERFACE:include>)

   # 目标文件 + 头文件 + 包配置文件，一起装进规范目录
   install(TARGETS math EXPORT mathTargets
       ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR})
   install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})

   install(EXPORT mathTargets
       FILE mathTargets.cmake
       NAMESPACE math::
       DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/math)

   configure_package_config_file(
       "${CMAKE_CURRENT_SOURCE_DIR}/cmake/mathConfig.cmake.in"
       "${CMAKE_CURRENT_BINARY_DIR}/mathConfig.cmake"
       INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/math)
   write_basic_package_version_file(
       "${CMAKE_CURRENT_BINARY_DIR}/mathConfigVersion.cmake"
       VERSION ${PROJECT_VERSION}
       COMPATIBILITY SameMajorVersion)

   install(FILES
       "${CMAKE_CURRENT_BINARY_DIR}/mathConfig.cmake"
       "${CMAKE_CURRENT_BINARY_DIR}/mathConfigVersion.cmake"
       DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/math)

.. code-block:: cmake

   # cmake/mathConfig.cmake.in
   @PACKAGE_INIT@

   include("${CMAKE_CURRENT_LIST_DIR}/mathTargets.cmake")

   check_required_components(math)

.. code-block:: cpp

   // include/math/math.h
   #pragma once
   int add(int a, int b);
   int mul(int a, int b);

.. code-block:: cpp

   // src/math.cpp
   #include "math/math.h"
   int add(int a, int b) { return a + b; }
   int mul(int a, int b) { return a * b; }

安装到指定前缀：

.. code-block:: bash

   cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/tmp/math-stage
   cmake --build build
   cmake --install build

输出结果类似如下：

.. code-block:: text

   -- Installing: .../math-stage/lib/libmath.a
   -- Installing: .../math-stage/lib/cmake/math/mathTargets.cmake
   -- Installing: .../math-stage/lib/cmake/math/mathTargets-release.cmake
   -- Installing: .../math-stage/lib/cmake/math/mathConfig.cmake
   -- Installing: .../math-stage/lib/cmake/math/mathConfigVersion.cmake
   -- Installing: .../math-stage/include/math/math.h

五、消费者工程：find_package 接入
--------------------------------

下游项目只需要一个查找前缀，剩下的交给包：

.. code-block:: cmake

   # consumer/CMakeLists.txt
   cmake_minimum_required(VERSION 3.20)
   project(math-consumer LANGUAGES CXX)

   # 命令行也可传：-DCMAKE_PREFIX_PATH=/tmp/math-stage
   list(APPEND CMAKE_PREFIX_PATH "/tmp/math-stage")

   find_package(math 1.0 REQUIRED CONFIG)     # 版本协商走 mathConfigVersion.cmake
   message(STATUS "找到 math: ${math_DIR}")

   add_executable(consumer src/main.cpp)
   target_link_libraries(consumer PRIVATE math::math)
   # 头文件路径、库位置、依赖链全部由 math::math 目标自动携带

.. code-block:: cpp

   // consumer/src/main.cpp
   #include <math/math.h>
   #include <iostream>

   int main() {
       std::cout << "add(2, 3) = " << add(2, 3) << std::endl;
       std::cout << "mul(4, 5) = " << mul(4, 5) << std::endl;
       return 0;
   }

配置、构建、运行：

.. code-block:: bash

   cmake -S consumer -B consumer/build -DCMAKE_PREFIX_PATH=/tmp/math-stage
   cmake --build consumer/build
   ./consumer/build/consumer.exe     # Linux/macOS：./consumer/build/consumer

输出结果类似如下：

.. code-block:: text

   -- 找到 math: .../math-stage/lib/cmake/math
   -- Configuring done (0.3s)
   -- Generating done (0.1s)
   [1/2] Building CXX object CMakeFiles/consumer.dir/src/main.cpp.obj
   [2/2] Linking CXX executable consumer.exe

六、开发期导出：export(EXPORT)
------------------------------

包还没到安装阶段，同工作区的兄弟项目就想用？``export(EXPORT)`` 把目标说明写到 **构建目录**，配合 ``CMAKE_PREFIX_PATH`` 指向构建目录即可使用（不产生 Config.cmake，仅供本机临时协作）：

.. code-block:: cmake

   export(EXPORT mathTargets
       FILE "${CMAKE_CURRENT_BINARY_DIR}/cmake/mathTargets.cmake"
       NAMESPACE math::)

七、练习任务
------------

任务 1：给 math 包加 ``find_dependency(Threads)``（假定 math 用了线程），验证消费者工程在无 Threads 环境下得到清晰的错误信息

.. code-block:: cmake

   include(CMakeFindDependencyMacro)
   find_dependency(Threads)

任务 2：把 ``COMPATIBILITY`` 改成 ``SameMinorVersion``，分别用 ``find_package(math 1.2.0)`` 与 ``find_package(math 1.3.0)`` 配置消费者，观察版本协商结果

任务 3：用 ``write_basic_package_version_file`` 的 ``ARCH_INDEPENDENT TRUE``（3.21+）生成不区分架构的版本文件，便于纯头文件包跨架构复用
