# OpenWrt x86-64 Builder

一个基于 GitHub Actions 与 OpenWrt 官方 ImageBuilder 的 x86-64 固件自动构建项目。无需在本地准备 Linux 编译环境，也不必手动下载和配置 ImageBuilder；通过 GitHub Actions 页面选择固件版本、网络参数及可选组件，即可自动完成固件构建，并保存构建产物。

项目主要面向运行在 x86-64 设备上的软路由、虚拟化软路由及通用工控设备。构建过程使用 OpenWrt 官方发布的 ImageBuilder 和对应软件包仓库，尽量保持固件结构与官方构建方式一致。

## 项目功能

### 1. OpenWrt 版本选择

- 支持选择 OpenWrt 25.12 系列稳定版本。
- 支持构建 OpenWrt SNAPSHOT。
- 工作流会检查所选稳定版本是否存在，并自动获取对应架构的官方 ImageBuilder。
- 后续可根据项目维护情况更新可选版本列表。

> 当前工作流主要面向 OpenWrt 25.12 及更新版本，使用 APK 软件包管理体系；不适用于旧版 opkg 固件构建流程。

### 2. 固件网络参数自定义

构建时可以通过 Actions 输入参数设置 LAN 网络：

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| IP Mode | LAN 地址获取方式：static 或 dhcp | static |
| LAN IP | 静态 LAN IP 地址 | 10.0.0.99 |
| Gateway | 默认网关 | 10.0.0.2 |
| DNS | DNS 服务器地址 | 223.5.5.5 |
| RootFS Size | RootFS 分区大小，单位 MB | 1024 |

选择 static 时，固件会写入指定的 LAN IP、网关和 DNS；选择 dhcp 时，LAN 接口使用 DHCP 获取地址。

请根据实际网络环境填写地址，避免与现有网络中的设备发生 IP 冲突。

### 3. 可选组件集成

构建页面提供独立开关，可按需选择是否将以下组件集成到固件：

| 组件 | 集成内容 | 默认状态 |
| --- | --- | --- |
| bxplug | BeeconMini AP 管理软件 | 开启 |
| Open-Box | Open-Box x86_64 官方 APK 最新版本 | 开启 |
| OpenClash | luci-app-openclash 与 Meta 内核 | 关闭 |

- **bxplug**：BeeconMini 公司的 AP 管理软件，主要用于管理和维护 BeeconMini 品牌的无线 AP。该组件并非通用型无线控制器软件，不适用于大多数普通用户；只有在使用 BeeconMini 品牌 AP、确实需要对应管理功能时，才建议开启。构建所用 APK 由 BeeconMini 公司直接提供，并非来自公开的第三方代码仓库。
- **Open-Box**：自动获取官方最新 Release 中的 x86_64 APK 和 SHA256 校验文件，下载后执行完整性校验，再加入固件。
- **OpenClash**：启用后自动获取 luci-app-openclash APK，并集成官方 Meta 内核；关闭时不会执行相关下载和集成步骤。

可根据实际用途组合选择。未启用的组件不会被加入本次固件。若没有 BeeconMini 品牌 AP，请关闭 bxplug 选项，避免集成不需要的软件。

### 4. APK 软件包处理与完整性校验

针对 OpenWrt 25.12+ 的 APK 软件包体系，项目对自定义组件采用统一的本地暂存流程：

1. 下载或准备启用的组件 APK 到仓库工作目录中的 `packages/`。
2. 对 Open-Box 官方 APK 执行 SHA256 校验。
3. 将 bxplug 与 Open-Box APK 统一整理并复制到 ImageBuilder 的本地软件包目录。
4. 按 APK 仓库要求规范化软件包文件名。
5. 使用 apk-tools 生成本地 `packages.adb` 索引，并对索引进行签名。
6. 将自定义组件及其依赖交给 ImageBuilder 完成固件构建。

构建流程使用 apk-tools 3.0.6 处理本地 APK 索引，以规避已知的旧版工具兼容性问题。索引签名使用本次构建生成的本地密钥，并供同一次 ImageBuilder 构建过程使用。

### 5. 自动构建与产物

构建由 GitHub Actions 执行，完成后会：

- 上传名为 `openwrt-x86-64-firmware` 的 Actions Artifact，默认保留 30 天。
- 创建或更新对应 OpenWrt 版本的 GitHub Release。
- 将生成的 EFI 启动镜像（ext4 / squashfs，若对应文件成功生成）附加到 Release。

建议优先从本次成功运行的 Actions 页面下载 Artifact，或从对应版本的 Release 获取固件。下载后请核对文件名、版本及校验信息，再写入目标设备。

## 如何使用

1. 打开 [Actions - OpenWrt x86-64 Builder](../../actions/workflows/build.yml)。
2. 选择 **Run workflow**。
3. 按实际需求选择 OpenWrt 版本，填写 LAN 网络参数和 RootFS 大小。
4. 根据实际需要设置 bxplug、Open-Box、OpenClash 三个组件开关。没有 BeeconMini 品牌 AP 时，请关闭 bxplug。
5. 启动工作流，等待构建完成。
6. 进入本次运行详情，在 **Artifacts** 区域下载 `openwrt-x86-64-firmware`；也可以查看对应的 [Releases](../../releases)。

## 构建参数建议

如果希望构建包含 Open-Box 的常用固件，可参考以下设置：

- OpenWrt：选择当前需要的 25.12 稳定版本。
- IP Mode：按实际网络选择 static 或 dhcp。
- LAN IP / Gateway / DNS：填写目标网络中的真实参数。
- RootFS Size：按设备存储容量和后续软件安装需求设置。
- bxplug：仅在使用 BeeconMini 品牌 AP 且需要其管理软件时开启；其他情况建议关闭。
- Open-Box：按需开启。
- OpenClash：根据需要决定；不使用时保持关闭。

## 注意事项

- 本项目生成的是 **x86-64 架构**固件，不适用于 ARM、MIPS 等其他架构设备。
- 固件基于 OpenWrt 官方 ImageBuilder 构建，并非完整源码编译；组件及驱动范围受对应 ImageBuilder 和软件包仓库支持情况影响。
- SNAPSHOT 是滚动开发版本，软件包和构建环境可能变化，稳定性不等同于正式稳定版。
- 不同设备的网卡、存储控制器、启动模式和硬件驱动存在差异。刷机前请确认设备兼容性，并保留可恢复的原固件或配置备份。
- 固件构建成功不代表所有硬件和网络环境都已验证；首次部署后应检查网口识别、LAN 地址、默认路由、DNS 及组件运行状态。
- 第三方组件由各自上游项目维护，版本、功能和使用方式请以对应项目的官方说明为准。

## 相关项目

- [OpenWrt](https://openwrt.org/)
- [OpenWrt ImageBuilder](https://openwrt.org/docs/guide-user/additional-software/imagebuilder)
- [Open-Box](https://github.com/liandu2024/Open-Box)
- [OpenClash](https://github.com/vernesong/OpenClash)

## 致谢

本项目的实现离不开 OpenWrt 及相关开源项目作者和社区的工作，在此向所有相关开发者和贡献者表示感谢。

**特别感谢 Open-Box 作者**持续开发和维护这款优秀的软件，并提供 x86_64 版本及相应发布资源，使本项目能够方便地将 Open-Box 集成到 OpenWrt 固件中。

同时感谢 BeeconMini 公司提供 bxplug APK，以及所有为本项目提供帮助、反馈和建议的朋友。

## 欢迎参与

本项目以分享和交流为目的，欢迎大家 **Fork 本仓库**，根据自己的设备、网络环境和使用需求进行修改、定制与改进。也欢迎提交 Issue 反馈问题，或通过 Pull Request 分享优化建议和功能改进。

希望这个项目能为有需要的朋友提供一点便利。

---

本项目为个人维护的自动化构建工具，与 OpenWrt 及上述第三方组件项目的官方团队无隶属或背书关系。第三方软件的版权、许可及相关权利归其各自权利人所有。
