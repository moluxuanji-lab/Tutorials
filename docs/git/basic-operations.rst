Git 基本操作
============

.. meta::
   :group: 常用操作
   :summary: 掌握 git clone、push、add、commit、checkout、pull 六大常用命令，理解文件在未跟踪、已暂存、已修改、已提交状态间的流转。

Git 的工作就是创建和保存你项目的快照及与之后的快照进行对比。

本章将对有关创建与提交你的项目快照的命令作介绍。

Git 常用的是以下 6 个命令：**git clone**、**git push**、**git add**、**git commit**、**git checkout**、**git pull**，后面我们会详细介绍。

**说明：**

* workspace：工作区
* staging area：暂存区/缓存区
* local repository：版本库或本地仓库
* remote repository：远程仓库

一个简单的操作步骤：

.. code-block:: bash

   git init
   git add .
   git commit

* git init - 初始化仓库。
* git add . - 添加文件到暂存区。
* git commit - 将暂存区内容添加到仓库中。

一、命令总览
------------

创建仓库的命令：

.. csv-table:: 创建仓库命令
   :header: "命令", "说明"

   "``git init``", "初始化仓库"
   "``git clone``", "拷贝一份远程仓库，也就是下载一个项目"

提交与修改的命令：

.. csv-table:: 提交与修改命令
   :header: "命令", "说明"

   "``git add``", "添加文件到暂存区"
   "``git status``", "查看仓库当前的状态，显示有变更的文件"
   "``git diff``", "比较文件的不同，即暂存区和工作区的差异"
   "``git difftool``", "使用外部差异工具查看和比较文件的更改"
   "``git range-diff``", "比较两个提交范围之间的差异"
   "``git commit``", "提交暂存区到本地仓库"
   "``git reset``", "回退版本"
   "``git rm``", "将文件从暂存区和工作区中删除"
   "``git mv``", "移动或重命名工作区文件"
   "``git notes``", "添加注释"
   "``git checkout``", "分支切换"
   "``git switch``（Git 2.23 版本引入）", "更清晰地切换分支"
   "``git restore``（Git 2.23 版本引入）", "恢复或撤销文件的更改"
   "``git show``", "显示 Git 对象的详细信息"

提交日志的命令：

.. csv-table:: 提交日志命令
   :header: "命令", "说明"

   "``git log``", "查看历史提交记录"
   "``git blame <file>``", "以列表形式查看指定文件的历史修改记录"
   "``git shortlog``", "生成简洁的提交日志摘要"
   "``git describe``", "生成一个可读的字符串，基于标签系统描述当前的提交"

远程操作的命令：

.. csv-table:: 远程操作命令
   :header: "命令", "说明"

   "``git remote``", "远程仓库操作"
   "``git fetch``", "从远程获取代码库"
   "``git pull``", "下载远程代码并合并"
   "``git push``", "上传远程代码并合并"
   "``git submodule``", "管理包含其他 Git 仓库的项目"

二、Git 文件状态
----------------

Git 的文件状态流转发生在工作目录（Working Directory）、暂存区（Staging Area）、本地仓库（Local Repository）三个区域之间。了解这些概念及其交互方式是掌握 Git 的关键。

在工作目录中的文件可能有以下几种状态：

* **未跟踪（Untracked）**：新创建的文件，未被 Git 记录。
* **已修改（Modified）**：已被 Git 跟踪的文件发生了更改，但这些更改还没有被提交到 Git 记录中。
* **已暂存（Staged）**：使用 ``git add`` 把修改登记到暂存区，等待提交。
* **已提交（Committed）**：使用 ``git commit`` 提交后，这些更改被记录下来，工作区回到干净状态。

状态转换流程
~~~~~~~~~~~~

下面用一个全新的仓库演示一次完整的状态流转（已实际运行验证）。

**未跟踪（Untracked）**：新创建的文件最初是未跟踪的。它们存在于工作目录中，但没有被 Git 跟踪：

.. code-block:: bash

   touch newfile.txt       # 创建一个新文件
   git status              # 查看状态，显示 newfile.txt 未跟踪
   git status -s           # 简短输出

输出结果：

.. code-block:: text

   On branch master

   No commits yet

   Untracked files:
     (use "git add <file>..." to include in what will be committed)
   	newfile.txt

   nothing added to commit but untracked files present (use "git add" to track)

   ?? newfile.txt

**已暂存（Staged）**：通过 ``git add`` 命令将未跟踪的文件添加到暂存区后，文件变为已跟踪状态：

.. code-block:: bash

   git add newfile.txt     # 添加文件到暂存区
   git status
   git status -s

输出结果：

.. code-block:: text

   On branch master

   No commits yet

   Changes to be committed:
     (use "git rm --cached <file>..." to unstage)
   	new file:   newfile.txt

   A  newfile.txt

**已修改（Modified）**：对已跟踪的文件进行更改后，这些更改会显示为已修改状态，但这些更改还未添加到暂存区：

.. code-block:: bash

   echo "Hello, World!" > newfile.txt   # 修改文件
   git status
   git status -s
   git diff                             # 查看工作区与暂存区的差异

输出结果：

.. code-block:: text

   On branch master

   No commits yet

   Changes to be committed:
     (use "git rm --cached <file>..." to unstage)
   	new file:   newfile.txt

   Changes not staged for commit:
     (use "git add <file>..." to update what will be committed)
     (use "git restore <file>..." to discard changes in working directory)
   	modified:   newfile.txt

   AM newfile.txt

   diff --git a/newfile.txt b/newfile.txt
   index e69de29..8ab686e 100644
   --- a/newfile.txt
   +++ b/newfile.txt
   @@ -0,0 +1 @@
   +Hello, World!

**已暂存（Staged）**：使用 ``git add`` 命令将修改过的文件再次添加到暂存区后，文件进入已暂存状态，等待提交：

.. code-block:: bash

   git add newfile.txt     # 添加文件到暂存区
   git status -s

输出结果：

.. code-block:: text

   A  newfile.txt

**已提交（Committed）**：使用 ``git commit`` 命令将暂存区的更改提交到本地仓库后，这些更改被记录下来，文件状态返回为已跟踪的干净状态：

.. code-block:: bash

   git commit -m "Added newfile.txt"
   git status

输出结果：

.. code-block:: text

   [master (root-commit) 7da7ee8] Added newfile.txt
    1 file changed, 1 insertion(+)
    create mode 100644 newfile.txt

   On branch master
   nothing to commit, working tree clean

三、更多提交与修改操作
----------------------

git commit -am：一步完成 add + commit
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

对**已被跟踪**的文件做修改后，可以省略 ``git add``：

.. code-block:: bash

   echo "Line three." >> newfile.txt
   git commit -am "Add line three"

输出结果：

.. code-block:: text

   [master 438e858] Add line three
    1 file changed, 1 insertion(+)

.. warning::

   ``git commit -am`` 只对**已跟踪**的文件生效。新建的文件还是未跟踪状态时，必须先显式 ``git add``。

git diff 的三种视角
~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   git diff                  # 工作区 vs 暂存区
   git diff --cached         # 暂存区 vs 最新提交（HEAD）
   git diff --stat           # 只看改动统计

工作区与暂存区差异示例（修改未暂存时）：

.. code-block:: text

   diff --git a/newfile.txt b/newfile.txt
   index 8ab686e..921ef32 100644
   --- a/newfile.txt
   +++ b/newfile.txt
   @@ -1 +1,2 @@
   Hello, World!
   +Git is fun.

暂存之后，``git diff`` 不再显示内容，改用 ``--cached`` 查看：

.. code-block:: text

   diff --git a/newfile.txt b/newfile.txt
   index 8ab686e..921ef32 100644
   --- a/newfile.txt
   +++ b/newfile.txt
   @@ -1 +1,2 @@
   Hello, World!
   +Git is fun.

git reset：取消暂存
~~~~~~~~~~~~~~~~~~~

把文件从暂存区退回工作区（已实际运行验证）：

.. code-block:: bash

   git reset HEAD newfile.txt

输出结果：

.. code-block:: text

   Unstaged changes after reset:
   M	newfile.txt

之后 ``git status -s`` 显示 `` M newfile.txt``，改动仍保留在工作区。

git rm 与 git rm --cached
~~~~~~~~~~~~~~~~~~~~~~~~~

``git rm`` 会同时删除工作区与暂存区的文件，``--cached`` 只从暂存区（索引）删除，工作区保留：

.. code-block:: bash

   git rm --cached b.txt    # 只从暂存区删除
   git status

输出结果：

.. code-block:: text

   rm 'b.txt'
   On branch master
   Changes to be committed:
     (use "git restore --staged <file>..." to unstage)
   	deleted:    b.txt

   Untracked files:
     (use "git add <file>..." to include in what will be committed)
   	b.txt

而普通 ``git rm`` 会在工作区把文件也一并删掉，状态显示为 ``D  b.txt``，提交后工作区里就没有这个文件了。

git mv：移动或重命名
~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   git mv README README2
   git status -s

输出结果：

.. code-block:: text

   R  README -> README2

提交后 ``git log --oneline`` 会记录一次重命名提交，Git 靠内容相似度识别改名，而不是简单地删除再新建。

git switch 与 git restore
~~~~~~~~~~~~~~~~~~~~~~~~~

Git 2.23 引入了职责更单一的 ``git switch``（切换分支）和 ``git restore``（恢复文件），避免 ``git checkout`` 一个命令身兼数职（已实际运行验证）：

.. code-block:: bash

   git switch -c feature-x   # 创建并切换到新分支
   git switch master          # 切回主分支
   git restore renamed.txt    # 丢弃工作区对文件的未暂存修改

``git restore`` 执行后文件内容恢复为暂存区版本，被误改的内容找得回来：

.. code-block:: text

   Hello, World!
   Git is fun.
   Line three.

git commit --amend：修补最近一次提交
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

提交完才发现漏了文件，或提交说明写错，不必再补一个“修正”提交——``--amend`` 会用新内容替换最近一次提交（官方文档：`git-commit <https://git-scm.com/docs/git-commit>`_）：

.. code-block:: bash

   git add forgotten.txt
   git commit --amend --no-edit    # 保留原提交说明，把新暂存的内容并入上一次提交

输出结果（提交哈希变了，说明这是一次重写）：

.. code-block:: text

   [master 74dfb91] add a
    Date: Thu Dec 3 00:18:15 2026 +0800
    2 files changed, 2 insertions(+)
    create mode 100644 a.txt
    create mode 100644 b.txt

只想改提交说明，直接给新消息：

.. code-block:: bash

   git commit --amend -m "add a and b"

.. warning::

   ``--amend`` 生成的是全新的提交对象，哈希会变。已经推送到共享分支的提交不要再 amend，否则别人的历史会和你的分叉；确实要改，先确认没有其他人基于旧提交工作，再用 ``--force-with-lease`` 强推（见“Git 远程仓库”一章）。误操作后可以用 ``git reflog`` 找回 amend 前的提交。

忽略文件与清理：.gitignore 与 git clean
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

编译产物、日志、编辑器配置不该进仓库。在仓库根目录新建 ``.gitignore``，每行一条规则（官方文档：`gitignore <https://git-scm.com/docs/gitignore>`_）：

.. code-block:: text

   *.log
   build/
   !keep.log
   **/tmp/

规则要点：

* 后写的规则覆盖前面的；``!`` 开头表示例外，``/`` 结尾只匹配目录，``**`` 可以跨目录。
* ``.gitignore`` 只对未跟踪文件生效。已经提交过的文件要先 ``git rm --cached <file>``，之后才会被忽略。
* 不确定某条规则来自哪一行，用 ``git check-ignore -v`` 查（已实际运行验证）：

.. code-block:: bash

   git check-ignore -v debug.log build/out.bin keep.log

输出结果：

.. code-block:: text

   .gitignore:1:*.log	debug.log
   .gitignore:2:build/	build/out.bin
   .gitignore:3:!keep.log	keep.log

``keep.log`` 命中的是 ``!keep.log`` 这条例外规则，所以它仍是未跟踪文件，不会被忽略。

``git clean`` 删除未跟踪文件，是少数没有“撤销”的命令之一，务必先预览再执行：

.. code-block:: bash

   git clean -n        # 预览：将删除哪些未跟踪文件
   git clean -nd       # 连未跟踪目录一起预览
   git clean -fd       # 真正删除未跟踪文件和目录
   git clean -fdx      # 连同 .gitignore 忽略的文件一起删除
   git clean -fX       # 只删除被忽略的文件，保留未跟踪的源码

``-n`` 只列出、不执行：

.. code-block:: text

   Would remove keep.log

``-x`` 会连 ``debug.log``、``build/`` 一起清掉，``-X`` 则相反，只清忽略项、保留手写的新文件。执行前确认没有未备份的草稿。

git grep：只搜仓库里的文件
~~~~~~~~~~~~~~~~~~~~~~~~~~

``grep -r`` 会把 ``.git``、构建产物也翻一遍；``git grep`` 只搜索已跟踪文件，速度更快、结果更干净（官方文档：`git-grep <https://git-scm.com/docs/git-grep>`_）：

.. code-block:: bash

   git grep "demo"                  # 在当前工作区搜索
   git grep -n "demo"               # 带行号
   git grep -i -w "demo"            # 忽略大小写、全词匹配
   git grep "demo" -- '*.php'       # 限定路径
   git grep --cached "demo"         # 搜索暂存区（即将提交的内容）
   git grep "demo" v1.0 --          # 搜索某个标签/提交里的内容

输出结果形如 ``文件:行号:内容``：

.. code-block:: text

   demo.php:3:echo 'demo';

常用选项：``-l`` 只列文件名，``-c`` 统计每个文件的匹配行数，``-A/-B/-C`` 显示上下文行，``--heading`` 按文件分组显示。要连未跟踪文件一起搜，仍用系统的 ``grep -r``，但要自己排除 ``.git``。

四、相关概念辨析
----------------

.. csv-table:: 容易混淆的命令对比
   :header: "命令", "含义与区别"

   "``git commit``", "把本地修改过的文件提交到本地仓库"
   "``git push``", "把本地仓库中的最新提交发送给远程仓库"
   "``git pull``", "从远程获取最新版本到本地，并自动 merge，相当于 fetch + merge"
   "``git fetch``", "从远程获取最新版本到本地，不会自动 merge"
   "``git merge``", "把指定提交（或分支）合并到当前分支，用来合并两个分支"
   "``git checkout``", "既能切换分支、又能检出提交、又能丢弃修改，语义多"
   "``git switch`` / ``git restore``", "Git 2.23 后分别接管“切换分支”“恢复文件”两个单一职责"

.. tip::

   ``git status`` 是最便宜的命令，随时可以执行，没有任何副作用。养成“做一步、看一眼 status”的习惯，很多事故都能在发生前被拦住。
