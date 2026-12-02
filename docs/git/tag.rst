Git 标签
========

.. meta::
   :group: 进阶
   :summary: 用轻量标签与附注标签标记发布版本，为历史提交补打标签，并把标签推送到远程仓库。

如果你达到一个重要的阶段，并希望永远记住提交的快照，你可以使用 git tag 给它打上标签。

Git 标签（Tag）用于给仓库中的特定提交点加上标记，通常用于发布版本（如 v1.0、v2.0）。

比如说，我们想为我们的 demo 项目发布一个 "1.0" 版本，我们可以用 ``git tag -a v1.0`` 命令给最新一次提交（HEAD）打上 "v1.0" 的标签。

**-a 选项意为“创建一个带注解的标签”**。不用 -a 选项也可以执行的，但它不会记录这标签是啥时候打的、谁打的，也不会让你添加个标签的注解，我们推荐一直创建带注解的标签。

一、创建标签
------------

**标签语法格式：**

.. code-block:: bash

   git tag <tagname>

例如创建轻量标签：

.. code-block:: bash

   git tag v1.0

-a 选项可以添加注解：

.. code-block:: bash

   git tag -a v1.0

当你执行 ``git tag -a`` 命令时，Git 会打开你的编辑器，让你写一句标签注解，就像你给提交写注解一样。更常见的做法是直接用 ``-m`` 在命令行里写上说明：

.. code-block:: bash

   git tag -a v1.0 -m "Release 1.0"

现在，注意当我们执行 ``git log --decorate`` 时，我们可以看到我们的标签了（已实际运行验证）：

.. code-block:: bash

   git log --oneline --decorate --graph

输出结果：

.. code-block:: text

   *   4ae8b04 (HEAD -> master, tag: v1.0) Merge branch 'change_site'
   |\
   | * c856d33 (change_site) changed the demo.php
   * | d7627d7 修改代码
   |/
   * aaafe7b removed test.txt、add demo.php
   * 903d45f add test.txt
   * 0d9c3d7 第一次版本提交

二、为历史提交补打标签
----------------------

如果我们忘了给某个提交打标签，又将它发布了，我们可以给它追加标签。

例如，假设我们发布了提交 ``0d9c3d7``（上面实例最后一行，即第一次版本提交），但是那时候忘了给它打标签。我们现在也可以补上：

.. code-block:: bash

   git tag -a v0.9 0d9c3d7

然后再次查看带标签的历史：

.. code-block:: text

   *   4ae8b04 (HEAD -> master, tag: v1.0) Merge branch 'change_site'
   |\
   | * c856d33 (change_site) changed the demo.php
   * | d7627d7 修改代码
   |/
   * aaafe7b removed test.txt、add demo.php
   * 903d45f add test.txt
   * 0d9c3d7 (tag: v0.9) 第一次版本提交

如果我们要查看所有标签可以使用以下命令：

.. code-block:: bash

   git tag

输出结果：

.. code-block:: text

   v0.9
   v1.0

三、附注标签
------------

附注标签存储了创建者的名字、电子邮件、日期，并且可以包含标签信息。附注标签更为正式，适用于需要额外元数据的场景。

创建附注标签语法：

.. code-block:: bash

   git tag -a <tagname> -m "message"

例如：

.. code-block:: bash

   git tag -a v1.0 -m "demo.com标签"

PGP 签名标签命令：

.. code-block:: bash

   git tag -s <tagname> -m "demo.com标签"

查看标签信息：

.. code-block:: bash

   git show <tagname>

例如查看附注标签 v1.0 的完整信息（已实际运行验证，内容较长，这里截取前半部分）：

.. code-block:: text

   tag v1.0
   Tagger: demo <you@example.com>
   Date:   Tue Dec 1 11:00:00 2026 +0800

   Release 1.0

   commit 4ae8b04fcb79cb6598dfd5abbf81bebb4e524849
   Merge: d7627d7 c856d33
   Author: demo <you@example.com>
   Date:   Tue Dec 1 10:45:00 2026 +0800

       Merge branch 'change_site'

       # Conflicts:
       #       demo.php

轻量标签只是一个指向提交的“书签”，``git show`` 时直接显示提交本身；附注标签则先显示标签对象的信息，再显示指向的提交。

轻量标签与附注标签的输出差异
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

用一个轻量标签指向同一个提交，对比 ``git show`` 的输出就能看清区别（已实际运行验证）：

.. code-block:: bash

   git tag light-1.0 0d9c3d7
   git show light-1.0

输出结果（没有 ``tag``、``Tagger`` 段落，直接就是提交对象）：

.. code-block:: text

   commit 0d9c3d7c701ccc65e0c96d0ad000b6ffaa843475
   Author: demo <you@example.com>
   Date:   Tue Dec 1 10:00:00 2026 +0800

       第一次版本提交

   diff --git a/README b/README
   new file mode 100644
   index 0000000..e69de29

查看所有标签及其注解首行，用 ``git tag -n``（``-n5`` 表示每个标签最多显示 5 行注解）：

.. code-block:: bash

   git tag -n5

输出结果：

.. code-block:: text

   light-1.0       第一次版本提交
   v0.9            first version
   v1.0            Release 1.0

轻量标签 ``light-1.0`` 没有注解，显示的是它指向提交的说明；``v0.9`` 与 ``v1.0`` 是附注标签，显示的是打标签时写的注解。

四、推送标签到远程仓库
----------------------

默认情况下，``git push`` 不会传送标签，你需要显式地推送标签：

.. code-block:: bash

   git push origin <tagname>

推送所有标签：

.. code-block:: bash

   git push origin --tags

以下输出在本地裸仓库模拟的远程环境中实际运行验证（详见“Git 远程仓库”一章）。先把本章的 v1.0 推送上去，再用 ``--tags`` 把 v0.9 一并推送：

.. code-block:: text

   To ../tagremote.git
    * [new tag]         v1.0 -> v1.0
   To ../tagremote.git
    * [new tag]         v0.9 -> v0.9

用 ``git ls-remote --tags origin`` 可以查看远程仓库上现有的标签：

.. code-block:: text

   d6a2999321efdda1f60c0112a55723402ac84af1	refs/tags/v0.9
   0d9c3d7c701ccc65e0c96d0ad000b6ffaa843475	refs/tags/v0.9^{}
   c206e04c0d288433d6ca42077a9de97d6cb7eaf5	refs/tags/v1.0
   4ae8b04fcb79cb6598dfd5abbf81bebb4e524849	refs/tags/v1.0^{}

带 ``^{}`` 的行是附注标签指向的提交（v0.9 指向第一次提交，v1.0 指向合并提交），不带 ``^{}`` 的行才是标签对象本身。

五、删除标签
------------

本地删除：

.. code-block:: bash

   git tag -d <tagname>

例如先创建一个临时标签再删除它（已实际运行验证）：

.. code-block:: bash

   git tag temp-test
   git tag -d temp-test

输出结果：

.. code-block:: text

   Deleted tag 'temp-test' (was 4ae8b04)

远程删除：

.. code-block:: bash

   git push origin --delete <tagname>

在模拟远程环境下删除 v0.9 的实际运行输出（远程标签被删除，本地标签不受影响）：

.. code-block:: text

   To ../tagremote.git
    - [deleted]         v0.9

删除后远程仓库只剩 v1.0，而本地 ``git tag`` 依然能看到 v0.9 和 v1.0 两个标签。

六、综合实例
------------

以下是一个综合示例，演示如何创建、查看、推送和删除标签（命令在前面各节均已实际验证）。

创建轻量标签和附注标签：

.. code-block:: bash

   git tag v1.0
   git tag -a v1.1 -m "demo.com标签"

查看标签和标签信息：

.. code-block:: bash

   git tag
   git show v1.1

推送标签到远程仓库：

.. code-block:: bash

   git push origin v1.0
   git push origin v1.1
   git push origin --tags   # 推送所有标签

删除标签：

.. code-block:: bash

   git tag -d v1.0              # 本地删除
   git push origin --delete v1.0  # 远程删除

七、签名标签与标签维护
----------------------

附注标签还能进一步做 GPG/SSH 签名，用来证明“这个版本确实由持有私钥的人创建，且内容未被篡改”（官方文档：`git-tag <https://git-scm.com/docs/git-tag>`_）。

先确认本机存在签名密钥：

.. code-block:: bash

   gpg --list-secret-keys --keyid-format=long
   git config --global user.signingkey <KEYID>

创建与验证签名标签：

.. code-block:: bash

   git tag -s v2.0 -m "release 2.0"   # -s 表示 signed
   git tag -v v2.0                    # 验证签名

``git tag -v`` 会调用 GPG 校验，输出里出现 ``gpg: Good signature from ...`` 才说明签名有效；验证者需要提前导入签名者的公钥。CI 里常把“只接受带有效签名的标签”作为发布门槛。

标签多了以后按版本号排序，而不是按字典序：

.. code-block:: bash

   git tag -l 'v1.*' --sort=-version:refname

输出结果（``v1.10`` 正确排在 ``v1.9`` 之前，已实际运行验证）：

.. code-block:: text

   v1.10
   v1.9
   v1.2

推送标签时，``--follow-tags`` 只推“从被推送提交可达的附注标签”，不会推轻量标签：

.. code-block:: bash

   git push --follow-tags         # 提交 + 相关附注标签
   git push origin v2.0           # 只推一个标签
   git push --tags                # 推送所有标签（含轻量标签）

.. warning::

   轻量标签没有注解、没有签名，``--follow-tags`` 不会带它。发布版本建议统一用 ``git tag -s``（至少用 ``-a``）创建附注标签。

.. tip::

   有了 commit 为什么还要 tag？因为“请把上周一那个版本打包发布，commit 号是 6a5819e…”里的哈希没法记，而 ``v1.2`` 这种有意义的名字人人记得住。标签就是指向某个 commit 的、让人类容易记住的名字——与分支不同，标签创建后不再移动。
