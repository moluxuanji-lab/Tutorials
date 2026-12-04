Uptime Kuma 服务监控
============================================================

.. meta::
   :group: 运维
   :summary: 在内网监控一个可控服务，验证正常、故障和恢复。

创建监控项目
--------------------------------

根据 `Uptime Kuma 官方安装说明 <https://github.com/louislam/uptime-kuma/wiki/%F0%9F%94%A7-How-to-Install>`_，在已启用 Docker 的 NAS 上创建独立项目。将下列配置保存为 ``compose.yaml``；用飞牛 Docker 的「Compose → 新增项目」选择该配置所在目录。可参考 `腾讯云开发者社区的飞牛 Uptime Kuma 实操 <https://cloud.tencent.com/developer/article/2643816>`_ 对照「添加监控项」的界面；文章示例映射的宿主端口是 7301，本章用 3001，打开网页时用冒号左边的宿主端口，不用照搬作者的地址或镜像版本。把示例 IP 替换为 NAS 的可信内网地址，不转发 3001。这个 HTTP 监控示例不需要 Docker 套接字。

.. code-block:: yaml

   services:
     uptime-kuma:
       image: louislam/uptime-kuma:2
       restart: unless-stopped
       ports:
         - "192.0.2.10:3001:3001"
       volumes:
         - kuma-data:/app/data
   volumes:
     kuma-data: {}

添加一次 HTTP 检查
--------------------------------

.. code-block:: bash

   docker compose config --quiet
   docker compose up -d
   docker compose ps

从可信网络打开 NAS 的 3001 端口，创建管理账号。在主页点「添加监控项」，类型选 HTTP(S)，起一个容易识别的名字，填从 Kuma 所在容器可以访问的完整 URL；容器内的 localhost 指向容器自己。目标只选自己有权测试、可临时停止的站点。先确认状态页出现成功记录；如果浏览器能开而 Kuma 失败，优先核对容器到目标的 DNS、网络和证书，不先关证书检查。记下正常状态；只停止这个测试站点，等待一次检查及设定的重试，再恢复它，应该看到异常和恢复两次变化。若只在 NAS 内监控，NAS 整机停机时监控本身也停，整机监控要放在另一台设备。

本章步骤按项目文档整理，未在本课程的 fnOS 虚拟机部署。
