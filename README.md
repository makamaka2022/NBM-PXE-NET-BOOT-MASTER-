# NBM-PXE-NET-BOOT-MASTER

Install various system ISO files via PXE boot.

No authorization required, completely free of charge.

The software is still under development: currently only supports installation of Linux ISOs under UEFI mode.

Systems verified and testable for installation so far:

- Fedora
- Ubuntu
- Deepin V25
- Debian

The server is implemented as a single executable file, compatible with Windows and Linux (x64, arm64, arm32 architectures), and can be embedded directly into OpenWrt for operation.

Testers and bug reports are welcome.

The demonstration video uses virtual machines; boot speeds perform better on physical hardware.

演示视频：[Bilibili](https://www.bilibili.com/video/BV1YgJs63Ekb/?vd_source=abe3a5669e6ce80bbc84341c8c30f51a)

Planned upcoming features:

1. Support booting Windows ISO images
2. Enable boot for Linux and Windows QCOW2 disk images to achieve diskless system deployment
