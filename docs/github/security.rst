安全与仓库治理
===============

.. meta::
   :group: 管理与安全
   :summary: 用 Rulesets 保护分支与标签，配置 Dependabot、Secret Scanning、Code Scanning、环境审批与漏洞披露。

仓库一旦有人协作，安全问题就从“个人习惯”变成“平台策略”：谁能推、能不能强推、合并前必须通过什么检查、依赖有漏洞怎么办、密钥泄露了怎么拦。本章按这条链路讲。

一、账号层：先守住入口
----------------------

* 强制 2FA，恢复码离线保存；
* SSH 密钥一机一把，离职/换机及时删除；
* PAT 最小权限、最短有效期，优先 fine-grained；
* 定期检查 **Settings → Sessions** 与 **Security log**；
* 组织开启 **IP allow list**、限制 PAT 类型、要求 SSO。

账号被盗后，攻击者第一件事往往是加 SSH key、建 PAT、改仓库可见性。上面这些设置能显著缩小窗口。

二、Rulesets：分支与标签的规则集
--------------------------------

**Settings → Rules → Rulesets** 可以给分支、标签或推送设置规则。相比旧的分支保护，Rulesets 支持多条规则叠加、按目标模式匹配、配置 bypass 列表，并且能同时作用于多个分支。

一个典型的 ``main`` 保护规则：

.. csv-table:: 常用规则
   :header: "规则", "作用"

   "Restrict deletions", "禁止删除受保护分支"
   "Block force pushes", "禁止强推，保护历史"
   "Require a pull request before merging", "所有改动必须走 PR"
   "Require approvals", "至少 N 人批准"
   "Dismiss stale approvals", "新提交后旧批准失效"
   "Require review from Code Owners", "``CODEOWNERS`` 指定的所有者必须审"
   "Require status checks to pass", "指定 CI 检查必须通过"
   "Require branches to be up to date", "合并前必须先同步目标分支"
   "Require signed commits", "提交必须有 GPG/SSH/S-MIME 签名"
   "Require linear history", "禁止合并提交，只允许 squash/rebase"
   "Require conversation resolution", "所有评论必须标记已解决"
   "Require deployments to succeed", "部署环境成功后才能合并"

**Bypass list** 允许特定账号、团队或 GitHub App 跳过规则。给自动化机器人与管理员开 bypass 很常见，但范围要尽可能小；bypass 是“后门”，不是日常通道。

**Push rulesets** 还能限制文件路径、文件扩展名与最大文件大小，例如禁止提交 ``*.pem``、禁止超过 10 MB 的文件。**Tag rulesets** 可以保护发布标签不被移动或删除。

.. note::

   一个仓库最多 75 条 ruleset。多条规则同时匹配时，GitHub 取**最严格**的组合，而不是后者覆盖前者；排查“为什么推不上去”时要看所有命中的规则。

三、CODEOWNERS
--------------

``.github/CODEOWNERS`` 指定目录或文件的负责人，配合 “Require review from Code Owners” 使用：

.. code-block:: text

   # 默认负责人
   *                       @org/maintainers

   # 指定目录
   /docs/                  @org/docs-team
   /src/api/               @alice @bob

   # 按扩展名
   *.sql                   @org/dba

规则从下往上匹配，最后命中的模式优先；一个文件可以有多组 owner，需要全部批准或其中一人批准取决于仓库设置。

四、Dependabot：依赖漏洞与版本更新
----------------------------------

Dependabot 有三块能力，入口都在 **Settings → Security** 或 **Insights → Dependency graph**：

.. csv-table:: 三种能力
   :header: "能力", "做什么", "触发"

   "Dependabot alerts", "发现依赖中的已知漏洞并告警", "依赖图检测到受影响的版本"
   "Dependabot security updates", "自动提 PR 升级到安全版本", "告警产生后"
   "Dependabot version updates", "按配置定期升级依赖", "``dependabot.yml`` 定时"

版本更新配置放在 ``.github/dependabot.yml``：

.. code-block:: yaml

   version: 2
   updates:
     - package-ecosystem: npm
       directory: "/"
       schedule:
         interval: weekly
       open-pull-requests-limit: 5
       groups:
         dev-dependencies:
           dependency-type: development
           update-types:
             - minor
             - patch

     - package-ecosystem: github-actions
       directory: "/"
       schedule:
         interval: weekly

``groups`` 把同类更新合并成一个 PR，避免 PR 洪水。Dependabot 只在**默认分支**上扫描与提 PR；归档仓库不扫描；告警只针对 GitHub 已审核的公告数据库。

.. warning::

   自动升级 PR 也要过 CI。不要给 Dependabot PR 配置“无条件自动合并”，尤其是 major 版本升级——依赖的破坏性变更不会被 SemVer 完全表达。

五、Secret Scanning 与 Push Protection
--------------------------------------

**Secret scanning** 扫描仓库历史与新增提交中的密钥格式（云厂商 AK、GitHub PAT、私钥等），命中后通知维护者。**Push protection** 在推送时直接拦截，让泄露发生在“进仓库之前”。

* 公开仓库默认启用 secret scanning 与 push protection（由 GitHub 免费提供）；
* 私有仓库需要 GitHub Secret Protection（付费）；
* 可以在 **Settings → Code security** 查看开关与自定义模式；
* 被拦截时按提示删除提交里的密钥，或证明是测试用的假密钥后申请 bypass；
* **密钥一旦推送过，即使删除提交也要立刻轮换**——历史、缓存、fork 都可能留有副本。

六、Code Scanning
-----------------

Code scanning 用 CodeQL 或第三方工具静态分析代码，发现注入、路径穿越、硬编码凭据等问题。最简单的开启方式：

**Settings → Code security → Code scanning → Set up → Default**，选择语言后 GitHub 会自动生成并运行 CodeQL workflow。

也可以手写：

.. code-block:: yaml

   name: CodeQL

   on:
     push:
       branches: [main]
     pull_request:
       branches: [main]
     schedule:
       - cron: '0 2 * * 1'

   permissions:
     security-events: write
     contents: read

   jobs:
     analyze:
       runs-on: ubuntu-latest
       strategy:
         matrix:
           language: [javascript-typescript]
       steps:
         - uses: actions/checkout@v6
         - uses: github/codeql-action/init@v3
           with:
             languages: ${{ matrix.language }}
         - uses: github/codeql-action/analyze@v3

扫描结果出现在 **Security → Code scanning alerts**，可以指派、标记误报、修复后自动关闭。

七、环境、部署密钥与 OIDC
-------------------------

* **Environments**：生产部署加 Required reviewers、等待计时器、只允许受保护分支；环境级 secrets 只在该 job 可见。
* **Deploy keys**：给单个仓库的只读/读写 SSH 密钥，适合服务器拉代码；一仓一钥，不要复用。
* **OIDC**：让 Actions 直接向云厂商换取短期凭据，避免长期 AK 存在 secrets 里。AWS、Azure、GCP 都支持，配置信任策略时限定 ``repo:OWNER/REPO:ref:refs/heads/main``。
* **GitHub Apps**：比 PAT 更适合组织级自动化，权限细、可审计、可随时撤销。

八、漏洞披露与安全策略
----------------------

* 根目录放 ``SECURITY.md``，写清楚如何私下报告漏洞、响应时限与支持版本。
* 开启 **Private vulnerability reporting**，让研究者能在仓库内私下提交报告，而不是公开 Issue。
* 使用 **Security advisories** 发布已修复漏洞的公告，可申请 CVE。
* 组织可启用 **Security overview**，跨仓库查看告警与覆盖率。

.. tip::

   安全检查的顺序建议：先开 2FA 与 push protection（挡住最常见的泄露），再配 Rulesets（挡住误推与强推），然后开 Dependabot 与 Code scanning（持续发现），最后用 Environments 与 OIDC 管住部署。不要一开始就堆满规则，否则团队会想办法绕过。
