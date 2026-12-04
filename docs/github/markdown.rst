Markdown 与 README 写作
========================

.. meta::
   :group: 内容与自动化
   :summary: 掌握 GitHub Flavored Markdown 的常用语法、任务列表、代码块、表格、警报、Mermaid 与 README 组织方式。

GitHub 使用 **GitHub Flavored Markdown（GFM）** 渲染 ``.md`` 文件：在标准 Markdown 之上增加了表格、任务列表、删除线、自动链接、警报、脚注、数学公式与 Mermaid 图。Issue、PR 描述、评论、Wiki、README 都用同一套语法。

一、基础语法
------------

.. code-block:: markdown

   # 一级标题
   ## 二级标题

   普通段落，**加粗**，*斜体*，~~删除线~~，`行内代码`。

   - 无序列表
   - 第二项
     - 嵌套项

   1. 有序列表
   2. 第二项

   > 引用段落

   [链接文字](https://github.com)
   ![图片替代文本](images/demo.png)

标题最多六级。段落之间留空行；列表与代码块前后也要留空行，否则渲染容易粘连。

二、代码块与表格
----------------

代码块用三个反引号加语言标识，GitHub 会做语法高亮：

.. code-block:: markdown

   ```bash
   git switch -c feature/login
   git push -u origin feature/login
   ```

   ```yaml
   name: CI
   on: [push]
   ```

表格用管道符与分隔行：

.. code-block:: markdown

   | 命令 | 作用 |
   | --- | --- |
   | `git status` | 查看状态 |
   | `git log` | 查看历史 |

对齐方式由分隔行决定：``:---`` 左对齐、``:---:`` 居中、``---:`` 右对齐。

三、任务列表与折叠
------------------

任务列表在 Issue/PR 里会显示可勾选复选框，进度会汇总到列表顶部：

.. code-block:: markdown

   - [x] 完成登录表单
   - [ ] 补充单元测试
   - [ ] 更新文档

长日志或大段输出可以折叠，避免刷屏：

.. code-block:: markdown

   <details>
   <summary>点击展开完整日志</summary>

   ```text
   ... 很长很长的日志 ...
   ```

   </details>

GitHub 允许在 Markdown 中直接写部分 HTML，``<details>``、``<summary>``、``<br>``、``<sub>`` 等都可用；但复杂 HTML 会被安全策略过滤，优先用原生 Markdown。

四、GitHub 扩展：警报、Mermaid、脚注
------------------------------------

**警报（Alerts）** 用引用块加类型标记，渲染成带颜色的提示框，支持五种类型：

.. code-block:: markdown

   > [!NOTE]
   > 有用的补充信息。

   > [!TIP]
   > 更省事的做法。

   > [!IMPORTANT]
   > 必须知道的关键信息。

   > [!WARNING]
   > 可能造成数据丢失。

   > [!CAUTION]
   > 高风险操作的警告。

**Mermaid** 用代码块声明语言即可画流程图、时序图、甘特图：

.. code-block:: markdown

   ```mermaid
   flowchart LR
     A[开分支] --> B[提交]
     B --> C[推送]
     C --> D[创建 PR]
     D --> E[评审与合并]
   ```

**脚注** 用 ``[^1]`` 标记，文末统一解释：

.. code-block:: markdown

   这里有一个结论[^1]。

   [^1]: 数据来源与说明。

**数学公式** 用 ``$...$``（行内）或 ``$$...$$``（独立成段），GitHub 原生支持 MathJax 渲染。

五、相对链接、图片与徽章
------------------------

仓库内链接优先用相对路径，这样 fork、镜像、离线浏览都不会断：

.. code-block:: markdown

   [安装说明](docs/install.md)
   [贡献指南](./CONTRIBUTING.md)
   ![架构图](docs/assets/architecture.png)

指向某个分支的固定内容，可以用 ``blob`` 链接；需要永久引用某次提交，用 commit SHA：

.. code-block:: text

   https://github.com/OWNER/REPO/blob/main/docs/install.md
   https://github.com/OWNER/REPO/blob/9a0d3e1/docs/install.md

徽章（badge）常用 shields.io 生成，放在 README 顶部展示构建状态、版本、许可证：

.. code-block:: markdown

   ![CI](https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg)
   ![License](https://img.shields.io/badge/license-MIT-blue.svg)

Actions 徽章地址可以在 **Actions → 某个 workflow → 右上角 … → Create status badge** 里直接复制，比自己拼 URL 可靠。

六、README 的结构
-----------------

一个能让人快速上手的 README，通常按这个顺序：

1. **项目名 + 一句话定位**：这是什么、解决什么问题。
2. **徽章**：CI、版本、License（可选，别堆太多）。
3. **快速开始**：安装、配置、最小可运行命令。
4. **使用示例**：输入与输出，最好可直接复制。
5. **目录结构**：只列关键目录，不必贴完整树。
6. **贡献与测试**：如何跑测试、提交 PR、代码规范。
7. **License**：许可证名称与链接。

.. tip::

   写 README 时假设读者**完全不懂你的项目**：每条命令都能直接粘贴运行，每个占位符都说明要替换成什么。可以在 GitHub 网页的预览标签里实时检查渲染效果，再提交。
