# PKGBUILDREPO

这是我个人所使用 ArchLinux 的 PKGBUILD 仓库，包含了以下包：

## redmi-perf

用于 Redmi G Pro 2024 性能模式的切换，原始项目为 [wanxinhao/redmi-perf](https://github.com/wanxinhao/redmi-perf) ，我使用 Deepseek Herness 搭配官方 DeepSeek V4.1 Flash 模型对其进行了 ArchLinux 的适配并提了一个 PR。

由于原始项目尚未合并该 PR ，所以该 PKGBUILD 的源指向的是我自己的仓库 [BiHai1300/redmi-perf](https://github.com/BiHai1300/redmi-perf)。

## xpad-gamesirg7pro-dkms

Gamesir G7 Pro 手柄在使用自带的 2.4G 接收器连接计算机时，因为 VID 和 PID 与内核驱动 xpad 中被分配到 Xbox 360 协议的 Gamesir T4 Kaleid 重合，导致会以错误的协议与该手柄通信（Gamesir G7 Pro 手柄使用的是 Xbox One 协议）致使手柄无法使用。

Linux 邮件列表中已有一个[补丁](https://lists.openwall.net/linux-kernel/2026/11/15/783#1)对其进行了修复，但该补丁尚未合入主线内核，本 PKGBUILD 会拉取 Linux 最新正式版内核中的 xpad.c （从 GitHub 上的镜像仓库获取）并自动应用该补丁，并将其编译为 dkms 模块。

Makefile 和 dkms.conf 的原始版本来自 [paroj/xpad](https://github.com/paroj/xpad) ，PKGBUILD 的原始版本则来自 AUR 上的 xpad-dkms-git。