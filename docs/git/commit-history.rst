Git 查看提交历史
================

.. meta::
   :group: 常用操作
   :summary: 使用 git log 的各种选项回顾提交历史，用 git blame 追踪文件每行的修改者，并掌握 checkout、reset、revert、reflog 四种恢复与回退手段。

查看 Git 提交历史可以帮助你了解代码的变更情况和开发进度。Git 提供了多种命令和选项来查看提交历史，从简单的日志到详细的差异对比。

Git 提交历史一般常用两个命令：

* **git log** - 查看历史提交记录。
* **git blame <file>** - 以列表形式查看指定文件的历史修改记录。

一、git log
-----------

在使用 Git 提交了若干更新之后，又或者克隆了某个项目，想回顾下提交历史，我们可以使用 git log 命令查看。

**git log** 显示了从最新提交到最早提交的所有提交信息，包括提交的哈希值、作者、提交日期和提交消息等。

基本语法：

.. code-block:: bash

   git log [选项] [分支名/提交哈希]

常用的选项包括：

* ``-p``：显示提交的补丁（具体更改内容）。
* ``--oneline``：以简洁的一行格式显示提交信息。
* ``--graph``：以图形化方式显示分支和合并历史。
* ``--decorate``：显示分支和标签指向的提交。
* ``--author=<作者>``：只显示特定作者的提交。
* ``--since=<时间>``：只显示指定时间之后的提交。
* ``--until=<时间>``：只显示指定时间之前的提交。
* ``--grep=<模式>``：只显示包含指定模式的提交消息。
* ``--no-merges``：不显示合并提交。
* ``--stat``：显示简略统计信息，包括修改的文件和行数。
* ``--abbrev-commit``：使用短提交哈希值。
* ``--pretty=<格式>``：使用自定义的提交信息显示格式。

默认输出
~~~~~~~~

针对我们前一章节 gitdemo 的操作，使用 git log 命令列出历史提交记录如下（以下输出均在 Git 2.56 下实际运行验证）：

.. code-block:: bash

   git log

输出结果：

.. code-block:: text

   commit 4ae8b04fcb79cb6598dfd5abbf81bebb4e524849
   Merge: d7627d7 c856d33
   Author: demo <you@example.com>
   Date:   Tue Dec 1 10:45:00 2026 +0800

       Merge branch 'change_site'

       # Conflicts:
       #       demo.php

   commit d7627d7f13821c2e2c3bb075996708d06c1dbdfb
   Author: demo <you@example.com>
   Date:   Tue Dec 1 10:40:00 2026 +0800

       修改代码

   commit c856d3375ff5ca15815a9217bde9c40c26242f59
   Author: demo <you@example.com>
   Date:   Tue Dec 1 10:30:00 2026 +0800

       changed the demo.php

   commit aaafe7bf1c42a108ad361c9a93c1c8ed5b358df3
   Author: demo <you@example.com>
   Date:   Tue Dec 1 10:20:00 2026 +0800

       removed test.txt、add demo.php

   commit 903d45f8d12487d0dc8746d79c7bedc761031f08
   Author: demo <you@example.com>
   Date:   Tue Dec 1 10:10:00 2026 +0800

       add test.txt

   commit 0d9c3d7c701ccc65e0c96d0ad000b6ffaa843475
   Author: demo <you@example.com>
   Date:   Tue Dec 1 10:00:00 2026 +0800

       第一次版本提交

--oneline 简洁版本
~~~~~~~~~~~~~~~~~~

我们可以用 ``--oneline`` 选项来查看历史记录的简洁的版本：

.. code-block:: bash

   git log --oneline

输出结果：

.. code-block:: text

   4ae8b04 Merge branch 'change_site'
   d7627d7 修改代码
   c856d33 changed the demo.php
   aaafe7b removed test.txt、add demo.php
   903d45f add test.txt
   0d9c3d7 第一次版本提交

--graph 拓扑图
~~~~~~~~~~~~~~

我们还可以用 ``--graph`` 选项，查看历史中什么时候出现了分支、合并：

.. code-block:: bash

   git log --oneline --graph

输出结果：

.. code-block:: text

   *   4ae8b04 Merge branch 'change_site'
   |\
   | * c856d33 changed the demo.php
   * | d7627d7 修改代码
   |/
   * aaafe7b removed test.txt、add demo.php
   * 903d45f add test.txt
   * 0d9c3d7 第一次版本提交

现在我们可以更清楚明了地看到何时工作分叉、又何时归并。

--reverse 逆向显示
~~~~~~~~~~~~~~~~~~

你也可以用 **--reverse** 参数来逆向显示所有日志：

.. code-block:: bash

   git log --reverse --oneline

输出结果：

.. code-block:: text

   0d9c3d7 第一次版本提交
   903d45f add test.txt
   aaafe7b removed test.txt、add demo.php
   c856d33 changed the demo.php
   d7627d7 修改代码
   4ae8b04 Merge branch 'change_site'

--author 按作者过滤
~~~~~~~~~~~~~~~~~~~

如果只想查找指定用户的提交日志可以使用命令 ``git log --author``：

.. code-block:: bash

   git log --author=demo --oneline

输出结果：

.. code-block:: text

   4ae8b04 Merge branch 'change_site'
   d7627d7 修改代码
   c856d33 changed the demo.php
   aaafe7b removed test.txt、add demo.php
   903d45f add test.txt
   0d9c3d7 第一次版本提交

常用选项
~~~~~~~~

限制显示的提交数：

.. code-block:: bash

   git log -n 3 --oneline

输出结果：

.. code-block:: text

   4ae8b04 Merge branch 'change_site'
   d7627d7 修改代码
   c856d33 changed the demo.php

显示自指定日期之后（以及指定日期之前）的提交：

.. code-block:: bash

   git log --since="2026-12-01 10:05:00" --until="2026-12-01 10:35:00" --oneline

输出结果：

.. code-block:: text

   c856d33 changed the demo.php
   aaafe7b removed test.txt、add demo.php
   903d45f add test.txt

按提交信息搜索、隐藏合并提交、自定义格式（均已实际运行验证）：

.. code-block:: bash

   git log --grep="demo" --oneline       # 按提交信息搜索
   git log --oneline --no-merges          # 不显示合并提交
   git log --pretty=format:"%h - %an, %ar : %s"   # 自定义显示格式

输出结果：

.. code-block:: text

   4ae8b04 Merge branch 'change_site'
   c856d33 changed the demo.php
   aaafe7b removed test.txt、add demo.php

   d7627d7 修改代码
   c856d33 changed the demo.php
   aaafe7b removed test.txt、add demo.php
   903d45f add test.txt
   0d9c3d7 第一次版本提交

   4ae8b04 - demo, 30 hours ago : Merge branch 'change_site'
   d7627d7 - demo, 30 hours ago : 修改代码
   c856d33 - demo, 30 hours ago : changed the demo.php
   aaafe7b - demo, 30 hours ago : removed test.txt、add demo.php
   903d45f - demo, 30 hours ago : add test.txt
   0d9c3d7 - demo, 30 hours ago : 第一次版本提交

更多 **git log** 命令可查看 `http://git-scm.com/docs/git-log <http://git-scm.com/docs/git-log>`_ 或使用 ``git log --help`` 命令查看帮助信息。

按改动内容搜索：-S 与 -G
~~~~~~~~~~~~~~~~~~~~~~~~

``--grep`` 搜的是提交说明，``-S`` / ``-G`` 搜的是代码变化（官方文档：`git-log <https://git-scm.com/docs/git-log>`_ 的 “Diff Formatting” 一节）：

.. code-block:: bash

   git log -S"demo" --oneline          # 某个字符串出现次数发生变化的提交
   git log -S"demo" --pickaxe-regex    # 把 -S 的参数当作正则
   git log -G"demo|test" --oneline     # 补丁内容能匹配正则的提交
   git log -S"demo" -p                 # 同时显示具体改动

* ``-S<string>``（pickaxe）：只看字符串出现次数的增减，改名、挪位置不算，适合查“这个函数是什么时候引入或删除的”。
* ``-G<regex>``：只要补丁里出现匹配正则的行就算，范围比 ``-S`` 宽。
* 两者都基于 diff，默认跳过合并提交；需要时可用 ``-m`` 展开合并提交的差异。

跟踪重命名与行级历史：--follow 与 -L
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

文件改过名后，普通 ``git log -- <file>`` 会在改名处断掉。``--follow`` 会顺着重命名继续往前追（一次只能跟一个文件）：

.. code-block:: bash

   git log --follow -- demo.php

看某几行代码的演变，用 ``-L``（会隐式带上 ``-p``）：

.. code-block:: bash

   git log -L 10,20:demo.php     # 第 10–20 行的历史
   git log -L :main:app.c          # 按函数名追踪（文件里要有函数定义）

.. note::

   ``--follow`` 与 ``-L`` 都比较慢，且 ``--follow`` 只能用于单个路径；跨文件重构的追踪可以配合 ``git blame -C``（检测复制与移动）。

二、git blame
--------------

**git blame** 命令用于逐行显示指定文件的每一行代码是由谁在什么时候引入或修改的。它可以追踪文件中每一行的变更历史，包括作者、提交哈希、提交日期和提交消息等信息。

格式：

.. code-block:: bash

   git blame [选项] <文件路径>

常用的选项包括：

* ``-L <起始行号>,<结束行号>``：只显示指定行号范围内各行 blame 的来源信息。
* ``-C``：对于重命名或拷贝的代码行，也进行代码行溯源。
* ``-M``：对于移动的代码行，也进行代码行溯源。
* ``-C -C`` 或 ``-M -M``：对于较多改动的代码行，进行更进一步的溯源。
* ``--show-stats``：显示包含每个作者的行数统计信息。

准备一个由两位作者先后修改过的 README.md（第一行由 your-username 提交，第二行由 demo 追加），然后查看每行的出处：

.. code-block:: bash

   git blame README.md

输出结果（已实际运行验证）：

.. code-block:: text

   ^428e64a (your-username 2026-12-01 14:59:25 +0800 1) # Demo Git 测试
   a36e322f (demo    2026-12-01 16:00:23 +0800 2) # Git 示例

行首的 ``^`` 表示这是一个“边界提交”——通常是仓库的第一次提交，Git 无法看到它之前的历史。

只显示指定行号范围：

.. code-block:: bash

   git blame -L 2,2 README.md

输出结果：

.. code-block:: text

   a36e322 (demo 2026-12-01 16:00:23 +0800 2) # Git 示例

更多内容可以使用 ``git blame --help`` 查看完整的帮助文档，了解更多选项和使用方式。

三、恢复和回退
--------------

Git 提供了多种方式来恢复和回退到之前的版本，不同的命令适用于不同的场景和需求。

以下是几种常见的方法：

* **``git checkout``**：切换分支或恢复文件到指定提交。
* **``git reset``**：重置当前分支到指定提交（软重置、混合重置、硬重置）。
* **``git revert``**：创建一个新的提交以撤销指定提交，不改变提交历史。
* **``git reflog``**：查看历史操作记录，找回丢失的提交。

1、git checkout：检出特定版本
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

git checkout 命令用于切换分支或恢复工作目录中的文件到指定的提交。

恢复工作目录中的文件到某个提交：

.. code-block:: bash

   git checkout <commit> -- <filename>

切换到特定提交（处于分离头指针状态）：

.. code-block:: bash

   git checkout <commit>

2、git reset：重置当前分支到特定提交
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

git reset 命令可以更改当前分支的提交历史，它有三种主要模式：

* ``--soft``：只重置 HEAD 到指定的提交，暂存区和工作目录保持不变。
* ``--mixed``（默认）：重置 HEAD 到指定的提交，暂存区重置，但工作目录保持不变。
* ``--hard``：重置 HEAD 到指定的提交，暂存区和工作目录都重置。

3、git revert：撤销某次提交
~~~~~~~~~~~~~~~~~~~~~~~~~~

git revert 命令创建一个新的提交，用来撤销指定的提交，它不会改变提交历史，适用于已经推送到远程仓库的提交。

4、git reflog：查看历史操作记录
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

git reflog 命令记录了所有 HEAD 的移动。即使提交被删除或重置，也可以通过 reflog 找回。

实例：三种重置模式对比
~~~~~~~~~~~~~~~~~~~~~~

准备三个提交（已实际运行验证）：

.. code-block:: bash

   git log --oneline

输出结果：

.. code-block:: text

   b87cdfa Commit 3
   77464bf Commit 2
   a701bbc Commit 1

**软重置到 Commit 2：** 提交历史退回，但改动完整保留在暂存区：

.. code-block:: bash

   git reset --soft 77464bf
   git status

输出结果：

.. code-block:: text

   On branch master
   Changes to be committed:
     (use "git restore --staged <file>..." to unstage)
   	modified:   file.txt

**混合重置到 Commit 2：** 改动保留在工作区（未暂存）：

.. code-block:: bash

   git reset --mixed 77464bf
   git status

输出结果：

.. code-block:: text

   Unstaged changes after reset:
   M	file.txt
   On branch master
   Changes not staged for commit:
     (use "git add <file>..." to update what will be committed)
     (use "git restore <file>..." to discard changes in working directory)
   	modified:   file.txt

   no changes added to commit (use "git add" and/or "git commit -a")

**硬重置到 Commit 2：** 暂存区和工作区全部丢弃，看起来就像 Commit 3 从没发生过：

.. code-block:: bash

   git reset --hard 77464bf

输出结果：

.. code-block:: text

   HEAD is now at 77464bf Commit 2

.. warning::

   ``git reset --hard`` 会无条件丢弃工作区和暂存区中未提交的改动，且重置掉的提交不再出现在 ``git log`` 中。团队共享的分支上应优先使用 ``git revert``，个人分支上才考虑 ``reset``。

实例：用 reflog 找回丢失的提交
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

硬重置“丢掉”的提交其实还在对象库里，``git reflog`` 记录了 HEAD 的每一次移动——包括刚才连续三次重置：

.. code-block:: bash

   git reflog

输出结果：

.. code-block:: text

   77464bf HEAD@{0}: reset: moving to 77464bf
   77464bf HEAD@{1}: reset: moving to 77464bf
   77464bf HEAD@{2}: reset: moving to 77464bf
   b87cdfa HEAD@{3}: commit: Commit 3
   77464bf HEAD@{4}: commit: Commit 2
   a701bbc HEAD@{5}: commit (initial): Commit 1

从记录里看到 Commit 3 的哈希是 ``b87cdfa``，它就在 ``HEAD@{3}``，把它重置回来：

.. code-block:: bash

   git reset --hard HEAD@{3}

输出结果：

.. code-block:: text

   HEAD is now at b87cdfa Commit 3

再次 ``git log --oneline``，Commit 3 已经回来：

.. code-block:: text

   b87cdfa Commit 3
   77464bf Commit 2
   a701bbc Commit 1

实例：用 revert 撤销提交
~~~~~~~~~~~~~~~~~~~~~~~~

revert 不改写历史，而是生成一个“反向提交”。撤销最新的 Commit 3：

.. code-block:: bash

   git revert --no-edit HEAD

输出结果：

.. code-block:: text

   [master dea8ea3] Revert "Commit 3"
    Date: Tue Dec 1 17:35:00 2026 +0800
    1 file changed, 1 deletion(-)

历史里两个提交都在，撤销只是追加了一条新记录：

.. code-block:: text

   dea8ea3 Revert "Commit 3"
   b87cdfa Commit 3
   77464bf Commit 2
   a701bbc Commit 1

.. note::

   如果要撤销的是中间某个提交（而不是最新提交），revert 可能遇到内容冲突，Git 会像合并冲突一样标记出来，解决冲突后执行 ``git revert --continue`` 即可完成撤销。

命令选择速查
~~~~~~~~~~~~

.. csv-table:: 恢复与回退命令对比
   :header: "场景", "推荐命令", "说明"

   "文件改坏了，还没 add", "``git restore <file>``", "丢弃工作区改动"
   "改坏了且已 add，还没 commit", "``git restore --staged <file>`` + 上一行", "先取消暂存再丢弃"
   "提交错了，还没 push", "``git reset --soft HEAD^``", "撤销提交，改动回到暂存区"
   "提交错了，已经 push", "``git revert <commit>``", "用反向提交撤销，不改写共享历史"
   "想回看某个旧版本", "``git checkout <commit>``", "分离头指针状态，看完 ``git switch -`` 回来"
   "reset --hard 误删了提交", "``git reflog`` + ``git reset --hard <hash>``", "从操作记录里找回"

四、git show、shortlog 与 describe
---------------------------------

``git log`` 之外，Git 还提供几个从不同角度回顾提交的命令。下面的输出都在前面章节的 gitdemo 仓库中实际运行验证。

git show：一次看清某个提交
~~~~~~~~~~~~~~~~~~~~~~~~

``git log`` 列出整条历史，``git show`` 则聚焦单个提交：既显示提交信息，也显示这次提交的完整补丁。不带参数时默认查看 HEAD：

.. code-block:: bash

   git show HEAD

输出结果（合并提交的差异用 ``@@@`` 三路合并格式展示）：

.. code-block:: text

   commit 4ae8b04fcb79cb6598dfd5abbf81bebb4e524849
   Merge: d7627d7 c856d33
   Author: demo <you@example.com>
   Date:   Tue Dec 1 10:45:00 2026 +0800

       Merge branch 'change_site'

       # Conflicts:
       #       demo.php

   diff --cc demo.php
   index ac60739,b63d7d7..c212a8c
   --- a/demo.php
   +++ b/demo.php
   @@@ -1,3 -1,3 +1,4 @@@
     <?php
    +echo 1;
   + echo 'demo';
     ?>

如果只想看“改了哪些文件、增删多少行”，加 ``--stat``：

.. code-block:: bash

   git show --stat --oneline HEAD

输出结果：

.. code-block:: text

   4ae8b04 Merge branch 'change_site'

    demo.php | 1 +
    1 file changed, 1 insertion(+)

git shortlog：按作者汇总
~~~~~~~~~~~~~~~~~~~~~~~~

``git shortlog`` 把提交按作者分组统计，生成发布说明时很有用：

.. code-block:: bash

   git shortlog -sn HEAD            # -s 只输出数量，-n 按次数排序
   git shortlog -sn --no-merges HEAD

输出结果（6 次提交中有 1 次是合并提交，排除后为 5 次）：

.. code-block:: text

        6	demo
        5	demo

.. note::

   ``git shortlog`` 不带任何参数时会从标准输入读取提交列表，在终端里直接执行可能看起来“卡住”。给它一个版本范围（如 ``HEAD``、``master``）即可。

git describe：用标签描述提交
~~~~~~~~~~~~~~~~~~~~~~~~~~~

发布脚本常需要知道“当前代码在哪个版本附近”，``git describe`` 以最近的标签加偏移量给出人类可读的版本描述：

.. code-block:: bash

   git describe --tags
   git describe --tags --abbrev=0

输出结果：

.. code-block:: text

   v1.0
   v1.0

当前 HEAD 正好落在 v1.0 标签上，所以没有后缀；若标签之后又有提交，输出会形如 ``v1.0-2-g4ae8b04``——2 表示超前标签 2 个提交，``g`` 前缀表示后面是 Git 哈希。

git notes：给已有提交补备注
~~~~~~~~~~~~~~~~~~~~~~~~~~

提交说明写漏了又不想改写历史？``git notes`` 可以给提交附加备注，备注独立于提交信息，随 ``git log`` 一起显示：

.. code-block:: bash

   git notes add -m "评审通过，可以发布" HEAD
   git notes show HEAD
   git log -1 --format="%h %s%n    备注：%N"

输出结果：

.. code-block:: text

   评审通过，可以发布
   4ae8b04 Merge branch 'change_site'
   4ae8b04 Merge branch 'change_site'
       备注：评审通过，可以发布

.. tip::

   这四个命令的分工：``show`` 看单次提交细节，``shortlog`` 看作者贡献，``describe`` 产出可读版本号，``notes`` 补充说明。它们都不改写历史，可以放心在已推送的仓库上使用。
