Git 分支管理
============

.. meta::
   :group: 常用操作
   :summary: 从创建、切换、合并到解决冲突、删除分支，用一个贯穿全章的 gitdemo 实例完整演练 Git 分支管理。

Git 分支管理是 Git 强大功能之一，能够让多个开发人员并行工作，开发新功能、修复 bug 或进行实验，而不会影响主代码库。

几乎每一种版本控制系统都以某种形式支持分支，一个分支代表一条独立的开发线。

使用分支意味着你可以从开发主线上分离开来，然后在不影响主线的同时继续工作。

Git 分支实际上是指向更改快照的指针。有人把 Git 的分支模型称为**必杀技特性**，而正是因为它，将 **Git** 从版本控制系统家族里区分出来。

一、分支基本操作
----------------

创建分支并切换到该分支：

.. code-block:: bash

   git checkout -b <branchname>

例如：

.. code-block:: bash

   git checkout -b feature-xyz

切换分支命令：

.. code-block:: bash

   git checkout <branchname>

例如：

.. code-block:: bash

   git checkout main

当你切换分支的时候，Git 会用该分支的最后提交的快照替换你的工作目录的内容，所以多个分支不需要多个目录。

查看分支
~~~~~~~~

查看所有本地分支：

.. code-block:: bash

   git branch

查看远程分支：

.. code-block:: bash

   git branch -r

查看所有本地和远程分支：

.. code-block:: bash

   git branch -a

合并分支
~~~~~~~~

将其他分支合并到当前分支：

.. code-block:: bash

   git merge <branchname>

例如，切换到 master 分支并合并 feature-xyz 分支：

.. code-block:: bash

   git checkout master
   git merge feature-xyz

解决合并冲突
~~~~~~~~~~~~

当合并过程中出现冲突时，Git 会标记冲突文件，你需要手动解决冲突。打开冲突文件，按照标记解决冲突；标记冲突解决完成：

.. code-block:: bash

   git add <conflict-file>

提交合并结果：

.. code-block:: bash

   git commit

删除分支
~~~~~~~~

删除本地分支：

.. code-block:: bash

   git branch -d <branchname>

强制删除未合并的分支：

.. code-block:: bash

   git branch -D <branchname>

删除远程分支：

.. code-block:: bash

   git push origin --delete <branchname>

重命名分支
~~~~~~~~~~

分支名写错了不必删掉重建，``git branch -m`` 可以原地改名（已实际运行验证）：

.. code-block:: bash

   git branch -m old-name new-name   # 重命名指定分支
   git branch -m new-name            # 重命名当前所在分支

在下面的演示仓库中，把 testing 改名为 testing-renamed，然后查看分支列表（该仓库已存在 change_site、master、testing 三个分支）：

.. code-block:: bash

   git branch -m testing testing-renamed
   git branch

输出结果：

.. code-block:: text

     change_site
     master
   * testing-renamed

命令成功时没有任何提示，星号已经跟到新名字上。如果新名字已被占用，``-m`` 会报错拒绝，改用 ``git branch -M`` 可强制覆盖同名分支。

查看已合并与未合并的分支
~~~~~~~~~~~~~~~~~~~~~~~~

分支越开越多时，先用 ``--merged`` / ``--no-merged`` 分清哪些可以安全删除：

.. code-block:: bash

   git branch --merged      # 已经合并进当前分支的
   git branch --no-merged   # 还有独立提交、尚未合并的

输出结果：

.. code-block:: text

     change_site
   * master
     testing-renamed

本例中三个分支都已合并进 master，所以 ``--no-merged`` 没有任何输出。配合 ``git branch -vv`` 还能看到每个分支的最新提交与上游跟踪关系：

.. code-block:: text

     change_site     c856d33 changed the demo.php
   * master          4ae8b04 Merge branch 'change_site'
     testing-renamed 4ae8b04 Merge branch 'change_site'

二、实例：gitdemo 全流程
------------------------

开始前我们先创建一个测试目录并完成第一次提交（已实际运行验证，输出中的提交哈希与你的机器不同属正常现象）：

.. code-block:: bash

   mkdir gitdemo
   cd gitdemo
   git init
   touch README
   git add README
   git commit -m "第一次版本提交"

输出结果：

.. code-block:: text

   Initialized empty Git repository in ~/gitdemo/.git/
   [master (root-commit) 0d9c3d7] 第一次版本提交
    1 file changed, 0 insertions(+), 0 deletions(-)
    create mode 100644 README

三、列出分支
------------

列出分支基本命令：

.. code-block:: bash

   git branch

没有参数时，**git branch** 会列出你在本地的分支：

.. code-block:: text

   * master

此例的意思就是，我们有一个叫做 **master** 的分支，并且该分支是当前分支（前面的星号 ``*`` 表示当前所在分支）。

当你执行 **git init** 的时候，默认情况下 Git 就会为你创建 **master** 分支。

.. note::

   Git 自身仍以 ``master`` 作为 ``git init`` 的默认分支名，但可以通过 ``git config --global init.defaultBranch main`` 改成 ``main``；GitHub 新建仓库默认也使用 ``main``。本文示例沿用 ``master``，如果你的仓库使用 ``main``，把命令中的 ``master`` 换成 ``main`` 即可。

如果我们要手动创建一个分支，执行 ``git branch <branchname>`` 即可：

.. code-block:: bash

   git branch testing

然后再次查看分支列表：

.. code-block:: text

   * master
     testing

现在我们可以看到，有了一个新分支 **testing**。

接下来我们演示如何切换分支，用 ``git checkout <branch>`` 切换到我们要修改的分支。

先在 master 上新增一个文件：

.. code-block:: bash

   echo 'demo.com' > test.txt
   git add .
   git commit -m 'add test.txt'

输出结果：

.. code-block:: text

   [master 903d45f] add test.txt
    1 file changed, 1 insertion(+)
    create mode 100644 test.txt

接着切换到 testing 分支，观察工作目录的变化：

.. code-block:: bash

   git checkout testing
   ls

输出结果：

.. code-block:: text

   Switched to branch 'testing'
   README

当我们切换到 **testing** 分支的时候，我们添加的新文件 test.txt 被移除了。切换回 **master** 分支的时候，它们又重新出现了：

.. code-block:: bash

   git checkout master
   ls

输出结果：

.. code-block:: text

   Switched to branch 'master'
   README
   test.txt

我们也可以使用 ``git checkout -b <branchname>`` 命令来创建新分支并立即切换到该分支下，从而在该分支中操作：

.. code-block:: bash

   git checkout -b newtest
   git rm test.txt
   ls
   touch demo.php
   git add .
   git commit -am 'removed test.txt、add demo.php'

输出结果：

.. code-block:: text

   Switched to a new branch 'newtest'
   rm 'test.txt'
   README
   [newtest aaafe7b] removed test.txt、add demo.php
    2 files changed, 1 deletion(-)
    create mode 100644 demo.php
    delete mode 100644 test.txt

如你所见，我们创建了一个分支，在该分支上删除了 test.txt、添加了 demo.php 文件，然后切换回我们的主分支，删除的 test.txt 文件又回来了，且新增加的 demo.php 不存在主分支中：

.. code-block:: bash

   git checkout master
   ls

输出结果：

.. code-block:: text

   Switched to branch 'master'
   README
   test.txt

使用分支将工作切分开来，从而让我们能够在不同开发环境中做事，并来回切换。

四、删除分支
------------

删除分支命令：

.. code-block:: bash

   git branch -d <branchname>

例如我们要删除 testing 分支：

.. code-block:: bash

   git branch -d testing

输出结果：

.. code-block:: text

   Deleted branch testing (was 0d9c3d7).

如果分支上的提交还没有合并就删除，Git 会拒绝并给出提示。下面的输出来自另一个测试仓库：master 之外建了一个 ``experiment`` 分支并在上面提交了实验性改动（已实际运行验证）：

.. code-block:: text

   error: the branch 'experiment' is not fully merged
   hint: If you are sure you want to delete it, run 'git branch -D experiment'

此时改用 ``git branch -D experiment`` 即可强制删除：

.. code-block:: text

   Deleted branch experiment (was 1460de6).

五、分支合并
------------

一旦某分支有了独立内容，你终究会希望将它合并回到你的主分支。你可以使用以下命令将任何分支合并到当前分支中去：

.. code-block:: bash

   git merge <branchname>

把 newtest 分支合并到 master：

.. code-block:: bash

   git merge newtest

输出结果：

.. code-block:: text

   Updating 903d45f..aaafe7b
   Fast-forward
    demo.php | 0
    test.txt   | 1 -
    2 files changed, 1 deletion(-)
    create mode 100644 demo.php
    delete mode 100644 test.txt

以上实例中我们将 newtest 分支合并到主分支去，合并方式是 **Fast-forward（快进合并）**：master 分支自创建 newtest 后没有新提交，所以 Git 只需把指针向前移动。

合并完后就可以删除分支：

.. code-block:: bash

   git branch -d newtest

输出结果：

.. code-block:: text

   Deleted branch newtest (was aaafe7b).

删除后，就只剩下 master 分支了：

.. code-block:: text

   * master

快进、禁用快进与压缩合并
~~~~~~~~~~~~~~~~~~~~~~~~

``git merge`` 默认“能快进就快进”，历史是一条直线；不同场景需要不同策略（官方文档：`git-merge <https://git-scm.com/docs/git-merge>`_）：

.. code-block:: bash

   git merge --ff-only feature    # 只允许快进，分叉时直接拒绝
   git merge --no-ff feature      # 即使能快进也生成合并提交，保留分支痕迹
   git merge --squash feature     # 把分支改动压进暂存区，不产生合并提交

* ``--ff-only``：保证线性历史。若分支已经分叉，命令报错退出，适合要求“必须先 rebase 再合并”的团队。
* ``--no-ff``：每个功能在历史上都是一个明确的合并节点，方便按分支整体回滚；Git Flow 的 ``feature finish`` 默认采用这种方式。
* ``--squash``：把整个分支的改动合并成一个“未提交”的变更，随后自己 ``git commit``。历史干净，但分支内的提交记录和合并关系都会丢失，Git 也不认为该分支已合并，删除时要用 ``git branch -D``。

.. note::

   三种方式对已推送分支的影响不同：``--no-ff`` 只是新增一个合并提交，最安全；``--ff-only`` 要求先同步远端；``--squash`` 产生的是全新提交，原作者信息不再保留。

六、合并冲突
------------

合并并不仅仅是简单的文件添加、移除的操作，Git 也会合并修改。如果两个分支改动了同一个位置，就会产生冲突。

首先，我们创建一个叫做 change_site 的分支，切换过去，将 demo.php 内容改为：

.. code-block:: php

   <?php
   echo 'demo';
   ?>

创建分支并提交：

.. code-block:: bash

   git checkout -b change_site
   git commit -am 'changed the demo.php'

输出结果：

.. code-block:: text

   Switched to a new branch 'change_site'
   [change_site c856d33] changed the demo.php
    1 file changed, 3 insertions(+)

现在切换回 master 分支，此时 demo.php 是空文件，我们再次修改 demo.php 的内容并提交：

.. code-block:: bash

   git checkout master

输出结果：

.. code-block:: text

   Switched to branch 'master'

把 master 上的 demo.php 改为：

.. code-block:: php

   <?php
   echo 1;
   ?>

提交前先用 ``git diff`` 看一眼改动，再提交：

.. code-block:: bash

   git diff
   git commit -am '修改代码'

输出结果：

.. code-block:: text

   Switched to branch 'master'
   diff --git a/demo.php b/demo.php
   index e69de29..ac60739 100644
   --- a/demo.php
   +++ b/demo.php
   @@ -0,0 +1,3 @@
   +<?php
   +echo 1;
   +?>
   [master d7627d7] 修改代码
    1 file changed, 3 insertions(+)

现在这些改变已经记录到我的 "master" 分支了。接下来我们将 "change_site" 分支合并过来：

.. code-block:: bash

   git merge change_site

输出结果：

.. code-block:: text

   Auto-merging demo.php
   CONFLICT (content): Merge conflict in demo.php
   Automatic merge failed; fix conflicts and then commit the result.

打开文件，可以看到冲突内容被标记出来：

.. code-block:: text

   <?php
   <<<<<<< HEAD
   echo 1;
   =======
   echo 'demo';
   >>>>>>> change_site
   ?>

我们将前一个分支合并到 master 分支，一个合并冲突就出现了，接下来我们需要手动去修改它。编辑文件，保留双方都要的内容：

.. code-block:: php

   <?php
   echo 1;
   echo 'demo';
   ?>

在 Git 中，我们可以用 git add 来告诉 Git 文件冲突已经解决：

.. code-block:: bash

   git status -s
   git add demo.php
   git status -s
   git commit --no-edit

输出结果：

.. code-block:: text

   UU demo.php
   M  demo.php
   [master 4ae8b04] Merge branch 'change_site'

``UU`` 表示双方修改未解决，``git add`` 之后变成 ``M`` 表示已标记解决，``git commit --no-edit`` 使用默认的合并说明完成这次合并提交（不带 ``--no-edit`` 时 Git 会打开编辑器让你确认合并说明）。现在我们成功解决了合并中的冲突，并提交了结果。

用 --ours / --theirs 快速取舍
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

冲突文件很多、又明确想整份采用某一方的版本时，不必手工删标记，``git checkout --ours`` / ``--theirs`` 可以直接取出对应版本（已在独立演示仓库中实际运行验证）。

先确认哪些文件还没解决：

.. code-block:: bash

   git status -s
   git diff --name-only --diff-filter=U

输出结果（``UU`` 与列出的文件都表示“双方修改、尚未解决”）：

.. code-block:: text

   UU file.txt
   file.txt

然后按需要取用某一方。在普通 ``git merge`` 中，``--ours`` 是当前分支（HEAD），``--theirs`` 是被合并进来的分支：

.. code-block:: bash

   git checkout --ours file.txt
   cat file.txt

输出结果：

.. code-block:: text

   Updated 1 path from the index
   line1
   master
   line3

.. code-block:: bash

   git checkout --theirs file.txt
   cat file.txt

输出结果：

.. code-block:: text

   Updated 1 path from the index
   line1
   feature
   line3

.. warning::

   在 ``git rebase`` 过程中 ``--ours`` / ``--theirs`` 的含义正好相反：``--ours`` 是被变基的分支（即将被重放的旧提交），``--theirs`` 才是变基目标。拿不准时先 ``cat`` 一下文件确认内容再 ``git add``。

放弃这次合并：git merge --abort
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

冲突太多、暂时不想合了，``git merge --abort`` 可以把仓库恢复到执行 ``git merge`` 之前的状态（已实际运行验证）：

.. code-block:: bash

   git merge --abort
   git status -s
   git log --oneline -2

输出结果（第一行是执行前的工作区状态；执行后 ``git status -s`` 已无输出，历史里也没有多出合并提交）：

.. code-block:: text

   UU file.txt

   1196e68 m2 change
   497154e master change

如果冲突已经解决了一半，也可以选择 ``git merge --continue`` 完成提交；这两个命令都只在“合并进行中”有效。

七、命令手册
------------

.. csv-table:: 分支相关命令速查
   :header: "命令", "说明", "用法示例"

   "``git branch``", "列出、创建或删除分支，不切换分支", "``git branch`` 列出；``git branch new-branch`` 创建；``git branch -d old-branch`` 删除"
   "``git checkout``", "切换分支或恢复工作区文件，也可检出特定提交", "``git checkout branch-name`` 切分支；``git checkout -- file.txt`` 恢复文件"
   "``git switch``", "专门用于切换分支，比 checkout 更直观", "``git switch branch-name`` 切换；``git switch -c new-branch`` 创建并切换"
   "``git merge``", "合并指定分支的更改到当前分支", "``git merge branch-name``"
   "``git mergetool``", "启动合并工具解决冲突", "``git mergetool --tool=<tool>``"
   "``git log``", "显示提交历史记录", "``git log --oneline --graph``"
   "``git stash``", "保存未提交更改并清理工作区", "``git stash`` 保存；``git stash pop`` 恢复；``git stash list`` 列出"
   "``git tag``", "创建、列出或删除标签", "``git tag v1.0`` 创建；``git tag -d v1.0`` 删除"
   "``git worktree``", "一个仓库同时检出多个工作区", "``git worktree add <path> <branch>``"
   "``git branch -r / -a``", "查看远程 / 全部分支", "``git branch -r``；``git branch -a``"

在配置了远程仓库的仓库中（详见“Git 远程仓库”一章），远程分支也可以直接查看（已实际运行验证）：

.. code-block:: bash

   git branch -r
   git branch -a

输出结果：

.. code-block:: text

     origin/HEAD -> origin/master
     origin/master

   * master
     remotes/origin/HEAD -> origin/master
     remotes/origin/master

八、git worktree：一个仓库，多个工作目录
----------------------------------------

正在改一个分支，忽然要修紧急 bug，又不想 stash？``git worktree`` 让同一个仓库同时检出多个分支到不同目录，它们共享对象库与分支引用，各自拥有独立的 HEAD 和工作区（官方文档：`git-worktree <https://git-scm.com/docs/git-worktree>`_）。

.. code-block:: bash

   git worktree add -b hotfix ../hotfix     # 新建 hotfix 分支并检出到 ../hotfix
   git worktree add ../release release      # 检出已存在的 release 分支
   git worktree list                        # 查看所有工作树

输出结果（路径已简化，哈希因仓库而异）：

.. code-block:: text

   ~/gitdemo   6856c8e [master]
   ~/hotfix    6856c8e [hotfix]

同一个分支不能在两个工作树同时检出，Git 会直接拒绝：

.. code-block:: text

   fatal: 'hotfix' is already used by worktree at '~/hotfix'

用完及时删除，避免留下悬空目录：

.. code-block:: bash

   git worktree remove ../hotfix    # 工作区有未提交改动时需加 -f
   git worktree prune               # 目录被手工删掉后，用 prune 清理元数据
   git worktree lock ../usb-work    # 工作树放在移动硬盘上时加锁，防止被自动清理

几点注意：

* 工作树共享提交对象和分支引用，在任一工作树里提交，其他工作树都能看到新提交。
* 子模块不会自动在新工作树中初始化，需要进入该工作树执行 ``git submodule update --init``。
* 不要直接手动删除工作树目录；已经手动删了，就执行 ``git worktree prune`` 清理。

.. tip::

   分支工作流的最佳实践是：永远不要直接在主分支上开发，每个功能开一个 ``feature/xxx`` 分支，完成、评审、合并后再删除它。分支创建和删除几乎零成本，放心大胆地用。
