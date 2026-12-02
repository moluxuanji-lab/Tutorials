CMake 外部依赖进阶
==================

.. meta::
   :group: 工程化
   :summary: FindPython 系列、pkg-config 桥接、ExternalProject、FetchContent 进阶与依赖管理器接入点，覆盖各类第三方依赖的接入姿势。

“查找库与包”一章讲了 ``find_package`` 的两种模式。这一章补齐剩下几类依赖：Python 解释器、pkg-config 管理的库、需要在构建期从源码编译的外部工程，以及 FetchContent 的进阶玩法。

一、FindPython 系列
-------------------

CMake 内置三套等价的查找模块：``FindPython``（Python 2/3 自适应）、``FindPython3``、``FindPython2``，推荐按明确版本选 ``FindPython3``：

.. code-block:: cmake

   # CMakeLists.txt
   cmake_minimum_required(VERSION 3.20)
   project(py-demo LANGUAGES CXX)

   find_package(Python3 REQUIRED COMPONENTS Interpreter)   # 只要解释器
   message(STATUS "Python: ${Python3_EXECUTABLE} (${Python3_VERSION})")

   # 构建期调用脚本
   add_custom_target(py_report
       COMMAND ${Python3_EXECUTABLE} -c "import sys; print('python ok', sys.version_info[0])"
       VERBATIM)

组件决定拿到什么：

.. csv-table::
   :header: "组件", "提供的东西"

   "Interpreter", "``Python3_EXECUTABLE`` 与 ``Python3::Interpreter`` 目标"
   "Development.Module", "嵌入 Python 用的头文件与链接库（不做扩展模块可用 Module）"
   "Development.Embed", "完整嵌入解释器所需的一切"
   "NumPy", "``NumPy::NumPy``（需要 Development）"

常见用法速查：

.. code-block:: cmake

   # 探测而不强制
   find_package(Python3 COMPONENTS Interpreter)
   if(Python3_FOUND)
       message(STATUS "找到 Python ${Python3_VERSION}")
   endif()

   # 多版本共存：提示词搜索策略
   set(Python3_FIND_STRATEGY VERSION)     # 优先满足版本要求（默认 LOCATION）

   # 虚拟环境优先：4.0 起默认偏向当前激活的虚拟环境
   # 交叉编译时用 CMAKE_FIND_ROOT_PATH 收敛搜索范围（见跨平台章）

.. note::

   ``find_package(Python3)`` 命中的版本可变量都以 ``Python3_`` 开头；不要混用 ``FindPython`` 与 ``FindPython3`` 的结果变量。4.1 起同一目录多次调用可用 ``Python_ARTIFACTS_PREFIX`` 区分产物前缀。

二、pkg-config 桥接
-------------------

很多系统库只提供 ``.pc`` 文件。``FindPkgConfig`` 模块把 pkg-config 的查询结果包装成导入目标：

.. code-block:: cmake

   find_package(PkgConfig REQUIRED)
   pkg_check_modules(GLIB REQUIRED IMPORTED_TARGET glib-2.0)

   add_executable(app src/main.cpp)
   target_link_libraries(app PRIVATE PkgConfig::GLIB)

``IMPORTED_TARGET`` 生成 ``PkgConfig::<名字>`` 目标，头文件路径与链接参数随目标传递，比手拼 ``${GLIB_INCLUDE_DIRS}`` 可靠。该方式需要系统装有 pkg-config（Windows 上常由 MSYS2 / vcpkg 提供）。

三、ExternalProject：构建期外部工程
-----------------------------------

``FetchContent`` 在 **配置期** 把源码并入构建图；``ExternalProject_Add`` 则在 **构建期** 单独走一遍下载 → 配置 → 编译 → 安装，适合大型外部项目或需要独立构建参数的场景：

.. code-block:: cmake

   include(ExternalProject)
   ExternalProject_Add(
       zlib_ext
       URL        https://github.com/madler/zlib/releases/download/v1.3.1/zlib-1.3.1.tar.gz
       PREFIX     ${CMAKE_BINARY_DIR}/external/zlib
       CMAKE_ARGS -DCMAKE_INSTALL_PREFIX=${CMAKE_BINARY_DIR}/external/stage
       BUILD_BYPRODUCTS ${CMAKE_BINARY_DIR}/external/stage/lib/libz.a
   )

   # 使用外部工程的产物：手动声明导入目标，依赖加到构建期
   add_library(zlib STATIC IMPORTED)
   set_target_properties(zlib PROPERTIES
       IMPORTED_LOCATION ${CMAKE_BINARY_DIR}/external/stage/lib/libz.a)
   add_dependencies(zlib zlib_ext)

.. csv-table:: FetchContent 与 ExternalProject 对比
   :header: "维度", "FetchContent", "ExternalProject"

   "并入时机", "配置期，同一构建图", "构建期，独立子构建"
   "IDE 可见", "源码出现在工程里，可跳转", "不出现，黑盒"
   "依赖推导", "全自动（target 级）", "需手动 add_dependencies / BUILD_BYPRODUCTS"
   "典型用途", "小型源码库（fmt、json）", "大型项目、工具链程序（qemu、protobuf 编译器）"

四、FetchContent 进阶
---------------------

基础用法见 “自定义模块与脚本” 一章。真实项目还要处理 “系统里已经有了” 与 “离线构建” 两个问题：

.. code-block:: cmake

   include(FetchContent)
   FetchContent_Declare(
       fmt
       GIT_REPOSITORY https://github.com/fmtlib/fmt.git
       GIT_TAG        11.1.4
       GIT_SHALLOW    TRUE              # 浅克隆，加速下载
   )

   # 1) 已安装的 fmt 优先（find_package 找到就不下载源码；3.24+）
   set(FETCHCONTENT_TRY_FIND_PACKAGE_MODE ALWAYS)
   FetchContent_MakeAvailable(fmt)

   # 2) 让 find_package(fmt) 直接落到 FetchContent 的声明上（3.24+）
   FetchContent_Declare(fmt2 URL ... OVERRIDE_FIND_PACKAGE)

   # 3) 排除出默认构建（单独 --target 才构建）
   FetchContent_Declare(ext_test ... EXCLUDE_FROM_ALL)

.. csv-table::
   :header: "开关", "含义"

   "FETCHCONTENT_TRY_FIND_PACKAGE_MODE", "ALWAYS / NEVER / 默认；控制是否先用 find_package"
   "FETCHCONTENT_SOURCE_DIR_<名字>", "指向本地源码镜像，离线构建/审查源码用"
   "FETCHCONTENT_BASE_DIR", "源码缓存根目录（默认 build/_deps）"
   "FETCHCONTENT_QUIET", "静默下载过程输出"

五、依赖管理器与项目入口
------------------------

vcpkg、conan 等依赖管理器的标准接入点是 ``CMAKE_TOOLCHAIN_FILE``（vcpkg）或 ``CMAKE_PROJECT_TOP_LEVEL_INCLUDES``（3.24+，在 ``project()`` 之前注入模块）。以 vcpkg 为例：

.. code-block:: bash

   cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake

接入后 ``find_package`` 自动重定向到 vcpkg 安装的库，项目脚本零改动。Conan 2 则推荐 ``conan_provider.cmake`` + ``CMAKE_PROJECT_TOP_LEVEL_INCLUDES``：

.. code-block:: bash

   cmake -S . -B build \
       -DCMAKE_PROJECT_TOP_LEVEL_INCLUDES=conan_provider.cmake

六、练习任务
------------

任务 1：用 FindPython3 打印本机 Python 路径，并注册一个 ``py_report`` 目标

.. code-block:: cmake

   find_package(Python3 REQUIRED COMPONENTS Interpreter)
   add_custom_target(py_report
       COMMAND ${Python3_EXECUTABLE} -c "import sys; print(sys.version)"
       VERBATIM)

任务 2：对比 ``ExternalProject_Add`` 与 ``FetchContent_Declare`` 下载同一小库的配置、构建耗时

任务 3：用 ``FETCHCONTENT_SOURCE_DIR_FMT`` 指向本地 fmt 源码目录，验证离线配置
