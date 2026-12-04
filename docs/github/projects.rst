Projects：跨仓库的项目管理
===========================

.. meta::
   :group: 管理与安全
   :summary: 用 Projects 的表格、看板、路线图视图管理 Issue 与 PR，掌握自定义字段、内置自动化与 Insights。

GitHub Projects 是挂在仓库或组织下的轻量项目管理系统。它不是另一个 Jira，而是把 Issue、PR 与自定义任务放进同一个表/看板/路线图里，让“计划”和“代码”保持同一数据源。

一、Projects、Milestones 与 Issues 的分工
-----------------------------------------

.. csv-table:: 三层管理工具
   :header: "工具", "管理粒度", "适用"

   "Issue", "单个任务/缺陷", "具体工作项"
   "Milestone", "一组 Issue/PR 的目标版本或日期", "版本冲刺、发布范围"
   "Projects", "跨仓库、跨状态的持续视图", "排期、看板、路线图、团队协作"

Milestone 像“里程碑清单”，Projects 像“可自定义的工作台”。两者可以叠加：Project 里按 Milestone 分组，同时用自定义字段记录优先级与规模。

二、创建与三种视图
------------------

入口：个人主页 **Projects**，或仓库 **Projects** 标签，或组织级 Projects。点 **New project** 可以从空白、模板（Feature release、Kanban、Bug tracker 等）开始。

.. csv-table:: 三种布局
   :header: "视图", "形态", "适合"

   "Table", "电子表格式，列是字段", "批量编辑、排序筛选、跨仓库汇总"
   "Board", "看板，按列拖拽", "日常推进、状态流转"
   "Roadmap", "时间轴，按日期排布", "版本规划、跨团队路线图"

同一 Project 可以建多个视图，每个视图保存自己的筛选、分组、排序与显示字段，互不影响。

三、自定义字段
--------------

内置字段包括 Status、Assignees、Labels、Milestone、Repository、Title 等。可以新增：

* **Text**：短文本，如发布说明链接。
* **Number**：故事点、预估工时。
* **Date**：开始/截止日期。
* **Single select**：优先级（P0/P1/P2）、规模（S/M/L）。
* **Iteration**：按固定的迭代周期（如两周）排期。

字段是 Project 级的，跨仓库的 Issue 放进同一个 Project 后共享同一套字段值。批量修改在 Table 视图里最快：选中多行，直接改列。

四、内置自动化
--------------

Project 的 **Workflows**（右上角 ``...`` → Workflows）可以不写代码实现常见规则：

* Item closed → Status 设为 **Done**；
* Item reopened → Status 设为 **In progress**；
* PR merged → Status 设为 **Done**；
* Auto-add items：Issue/PR 创建或打上某标签时自动加入 Project；
* Auto-archive：关闭一段时间后归档。

更复杂的规则可以用 **Actions**（``actions/add-to-project``）或 **GraphQL API** 操作 ProjectV2。例如新 Issue 自动入表：

.. code-block:: yaml

   - uses: actions/add-to-project@v1
     with:
       project-url: https://github.com/orgs/ORG/projects/1
       github-token: ${{ secrets.ADD_TO_PROJECT_PAT }}

这里的 PAT 需要 ``project`` 与 ``repo`` 权限；``GITHUB_TOKEN`` 默认不能跨仓库写 Project，别直接套用。

五、Insights 与状态更新
-----------------------

**Insights** 提供燃尽图、完成趋势、按字段分组的统计，用来回答“还剩多少、卡在哪、速度如何”。图表基于当前字段值，字段口径要先统一，否则数字好看但没有意义。

**Status updates** 可以定期给项目写一段进展摘要（On track / At risk / Off track），关注者能在 Project 首页看到。适合周报场景，比在群里刷消息可追溯。

六、与 Issue/PR 的双向联动
--------------------------

* Issue/PR 侧边栏的 **Projects** 可以直接挂到某个 Project。
* Project 里的 Item 点进去仍回到原 Issue/PR，评论、评审、CI 都在原处。
* 关闭 Issue 会自动反映到 Project 的 Status（若启用了该 workflow）。
* PR 合并后，关联 Issue 关闭，Project 中对应条目同步完成。

.. tip::

   先定字段，再建视图。字段是数据模型，视图只是呈现方式；字段一多，表就会变成“什么都想记、什么都查不清”。一个团队通常 5～8 个字段足够：状态、负责人、优先级、迭代、仓库、日期。
