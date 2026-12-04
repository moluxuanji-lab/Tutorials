restic 备份与恢复
============================================================

.. meta::
   :group: 运维
   :summary: 初始化独立备份仓库，写入快照并恢复测试文件。

备份前检查
--------------------------------

从 `restic 官方安装说明 <https://restic.readthedocs.io/en/stable/020_installation.html>`_ 安装与系统匹配的程序。下面在 Linux 备份机运行；先手动确认独立备份盘已挂载，再把路径替换成实际挂载点。练习使用新建的示例仓库，不使用生产仓库。

备份与恢复
--------------------------------

来源和恢复目录是临时目录，仓库在独立介质。初始化和后续命令会提示输入仓库密码；将其与备份介质分开保存。以下为原创实验步骤，参数可对照 `restic 官方操作手册 <https://restic.readthedocs.io/en/stable/040_backup.html>`_：

.. code-block:: bash

   (
     set -eu
     media=/mnt/backup-exercise
     mountpoint -q "$media" || { echo 'Check the backup mount first.' >&2; exit 1; }
     repo=$(mktemp -d "$media/restic-repo.XXXXXX")
     work=$(mktemp -d)
     mkdir "$work/source"
     printf '%s\n' 'backup exercise' > "$work/source/probe.txt"
     restic -r "$repo" init
     (cd "$work/source" && restic -r "$repo" backup probe.txt)
     restic -r "$repo" snapshots
     restic -r "$repo" check
     restic -r "$repo" restore latest --target "$work/restored"
     sha256sum "$work/source/probe.txt" "$work/restored/probe.txt"
     cmp "$work/source/probe.txt" "$work/restored/probe.txt"
   )

预期 ``snapshots`` 显示一条快照，``check`` 无错误，最后两行哈希相同且 ``cmp`` 无输出。正式恢复时指定已确认的快照 ID，不用 ``latest`` 代替确定版本。普通 ``check`` 不能代替内容回读；本章只对一个测试文件做恢复练习，不删除快照。

本章步骤按项目文档整理，未在本课程的 fnOS 虚拟机部署。
