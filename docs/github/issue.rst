Issue：任务、缺陷与讨论
=======================

.. meta::
   :group: 日常协作
   :summary: 用 Issue 管理需求与缺陷，掌握标签、里程碑、指派、模板、自动关闭与搜索语法。

Issue 是 GitHub 上最轻量的任务单元：一个缺陷、一条需求、一次重构、一个疑问，都可以是一条 Issue。它和 PR 的区别是——PR 一定关联代码改动，Issue 可以先于代码存在，用来记录“要做什么、为什么”。

一、Issue、Discussions 与 PR 的分工
-----------------------------------

.. csv-table:: 三者怎么选
   :header: "场景", "用哪个", "原因"

   "确定的缺陷或任务，需要跟进状态", "Issue", "可指派、可标签、可挂里程碑、可被 PR 关闭"
   "开放式讨论、问答、公告", "Discussions", "支持分类、投票、标记最佳答案，不强调“完成”"
   "已经有代码改动，请求合并", "Pull Request", "带 diff、评审与 Checks"

仓库 **Settings → General → Features** 可以开启或关闭 Issues、Discussions、Projects、Wiki。多数项目会同时开启 Issues 与 Discussions：前者跟踪工作，后者承载社区交流。

二、创建一条好 Issue
--------------------

1. 进入仓库 **Issues → New issue**。
2. 写一个能检索到的标题，例如“登录页在 Safari 下布局错位”，而不是“有个 bug”。
3. 正文包含：环境（浏览器/系统/版本）、复现步骤、期望结果、实际结果、截图或日志、可能的排查方向。
4. 右侧设置 **Assignees**、**Labels**、**Milestone**、**Projects**。
5. 提交后可继续编辑；每条评论都会进入时间线，支持 ``@mention`` 通知相关人。

命令行创建：

.. code-block:: bash

   gh issue create --title "Login page broken on Safari" \
     --body "Steps: ...\nExpected: ...\nActual: ..." \
     --label bug --assignee @me --milestone "v1.2"

   gh issue list --state open --label bug
   gh issue view 42
   gh issue close 42 --comment "Fixed in #43"
   gh issue reopen 42

三、标签、里程碑与指派
----------------------

* **Labels**：给 Issue 分类，例如 ``bug``、``enhancement``、``documentation``、``good first issue``、``help wanted``。标签颜色与描述在 **Issues → Labels** 管理。
* **Milestones**：把一批 Issue/PR 归到某个版本或截止日期，页面会显示完成百分比。
* **Assignees**：明确负责人，最多可指派多人；不指派不等于没人负责，团队最好约定规则。
* **Projects**：把 Issue 放进看板或表格，做跨仓库排期（详见“Projects 项目管理”一章）。
* **Issue types**（组织版）：用 Task、Bug、Feature 等类型做更结构化的分类。

四、Issue 模板
--------------

在仓库的 ``.github/ISSUE_TEMPLATE`` 目录放模板，新建 Issue 时会出现选择界面。一个 Bug 模板示例：

.. code-block:: markdown

   ---
   name: Bug report
   about: 报告一个可复现的缺陷
   title: "[Bug] "
   labels: bug
   assignees: ""
   ---

   **描述**
   简要说明问题。

   **复现步骤**
   1.
   2.

   **期望结果**

   **实际结果**

   **环境**
   - OS:
   - Browser:
   - Version:

文件名以 ``.md`` 结尾即可；顶部的 YAML front matter 决定模板名称、默认标题前缀、默认标签与指派。也可以使用 **Issue Forms**（``.yml``）做表单式字段校验，适合需要强制填写版本号、复现步骤的项目。

.. tip::

   ``config.yml`` 可以关闭空白 Issue，或把 Discussions 链接放进模板选择页：

   .. code-block:: yaml

      blank_issues_enabled: false
      contact_links:
        - name: 使用问题
          url: https://github.com/OWNER/REPO/discussions
          about: 请先在 Discussions 提问

五、引用与自动关闭
------------------

在 PR 描述或提交信息里引用 Issue，合并后会自动关闭：

.. code-block:: text

   Closes #12
   Fixes #34, #35
   Resolves owner/repo#56

支持的关键词包括 ``close``、``closes``、``closed``、``fix``、``fixes``、``fixed``、``resolve``、``resolves``、``resolved``，大小写不敏感；同一行写多个编号需要用逗号分隔。只是提一下而不想关闭，用 ``Refs #12`` 或 ``#12`` 即可。

六、搜索与筛选
--------------

Issue 页面顶部搜索框支持限定词，组合起来非常强：

.. code-block:: text

   is:issue is:open label:bug
   is:issue is:closed milestone:"v1.2"
   assignee:@me is:open
   author:octocat comments:>10
   label:bug no:assignee
   created:>=2026-01-01 sort:comments-desc

常用限定词：

.. csv-table:: Issue 搜索限定词
   :header: "限定词", "作用"

   "``is:issue`` / ``is:pr``", "只看 Issue 或只看 PR"
   "``is:open`` / ``is:closed``", "按状态过滤"
   "``label:bug``", "按标签过滤，多个标签可叠加"
   "``assignee:@me``", "指派给我的"
   "``author:USER``", "按创建者过滤"
   "``milestone:v1.2``", "按里程碑过滤"
   "``no:assignee``", "没有负责人的"
   "``comments:>10``", "评论数大于 10"
   "``created:>=2026-01-01``", "按创建时间过滤"

组织或全局搜索同样适用，加上 ``repo:OWNER/REPO`` 可以跨仓库查找。

.. warning::

   Issue 的自动关闭只在**默认分支**上的合并生效。如果 PR 合入的是其他分支，Issue 不会自动关闭；此时在 PR 里手动说明，合并到默认分支后再关。
