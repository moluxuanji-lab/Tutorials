Git 工作区、暂存区和版本库
==========================

.. meta::
   :group: 核心概念
   :summary: 深入理解工作区、暂存区和版本库三个概念，掌握各区域之间转换的命令与危险操作。

一、基本概念
------------

我们先来理解下 Git 工作区、暂存区和版本库概念：

* **工作区：** 就是你在电脑里能看到的目录。
* **暂存区：** 英文叫 stage 或 index。一般存放在 ``.git`` 目录下的 index 文件（``.git/index``）中，所以我们把暂存区有时也叫作索引（index）。
* **版本库：** 工作区有一个隐藏目录 ``.git``，这个不算工作区，而是 Git 的版本库。

理解三者的关系要点如下：

* 左侧是工作区，右侧是版本库。在版本库中标记为 "index" 的区域是暂存区（stage/index），标记为 "master" 的是 master 分支所代表的目录树。
* "HEAD" 实际是指向 master 分支的一个“游标”，所以命令中出现 HEAD 的地方可以用 master 来替换。
* objects 标识的区域为 Git 的对象库，实际位于 ``.git/objects`` 目录下，里面包含了创建的各种对象及内容。
* 当对工作区修改（或新增）的文件执行 **git add** 命令时，暂存区的目录树被更新，同时工作区修改（或新增）的文件内容被写入到对象库中的一个新的对象中，而该对象的 ID 被记录在暂存区的文件索引中。
* 当执行提交操作（**git commit**）时，暂存区的目录树写到版本库（对象库）中，master 分支会做相应的更新，即 master 指向的目录树就是提交时暂存区的目录树。
* 当执行 **git reset HEAD** 命令时，暂存区的目录树会被重写，被 master 分支指向的目录树所替换，但是工作区不受影响。
* 当执行 ``git rm --cached <file>`` 命令时，会直接从暂存区删除文件，工作区则不做出改变。
* 当执行 ``git checkout .`` 或者 ``git checkout -- <file>`` 命令时，会用暂存区全部或指定的文件替换工作区的文件。这个操作很危险，会清除工作区中未添加到暂存区中的改动。
* 当执行 ``git checkout HEAD .`` 或者 ``git checkout HEAD <file>`` 命令时，会用 HEAD 指向的 master 分支中的全部或者部分文件替换暂存区和工作区中的文件。这个命令也是极具危险性的，因为不但会清除工作区中未提交的改动，也会清除暂存区中未提交的改动。

二、三个区域详解
----------------

工作区（Working Directory）
~~~~~~~~~~~~~~~~~~~~~~~~~~~

工作区是你在本地计算机上的项目目录，你在这里进行文件的创建、修改和删除操作。工作区包含了当前项目的所有文件和子目录。

**特点：**

* 显示项目的当前状态。
* 文件的修改在工作区中进行，但这些修改还没有被记录到版本控制中。

暂存区（Staging Area）
~~~~~~~~~~~~~~~~~~~~~~

暂存区是一个临时存储区域，它包含了即将被提交到版本库中的文件快照。在提交之前，你可以选择性地将工作区中的修改添加到暂存区。

**特点：**

* 暂存区保存了将被包括在下一个提交中的更改。
* 你可以多次使用 ``git add`` 命令来将文件添加到暂存区，直到你准备好提交所有更改。

**常用命令：**

.. code-block:: bash

   git add filename       # 将单个文件添加到暂存区
   git add .              # 将工作区中的所有修改添加到暂存区
   git status             # 查看哪些文件在暂存区中

版本库（Repository）
~~~~~~~~~~~~~~~~~~~~

版本库包含项目的所有版本历史记录。每次提交都会在版本库中创建一个新的快照，这些快照是不可变的，确保了项目的完整历史记录。

**特点：**

* 版本库分为本地版本库和远程版本库，这里主要指本地版本库。
* 本地版本库存储在 ``.git`` 目录中，它包含了所有提交的对象和引用。

**常用命令：**

.. code-block:: bash

   git commit -m "Commit message"   # 将暂存区的更改提交到本地版本库
   git log                          # 查看提交历史
   git diff                         # 查看工作区和暂存区之间的差异
   git diff --cached                # 查看暂存区和最后一次提交之间的差异

从对象层面看三个区域
~~~~~~~~~~~~~~~~~~~~

除了记住概念图，还可以直接打开 ``.git`` 目录，看三个区域各自落在哪个文件上（以下输出在 threewoods 仓库中实际运行验证）。

.. code-block:: bash

   ls .git
   cat .git/HEAD
   cat .git/refs/heads/master

输出结果：

.. code-block:: text

   COMMIT_EDITMSG
   HEAD
   config
   description
   hooks
   index
   info
   logs
   objects
   refs
   ref: refs/heads/master
   2c3acc93feb8af2a0c4c1b787ec3120ac228b79e

``HEAD`` 只是一个文本引用，写着“我指向 refs/heads/master”；真正保存当前提交哈希的是 ``refs/heads/master``。这正是“HEAD 是指向分支的游标”的字面含义——切分支时 Git 改的是 HEAD 的内容，而不是提交本身。

继续查看暂存区与对象库：

.. code-block:: bash

   git ls-files -s
   git cat-file -t HEAD
   git cat-file -t HEAD^{tree}
   git cat-file -p HEAD
   git cat-file -p HEAD^{tree}

输出结果：

.. code-block:: text

   100644 06fcdd77c9348567c50638b30d406500f521c304 0	file.txt
   commit
   tree
   tree acb9fafe07444952840c293452b8c2df6b327d0e
   parent 3cdab9c7288443b8f635eb9929f98a8268f6840a
   author demo <you@example.com> 1796108700 +0800
   committer demo <you@example.com> 1796108700 +0800

   Update file.txt
   100644 blob 06fcdd77c9348567c50638b30d406500f521c304	file.txt

对照可以看出三件事：

* ``git ls-files -s`` 输出的哈希，正是暂存区（``.git/index``）为 ``file.txt`` 记录的内容对象 ID；最后一行 ``git cat-file -p HEAD^{tree}`` 里同一个 blob 哈希，说明暂存区与提交里的目录树指向同一份内容。
* 提交对象（type 为 ``commit``）包含一个 ``tree``（目录树）指针、一个 ``parent``（上一次提交）指针，以及作者、提交者与提交说明。时间戳 ``1796108700`` 对应 2026-12-01。
* ``HEAD^{tree}`` 这种写法表示“顺着 HEAD 找到提交，再取出它的目录树”，``git cat-file -t`` 能先告诉你对象类型是 ``commit`` 还是 ``tree`` 还是 ``blob``。

三、区域之间的转换
------------------

**1、工作区 → 暂存区**

使用 git add 命令将工作区中的修改添加到暂存区：

.. code-block:: bash

   git add filename

**2、暂存区 → 版本库**

使用 git commit 命令将暂存区中的修改提交到版本库：

.. code-block:: bash

   git commit -m "Commit message"

**3、版本库 → 远程仓库**

使用 git push 命令将本地版本库的提交推送到远程仓库：

.. code-block:: bash

   git push origin branch-name

**4、远程仓库 → 本地版本库**

使用 git pull 或 git fetch 命令从远程仓库获取更新：

.. code-block:: bash

   git pull origin branch-name
   # 或者
   git fetch origin branch-name
   git merge origin/branch-name

四、实例
--------

假设你在工作目录中修改了 file.txt，完整走一遍四个阶段（已实际运行验证）。

**1、工作区：修改 file.txt 并保存**

.. code-block:: bash

   echo "second line" >> file.txt
   git status

输出结果，可以看到修改停留在工作区：

.. code-block:: text

   On branch master
   Changes not staged for commit:
   	(use "git add <file>..." to update what will be committed)
   	(use "git restore <file>..." to discard changes in working directory)
   	modified:   file.txt

   no changes added to commit (use "git add" and/or "git commit -a")

**2、暂存区：将修改添加到暂存区**

.. code-block:: bash

   git add file.txt

输出结果，修改进入待提交状态：

.. code-block:: text

   On branch master
   Changes to be committed:
   	(use "git restore --staged <file>..." to unstage)
   	modified:   file.txt

**3、版本库：将暂存区的修改提交到本地版本库**

.. code-block:: bash

   git commit -m "Update file.txt"

输出结果：

.. code-block:: text

   [master 2c3acc9] Update file.txt
    1 file changed, 1 insertion(+)

**4、远程仓库：将本地提交推送到远程仓库**

.. code-block:: bash

   git push origin main

关于推送远程仓库的完整操作与输出，详见“Git 远程仓库”一章。

五、三区命令对照
----------------

.. csv-table:: 常用的三区转换命令
   :header: "命令", "作用方向", "说明"

   "``git add <file>``", "工作区 → 暂存区", "把修改登记到暂存区索引"
   "``git commit``", "暂存区 → 版本库", "把暂存区快照写入提交历史"
   "``git reset HEAD <file>``", "版本库 → 暂存区", "用 HEAD 的目录树重写暂存区，工作区不受影响"
   "``git rm --cached <file>``", "暂存区（删除）", "只从暂存区删除文件，工作区保留"
   "``git checkout -- <file>``", "暂存区 → 工作区", "用暂存区内容覆盖工作区，丢弃未暂存改动（危险）"
   "``git checkout HEAD <file>``", "版本库 → 暂存区+工作区", "用 HEAD 内容同时覆盖暂存区与工作区（更危险）"
   "``git push``", "版本库 → 远程仓库", "把本地提交推送到远程"
   "``git fetch`` / ``git pull``", "远程仓库 → 本地", "取回远程更新，``pull`` 相当于 ``fetch`` + ``merge``"

.. warning::

   ``git checkout .`` 与 ``git checkout HEAD <file>`` 都属于“无法撤销”的覆盖操作，会丢弃尚未提交的改动。执行前先用 ``git status`` 确认没有还需要的修改，或者先用 ``git stash`` 把现场保存起来。

通过理解工作区、暂存区和版本库的作用及其相互关系，你可以更加高效地使用 Git 进行版本控制和协同开发。
