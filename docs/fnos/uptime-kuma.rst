Uptime Kuma 服务监控
============================================================

.. meta::
   :group: 运维
   :summary: 在内网监控一个可控服务，验证正常、故障和恢复。

创建监控项目
--------------------------------

根据 `Uptime Kuma 官方安装说明 <https://github.com/louislam/uptime-kuma/wiki/%F0%9F%94%A7-How-to-Install>`_，在已启用 Docker 的 NAS 上创建独立项目。将下列配置保存为 ``compose.yaml``；把示例 IP 替换为 NAS 的可信内网地址，不转发 3001。这个 HTTP 监控示例不需要 Docker 套接字。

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

从可信网络打开 NAS 的 3001 端口，创建管理账号。添加 HTTP(S) 监控，目标只选自己有权测试、可临时停止的站点。记下正常状态；只停止这个测试站点，等待一次检查及设定的重试，再恢复它，应该看到异常和恢复两次变化。若只在 NAS 内监控，NAS 整机停机时监控本身也停，整机监控要放在另一台设备。

本章步骤按项目文档整理，未在本课程的 fnOS 虚拟机部署。
