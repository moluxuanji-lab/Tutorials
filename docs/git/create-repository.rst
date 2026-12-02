Git 创建仓库
============

.. meta::
   :group: 核心概念
   :summary: 使用 git init 初始化仓库、git clone 克隆已有仓库，并掌握仓库级配置的查看与修改。

本章节介绍如何创建一个 Git 仓库。你可以使用一个已经存在的目录作为 Git 仓库，也可以从远程仓库克隆一个新仓库。

一、git init
------------

Git 使用 **git init** 命令来初始化一个 Git 仓库，Git 的很多命令都需要在 Git 的仓库中运行，所以 **git init** 是使用 Git 的第一个命令。

在执行完成 **git init** 命令后，Git 仓库会生成一个 ``.git`` 目录，该目录包含了资源的所有元数据，其他的项目目录保持不变。

使用方法
~~~~~~~~

进入你想要创建仓库的目录，或者先创建一个新的目录：

.. code-block:: bash

   mkdir my-project
   cd my-project

使用当前目录作为 Git 仓库，我们只需使它初始化：

.. code-block:: bash

   git init

输出结果：

.. code-block:: text

   Initialized empty Git repository in ~/my-project/.git/

该命令执行完后会在当前目录生成一个 ``.git`` 目录。

使用我们指定目录作为 Git 仓库：

.. code-block:: bash

   git init newrepo

输出结果：

.. code-block:: text

   Initialized empty Git repository in ~/newrepo/.git/

初始化后，会在 newrepo 目录下出现一个名为 ``.git`` 的目录，所有 Git 需要的数据和资源都存放在这个目录中。

第一次提交
~~~~~~~~~~

如果当前目录下有几个文件想要纳入版本控制，需要先用 git add 命令告诉 Git 开始对这些文件进行跟踪，然后提交：

.. code-block:: bash

   git add *.c
   git add README
   git commit -m '初始化项目版本'

以上命令将目录下以 ``.c`` 结尾及 README 文件提交到仓库中（已实际运行验证）：

.. code-block:: text

   [master (root-commit) 2ac1880] 初始化项目版本
    2 files changed, 4 insertions(+)
    create mode 100644 README
    create mode 100644 hello.c

.. note::

   在 Linux 系统中，commit 信息使用单引号 ``'``；在 Windows 系统中，commit 信息使用双引号 ``"``。所以在 Git Bash 中 ``git commit -m '提交说明'`` 是可以的，但在 Windows 命令行（cmd.exe）中就要使用双引号 ``git commit -m "提交说明"``，否则提交说明会被拆散导致报错。

二、git clone
-------------

我们使用 **git clone** 从现有 Git 仓库中拷贝项目（类似 **svn checkout**）。

克隆仓库的命令格式为：

.. code-block:: bash

   git clone <repo>

如果我们需要克隆到指定的目录，可以使用以下命令格式：

.. code-block:: bash

   git clone <repo> <directory>

**参数说明：**

* **repo:** Git 仓库。
* **directory:** 本地目录。

比如，要克隆 Ruby 语言的 Git 代码仓库 Grit，可以用下面的命令：

.. code-block:: bash

   git clone git://github.com/schacon/grit.git

执行该命令后，会在当前目录下创建一个名为 grit 的目录，其中包含一个 ``.git`` 的目录，用于保存下载下来的所有版本记录。

如果要自己定义要新建的项目目录名称，可以在上面的命令末尾指定新的名字：

.. code-block:: bash

   git clone git://github.com/schacon/grit.git mygrit

克隆本地仓库
~~~~~~~~~~~~

克隆不一定要来自远程服务器，本地仓库同样可以克隆（已实际运行验证）：

.. code-block:: bash

   git clone my-project my-project-copy

输出结果：

.. code-block:: text

   Cloning into 'my-project-copy'...
   done.

克隆完成后，目标目录里包含原仓库的全部文件和完整的 ``.git`` 版本库：

.. code-block:: text

   .git
   README
   hello.c

git clone 时可以使用不同的协议，其中最常用的是 SSH，因为速度较快，还可以配置公钥免输入密码：

.. code-block:: bash

   git clone git@github.com:fsliurujie/test.git      # SSH 协议
   git clone git://github.com/fsliurujie/test.git     # Git 协议
   git clone https://github.com/fsliurujie/test.git   # HTTPS 协议

浅克隆与部分克隆
~~~~~~~~~~~~~~~~

仓库很大、只想拿最近一次提交做构建时，没必要下载全部历史（官方文档：`git-clone <https://git-scm.com/docs/git-clone>`_）：

.. code-block:: bash

   git clone --depth 1 https://github.com/example/big-repo.git    # 只取最近 1 次提交
   git clone --depth 1 --single-branch --branch main <repo>       # 只取一个分支
   git clone --shallow-since="2026-01-01" <repo>                  # 只取指定日期之后的提交
   git clone --depth 1 --shallow-exclude=v1.0 <repo>              # 排除某个标签之前的历史
   git fetch --unshallow                                          # 之后需要完整历史时补全

部分克隆把大文件（blob）延迟到真正需要时再下载，适合历史里存了很多二进制资源的仓库：

.. code-block:: bash

   git clone --filter=blob:none <repo>    # 只取提交与目录树，blob 按需下载
   git clone --filter=tree:0 <repo>       # 连目录树也延迟，更激进

.. note::

   浅克隆会限制 ``git log``、``git blame`` 的可查范围，``git merge-base`` 也可能找不到共同祖先；需要完整历史时用 ``git fetch --unshallow`` 补全。部分克隆需要服务端支持 ``uploadpack.allowFilter``。克隆时加 ``--recurse-submodules`` 可以一并初始化子模块（详见“Git 远程仓库”一章）。

三、配置
--------

git 的设置使用 git config 命令。

显示当前的 git 配置信息：

.. code-block:: bash

   git config --list

在仓库内执行时，会同时显示仓库级与全局级配置（已实际运行验证）：

.. code-block:: text

   user.name=demo
   user.email=you@example.com
   core.repositoryformatversion=0
   core.filemode=false
   core.bare=false
   core.logallrefupdates=true
   core.ignorecase=true

编辑 git 配置文件：

.. code-block:: bash

   git config -e            # 针对当前仓库

或者：

.. code-block:: bash

   git config -e --global   # 针对系统上所有仓库

设置提交代码时的用户信息：

.. code-block:: bash

   git config --global user.name "demo"
   git config --global user.email "you@example.com"

如果去掉 **--global** 参数则只对当前仓库有效，配置保存在 ``.git/config`` 文件里。

.. tip::

   ``git init`` 只是创建了一个空仓库，此时工作区里的文件还没有被跟踪。要判断一个文件是否被跟踪，可以看 ``git status`` 的输出：出现在 "Untracked files" 里就是未跟踪，出现在 "Changes to be committed" 里就是已暂存等待提交。
