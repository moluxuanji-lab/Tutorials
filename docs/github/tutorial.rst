GitHub 教程
===========

.. meta::
   :group: 入门
   :summary: 认识 GitHub 的定位、它与 Git 的关系，以及仓库、分支、Pull Request、Issue、Fork、Actions 等核心概念。

GitHub 是全球最大的代码托管与协作平台，2008 年上线，2018 年被微软收购。它建立在 Git 之上，但提供的远不止“远程仓库”：Pull Request 把代码评审流程化，Issues 把任务与缺陷管理起来，Actions 提供 CI/CD，Pages 可以直接托管静态网站，Projects 则把计划和代码放在一起。

一、GitHub 与 Git 的关系
------------------------

Git 是本地版本控制工具，GitHub 是托管 Git 仓库的在线平台。两者不是一回事，但配合起来构成现代开源协作的标准工作流。

.. csv-table:: Git 与 GitHub 对比
   :header: "对比项", "Git", "GitHub"

   "本质", "分布式版本控制系统", "代码托管与协作平台"
   "安装位置", "每台开发机本地", "云端服务，浏览器或 CLI 访问"
   "核心功能", "提交、分支、合并、历史", "仓库托管、PR、Issue、Actions、Pages"
   "网络依赖", "可完全离线工作", "推送、评审、CI 需要联网"
   "账号体系", "无账号概念", "GitHub 账号、组织、团队、权限"
   "替代产品", "Mercurial、SVN", "GitLab、Gitee、Bitbucket"

一句话：**Git 管版本，GitHub 管协作**。不会 Git 也能在网页上改文件，但要参与真实项目，Git 是绕不开的基础；本站的“Git 教程”可以先补这一课。

二、GitHub 能做什么
-------------------

* **代码托管**：公开或私有仓库，完整的提交历史、分支、标签与 Releases。
* **协作评审**：Pull Request、Review、Checks、合并队列，把“改代码”变成可讨论、可追溯的流程。
* **任务管理**：Issues、Labels、Milestones、Projects，缺陷、需求、排期都能挂在代码旁边。
* **自动化**：GitHub Actions 跑测试、构建、发布、定时任务，支持矩阵与自托管 Runner。
* **网站托管**：GitHub Pages 直接从仓库发布静态站点，支持自定义域名与 HTTPS。
* **安全治理**：Rulesets、Dependabot、Secret Scanning、Code Scanning、环境审批。
* **开放生态**：GitHub Apps、REST/GraphQL API、GitHub CLI、Codespaces、Copilot。

三、六个核心概念
----------------

* **Repository（仓库）**：一个项目的主目录，包含代码、历史、Issues、PR、Actions 等全部协作数据。
* **Branch（分支）**：从主分支拉出的独立开发线。GitHub 的默认分支通常叫 ``main``。
* **Pull Request（PR）**：请求把一个分支的改动合并进另一个分支，附带讨论、评审、CI 检查与合并操作。
* **Issue**：任务、缺陷或讨论的最小单位，可打标签、指派、挂里程碑，并被 PR 引用后自动关闭。
* **Fork（派生）**：把别人的仓库复制一份到自己账号下。你通常没有原仓库的写权限，于是 fork 后改代码，再向上游发 PR。
* **Action（动作 / 工作流）**：``.github/workflows`` 下的 YAML 文件，定义“什么时候、在什么机器上、按什么步骤执行”。

四、账号与计划
--------------

GitHub 的个人账号免费注册。免费计划可以创建公开与私有仓库，私有仓库的 Actions 有月度额度；Pro、Team、Enterprise 逐级增加私有仓库协作、代码所有者、强制策略、审计日志等能力。组织（Organization）用于把多个仓库和成员放在同一套权限下，团队（Team）则在组织内细化成员分组。

对个人学习来说，免费账号足够完成本教程的全部流程。需要注意的是：**公开仓库对全网可见**，密钥、令牌、内部资料不要提交到公开仓库。

五、学习路线
------------

本课程分为五个阶段：

1. **入门**：账号与安全设置、创建仓库、本地与远程的基本循环。
2. **日常协作**：分支与 Pull Request、Fork 与开源贡献、Issue 管理。
3. **内容与自动化**：Markdown、Actions 基础与进阶、Pages、Releases。
4. **管理与安全**：Projects、GitHub CLI、Rulesets 与依赖安全。
5. **实战与测验**：把一条“从分支到发布”的链路完整走一遍，并用测验检验掌握程度。

.. tip::

   如果只想先跑通一次协作，读第 2～5 章即可；想给项目加 CI 与自动发布，重点看第 9～12 章。教程中的网页步骤来自 GitHub 官方文档，本地命令示例都经过实际运行；界面按钮名称若与你看到的略有差异，以页面当前文案为准。
