Syncthing 文件同步
============================================================

.. meta::
   :group: 运维
   :summary: 用一对测试目录理解单向同步、内容校验与删除传播。

添加设备与文件夹
--------------------------------

按 `Syncthing 设备和文件夹入门 <https://docs.syncthing.net/intro/getting-started.html>`_ 在两端安装官方发行版，核对两台设备 ID 后互相添加。保留管理界面默认的本机监听，不将 8384 转发到公网。创建空的测试目录，使用相同文件夹 ID；电脑端选「仅发送」，NAS 端选「仅接收」。如果用 Docker，先在应用设置里为测试目录提供持久路径，并确认应用账号对它有写权限。

验证同步
--------------------------------

以下在已建好测试目录的 Windows 发送端运行。路径换成专用测试目录，不指向日常资料：

.. code-block:: powershell

   $probe = 'C:\Sync-Exercise\probe.txt'
   Set-Content -LiteralPath $probe -Value 'Syncthing test' -Encoding utf8
   Get-FileHash -LiteralPath $probe -Algorithm SHA256

等待两端显示已同步。把 NAS 上的测试文件经已授权的 Web 下载到另一个目录，用同样的哈希命令比对，两份哈希应相同。再创建另一份无用测试文件，等同步后只在发送端删掉它：删除可能也传到接收端。因此「仅接收」限制的是本地改动的传播，不是独立备份。

本章步骤按项目文档整理，未在本课程的 fnOS 虚拟机部署。
