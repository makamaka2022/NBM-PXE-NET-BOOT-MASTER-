# NBM PXE Net Boot 主项目 / NBM PXE Net Boot (Main)

## 简体中文说明

NBM PXE Net Boot 是一个用于无盘启动（网络启动 / PXE）的工具与解决方案，支持 Windows 与 Linux 客户端通过网络启动并加载磁盘镜像进行运行。该项目旨在提供灵活、易用的无盘部署方案，适用于教学、实验室、运维与批量部署场景。

主要功能：

- 支持 Windows 无盘启动（包括 PE 或完整系统镜像）。
- 支持 Linux 无盘启动（支持多种发行版）。
- 支持常见虚拟磁盘镜像格式：qcow2、vmdk、vhd（以及 vhdx）。
- 支持通过 iSCSI、NBD 或自定义网络块设备导出镜像（视实现和配置而定）。
- 提供 PXE 引导配置、TFTP/HTTP/FTP 镜像分发与自动化部署脚本（根据部署脚本而定）。

系统要求（示例，实际以项目中的脚本与文档为准）：

- 一台或多台服务器用于托管镜像与启动服务（Linux 环境推荐）。
- 支持 DHCP 或在路由器上配置静态引导选项的网络环境。
- 客户端支持网络启动（主板/BIOS/UEFI 支持 PXE/网络引导）。

快速开始（示例，具体命令请参阅项目内脚本与配置文件）：

1. 在服务器上准备镜像文件（qcow2/vmdk/vhd）。
2. 配置 DHCP 与 TFTP/HTTP 服务，指向本项目提供的引导文件。 
3. 根据需要配置 iSCSI/NBD 导出或使用引导镜像进行网络加载。 
4. 启动客户端并选择网络启动（PXE），确认能加载到镜像并正常运行。

演示视频：

- https://www.bilibili.com/video/BV1ESjH6TESg
- https://www.bilibili.com/video/BV1kyug6xEuG

加入 QQ 群获取软件更新与技术支持：

- QQ 群：1043407322

许可证与贡献：

- 本仓库中的代码、脚本与配置文件请参见仓库根目录的 LICENSE 文件（如果没有，请补充合适的开源许可证，例如 MIT、Apache-2.0 等）。欢迎提交 Issues 与 Pull Requests 以贡献改进。


---

## English (README)

NBM PXE Net Boot is a PXE-based network boot solution for diskless booting that allows Windows and Linux clients to boot over the network and run from disk images. The project aims to provide a flexible and easy-to-use diskless deployment solution suitable for classrooms, labs, IT operations, and bulk provisioning.

Features:

- Support for diskless booting of Windows systems (Windows PE or full system images).
- Support for diskless booting of various Linux distributions.
- Compatibility with common virtual disk image formats: qcow2, vmdk, vhd, and vhdx.
- Ability to export images as block devices via iSCSI, NBD, or custom network block device backends (depending on configuration and setup).
- Includes PXE boot configuration examples, and scripts for distributing images over TFTP/HTTP/FTP and automating deployments (see repository for exact scripts and options).

Requirements (examples — check project scripts and documentation for exact requirements):

- One or more servers to host images and boot services (a Linux server environment is recommended).
- A network environment with DHCP or the ability to set static network boot options on the router.
- Clients with PXE/network boot support (BIOS or UEFI with PXE support).

Quick start (example — consult repository scripts and configuration for details):

1. Prepare disk image files on the server (qcow2, vmdk, or vhd).
2. Configure DHCP and TFTP/HTTP services to point to the boot files provided by this project.
3. Configure iSCSI/NBD exports if you plan to expose the disk image as a remote block device, or prepare a network-bootable image.
4. Boot the client via network (PXE) and verify the image loads and runs correctly.

Demo videos:

- https://www.bilibili.com/video/BV1ESjH6TESg
- https://www.bilibili.com/video/BV1kyug6xEuG

Join the QQ group for updates and support:

- QQ Group: 1043407322

License & Contributing:

- See the LICENSE file at the repository root for the project's license. If no license is present, consider adding a suitable open-source license (for example, MIT or Apache-2.0). Contributions via Issues and Pull Requests are welcome — please follow any contribution guidelines in the repo.
