Release：把版本发布出去
========================

.. meta::
   :group: 内容与自动化
   :summary: 理解 tag 与 release 的区别，用网页或 gh 创建版本、生成发布说明、附加构建产物，并遵循语义化版本。

Tag 是 Git 里的一个指向提交的引用，Release 是 GitHub 在 tag 之上加的一层“发布页”：包含标题、说明、附件、下载入口与通知。没有 Release 的 tag 依然存在，但没有面向用户的发布页面。

一、Tag 与 Release 的区别
-------------------------

.. csv-table:: 对比
   :header: "对比", "Tag", "Release"

   "本质", "Git 引用，指向某个提交", "GitHub 平台对象，基于 tag"
   "内容", "只有名字与目标提交", "标题、说明、附件、源码包、发布状态"
   "创建方式", "``git tag`` + ``git push --tags``", "网页、API、``gh release create``"
   "用途", "标记版本节点", "面向用户的版本发布与下载"
   "可否草稿", "无此概念", "支持 draft / prerelease / latest"

常见做法：先打 tag，再基于 tag 建 Release；``gh release create`` 可以在 tag 不存在时自动创建。

二、在网页创建 Release
----------------------

1. 进入仓库 **Releases → Draft a new release**。
2. 选择或新建 tag（如 ``v1.4.2``），选择目标分支。
3. 填 Release title 与描述；可以勾选 **Generate release notes** 自动生成。
4. 可选上传二进制附件，设置 **Set as the latest release**、**Set as a pre-release** 或 **Save draft**。
5. 点击 **Publish release**。

GitHub 会自动为每个 Release 生成源码包：``Source code (zip)`` 与 ``Source code (tar.gz)``，指向该 tag 的提交快照。这部分不需要你手动上传。

三、自动生成发布说明
--------------------

仓库根目录放 ``.github/release.yml``，可以按标签分类 PR，生成结构化 notes：

.. code-block:: yaml

   changelog:
     categories:
       - title: 新功能
         labels:
           - feature
           - enhancement
       - title: 修复
         labels:
           - bug
           - fix
       - title: 其他
         labels:
           - "*"

创建 Release 时点 **Generate release notes**，GitHub 会按配置把自上一个 Release 以来的 PR/提交归类。注意：自动 notes 依赖 PR 标题与标签质量，提交信息不规范时生成结果会很乱。

四、用 gh 创建与维护 Release
----------------------------

.. code-block:: bash

   # 基于已有 tag 创建，自动生成 notes
   gh release create v1.4.2 --generate-notes

   # 指定标题与说明
   gh release create v1.4.2 --title "v1.4.2" --notes "修复登录页布局问题。"

   # 草稿 / 预发布 / 最新标记
   gh release create v1.4.3 --draft
   gh release create v2.0.0-rc.1 --prerelease
   gh release create v1.4.2 --latest

   # 上传附件（可多个）
   gh release create v1.4.2 dist/app.zip dist/checksums.txt --generate-notes

   # 给已有 release 追加附件
   gh release upload v1.4.2 dist/extra.zip

   # 查看与下载
   gh release list
   gh release view v1.4.2
   gh release download v1.4.2 --pattern "*.zip"

``--verify-tag`` 要求 tag 必须已存在，否则报错；适合“先推 tag、再发布”的严格流程。

五、在 Actions 中自动发布
-------------------------

打 tag 时触发发布，是常见的自动化方式：

.. code-block:: yaml

   name: Release

   on:
     push:
       tags: ['v*']

   permissions:
     contents: write

   jobs:
     release:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v6
           with:
             fetch-depth: 0
         - run: npm ci && npm run build
         - run: gh release create "${GITHUB_REF_NAME}" dist/app.zip --generate-notes
           env:
             GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}

要点：

* ``tags: ['v*']`` 只匹配以 ``v`` 开头的标签。
* ``permissions: contents: write`` 才能创建 Release。
* ``fetch-depth: 0`` 拉完整历史，生成 notes 时才能找到上一个 tag。
* ``GH_TOKEN`` 用内置 ``GITHUB_TOKEN`` 即可，不必额外配 PAT。

六、附件、限额与校验
--------------------

* 单个 Release 附件上限 **2 GiB**，一个 Release 最多 **1000** 个附件。
* 附件存在 GitHub 的 release asset 存储，下载地址稳定；删除 Release 会一并删除附件。
* 发布二进制时同时上传 ``SHA256SUMS``，并在说明里写校验方法：

.. code-block:: bash

   sha256sum dist/app.zip > dist/SHA256SUMS
   shasum -a 256 dist/app.zip   # macOS 备选

用户下载后执行 ``sha256sum -c SHA256SUMS`` 即可确认文件未被篡改。对安装包、可执行文件，这一步比“看起来正常”可靠得多。

七、语义化版本
--------------

``MAJOR.MINOR.PATCH`` 是通用约定：

.. csv-table:: 版本号含义
   :header: "位", "何时递增", "例子"

   "MAJOR", "不兼容的破坏性变更", "``2.0.0``"
   "MINOR", "向后兼容的新功能", "``1.5.0``"
   "PATCH", "向后兼容的修复", "``1.4.2``"
   "预发布", "候选版本，小于对应正式版", "``2.0.0-rc.1``"
   "构建元数据", "不影响排序的附加信息", "``1.4.2+build.7``"

Tag 名建议统一加 ``v`` 前缀（``v1.4.2``），与工具链、Actions 触发规则保持一致。发布前确认版本号、CHANGELOG、Release notes 三处一致，避免用户下载到“标题写 1.5、包内是 1.4”的错位版本。

.. warning::

   不要删除或移动已经发布的 tag，也不要让同名 tag 指向新提交。依赖方可能已经缓存了旧内容，重写会造成校验失败与供应链风险。需要撤回时，发布一个新版本并在 Release notes 里说明。
