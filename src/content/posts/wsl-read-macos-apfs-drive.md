---
title: Windows / WSL 读取 macOS APFS 移动硬盘实操
published: 2026-12-23
description: 记录一次在 Windows 上通过 WSL2 裸盘直通（wsl --mount --bare）搭配 libfsapfs-utils 只读挂载 macOS APFS 移动硬盘，并安全打包拷出大体积目录的完整实操与踩坑记录。
tags: [windows, wsl, apfs, macos, storage, fuse]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: Windows / WSL
---

之前写过一篇 [macOS 读写 NTFS 移动硬盘](/posts/macos-ntfs-read-write/)，这次反过来：把一块在 macOS 上格式化为 APFS 的外置 SSD 插到 Windows 电脑上，想把里面的一个 46 GB 目录安全拷到 Windows 本机盘里。

Windows 原生完全不认 APFS，插上硬盘后磁盘管理里只能看到一块没有盘符的 GPT 分区，资源管理器里根本不显示。与其为了临时导一次数据去折腾收费的商业 APFS 驱动，不如直接借道本机现成的 WSL2：把物理硬盘以裸盘形式直通进 Linux，再用用户态 FUSE 工具只读挂载出来。

> [!IMPORTANT]
> 先说明边界：这套方案通过 `libfsapfs-utils`（`fsapfsmount`）实现**纯只读挂载**，不能往 APFS 盘里写数据。不过对“在 Windows 上安全拷出 macOS 硬盘里的文件”这个场景来说，只读反而是优点——不用担心误写把 APFS 容器结构搞坏。

## 这次实测的环境

先交代一下手头的软硬件状态，方便对照排查：

- 宿主系统：Windows（具备管理员权限的 PowerShell）
- WSL2 发行版：Ubuntu 22.04.5 LTS（内核 `6.18.33.2-microsoft-standard-WSL2`）
- `/dev/fuse` 可用，内核无原生 APFS 驱动（`grep -i apfs /proc/filesystems` 无输出）
- 外置硬盘：Realtek RTL9220 芯片 USB 移动固态硬盘（约 953.9 GB，GPT 分区表，未开启 FileVault 加密）
- APFS 读取工具：`libfsapfs-utils`（`20201107-1build2`，提供 `fsapfsinfo` 和 `fsapfsmount`）
- 目标盘：Windows 本地 NTFS 分区（WSL 内挂载在 `/mnt/e`，剩余空间充足）

和 macOS 下的 `/dev/diskXsY` 一样，Windows 下的物理磁盘编号（`PHYSICALDRIVEX`）以及 WSL 里的块设备名（`/dev/sdX`）都会随着外设插拔和重启变化。动手前务必先查清自己机器上的编号，千万别直接照抄。

## 第一步：在 Windows 侧确认 APFS 盘的物理编号

插上移动硬盘后，先在 Windows **管理员 PowerShell** 里列出物理磁盘和分区表：

```powershell
Get-Disk | Format-Table -AutoSize
Get-Partition | Select-Object DiskNumber, PartitionNumber, DriveLetter, GptType, Size | Format-Table -AutoSize
```

重点盯住 `Get-Partition` 输出里的 `GptType` 一列。Apple APFS 容器对应的标准 GPT 分区类型 GUID 是 `{7c3457ef-0000-11aa-aa11-00306543ecac}`：

```text
DiskNumber PartitionNumber DriveLetter GptType                                         Size
---------- --------------- ----------- -------                                         ----
         3               1             {c12a7328-f81f-11d2-ba4b-00a0c93ec93b}     209715200
         3               2             {7c3457ef-0000-11aa-aa11-00306543ecac} 1023865569280
```

这里可以看到，移动硬盘在 Windows 侧是 **Disk 3**（即 `\\.\PHYSICALDRIVE3`），分区 1 是 200 MB 的 EFI 分区，分区 2 才是我们需要读取的 APFS 容器。

## 第二步：在 WSL2 里安装 `libfsapfs-utils`

进到 WSL2 里，先确认 `/dev/fuse` 存在，然后直接从 Ubuntu 官方源安装 `libfsapfs-utils`：

```bash
ls -l /dev/fuse
sudo apt-get update
sudo apt-get install -y libfsapfs-utils
command -v fsapfsinfo fsapfsmount
```

安装完成后能看到两个核心命令已经就位：

```text
/usr/bin/fsapfsinfo
/usr/bin/fsapfsmount
```

## 第三步：以 `--bare` 裸盘模式挂载进 WSL2

这一步很关键：直接跑 `wsl --mount \\.\PHYSICALDRIVE3` 会失败，因为 WSL2 默认会尝试用 Linux 内核文件系统（默认 `ext4`）去挂载分区，而 WSL2 内核并不支持 APFS。

正确做法是加上 `--bare` 参数，只把整块物理磁盘直通给 WSL2，不让 WSL 自动挂载文件系统，留给后面的 FUSE 工具接管。

先在 WSL2 里看一眼当前的块设备列表，留个对照：

```bash
lsblk -ndo NAME,SIZE
```

再切回 Windows **管理员 PowerShell** 执行裸盘挂载：

```powershell
wsl --mount \\.\PHYSICALDRIVE3 --bare
```

提示“操作成功完成”后，回到 WSL2 里查一下新出现的块设备和分区 GUID：

```bash
lsblk -o NAME,SIZE,PARTTYPE
```

我这边新挂进来的盘分配到了 `sdf`：

```text
NAME     SIZE PARTTYPE
sda    356.9M
sdb    159.4M
sdc       10G
sdd        1T
sde        1T
sdf    953.9G
├─sdf1   200M c12a7328-f81f-11d2-ba4b-00a0c93ec93b
└─sdf2 953.5G 7c3457ef-0000-11aa-aa11-00306543ecac
```

核对 `PARTTYPE` 为 `7c3457ef-0000-11aa-aa11-00306543ecac`，确认 `/dev/sdf2` 就是目标 APFS 分区。

## 第四步：检查容器信息并只读挂载 APFS 卷

正式挂载前，先用 `fsapfsinfo` 看一眼 APFS 容器的基本信息（卷数量、卷名以及特性标记）：

```bash
sudo fsapfsinfo /dev/sdf2
```

我这块盘的输出类似下面这样（UUID 与卷名已脱敏）：

```text
fsapfsinfo 20201107
Apple File System (APFS) information:
Container information:
	Identifier			: <container-uuid>
	Number of volumes		: 1
Volume: 1 information:
	Identifier			: <volume-uuid>
	Name				: <VolumeName>
	Compatible features		: 0x00000002
		(NX_FEATURE_LCFD)
	Incompatible features		: 0x00000001
		(NX_INCOMPAT_VERSION1)
	Read-only compatible features	: 0x00000000
```

确认是未加密的单卷 APFS 容器后，建一个临时挂载点并用 `fsapfsmount` 挂上：

```bash
sudo mkdir -p /tmp/apfs_mnt
sudo fsapfsmount /dev/sdf2 /tmp/apfs_mnt
ls -1 /tmp/apfs_mnt
```

单卷容器挂载后，`/tmp/apfs_mnt` 底下直接就是 APFS 卷的根目录内容。

## 第五步：估算大小、打包拷出并校验完整性

把大目录从 APFS 拷到 Windows 分区（`/mnt/e`）时，我选择直接用 `tar -cf` 无压缩打包成单个 `.tar` 文件，而不是直接散拷成千上万个零碎文件。原因有两个：一是经过 WSL 的 9P（DrvFs）写大量小文件到 NTFS 性能损耗明显，打包成单文件顺序写入更稳；二是可以顺带规避 macOS 与 Windows 之间可能出现的文件名字符差异，等拷到 Windows 盘后再按需解包。

动手前先确认目标盘剩余空间和源目录大小：

```bash
df -h /mnt/e
sudo du -sh --apparent-size /tmp/apfs_mnt/<source-dir>/<target-folder>
```

> [!TIP]
> 这里务必加上 `--apparent-size`。在 `fsapfsmount` 挂载的 FUSE 目录下，直接跑 `du -sh` 会返回 `0`（因为 FUSE 返回的已分配块数 `st_blocks` 为 `0`，用 `stat -c "%F %s %b"` 能看到块数是 `0`），加上 `--apparent-size` 才能看到真实的总大小（我这次是 `46G`）。

确认目标盘空间够用且没有同名文件冲突后，开始打包：

```bash
sudo tar -cf /mnt/e/<backup-dir>/<archive>.tar -C /tmp/apfs_mnt/<source-dir> <target-folder>
```

46 GB 的数据走 FUSE 读取再经 `/mnt/e` 写入，我这边实际耗时约 25 分钟。打包完成后，别光看文件大小就收工，顺手做一次只读遍历校验，确认归档完整、没有在半路被截断：

```bash
ls -lh /mnt/e/<backup-dir>/<archive>.tar
tar -tf /mnt/e/<backup-dir>/<archive>.tar >/dev/null && echo "TAR_OK"
```

我这边最终校验结果：

```text
-rwxrwxrwx 1 <username> <username> 46G Dec 10 15:48 /mnt/e/<backup-dir>/<archive>.tar
TAR_OK
```

46 GB 的归档用 `tar -tf >/dev/null` 扫完花了 37 秒，退出码为 `0` 且打印 `TAR_OK`，才算真正落袋为安。

## 第六步：安全卸载 FUSE 并把硬盘退回给 Windows

数据校验无误后，分两步把盘干净释放掉。

先在 WSL2 里卸载 FUSE 挂载点并删掉空目录：

```bash
sudo umount /tmp/apfs_mnt
sudo rmdir /tmp/apfs_mnt
```

再回到 Windows **管理员 PowerShell**，把裸盘从 WSL2 卸载退回给 Windows：

```powershell
wsl --unmount \\.\PHYSICALDRIVE3
```

最后在 WSL2 里跑一眼 `lsblk -o NAME,SIZE,PARTTYPE`，确认那块 APFS 盘已经不在列表里，就可以放心在 Windows 侧安全弹出硬盘了。

## 实操里踩过的几个坑

### 1. 在 Bash / SSH 里调 `wsl.exe --mount` 时反斜杠被吞掉

如果你像我一样是通过 SSH 连上 `<win-host>` 的 WSL，再通过 WSL Interop 去调 `/mnt/c/Windows/System32/wsl.exe`，直接在 Bash 字符串里写 `\\.\PHYSICALDRIVE3` 很容易被多层 Shell 转义吃成 `\.\PHYSICALDRIVE3`，结果 `wsl.exe` 直接报错：

```text
Wsl/Service/AttachDisk/MountDisk/HCS/ERROR_FILE_NOT_FOUND
```

最省心的做法是直接在 Windows 管理员 PowerShell 里敲 `wsl --mount \\.\PHYSICALDRIVE3 --bare`。如果确实要在 WSL 脚本里调用，可以用 Python 的 `subprocess.run` 绕开 Shell 转义：

```python
import subprocess

disk = r"\\.\PHYSICALDRIVE3"
r = subprocess.run(
    ["/mnt/c/Windows/System32/wsl.exe", "--mount", disk, "--bare"],
    capture_output=True,
)
print("RC:", r.returncode)
print(r.stdout.decode("utf-16-le", errors="replace"))
print(r.stderr.decode("utf-16-le", errors="replace"))
```

顺带一提，`wsl.exe` 的输出是 UTF-16LE 编码，在 Linux 终端里直接看容易乱码，用 `decode("utf-16-le")` 解出来就清楚了。

### 2. SSH 长连接半路断开与块设备号漂移

大目录打包动辄二三十分钟，我这次跑到第 13 分钟（写入约 17 GB）时，远程 SSH 连接触发了 `Connection reset by peer` 断开重连。虽然最终后台任务写完了完整的 46 GB 并通过了 `tar -tf` 校验，但建议拷大文件时老老实实套一层 `tmux`、`screen` 或 `nohup`，免得断网心里打鼓。

另外，重连之后我检查 `lsblk` 时发现，这块 APFS 裸盘在 WSL 里的设备名从原来的 `/dev/sdf`（`sdf2`）变成了 `/dev/sde`（`sde2`）。所以每次重新挂载分区前，一定重新核对 `lsblk -o NAME,SIZE,PARTTYPE` 里的 APFS GUID，别凭记忆硬写盘符。

### 3. WSL 重连后 `WSLInterop` 失效导致无法在 WSL 内执行 `--unmount`

重连后还遇到一个挺隐蔽的问题：在 WSL 里准备调 `/mnt/c/Windows/System32/wsl.exe --unmount` 时，直接报了：

```text
/mnt/c/Windows/System32/wsl.exe: cannot execute binary file: Exec format error
```

查了一下 `/proc/sys/fs/binfmt_misc/`，发现里面的 `WSLInterop` 注册项丢了，导致 Linux 内核不再把 `.exe` 交给 Windows Interop 处理。遇到这种情况不用在 WSL 里硬折腾，直接切回 Windows 管理员 PowerShell 跑 `wsl --unmount \\.\PHYSICALDRIVE3` 就行。

### 4. 关于加密卷和长期跨平台使用

这次实测的是未加密的 APFS 卷，Ubuntu 22.04 自带的 `libfsapfs-utils` 读取非常顺畅。如果手头的盘开启了 FileVault 加密，或者包含较新版本 macOS 的特殊压缩特性，先用 `fsapfsinfo` 确认卷状态，遇到不兼容时再考虑其他 APFS 工具。如果一块移动硬盘需要长期在 Windows 和 macOS 之间互拷数据，最省事的依然是备份后格式化成 exFAT。

## 回顾一下整条链路

```text
Windows 识别物理盘 (Get-Disk / Get-Partition)
        ↓ wsl --mount \\.\PHYSICALDRIVE3 --bare
WSL2 裸盘直通 (/dev/sdX2, APFS GUID)
        ↓ fsapfsmount 只读挂载
/tmp/apfs_mnt → tar 打包写入 /mnt/e → tar -tf 盲校验
        ↓ umount + wsl --unmount \\.\PHYSICALDRIVE3
安全卸载并退回 Windows
```

整套流程不需要在 Windows 里装任何第三方商业驱动，全程只读不伤原盘。记住三个关键点就行：挂载走 `--bare`、看大小加 `--apparent-size`、拷完一定要校验再 `wsl --unmount`。
