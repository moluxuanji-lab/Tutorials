创建仓库与初始化
=================

.. meta::
   :group: 入门
   :summary: 在网页创建第一个仓库，认识仓库页面结构，并学会把本地已有项目推送到 GitHub。

仓库（Repository）是 GitHub 上一切协作的载体：代码、提交历史、Issues、Pull Requests、Actions 都挂在它下面。创建仓库有两条路径——从网页从零开始，或把本地已有项目推上去。

一、在网页创建仓库
------------------

1. 登录 GitHub，点击右上角 **+**，选择 **New repository**。
2. 填写 **Repository name**（例如 ``hello-github``），选择 **Public** 或 **Private**。
3. 可选填写 Description，勾选 **Add a README file**、**Add .gitignore**（选择语言模板）、**Choose a license**。
4. 点击 **Create repository**。

创建完成后会得到仓库主页，地址形如 ``https://github.com/USERNAME/hello-github``。README 会直接渲染在页面下方，这是别人了解项目的第一入口。

.. csv-table:: 创建时的几个选项
   :header: "选项", "作用", "建议"

   "Public / Private", "公开仓库全网可见，私有仓库仅授权成员可见", "学习用公开，公司项目用私有"
   "Add a README", "生成并渲染项目说明", "几乎总要勾选"
   "Add .gitignore", "按语言模板排除构建产物与本地配置", "按项目语言选择，之后仍可手改"
   "Choose a license", "声明他人可以如何使用你的代码", "开源项目建议 MIT / Apache-2.0 / GPL"

二、仓库页面结构
----------------

打开仓库，顶部一排标签页各有分工：

* **Code**：文件列表、分支切换、提交历史、克隆地址。
* **Issues**：缺陷、任务与讨论。
* **Pull requests**：待评审与已合并的代码变更。
* **Actions**：工作流运行记录。
* **Projects**：看板、表格、路线图。
* **Wiki**：项目文档，可独立于代码组织。
* **Security**：Dependabot、Code scanning、Secret scanning 等安全告警。
* **Insights**：流量、克隆、贡献者等统计。
* **Settings**：可见性、协作者、分支规则、Pages、Actions 权限等。

仓库名下方还有 About 简介、Releases、Packages、Contributors 等入口。第一次进入可以先把 README、Description、Topics 填好，让项目看起来“可被理解”。

三、把本地项目推上 GitHub
-------------------------

已经有一个本地 Git 仓库（还没有远程地址）时，先在网页创建一个**空仓库**（不要勾选 README），然后：

.. code-block:: bash

   cd my-project
   git init                          # 如果还没有初始化
   git add .
   git commit -m "Initial commit"
   git branch -M main                # 把默认分支改为 main
   git remote add origin https://github.com/USERNAME/my-project.git
   git push -u origin main

``-u`` 会把本地 ``main`` 与 ``origin/main`` 建立跟踪关系，之后直接 ``git push`` / ``git pull`` 即可。若仓库已有 README 等文件，第一次推送可能被拒绝（远程有你本地没有的提交），先 ``git pull --rebase origin main`` 再推。

.. code-block:: bash

   # 先合并远程已有内容，再推送
   git pull --rebase origin main
   git push -u origin main

从零新建本地仓库并直接连到 GitHub，也可以用 GitHub CLI 一条命令完成：

.. code-block:: bash

   gh repo create my-project --public --source=. --remote=origin --push

四、README、License 与 .gitignore
---------------------------------

**README.md** 决定别人愿不愿意继续看。一个好 README 通常包含：

* 一句话说明项目做什么；
* 安装与运行命令（可直接复制）；
* 最小使用示例；
* 目录结构或架构图（可选）；
* 如何贡献、如何报告问题；
* License 名称。

**LICENSE** 文件声明版权与使用许可。没有 License 的公开代码，默认保留所有权利，别人不能合法复用。常见选择：

.. csv-table:: 常见开源许可证
   :header: "许可证", "特点", "适用"

   "MIT", "最短、最宽松，保留版权声明即可", "库、工具、示例项目"
   "Apache-2.0", "含专利授权条款", "企业友好型开源项目"
   "GPL-3.0", "衍生作品需同样开源", "强调开源的完整传递"
   "BSD-3-Clause", "宽松，禁止用作者名义背书", "学术与社区项目"

**.gitignore** 用来排除不该进仓库的文件。GitHub 创建仓库时可选择模板，也可以自己写：

.. code-block:: text

   node_modules/
   dist/
   .env
   *.log
   .DS_Store

.. warning::

   ``.gitignore`` 只对未跟踪文件生效。已经提交过的 ``.env`` 或密钥，需要 ``git rm --cached`` 并立刻轮换密钥——历史里仍然能翻到旧内容。

五、仓库设置与模板
------------------

**Settings** 里常用的几项：

* **General**：修改仓库名、Description、默认分支、Topics；归档或删除仓库。
* **Collaborators**：添加协作者并分配 Read / Write / Admin 权限。
* **Branches / Rulesets**：保护默认分支，要求评审与状态检查。
* **Actions → General**：控制工作流权限、允许哪些 Action、是否允许 PR from fork。
* **Pages**：配置静态站点发布源。
* **Secrets and variables → Actions**：保存令牌、部署密钥等敏感变量。

GitHub 还提供 **Template repository**：在 Settings 勾选 “Template repository” 后，别人可以用这个仓库作为模板创建新项目，适合公司脚手架、作业模板、项目初始结构。

.. tip::

   仓库刚创建时提交历史为空，所有内容都还没“被信任”。趁这个时候把 README、License、.gitignore、CI 配好，比项目做大后再补要容易得多。
