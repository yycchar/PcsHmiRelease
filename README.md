# PcsHmi 发布下载

本仓库维护 PCS 调试、维护、部署软件及 08B 边端服务的版本说明；工程源码位于 [PcsHmi](https://github.com/yycchar/PcsHmi)。

## 当前打包版本 1.1.12 · 2026-12-02

四个安装包及 SHA-256 校验清单已公开发布：[下载 PcsHmi 1.1.12](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261202-01)。该版本已设为最新 Release。

| 产品 | 版本 | 平台与运行要求 |
|---|---|---|
| 调试上位机 PcsHmi.App | 1.1.12 | Windows x64，需安装 .NET 10 x64 Runtime |
| 维护上位机 PcsHmi.StationApp | 1.1.12 | Windows x64，已包含 .NET 运行时 |
| 部署上位机 PcsHmi.DeployApp | 1.1.12 | Windows x64，已包含 .NET 运行时 |
| 边端服务 PcsHmi.EdgeService | 1.1.12 | Linux ARM64 / 08B，包含 .NET 运行时，需兼容的系统库及系统 SQLite |

### 本次更新

- 调试上位机启动时可核对和调整 TCP/RTU 参数；增加独立 630kWPCS 配置，其参数连接仅支持 RTU。
- 示波器可从本机固件源文件同步波形组；频谱显示补充相位信息并完善幅值/相位交互。
- 阶梯下发支持按机型保存可选数值点位，执行前确认方案；页面相关点位优先轮询，并继续采集记录和事件需要的点位。
- 四产品版本统一为 1.1.12，检查受影响的共享模块。

调试包包含 3.5MW、2.5MW 和 630kW 独立配置。3.5MW 默认 PCS01 为 `192.168.111.200:502`、PCS02 为 `192.168.111.201:502`，Unit ID 均为 1；边端包使用同一份通用 3.5MW 点表。2.5MW 和 630kW 的参数连接默认 COM2、38400、None、8 数据位、1 停止位、RTU 从站 6；示波器为独立 TCP `192.168.111.200:8000`。使用前核对实际设备及连接参数。

波形字典保留固件相对源文件名，本机固件工程根目录在“编辑配置”中填写。现场串口、设备启停配置和本机固件路径未覆盖到通用发布默认值中。维护上位机参数页面选择调试包的 `config/profiles/PCS_3.5MW`，不使用 2.5MW 或 630kW 点表。

Windows ZIP 请完整解压后运行对应 EXE。边端 TAR 供部署上位机选择后安装；本次打包没有部署或重启任何现场 08B。

### 验证

从[源码提交 2f67964](https://github.com/yycchar/PcsHmi/commit/2f67964fde8e37523a941a8562aadfbee318b734)的独立快照构建。六个 .NET 测试项目共 714 项通过，部署上位机构建通过。检查实际 ZIP/TAR 的版本、架构、运行时、配置 JSON、Linux 脚本换行及 SHA-256，确认未包含 PDB、运行数据、配置历史和临时文件。本次未开展现场 PCS/08B 验收；新增界面仍需正常、最小和高 DPI 窗口验收。

### 安装包及大小

| 文件 | 大小 |
|---|---|
| PcsHmi.App-1.1.12-win-x64-Release.zip | 14.11 MiB |
| PcsHmi.DeployApp-1.1.12-win-x64-Release.zip | 48.55 MiB |
| PcsHmi.StationApp-1.1.12-win-x64-Release.zip | 49.96 MiB |
| PcsHmi.EdgeService-1.1.12-linux-arm64-Release.tar.gz | 32.19 MiB |

### SHA-256

```text
873600822769a342ea8ce79cb882acd9e8e0f9e8634ab531da0c535ff8db4923  PcsHmi.App-1.1.12-win-x64-Release.zip
5a0863cdb32853dfb2be9a589a95242dd43295254a65cb6adcdb8133fbdda90c  PcsHmi.DeployApp-1.1.12-win-x64-Release.zip
960278059ef943c0f71a9d60ababf92bb990b6078d17d8b0309d90285012bb4f  PcsHmi.StationApp-1.1.12-win-x64-Release.zip
aaf3010d94d6c184ab808dc99a19e78bf3fa34c01be5a22e93aa1558737d92f2  PcsHmi.EdgeService-1.1.12-linux-arm64-Release.tar.gz
```

GitHub 自动生成的 Source code ZIP/TAR 只含本发布仓库的说明，不是软件安装包。

## 历史公开发布

- [1.1.10 四程序发布 · 2026-11-16](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261116-01)
- [1.1.7 四程序发布](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261105-01)
- [2026-10-30 四程序发布](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261030-01)
- [调试上位机 1.0.10](https://github.com/yycchar/PcsHmiRelease/releases/tag/pcshmi-app-v1.0.10)
- [2026-10-15 产物快照](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261015-01)
