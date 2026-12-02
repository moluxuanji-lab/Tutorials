Git 测验
========

.. meta::
   :group: 实战与测验
   :summary: 用 25 道选择题检验对 Git 核心概念、常用命令、分支、标签与远程协作的掌握程度，每题附答案与解析。

学完了前面各章，用一组选择题检验一下学习成果。建议先自己作答，再看后面的“答案与解析”——解析里的每一条结论，都在前面章节中实际运行验证过。

一、基础概念（1~6）
-------------------

**1、Git 与 SVN 最核心的区别是什么？**

A. Git 只能在 Linux 上使用
B. Git 是分布式版本控制系统，每个克隆都是完整仓库
C. Git 必须联网才能提交
D. Git 的分支必须从 master 创建

**2、执行 ``git init`` 后，会在当前目录生成什么？**

A. 一个 README 文件
B. 一个 ``git`` 目录
C. 一个 ``.git`` 目录
D. 一个 ``index`` 文件

**3、Git 的暂存区（stage）数据一般存放在哪里？**

A. ``.git/index``
B. ``.git/HEAD``
C. ``objects/stage``
D. ``.gitconfig``

**4、哪个命令把工作区的修改登记到暂存区？**

A. ``git commit``
B. ``git push``
C. ``git add``
D. ``git pull``

**5、``git commit -am "msg"`` 有什么限制？**

A. 只对已被 Git 跟踪的文件生效，新建文件不会被包含
B. 会自动推送到远程仓库
C. 只能提交一个文件
D. 没有任何限制

**6、``git status -s`` 输出中的 ``??`` 表示什么？**

A. 文件已暂存
B. 文件未跟踪
C. 文件有冲突
D. 文件被删除

二、分支与合并（7~12）
----------------------

**7、哪条命令可以“创建分支并立即切换过去”？**

A. ``git branch -d <name>``
B. ``git checkout -b <name>``
C. ``git merge <name>``
D. ``git branch <name>``

**8、删除一个“尚未合并”的分支时，Git 会怎样？**

A. 直接删除
B. 报错拒绝，并提示改用 ``git branch -D``
C. 自动先合并再删除
D. 把分支备份到远程

**9、什么情况下合并会以 Fast-forward（快进）方式完成？**

A. 两个分支都有新提交
B. 当前分支在分出后没有新提交，指针直接前移
C. 产生了冲突需要手动解决
D. 使用了 ``--no-ff`` 参数

**10、两个分支修改了同一处代码，``git merge`` 时会发生什么？**

A. Git 自动选择较新的修改
B. Git 自动选择较旧修改
C. Git 报告冲突，把双方内容用标记写入文件
D. Git 拒绝执行合并命令

**11、手动编辑解决冲突后，应该先执行什么告诉 Git 冲突已解决？**

A. ``git push``
B. ``git add <file>``
C. ``git tag``
D. ``git stash``

**12、合并冲突文件中的三组标记，按出现顺序是？**

A. ``=======``、``<<<<<<<``、``>>>>>>>``
B. ``<<<<<<<``、``=======``、``>>>>>>>``
C. ``>>>>>>>``、``=======``、``<<<<<<<``
D. ``<<<<<<<``、``>>>>>>>``、``=======``

三、历史与回退（13~17）
------------------------

**13、哪条命令以一行一条的简洁格式查看提交历史？**

A. ``git log --oneline``
B. ``git blame <file>``
C. ``git status``
D. ``git reflog``

**14、``git blame README.md`` 的作用是？**

A. 查看提交历史里的合并冲突
B. 逐行显示文件每一行是谁在什么时候修改的
C. 责备某位提交者
D. 撤销对 README.md 的修改

**15、``git reset --hard <commit>`` 会做什么？**

A. 只移动 HEAD，暂存区与工作区不变
B. 移动 HEAD 并清空暂存区，工作区不变
C. 移动 HEAD，并把暂存区和工作区都重置到该提交
D. 生成一个反向提交

**16、团队共享分支上想要撤销某次已推送的提交，推荐用？**

A. ``git reset --hard``
B. ``git revert <commit>``
C. ``git branch -D``
D. ``git checkout -- <file>``

**17、``git reset --hard`` 之后发现误删了提交，用哪条命令找回？**

A. ``git reflog``
B. ``git clone``
C. ``git gc``
D. ``git tag``

四、标签与进阶（18~21）
------------------------

**18、创建带注解的标签 v1.0 的正确命令是？**

A. ``git tag -a v1.0 -m "Release 1.0"``
B. ``git commit -a v1.0``
C. ``git push v1.0``
D. ``git branch v1.0``

**19、``git push`` 默认会不会推送标签？**

A. 会，标签随提交一起推送
B. 不会，需要 ``git push origin <tagname>`` 或 ``--tags`` 显式推送
C. 只推送附注标签
D. 只在首次推送时带上标签

**20、``git stash pop`` 与 ``git stash apply`` 的区别是？**

A. pop 恢复后删除该条贮藏，apply 恢复后保留
B. pop 只能用于未跟踪文件
C. apply 会清空全部贮藏
D. 没有区别

**21、把 dev 分支上的某一个提交移植到当前分支，用？**

A. ``git merge dev``
B. ``git rebase dev``
C. ``git cherry-pick <commit>``
D. ``git reset dev``

五、远程协作（22~25）
----------------------

**22、查看远程仓库的别名和实际地址，用哪条命令？**

A. ``git remote -v``
B. ``git status``
C. ``git log --graph``
D. ``git blame``

**23、``git pull`` 相当于哪两条命令的组合？**

A. ``git fetch`` + ``git merge``
B. ``git add`` + ``git commit``
C. ``git push`` + ``git merge``
D. ``git stash`` + ``git apply``

**24、搭建 Git 服务器时创建“裸仓库”的命令是？**

A. ``git init --bare demo.git``
B. ``git clone --bare demo.git``
C. ``git commit --bare``
D. ``git remote add bare``

**25、Git Flow 中，hotfix 分支应该从哪个分支创建？**

A. feature 分支
B. release 分支
C. master 分支
D. 随便哪个分支

六、答案与解析
--------------

.. csv-table:: 测验答案速查
   :header: "题号", "答案", "题号", "答案", "题号", "答案", "题号", "答案", "题号", "答案"

   "1", "B", "2", "C", "3", "A", "4", "C", "5", "A"
   "6", "B", "7", "B", "8", "B", "9", "B", "10", "C"
   "11", "B", "12", "B", "13", "A", "14", "B", "15", "C"
   "16", "B", "17", "A", "18", "A", "19", "B", "20", "A"
   "21", "C", "22", "A", "23", "A", "24", "A", "25", "C"

**逐题解析：**

1. **B**。分布式是 Git 与 SVN 家族最核心的区别：本地仓库拥有完整历史，离线也能提交、建分支、看历史。
2. **C**。``git init`` 生成隐藏目录 ``.git``，版本库的全部数据和资源都在其中，工作区其他文件保持不变。
3. **A**。暂存区也叫索引（index），保存在 ``.git/index`` 文件中。
4. **C**。``git add`` 负责“工作区 → 暂存区”这一步；commit 负责下一步。
5. **A**。``-am`` 里的 ``a`` 相当于对已跟踪文件自动执行 ``git add``，未跟踪的新文件必须先显式 ``git add``。
6. **B**。``??`` 表示未跟踪；``A`` 已暂存、``M`` 有修改、``D`` 已删除、``UU`` 双方冲突未解决。
7. **B**。``git checkout -b <name>`` 是传统写法，Git 2.23 之后推荐语义更清晰的 ``git switch -c <name>``。
8. **B**。Git 拒绝删除未合并分支以防丢失工作，输出 ``error: the branch ... is not fully merged``，确认后用 ``-D`` 强制删除。
9. **B**。快进合并的前提是当前分支自分出后没有新提交，例如 master 合并 newtest 时输出 ``Updating 903d45f..aaafe7b`` 与 ``Fast-forward``。
10. **C**。Git 会像我们在 demo.php 冲突中看到的那样，用 ``<<<<<<<``、``=======``、``>>>>>>>`` 标记双方改动，等待手动解决。
11. **B**。``git add`` 之后状态从 ``UU`` 变为 ``M``，表示冲突已标记解决，随后 ``git commit`` 完成合并。
12. **B**。``<<<<<<< HEAD`` 开头，``=======`` 分隔双方，``>>>>>>> change_site`` 结尾。
13. **A**。``--oneline`` 每条提交一行：短哈希加提交说明；配合 ``--graph`` 还能看到分叉与合并。
14. **B**。``git blame`` 输出形如 ``^428e64a (your-username 2026-12-01 14:59:25 +0800 1) # Demo Git 测试``，逐行标注来源提交。
15. **C**。``--hard`` 是三种模式中最彻底的：HEAD、暂存区、工作区一起重置，未提交改动全部丢弃，慎用。
16. **B**。``git revert`` 生成一条“反向提交”（如 ``Revert "Commit 3"``），不改写共享历史，团队协作中安全得多。
17. **A**。``git reflog`` 记录 HEAD 的每次移动，即使提交被 reset 掉也能从记录中找回哈希再 ``git reset --hard`` 回去。
18. **A**。``-a`` 创建附注标签、``-m`` 直接附上说明；附注标签记录打标签的人、时间与说明，适合发布场景。
19. **B**。标签默认不随 ``git push`` 推送，需要 ``git push origin v1.0`` 推送单个或 ``git push origin --tags`` 推送全部。
20. **A**。``pop`` = ``apply`` + ``drop``，恢复后该条贮藏被删除；想反复恢复同一次现场时用 ``apply``。
21. **C**。``cherry-pick`` 把指定提交的内容以新提交的形式应用到当前分支，遇到冲突解决后 ``git cherry-pick --continue``。
22. **A**。``git remote`` 只列别名，``-v`` 额外显示每个别名对应的 fetch/push 地址。
23. **A**。``git pull`` 就是先 ``fetch`` 再自动 ``merge``；想先审查再合并，就用 ``fetch`` + 手动 ``merge``。
24. **A**。``git init --bare`` 创建没有工作区的裸仓库，专门作为服务器端被推送和克隆；克隆空仓库时 Git 会提示 ``warning: You appear to have cloned an empty repository.``。
25. **C**。hotfix 针对的是线上版本（master 上的最新发布），所以从 master 创建，修复后合并回 master 与 develop 并打上标签。

.. tip::

   错题集中在哪一章，就回到对应章节把示例重新敲一遍。Git 是练出来的，不是背出来的——每个知识点都值得亲手验证一次。
