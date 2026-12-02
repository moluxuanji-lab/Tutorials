Git 进阶操作
============

.. meta::
   :group: 进阶
   :summary: 使用交互式暂存精细控制提交内容，用 stash 临时保存进度，用 rebase 保持线性历史，用 cherry-pick 移植单个提交。

在掌握了 Git 的基础操作之后，进阶操作可以帮助你更高效地管理和优化你的代码库。

以下是一些常见的进阶操作及其详细说明：

* **交互式暂存**：逐块选择要暂存的更改，精细控制提交内容。
* **Git Stash**：临时保存工作进度，方便切换任务。
* **Git Rebase**：将一个分支上的更改移到另一个分支之上，保持提交历史线性。
* **Git Cherry-Pick**：选择特定提交并应用到当前分支。

一、交互式暂存（Interactive Staging）
--------------------------------------

``git add`` 命令可以选择性地将文件或文件的一部分添加到暂存区，这在处理复杂更改时非常有用。

**使用 ``git add -p``**：逐块选择要暂存的更改：

.. code-block:: bash

   git add -p

执行此命令后，Git 会逐块显示文件的更改，你可以选择是否暂存每个块。常用选项包括：

* ``y``：暂存当前块
* ``n``：跳过当前块
* ``s``：拆分当前块
* ``e``：手动编辑当前块
* ``q``：退出暂存

实例：只暂存第一处修改
~~~~~~~~~~~~~~~~~~~~~~

假设 report.txt 中有两处相距较远的修改，我们只想提交第一处（以下为实际运行验证的完整过程）：

.. code-block:: text

   diff --git a/report.txt b/report.txt
   index 500fd6b..93743a2 100644
   --- a/report.txt
   +++ b/report.txt
   @@ -1,4 +1,4 @@
   -第一段：标题
   +第一段：标题（已修改）

    第二段：正文一
    第二段：正文二
   (1/2) Stage this hunk [y,n,q,a,d,k,K,j,J,g,/,e,p,P,?]? @@ -6,4 +6,4 @@
    第二段：正文四
    第二段：正文五

   -第三段：结尾
   +第三段：结尾（已修改）
   (2/2) Stage this hunk [y,n,q,a,d,K,J,g,/,e,p,P,?]? 

对第 1 块输入 ``y``、对第 2 块输入 ``n``，之后 ``git status -s`` 显示：

.. code-block:: text

   MM report.txt

``MM`` 的含义是：第一列 ``M`` 表示已暂存的修改，第二列 ``M`` 表示工作区还有未暂存的修改。此时两个视角分别只包含各自的改动：

.. code-block:: text

   git diff --cached          # 第一处修改已进入暂存区
   diff --git a/report.txt b/report.txt
   index 500fd6b..17a0f6c 100644
   --- a/report.txt
   +++ b/report.txt
   @@ -1,4 +1,4 @@
   -第一段：标题
   +第一段：标题（已修改）

    第二段：正文一
    第二段：正文二

   git diff                  # 第二处修改仍留在工作区
   diff --git a/report.txt b/report.txt
   index 17a0f6c..93743a2 100644
   --- a/report.txt
   +++ b/report.txt
   @@ -6,4 +6,4 @@
    第二段：正文四
    第二段：正文五

   -第三段：结尾
   +第三段：结尾（已修改）

这样一个文件里的两处改动就能分两次提交，每次提交说明都聚焦单一主题。

二、Git Stash：临时保存工作进度
--------------------------------

``git stash`` 命令允许你临时保存当前工作目录的更改，以便你可以切换到其他分支或处理其他任务。

**保存当前工作进度：**

.. code-block:: bash

   git stash

**查看存储的进度：**

.. code-block:: bash

   git stash list

**应用最近一次存储的进度：**

.. code-block:: bash

   git stash apply

**应用并删除最近一次存储的进度：**

.. code-block:: bash

   git stash pop

**删除特定存储：**

.. code-block:: bash

   git stash drop stash@{n}

**清空所有存储：**

.. code-block:: bash

   git stash clear

实例：stash 全流程
~~~~~~~~~~~~~~~~~~

任务写了一半需要切走，把现场“藏进抽屉”（以下为实际运行验证）：

.. code-block:: bash

   git stash
   git status

输出结果：

.. code-block:: text

   Saved working directory and index state WIP on master: d7339da Initial version
   On branch master
   nothing to commit, working tree clean

贮藏列表和内容可以这样查看：

.. code-block:: text

   stash@{0}: WIP on master: d7339da Initial version

   git stash show -p
   diff --git a/app.txt b/app.txt
   index e58e67c..40dedd9 100644
   --- a/app.txt
   +++ b/app.txt
   @@ -1 +1,2 @@
    base line
   +work in progress

忙完回来，``apply`` 恢复现场但保留贮藏，``pop`` 恢复现场的同时删除贮藏：

.. code-block:: text

   git stash apply
   On branch master
   Changes not staged for commit:
   	(use "git add <file>..." to update what will be committed)
   	(use "git restore <file>..." to discard changes in working directory)
   	modified:   app.txt

   no changes added to commit (use "git add" and/or "git commit -a")

   git stash list
   stash@{0}: WIP on master: d7339da Initial version

   git stash drop stash@{0}
   Dropped stash@{0} (8833153780fdafede9406a5d30118acd8b2ee29c)

再次修改后用 ``pop`` 一气呵成：

.. code-block:: text

   git stash pop
   On branch master
   Changes not staged for commit:
   	(use "git add <file>..." to update what will be committed)
   	(use "git restore <file>..." to discard changes in working directory)
   	modified:   app.txt

   no changes added to commit (use "git add" and/or "git commit -a")
   Dropped refs/stash@{0} (175a8162927d6f539cd458d0ba39ab477688f370)

.. note::

   默认 ``git stash`` 只会贮藏已跟踪文件的修改；新建的未跟踪文件会留在工作区。想把它们也一起藏起来，使用 ``git stash -u``。

实例：stash -u 与 stash branch
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

不加 ``-u`` 时，新建文件不会被收走，``git status -s`` 里仍是 ``??``；加上 ``-u`` 后工作区才真正干净（已实际运行验证）：

.. code-block:: bash

   git stash
   git status -s
   git stash -u
   git status -s

输出结果：

.. code-block:: text

   Saved working directory and index state WIP on master: 05b9a21 base
   ?? untracked.txt
   Saved working directory and index state WIP on master: 05b9a21 base

两条贮藏都留在列表里：

.. code-block:: bash

   git stash list

输出结果：

.. code-block:: text

   stash@{0}: WIP on master: 05b9a21 base
   stash@{1}: WIP on master: 05b9a21 base

如果贮藏的现场基于较旧的提交，直接 ``pop`` 容易冲突。``git stash branch`` 会以贮藏创建时的提交为起点新建分支，再恢复现场，恢复成功后删除该条贮藏：

.. code-block:: bash

   git stash branch from-stash stash@{0}
   git branch
   git stash list

输出结果（恢复现场时打印的状态明细已略去）：

.. code-block:: text

   Already up to date.
   Switched to a new branch 'from-stash'
   Dropped stash@{0} (1eeb6e054661e86c378da366ed91ea9fd437bf82)
   * from-stash
     master
   stash@{0}: WIP on master: 05b9a21 base

``stash@{0}`` 被删除后，原来的 ``stash@{1}`` 自动补位成 ``stash@{0}``。用这种方式恢复，改动直接落在独立分支上，不会打扰当前开发线。

三、Git Rebase：变基
--------------------

``git rebase`` 命令用于将一个分支上的更改移到另一个分支之上。它可以帮助保持提交历史的线性，减少合并时的冲突。

**变基当前分支到指定分支：**

.. code-block:: bash

   git rebase <branchname>

例如，将当前分支变基到 ``main`` 分支：

.. code-block:: bash

   git rebase main

**交互式变基：**

.. code-block:: bash

   git rebase -i <commit>

交互式变基允许你在变基过程中编辑、删除或合并提交。常用选项包括：

* ``pick``：保留提交
* ``reword``：修改提交信息
* ``edit``：编辑提交
* ``squash``：将当前提交与前一个提交合并
* ``fixup``：将当前提交与前一个提交合并，不保留提交信息
* ``drop``：删除提交

实例：变基保持线性历史
~~~~~~~~~~~~~~~~~~~~~~

feature 分支开发期间，master 又前进了。变基前两个分支各自发展：

.. code-block:: text

   * ba0f899 Feature commit 2
   * 289c57f Feature commit 1
   | * 42fa9ee Master commit
   |/
   * 2373c9d Base commit

执行变基：

.. code-block:: bash

   git switch feature
   git rebase master

输出结果：

.. code-block:: text

   Rebasing (1/2)
   Rebasing (2/2)
   Successfully rebased and updated refs/heads/feature.

变基后，feature 的两个提交被“搬到”了 master 新提交之上，历史变成一条直线：

.. code-block:: text

   * 2976324 Feature commit 2
   * 5a7c22d Feature commit 1
   * 42fa9ee Master commit
   * 2373c9d Base commit

此时 master 可以直接快进合并，不再需要额外的合并提交：

.. code-block:: text

   git merge feature
   Updating 42fa9ee..2976324
   Fast-forward
    feature.txt | 2 ++
    1 file changed, 2 insertions(+)
    create mode 100644 feature.txt

实例：用交互式变基合并提交
~~~~~~~~~~~~~~~~~~~~~~~~~~

提交历史太碎时，用 ``squash`` 把最后两个提交合成一个：

.. code-block:: bash

   git rebase -i HEAD~2

Git 会打开编辑器列出待办列表，把第二个 ``pick`` 改成 ``squash`` 后保存：

.. code-block:: text

   pick 5a7c22d Feature commit 1
   squash 2976324 Feature commit 2

保存退出后，两个提交合并为一个（以下为实际运行验证的输出）：

.. code-block:: text

   Rebasing (2/2)
   [detached HEAD 01e79bb] Feature commit 1
    Date: Wed Dec 2 10:10:00 2026 +0800
    1 file changed, 2 insertions(+)
    create mode 100644 feature.txt
   Successfully rebased and updated refs/heads/master.

.. warning::

   rebase 会改写提交的哈希。已经推送到远程、可能被他人获取的提交，不要执行 ``git pull --rebase`` 之外的变基；协作时改写共享历史是禁忌。

四、Git Cherry-Pick：拣选提交
-----------------------------

``git cherry-pick`` 命令允许你选择特定的提交并将其应用到当前分支。它在需要从一个分支移植特定更改到另一个分支时非常有用。

**拣选提交：**

.. code-block:: bash

   git cherry-pick <commit>

例如，将 ``abc123`` 提交应用到当前分支：

.. code-block:: bash

   git cherry-pick abc123

**处理拣选冲突**：如果拣选过程中出现冲突，解决冲突后使用 ``git cherry-pick --continue`` 继续拣选。

实例：把 dev 分支上的提交移植到 master
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

拣选前的历史，dev 分支上有一个 master 还没有的提交：

.. code-block:: text

   dd20368 Master own work
   4663a02 Add line 3
   e88d0a2 Base version

把 ``4663a02`` 拣选到 master：

.. code-block:: bash

   git switch master
   git cherry-pick 4663a02

输出结果：

.. code-block:: text

   [master f413d14] Add line 3
    Date: Wed Dec 2 11:10:00 2026 +0800
    1 file changed, 1 insertion(+)

拣选后 master 上多了一个内容相同、哈希不同的新提交：

.. code-block:: text

   f413d14 Add line 3
   dd20368 Master own work
   4663a02 Add line 3
   e88d0a2 Base version

实例：拣选冲突与 --continue
~~~~~~~~~~~~~~~~~~~~~~~~~~~

如果目标分支已经修改了同一个位置，拣选会冲突：

.. code-block:: text

   Auto-merging code.txt
   CONFLICT (content): Merge conflict in code.txt
   error: could not apply 88f0f13... Add line 4

此时打开文件手动取舍，然后：

.. code-block:: bash

   git add code.txt
   git cherry-pick --continue

输出结果：

.. code-block:: text

   [master 9924308] Add line 4
    Date: Wed Dec 2 11:25:00 2026 +0800
    1 file changed, 1 insertion(+)

拣选完成；若想放弃本次拣选，执行 ``git cherry-pick --abort`` 回到拣选前的状态。

五、git bisect：二分定位引入问题的提交
---------------------------------------

历史有几十上百个提交，不知道哪一次改坏了，``git bisect`` 用二分查找把排查次数降到 log₂N 次（官方文档：`git-bisect <https://git-scm.com/docs/git-bisect>`_）。

手动流程：

.. code-block:: bash

   git bisect start
   git bisect bad                 # 当前版本有问题
   git bisect good v1.0           # v1.0 是已知正常的版本

Git 会检出区间中间的提交，并提示还剩多少步：

.. code-block:: text

   Bisecting: 675 revisions left to test after this (roughly 10 steps)

验证后告诉 Git 结果，循环直到定位：

.. code-block:: bash

   git bisect good    # 这个版本正常，问题在更晚的提交
   git bisect bad     # 这个版本也有问题，问题在更早的提交
   git bisect skip    # 这个提交编译不过或无法测试，跳过
   git bisect reset   # 结束排查，回到原来的分支

自动化：``git bisect run`` 接收一个命令或脚本，用退出码判断结果——0 表示正常，1–127（125 除外）表示有问题，125 表示跳过，其他退出码中止。下面在 8 个提交的演示仓库里定位第一次出现 ``bad`` 的提交（已实际运行验证）：

.. code-block:: bash

   git bisect start HEAD HEAD~7 --
   git bisect run sh -c 'grep -q bad state.txt && exit 1 || exit 0'

输出结果（节选）：

.. code-block:: text

   Bisecting: 1 revision left to test after this (roughly 1 step)
   [2f2e619] c6 bad
   running 'sh' '-c' 'grep -q bad state.txt && exit 1 || exit 0'
   Bisecting: 0 revisions left to test after this (roughly 0 steps)
   [313ac80] c5 bad
   313ac80f14ce22eb6588c2655f82dc464c60462a is the first 'bad' commit

.. tip::

   ``git bisect run`` 里的脚本要可重复执行：编译失败返回 125（跳过），测试失败返回 1，通过返回 0。接进 CI 后，回归一出现就能自动指出“第一个坏提交”。

六、仓库维护：gc、fsck 与对象统计
----------------------------------

Git 把每次修改保存成对象，日常提交会不断产生松散对象；``git gc`` 负责打包与清理（官方文档：`git-gc <https://git-scm.com/docs/git-gc>`_）。

.. code-block:: bash

   git count-objects -vH    # 查看对象数量与占用
   git gc                   # 打包松散对象，清理不可达对象
   git gc --aggressive      # 更彻底的重打包，耗时明显更长
   git fsck --no-progress   # 校验对象完整性，无输出表示正常

执行 ``git gc`` 前后的对比（已实际运行验证）：

.. code-block:: text

   count: 9
   size: 678 bytes
   in-pack: 0
   packs: 0

   count: 0
   size: 0 bytes
   in-pack: 9
   packs: 1
   size-pack: 1.88 KiB

要点：

* 松散对象被打进 ``.git/objects/pack`` 后，日常操作会更快。``gc`` 默认只清理超过 2 周（``gc.pruneExpire``）的不可达对象，避免误删刚 reset 掉的提交。
* 怀疑仓库损坏（克隆报错、对象缺失）时先跑 ``git fsck``；加 ``--lost-found`` 会把悬空对象写入 ``.git/lost-found`` 供抢救。
* 不要手动删除 ``.git/objects`` 里的文件。``git prune`` 会永久删除不可达对象，通常交给 ``gc`` 自动触发即可，手动执行前务必确认。

打包发布：git archive
~~~~~~~~~~~~~~~~~~~~~

``git archive`` 直接把某个提交导出成 tar/zip，不经过工作区，适合打包发布（官方文档：`git-archive <https://git-scm.com/docs/git-archive>`_）：

.. code-block:: bash

   git archive --format=zip --prefix=gitdemo/ HEAD -o gitdemo.zip
   git archive --format=tar.gz -o gitdemo.tar.gz v1.0
   git archive HEAD src/ | tar -t        # 只导出子目录，先列出内容

* 只导出已提交的内容，未跟踪文件与 ``.gitignore`` 忽略的产物都不会进包。
* ``--prefix`` 给包内文件加一层目录，避免解压后散落一地。
* 在 ``.gitattributes`` 里给测试、CI 配置加 ``export-ignore``，``git archive`` 会自动排除它们。

七、Git 钩子：把检查自动化
--------------------------

钩子是放在 ``.git/hooks`` 下的可执行脚本，Git 在特定时机调用它们；去掉 ``.sample`` 后缀即启用（官方文档：`githooks <https://git-scm.com/docs/githooks>`_）。常用客户端钩子：

.. csv-table:: 常用客户端钩子
   :header: "钩子", "触发时机", "典型用途"

   "``pre-commit``", "执行 commit 前", "代码格式检查、lint、跑单元测试"
   "``commit-msg``", "拿到提交说明后", "校验提交信息符合规范（如必须带 issue 号）"
   "``pre-push``", "执行 push 前", "跑完整测试，阻止把坏代码推上去"
   "``post-commit``", "提交完成后", "通知、触发本地构建"

下面这个 ``pre-commit`` 用 ``git diff --cached --check`` 拦截行尾空白（已实际运行验证）：

.. code-block:: bash

   cat > .git/hooks/pre-commit <<'EOF'
   #!/bin/sh
   git diff --cached --check || {
     echo "提交被 pre-commit 拒绝：请先修正空白错误"
     exit 1
   }
   EOF
   chmod +x .git/hooks/pre-commit

故意提交一行带尾随空格的改动，提交会被拦下：

.. code-block:: text

   f.txt:1: trailing whitespace.
   +line one
   提交被 pre-commit 拒绝：请先修正空白错误

加 ``--no-verify`` 可以跳过钩子完成提交——适合临时绕过，不适合当作常规流程。

钩子默认不随 ``git clone`` 分发（``.git`` 目录不参与版本控制）。团队共享钩子时，把脚本放进仓库里的 ``.githooks`` 目录，并让每个人执行：

.. code-block:: bash

   git config core.hooksPath .githooks

.. warning::

   ``--no-verify`` 能绕过所有客户端钩子，所以钩子只能作为本地防线；编译、测试、签名等关键检查仍要在服务端或 CI 上再跑一遍。服务端的 ``pre-receive`` / ``post-receive`` 钩子见“Git 服务器搭建”一章。

八、综合示例
------------

把本章命令串成一次真实的工作流：

.. code-block:: bash

   git add -p                       # 交互式暂存，只提交第一处修改
   git stash                        # 临时保存写了一半的另一处改动
   git stash list                   # 查看贮藏
   git stash pop                     # 恢复现场继续写
   git rebase main                   # 提交前把功能分支变基到最新 main
   git rebase -i HEAD~3             # 合并琐碎提交，保持历史整洁
   git switch main
   git cherry-pick abc123            # 从别的分支移植一个修复提交

.. tip::

   一个实用的原则：**merge 保留真实历史，rebase 创造整洁历史**。个人分支合并前先 rebase，公共分支永远用 merge（或 revert）——两者配合，历史既有可读性又不至于误导。
