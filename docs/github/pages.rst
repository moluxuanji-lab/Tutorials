GitHub Pages：免费托管静态站点
===============================

.. meta::
   :group: 内容与自动化
   :summary: 从分支发布或 Actions 发布静态站点，配置自定义域名与 HTTPS，理解仓库命名、可见性与配额限制。

GitHub Pages 可以把仓库里的静态文件直接发布成网站：HTML、CSS、JavaScript、Markdown 生成的静态页都可以。它不适合运行后端服务，但非常适合项目文档、作品集、课程站点与演示页。

一、两种站点类型
----------------

.. csv-table:: 用户站与项目站
   :header: "类型", "仓库命名", "访问地址"

   "用户站", "``<owner>.github.io``", "``https://<owner>.github.io``"
   "组织站", "``<org>.github.io``", "``https://<org>.github.io``"
   "项目站", "任意仓库名", "``https://<owner>.github.io/<repo>``"

用户站每个账号只能有一个，仓库名必须严格等于 ``<owner>.github.io``；项目站则可以是任意仓库，路径带仓库名。一个账号可以同时有用户站和多个项目站。

二、发布源：分支还是 Actions
----------------------------

**Settings → Pages → Build and deployment → Source** 有两个大类：

* **Deploy from a branch**：选一个分支（``main``）与目录（``/root`` 或 ``/docs``），GitHub 直接发布该目录。
* **GitHub Actions**：由 workflow 构建并上传 artifact，适合需要编译的站点（Vite、Next.js 静态导出、Hugo、Sphinx）。

分支发布最简单，适合纯手写 HTML；Actions 发布可控性更强，能先跑构建、测试再上线。

三、从分支发布
--------------

1. 把静态文件放在仓库根目录或 ``docs/``。
2. **Settings → Pages**，Source 选 **Deploy from a branch**。
3. 选择分支与目录，点 **Save**。
4. 等待几分钟，页面顶部会出现站点地址；首次发布可能需要更久。

如果站点使用以 ``_`` 开头的目录（如 ``_next``、``_assets``），Jekyll 默认会忽略它们。在发布目录放一个空的 ``.nojekyll`` 文件即可关闭 Jekyll 处理：

.. code-block:: bash

   touch .nojekyll
   git add .nojekyll && git commit -m "Disable Jekyll" && git push

四、用 Actions 发布
-------------------

下面是 GitHub 官方 Pages 部署模板的结构（官方示例，未在本地复跑），适配“先构建到 ``dist`` 再发布”的项目：

.. code-block:: yaml

   name: Deploy to GitHub Pages

   on:
     push:
       branches: [main]
     workflow_dispatch:

   permissions:
     contents: read
     pages: write
     id-token: write

   concurrency:
     group: pages
     cancel-in-progress: false

   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v6
         - uses: actions/setup-node@v4
           with:
             node-version: 20
             cache: npm
         - run: npm ci
         - run: npm run build
         - uses: actions/configure-pages@v5
         - uses: actions/upload-pages-artifact@v3
           with:
             path: dist

     deploy:
       needs: build
       runs-on: ubuntu-latest
       environment:
         name: github-pages
         url: ${{ steps.deployment.outputs.page_url }}
       steps:
         - id: deployment
           uses: actions/deploy-pages@v4

关键点：

* ``permissions`` 必须包含 ``pages: write`` 与 ``id-token: write``，否则部署会失败。
* ``environment: github-pages`` 与部署 job 绑定，页面地址从 ``deploy-pages`` 的输出取。
* ``concurrency`` 组名固定为 ``pages``，避免多次部署互相覆盖。
* 发布源要选 **GitHub Actions**，而不是分支。

五、自定义域名与 HTTPS
----------------------

在 **Settings → Pages → Custom domain** 填入域名（如 ``docs.example.com``），然后到 DNS 服务商配置记录：

.. csv-table:: DNS 配置
   :header: "域名类型", "记录", "值"

   "apex 域名（example.com）", "A", "185.199.108.153 / 185.199.109.153 / 185.199.110.153 / 185.199.111.153"
   "www 子域", "CNAME", "``<owner>.github.io``"
   "普通子域（docs.example.com）", "CNAME", "``<owner>.github.io``"

保存后 GitHub 会做 DNS 检查，通过后可以勾选 **Enforce HTTPS**。证书由 GitHub 自动签发，DNS 刚改完可能需要等待一段时间。开启 HTTPS 后，``http://`` 会跳转到 ``https://``。

仓库里可以放一个 ``CNAME`` 文件写域名，防止自定义域名在重新部署时丢失；通过 Settings 配置时 GitHub 通常会自动提交这个文件。

六、可见性、限制与排错
----------------------

* **公开仓库**的 Pages 默认公开，免费。
* **私有仓库**的 Pages 需要付费计划（Pro、Team、Enterprise）；公开仓库则免费。
* 站点大小上限约 **1 GB**，每月软带宽约 **100 GB**，每小时约 **10 次构建**。
* Pages 只支持静态内容，不执行服务器端代码；需要 API 时调用外部服务。
* 发布目录里必须有入口 ``index.html``，否则访问根路径会 404。

.. csv-table:: 常见问题
   :header: "现象", "原因", "处理"

   "404", "发布目录没有 ``index.html``，或分支/目录选错", "检查 Settings → Pages 的源与文件位置"
   "样式/图片 404", "使用了绝对路径 ``/assets/...`` 但站点在子路径", "改用相对路径，或配置 base 路径"
   "部署成功但页面没更新", "浏览器/CDN 缓存", "强制刷新，等待几分钟"
   "Actions 部署报权限错误", "缺少 ``pages: write`` 或 ``id-token: write``", "补齐 permissions"
   "自定义域名验证失败", "DNS 未生效或记录错误", "用 ``dig``/``nslookup`` 检查，等待 TTL"

.. tip::

   项目站的资源路径最容易出错：站点地址是 ``https://<owner>.github.io/<repo>/``，不是根域名。构建工具里把 ``base`` 设为 ``/<repo>/``，或全部使用相对路径，能避免大部分“本地正常、线上白屏”的问题。
