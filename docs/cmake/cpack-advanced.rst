CMake 打包进阶
==============

.. meta::
   :group: 进阶
   :summary: 组件化安装、包文件名定制、源码包、DEB/RPM/NSIS 变量与校验和，把 CPack 用到正式发布的水准。

“测试与打包”一章完成了 ZIP 打包的最小闭环。这一章面向真实发布：按组件拆分运行时与开发件、定制文件名与生成器、产出源码包、配置 DEB/RPM/NSIS 元数据。

一、组件化安装与打包
--------------------

先在 ``install()`` 上划分组件，再让 CPack 按组件出包：

.. code-block:: cmake

   install(TARGETS math-demo RUNTIME DESTINATION bin COMPONENT runtime)
   install(TARGETS math ARCHIVE DESTINATION lib COMPONENT devel)
   install(DIRECTORY include/ DESTINATION include COMPONENT devel)

   set(CPACK_COMPONENTS_ALL runtime devel)
   set(CPACK_COMPONENT_RUNTIME_DISPLAY_NAME "运行时")
   set(CPACK_COMPONENT_DEVEL_DISPLAY_NAME "开发文件")
   set(CPACK_ARCHIVE_COMPONENT_INSTALL ON)   # 压缩包按组件拆分

   include(CPack)

打出的包按组件拆分：

.. code-block:: bash

   cpack -G ZIP -B build/_pack

输出结果类似如下：

.. code-block:: text

   CPack: Create package using ZIP
   CPack: Install projects
   CPack: - Run preinstall target for: compack
   CPack: - Install project: compack [devel]
   CPack: - Install project: compack [runtime]
   CPack: Create package
   CPack: - package: .../build/_pack/compack-1.0.0-win64-devel.zip generated.
   CPack: - package: .../build/_pack/compack-1.0.0-win64-runtime.zip generated.

安装器类生成器（NSIS/WIX）会自动加组件选择页；只挑一部分打包时用 ``cpack -D CPACK_COMPONENTS_ALL=runtime``。

二、包文件名与生成器
--------------------

.. code-block:: cmake

   set(CPACK_PACKAGE_NAME "math-demo")
   set(CPACK_PACKAGE_VERSION ${PROJECT_VERSION})
   # 自定义文件名：去掉平台后缀或加日期
   set(CPACK_PACKAGE_FILE_NAME
       "${CPACK_PACKAGE_NAME}-${CPACK_PACKAGE_VERSION}-${CMAKE_SYSTEM_NAME}")
   # 一次产出多种格式
   set(CPACK_GENERATOR "TGZ;ZIP")
   set(CPACK_OUTPUT_FILE_PREFIX "${CMAKE_BINARY_DIR}/_dist")

.. csv-table:: 常用生成器
   :header: "生成器", "平台", "产物"

   "ZIP / TGZ / TAR", "全平台", "压缩包"
   "DEB", "Debian / Ubuntu", ".deb"
   "RPM", "Fedora / RHEL", ".rpm"
   "NSIS / WIX", "Windows", "安装向导 .exe / .msi"
   "ProductBuild", "macOS", ".pkg"

命令行 ``cpack -G ZIP`` 的优先级高于脚本里的 ``CPACK_GENERATOR``，CI 里常用它指定输出格式。

三、源码包
----------

发布二进制的同时产出可复现构建的源码包：

.. code-block:: cmake

   set(CPACK_SOURCE_GENERATOR "TGZ")
   set(CPACK_SOURCE_IGNORE_FILES
       "/build[^/]*/"          # 构建目录
       "/\\.git/"              # 版本库
       "\\.swp$" "/_deps/")
   include(CPack)

.. code-block:: bash

   cpack --config CPackSourceConfig.cmake -G TGZ -B build/_pack

``CPackSourceConfig.cmake`` 由 ``include(CPack)`` 自动生成，别与二进制包的 ``CPackConfig.cmake`` 混淆。

四、平台元数据速查
------------------

.. csv-table:: DEB
   :header: "变量", "作用"

   "CPACK_DEBIAN_PACKAGE_MAINTAINER", "维护者（必填，格式 ``名字 <邮箱>``）"
   "CPACK_DEBIAN_PACKAGE_DEPENDS", "依赖列表，如 ``libc6 (>= 2.31)``"
   "CPACK_DEBIAN_PACKAGE_SECTION", "分类：devel / utils / libs …"

.. csv-table:: RPM
   :header: "变量", "作用"

   "CPACK_RPM_PACKAGE_RELEASE", "发行号（发布修订用）"
   "CPACK_RPM_PACKAGE_LICENSE", "许可证字段"
   "CPACK_RPM_PACKAGE_REQUIRES", "依赖表达式"

.. csv-table:: NSIS / WIX
   :header: "变量", "作用"

   "CPACK_NSIS_MUI_ICON", "安装器图标"
   "CPACK_NSIS_MODIFY_PATH", "安装后是否把 bin 加入 PATH"
   "CPACK_WIX_PRODUCT_GUID", "固定 GUID，保证升级安装不重复"

五、校验与收尾
--------------

.. code-block:: cmake

   set(CPACK_STRIP_FILES TRUE)               # 去符号瘦身
   set(CPACK_PACKAGE_CHECKSUM "SHA256")      # 生成 .sha256 校验文件（4.2 起可多值）
   set(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_SOURCE_DIR}/LICENSE")

构建期钩子用 ``CPACK_PRE_BUILD_SCRIPTS`` / ``CPACK_POST_BUILD_SCRIPTS`` 指向脚本，打包前后做文件调整；符号链接与权限等细节由各生成器文档章节（``cpack-generators(7)``）覆盖。

六、完整可构建示例
------------------

组件化 ZIP 打包的全流程：

.. code-block:: cmake

   # CMakeLists.txt
   cmake_minimum_required(VERSION 3.20)
   project(compack VERSION 1.0.0 LANGUAGES CXX)

   include(GNUInstallDirs)

   add_library(math STATIC src/math.cpp)
   target_include_directories(math PUBLIC include)

   add_executable(math-demo src/main.cpp)
   target_link_libraries(math-demo PRIVATE math)

   install(TARGETS math-demo RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR} COMPONENT runtime)
   install(TARGETS math ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR} COMPONENT devel)
   install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR} COMPONENT devel)

   set(CPACK_PACKAGE_NAME "compack")
   set(CPACK_PACKAGE_VERSION ${PROJECT_VERSION})
   set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "组件化打包示例")
   set(CPACK_COMPONENTS_ALL runtime devel)
   set(CPACK_ARCHIVE_COMPONENT_INSTALL ON)

   include(CPack)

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
       std::cout << "add(1, 1) = " << add(1, 1) << std::endl;
       return 0;
   }

.. code-block:: bash

   cmake -S . -B build
   cmake --build build
   cpack -G ZIP -B build/_pack

解包检查 ``compack-1.0.0-win64-runtime.zip`` 只含 ``bin/math-demo.exe``，``-devel.zip`` 只含 ``lib`` 与 ``include``，组件隔离正确。

七、练习任务
------------

任务 1：把 ``CPACK_PACKAGE_FILE_NAME`` 改成带日期的格式并验证产出文件名

.. code-block:: cmake

   string(TIMESTAMP today "%Y%m%d")
   set(CPACK_PACKAGE_FILE_NAME "compack-${CPACK_PACKAGE_VERSION}-${today}")

任务 2：只打包 runtime 组件并检查 devel 头文件没有混入

.. code-block:: bash

   cpack -G ZIP -B build/_pack -D CPACK_COMPONENTS_ALL=runtime

任务 3：配置 ``CPACK_SOURCE_IGNORE_FILES`` 产出源码 TGZ，并在干净目录里解包走通 “配置 → 构建 → 测试”
