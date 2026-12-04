飞牛 fnOS
=========

.. meta::
   :group: 部署
   :summary: 从局域网共享和手机备份，到远程访问、Docker 和家庭影音。

第一次用飞牛，先做两件事：用 Windows 上的普通账号往 NAS 写一个测试文件，再用飞牛 App 备份一张照片和一段视频。能从 NAS 把原件取回来，再搬真正的数据。不用把应用一口气装齐。

已有一台能打开网页的飞牛 NAS，可以跳过安装。若希望 Windows 照常用，在宿主机的 Hyper-V 里装 fnOS；把虚拟系统盘和虚拟数据盘分开，初次练习不直通已有文件的物理盘。

从哪里开始
----------

- **存文件和照片**：先看「文件共享与 SMB」和「手机照片备份」。多人共用时，先建一个普通账号，不把管理员账号当成家庭共享账号。
- **在外面访问**：先验证局域网正常，再看「FN Connect 远程访问」。验收时让手机关闭 Wi-Fi，用移动数据重新打开一个测试文件。
- **搭影音库或装第三方应用**：先看「Docker 项目、目录和端口」，再选一款应用。先用测试文件看路径和权限，不直接挂整个数据盘。
- **备份重要资料**：先完成一次恢复演练，写入另一个空目录并打开文件。共享、同步和备份不是同一件事。

.. toctree::
   :maxdepth: 2

   hyper-v-install
   web-storage
   local-access
   shared-files
   phone-photos
   backup-restore
   fn-connect
   app-center
   docker-projects
   jellyfin
   media-servers
   immich
   syncthing
   qbittorrent
   restic
   uptime-kuma
   home-assistant
   documents-cloud
