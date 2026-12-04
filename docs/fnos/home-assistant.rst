Home Assistant 部署方式
============================================================

.. meta::
   :group: 运维
   :summary: 选择独立虚拟机或容器，完成本地初始登录。

选择安装方式
--------------------------------

按 `Home Assistant 官方安装类型说明 <https://www.home-assistant.io/installation/#about-installation-types>`_ 选择方案。需要 Supervisor 和应用管理时，用 Home Assistant OS。在本教程的 Hyper-V 环境，优先按 Home Assistant 官方的 Windows 路线在 Windows 宿主另建一台虚拟机，与 fnOS 并列，不改 fnOS 盘。裸机 fnOS 读者如果已具备可用的虚拟机功能，可对照 `老王杂谈说整理的飞牛虚拟机图文 <https://www.hasscn.top/installations/fnos>`_ 识别虚拟机入口和控制台；这不是 Hyper-V 内的嵌套安装步骤，不机械照搬磁盘格式和网络设置。已维护 Docker 并只需要核心功能时可选 Container，它不带相同的应用管理能力。两条路线不要混用配置目录。

初次访问
--------------------------------

在所选虚拟机的管理器点「连接」或「控制台」，等 Home Assistant 完成初次启动。找的是这台新虚拟机的 IPv4，不是 fnOS Web 地址；虚拟机运行但没有 IP 时，先核对所连虚拟交换机和网络分配，不要反复安装。若文档或界面显示默认 8123 端口，在 Windows 上可以先检查 TCP 是否可达：

.. code-block:: powershell

   Test-NetConnection -ComputerName '192.0.2.10' -Port 8123

将示例地址换成 Home Assistant 所在 VM 或主机的内网地址。若 ``TcpTestSucceeded`` 为 ``True``，再从浏览器打开对应地址和端口，完成初始化、退出并再次登录。TCP 通只说明端口有响应，不能证明设备发现、自动化或外设工作。NAT 环境不保证自动发现，本练习不启用远程访问和自动控制。

本章步骤按项目文档整理，未在本课程的 fnOS 虚拟机部署。
