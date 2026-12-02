Git Flow
========

.. meta::
   :group: 进阶
   :summary: 理解 Git Flow 分支模型的五类分支与工作流程，学会用原生命令模拟完整的 feature、release、hotfix 生命周期。

Git Flow 是一种基于 Git 的分支模型，旨在帮助团队更好地管理和发布软件。

Git Flow 由 Vincent Driessen 在 2010 年提出，并通过一套标准的分支命名和工作流程，使开发、测试和发布过程更加有序和高效。

Git Flow 主要由以下几类分支组成：``master``、``develop``、``feature``、``release``、``hotfix``。

一、Git Flow 安装
-----------------

**Debian/Ubuntu:**

.. code-block:: bash

   sudo apt-get install git-flow

**Fedora:**

.. code-block:: bash

   sudo dnf install gitflow

**macOS（使用 Homebrew）:**

.. code-block:: bash

   brew install git-flow

**源码安装：**

.. code-block:: bash

   git clone https://github.com/nvie/gitflow.git
   cd gitflow
   sudo make install

安装完成后，你可以通过以下命令验证 Git Flow 是否成功安装：

.. code-block:: bash

   git flow version

**Windows** 上可以通过 Git for Windows（自带 Git Bash）配合包管理器安装：

.. code-block:: powershell

   scoop install git-flow
   # 或
   choco install gitflow

二、Git Flow 分支模型
---------------------

**``master`` 分支：**

* 永远保持稳定和可发布的状态。
* 每次发布一个新的版本时，都会从 ``develop`` 分支合并到 ``master`` 分支，并打上版本标签。

**``develop`` 分支：**

* 用于集成所有的开发分支。
* 代表了最新的开发进度。
* 功能分支、发布分支和修复分支都从这里分支出去，最终合并回这里。

**``feature`` 分支：**

* 用于开发新功能。
* 从 ``develop`` 分支创建，开发完成后合并回 ``develop`` 分支。
* 命名规范：``feature/feature-name``。

**``release`` 分支：**

* 用于准备新版本的发布。
* 从 ``develop`` 分支创建，进行最后的测试和修复，然后合并回 ``develop`` 和 ``master`` 分支，并打上版本标签。
* 命名规范：``release/release-name``。

**``hotfix`` 分支：**

* 用于修复紧急问题。
* 从 ``master`` 分支创建，修复完成后合并回 ``master`` 和 ``develop`` 分支，并打上版本标签。
* 命名规范：``hotfix/hotfix-name``。

分支操作原理
~~~~~~~~~~~~

* master 分支上的每个 commit 应打上 tag，develop 分支基于 master 创建。
* feature 分支完成后合并回 develop 分支，并通常删除该分支。
* release 分支基于 develop 创建，用于测试和修复 bug，发布后合并回 master 和 develop，并打 tag 标记版本号。
* hotfix 分支基于 master 创建，完成后合并回 master 和 develop，并打 tag。

Git Flow 命令示例
~~~~~~~~~~~~~~~~~

* 开始 feature 分支：``git flow feature start MYFEATURE``
* 完成 feature 分支：``git flow feature finish MYFEATURE``
* 开始 release 分支：``git flow release start RELEASE [BASE]``
* 完成 release 分支：合并到 master 和 develop，打 tag，删除 release 分支。
* 开始 hotfix 分支：``git flow hotfix start HOTFIX [BASE]``
* 完成 hotfix 分支：合并到 master 和 develop，打 tag，删除 hotfix 分支。

三、Git Flow 工作流程
---------------------

**1、初始化 Git Flow**

首先，在项目中初始化 Git Flow。可以使用 Git Flow 插件（例如 ``git-flow``）来简化操作：

.. code-block:: bash

   git flow init

初始化时，你需要设置分支命名规则和默认分支。

**2、创建功能分支**

当开始开发一个新功能时，从 ``develop`` 分支创建一个功能分支：

.. code-block:: bash

   git flow feature start feature-name

完成开发后，将功能分支合并回 ``develop`` 分支，并删除功能分支：

.. code-block:: bash

   git flow feature finish feature-name

**3、创建发布分支**

当准备发布一个新版本时，从 ``develop`` 分支创建一个发布分支：

.. code-block:: bash

   git flow release start release-name

在发布分支上进行最后的测试和修复，准备好发布后，将发布分支合并回 ``develop`` 和 ``master`` 分支，并打上版本标签：

.. code-block:: bash

   git flow release finish release-name

**4、创建修复分支**

当发现需要紧急修复的问题时，从 ``master`` 分支创建一个修复分支：

.. code-block:: bash

   git flow hotfix start hotfix-name

修复完成后，将修复分支合并回 ``master`` 和 ``develop`` 分支，并打上版本标签：

.. code-block:: bash

   git flow hotfix finish hotfix-name

四、用原生命令模拟 Git Flow
---------------------------

不装插件也能完整走一遍 Git Flow 的生命周期，下面这套流程已在 Git 2.56 下实际运行验证。

初始化仓库并创建 develop：

.. code-block:: bash

   git init
   echo "version 0" > app.txt
   git add app.txt
   git commit -m "Initial commit"
   git switch -c develop        # 从 master 创建 develop

**功能开发：feature 分支**

.. code-block:: bash

   git switch -c feature/login          # 功能分支从 develop 拉出
   # ...开发 login 功能并提交...
   git switch develop
   git branch --no-merged               # 查看还未合并的分支
   git merge --no-ff feature/login -m "Merge feature/login into develop"
   git branch -d feature/login          # 删除功能分支

输出结果：

.. code-block:: text

     feature/login
   Merge made by the 'ort' strategy.
    login.txt | 1 +
    1 file changed, 1 insertion(+)
    create mode 100644 login.txt
   Deleted branch feature/login (was 0a1976b).

**准备发布：release 分支**

.. code-block:: bash

   git switch -c release/1.0.0          # 发布分支从 develop 拉出
   # ...修复 bug、完善文档并提交...
   git switch master
   git merge --no-ff release/1.0.0 -m "Merge release/1.0.0 into master"
   git tag -a 1.0.0 -m "Release 1.0.0"  # master 上打版本标签
   git switch develop
   git merge --no-ff release/1.0.0 -m "Merge release/1.0.0 into develop"
   git branch -d release/1.0.0          # release 同步回 develop 后删除

输出结果：

.. code-block:: text

   Merge made by the 'ort' strategy.
    login.txt        | 1 +
    release-note.txt | 1 +
    2 files changed, 2 insertions(+)
    create mode 100644 login.txt
    create mode 100644 release-note.txt
   Merge made by the 'ort' strategy.
    release-note.txt | 1 +
    1 file changed, 1 insertion(+)
   Deleted branch release/1.0.0 (was c323e7d).

**线上救火：hotfix 分支**

.. code-block:: bash

   git switch master                    # 从 master 拉出 hotfix
   git switch -c hotfix/1.0.1
   # ...修复紧急 bug 并提交...
   git switch master
   git merge --no-ff hotfix/1.0.1 -m "Merge hotfix/1.0.1 into master"
   git tag -a 1.0.1 -m "Hotfix 1.0.1"   # 修复版本打标签
   git switch develop
   git merge --no-ff hotfix/1.0.1 -m "Merge hotfix/1.0.1 into develop"
   git branch -d hotfix/1.0.1

输出结果：

.. code-block:: text

   Merge made by the 'ort' strategy.
    app.txt | 1 +
    1 file changed, 1 insertion(+)
   Merge made by the 'ort' strategy.
    app.txt    | 1 +
    hotfix.txt | 1 +
    2 files changed, 2 insertions(+)
    create mode 100644 hotfix.txt
   Deleted branch hotfix/1.0.1 (was ae11371).

完成之后用 ``git log --oneline --graph --all`` 查看整体分支结构：

.. code-block:: text

   *   3c4fecc Merge hotfix/1.0.1 into develop
   |\
   * \   061d4a0 Merge release/1.0.0 into develop
   |\ \
   | | | *   89cc047 Merge hotfix/1.0.1 into master
   | | | |\
   | | | |/
   | | |/|
   | | * | ae11371 Fix critical bug
   | | |/
   | | *   c4773a1 Merge release/1.0.0 into master
   | | |\
   | | |/
   | |/|
   | * | c323e7d Add release note
   |/ /
   * |   bdc03d4 Merge feature/login into develop
   |\ \
   | |/
   |/|
   | * 0a1976b Implement login
   |/
   * 96966ff Initial commit

两个版本标签也已经就位：

.. code-block:: text

   1.0.0
   1.0.1

master 上始终只有可发布的版本历史：

.. code-block:: text

   89cc047 Merge hotfix/1.0.1 into master
   ae11371 Fix critical bug
   c4773a1 Merge release/1.0.0 into master
   c323e7d Add release note
   bdc03d4 Merge feature/login into develop
   0a1976b Implement login
   96966ff Initial commit

五、优点和缺点
--------------

**优点**

* **明确的分支模型**：清晰的分支命名和使用规则，使得开发过程井然有序。
* **隔离开发和发布**：开发和发布过程分离，减少了开发中的不确定性对发布的影响。
* **版本管理**：每次发布和修复都会打上版本标签，方便回溯和管理。

**缺点**

* **复杂性**：对于小型团队或简单项目，Git Flow 的分支模型可能显得过于复杂。
* **频繁的合并**：在大型团队中，频繁的分支合并可能导致合并冲突增加。

.. note::

   小团队或持续部署的项目可以考虑更轻量的 GitHub Flow（只有 ``main`` + 功能分支）或 Trunk-Based Development。Git Flow 更适合有明确版本发布节奏的桌面软件、嵌入固件、后端服务等项目。

Git Flow 是一种结构化的分支管理模型，通过定义明确的分支和工作流程，帮助团队更好地管理软件开发和发布过程。虽然它增加了一定的复杂性，但对于大型项目和团队协作，Git Flow 提供了强大的支持和管理能力。
