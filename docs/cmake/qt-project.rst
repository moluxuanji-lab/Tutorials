CMake 构建 Qt 项目
==================

.. meta::
   :group: 进阶
   :summary: 用 CMake 构建 Qt 6 应用：find_package、qt_standard_project_setup、qt_add_executable 与运行部署。

Qt 6 官方构建系统就是 CMake。本章用一个最小的 Widgets 应用演示完整流程，示例基于 Qt 6.12（MinGW 64 位套件），其他版本与套件命令完全一致。

一、项目结构
------------

.. code-block:: text

   qt-demo/
   ├── CMakeLists.txt
   └── src/
       └── main.cpp

二、CMakeLists.txt
------------------

.. code-block:: cmake

   # CMakeLists.txt
   cmake_minimum_required(VERSION 3.21)
   project(qt-demo VERSION 1.0.0 LANGUAGES CXX)

   set(CMAKE_CXX_STANDARD 17)
   set(CMAKE_CXX_STANDARD_REQUIRED ON)

   # CONFIG 模式查找 Qt6 的 Widgets 组件
   find_package(Qt6 REQUIRED COMPONENTS Widgets)

   # Qt 宏（moc/uic/rcc、动态库路径等）一次性配好
   qt_standard_project_setup()

   # qt_add_executable 会自动处理 moc 等预处理
   qt_add_executable(qt-demo src/main.cpp)

   target_link_libraries(qt-demo PRIVATE Qt6::Widgets)

关键命令说明：

.. csv-table::
   :header: "命令", "作用"

   "find_package(Qt6 COMPONENTS Widgets REQUIRED CONFIG)", "找到 Qt6 的 Widgets 组件及其依赖"
   "qt_standard_project_setup()", "Qt 6.3+ 提供：启用自动 moc/uic/rcc、设置 Qt 级 C++ 标准"
   "qt_add_executable(...)", "add_executable 的 Qt 版，自动挂接预处理工具"
   "target_link_libraries(... Qt6::Widgets)", "链接 Widgets；头文件路径与宏随目标传递"

三、源代码
----------

.. code-block:: cpp

   // src/main.cpp
   #include <QApplication>
   #include <QLabel>
   #include <QPushButton>
   #include <QVBoxLayout>
   #include <QWidget>

   int main(int argc, char *argv[]) {
       QApplication app(argc, argv);

       QWidget window;
       window.setWindowTitle("CMake + Qt6");
       window.resize(320, 160);

       auto *layout = new QVBoxLayout(&window);
       auto *label  = new QLabel("Hello, CMake!", &window);
       auto *button = new QPushButton("退出", &window);
       layout->addWidget(label);
       layout->addWidget(button);

       QObject::connect(button, &QPushButton::clicked, &app, &QApplication::quit);

       window.show();
       return app.exec();
   }

信号槽通过 ``&QPushButton::clicked`` 的函数指针写法连接，编译期即可检查签名，无需 ``SIGNAL()/SLOT()`` 宏。

四、配置与构建
--------------

Qt 是 CONFIG 模式的包，需要告诉 CMake 去 Qt 安装目录找。以 Qt 安装在 ``C:/Qt``、套件为 ``6.12.0/mingw_64`` 为例：

.. code-block:: bash

   cmake -S . -B build -G Ninja \
       -DCMAKE_PREFIX_PATH=C:/Qt/6.12.0/mingw_64
   cmake --build build

输出结果类似如下：

.. code-block:: text

   -- The CXX compiler identification is GNU 15.1.0
   -- Detecting CXX compile features - done
   -- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
   -- Found Widgets: TRUE
   -- Configuring done (1.2s)
   -- Generating done (0.1s)
   [2/3] Building CXX object CMakeFiles/qt-demo.dir/src/main.cpp.obj
   [3/3] Linking CXX executable qt-demo.exe

在 Qt Creator 里开发时，IDE 会自动设置 ``CMAKE_PREFIX_PATH`` 并选择套件，命令行反而简单；只有脱离 IDE 构建时才需要上面两条命令。

五、运行与部署
--------------

直接双击 ``qt-demo.exe`` 会因缺少 Qt DLL 报错。三种解决方式：

.. code-block:: bash

   # 方式一：临时把 Qt 的 bin 目录加入 PATH 再运行
   PATH="C:/Qt/6.12.0/mingw_64/bin:$PATH" ./build/qt-demo.exe

   # 方式二（发布推荐）：windeployqt 把所需 DLL 与插件复制到产物目录
   C:/Qt/6.12.0/mingw_64/bin/windeployqt build/qt-demo.exe

   # 方式三：Qt Creator 直接点运行（内部就是方式一）

``windeployqt`` 之后的 ``build`` 目录即是可分发的最小集合；再配合 CPack 打包安装器就能交付用户。

六、带界面的完整工程还差什么
----------------------------

真实 Qt 工程通常还要加：

.. code-block:: cmake

   # 资源文件（.qrc）
   qt_add_resources(qt-demo "res"
       PREFIX "/"
       FILES assets/logo.png)

   # 翻译（.ts -> .qm）
   find_package(Qt6 REQUIRED COMPONENTS LinguistTools)
   qt_add_translations(qt-demo TS_FILES qt-demo_zh_CN.ts)

   # Windows 下不弹控制台
   set_target_properties(qt-demo PROPERTIES WIN32_EXECUTABLE TRUE)

.. csv-table:: Qt 与 CMake 常见组合
   :header: "需求", "做法"

   "信号槽自动展开（Q_OBJECT）", "qt_add_executable / AUTOMOC ON"
   ".ui 界面文件", "qt_add_executable 源列表加入 .ui，或 AUTOUIC"
   "资源图标与样式", "qt_add_resources 或 .qrc"
   "静态发布", "改用 Qt 静态库套件并处理许可合规"

七、练习任务
------------

任务 1：给窗口添加一个 ``QLineEdit``，按钮点击时读取文本并更新标签

任务 2：把 ``CMAKE_PREFIX_PATH`` 写进 ``CMakeUserPresets.json``（不入库），``CMakePresets.json`` 里保留通用配置

任务 3：用 ``windeployqt`` 部署产物，并压缩成 ZIP 验证可在无 Qt 环境的机器上运行
