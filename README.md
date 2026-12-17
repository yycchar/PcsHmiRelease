# PcsHmi 发布下载

## 当前发布版本 1.1.19 · 2026-12-17

[下载 PcsHmi 1.1.19](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261217-01) · [最新版本](https://github.com/yycchar/PcsHmiRelease/releases/latest) · [历史公开发布](#历史公开发布)

| 产品 | 安装包 | 大小 |
|---|---|---:|
| 调试上位机 | PcsHmi.App-1.1.19-win-x64-Release.zip | 52.34 MiB |
| 运维上位机 | PcsHmi.FieldApp-1.1.19-win-x64-Release.zip | 51.92 MiB |
| 部署上位机 | PcsHmi.DeployApp-1.1.19-win-x64-Release.zip | 68.97 MiB |
| 维护上位机 | PcsHmi.StationApp-1.1.19-win-x64-Release.zip | 51.73 MiB |
| 08B 边端服务 | PcsHmi.EdgeService-1.1.19-linux-arm64-Release.tar.gz | 32.32 MiB |

五个安装包均自带 .NET 10.0.12 运行时。四款上位机适用于 Windows x64，请完整解压 ZIP 到新目录并运行对应 EXE。边端服务适用于 Linux ARM64 的 08B，由部署上位机安装，目标板需具备兼容的系统库和系统 SQLite。

### 点表与示波器

- 3.5 MW 点表 V7.0.02 修正了地址 915–918、987、988 的采样微调和零偏校正名称。模块 1 和模块 2 的累计充放电时间（1118、1120、1218、1220）改为 U32，每项占两个寄存器，分辨率仍为 0.01 h。
- 调试包与边端包使用相同的 3.5 MW 点表。运维包按机型开放范围生成加密配置，包含上述四个累计时间点。维护上位机选择调试包中的 `config/profiles/PCS_3.5MW` 作为共享配置目录。
- 升级 08B 时，默认选项会保留板卡原点表。如需同步新版点表，请先备份现场配置并核对设备、通信和记录策略，再选择使用包内点表或指定目录下的四份 CSV。
- 调试上位机同步了 3.5 MW 固件波形字典。新安装时，0 组的“电网电压”窗口使用 CH16–18（VeA、VeB、VeC）。已有布局优先，升级后请核对保存的通道选择。

### 连接与使用

调试和运维上位机均支持 3.5 MW、2.5 MW 和 630 kW。3.5 MW 默认连接 PCS01（`192.168.111.200:502`）和 PCS02（`192.168.111.201:502`），Unit ID 均为 1。2.5 MW 和 630 kW 参数连接默认使用 COM2、38400、无校验、8 数据位、1 停止位、RTU 从站 6。连接前请核对机型及设备参数。

运维上位机支持按配置下发参数、导出记录与录波。3.5 MW 可通过已授权的 08B 查看场站实时快照。安装包不含现场账号和厂家私钥。部署上位机包含精简的 UniFlash 工具。

### 验证与校验

从[源码提交 f0cc810](https://github.com/yycchar/PcsHmi/commit/f0cc810ea2b8f828bed29b390d18410ccc5e6146)构建。8 个测试项目共 951 项通过。已核对五个压缩包的版本、架构、依赖、点表、配置及 SHA-256，确认无 PDB 和现场运行数据。未连接 PCS 或 08B 进行实机验证。

下载后请将安装包的 SHA-256 与下表或 `SHA256SUMS.txt` 逐项核对。GitHub 自动生成的 Source code 压缩包仅含发布仓库文件。

```text
f140928e1900c931103ee159e81b6f06b6ca2b0d476fb6b931fb9e5010d2780d  PcsHmi.App-1.1.19-win-x64-Release.zip
2b11a32ede470370f2b2b5a349e8f93cf87dd8440deaf4d8c23234e3c985c786  PcsHmi.FieldApp-1.1.19-win-x64-Release.zip
ddbce239d1091dbd12c2e6329a48b2d14768d6bb9426518197fc38970d6c6b24  PcsHmi.DeployApp-1.1.19-win-x64-Release.zip
de53e33bdcdfd887cde17fc0cd5dfe27e0166776c1d77dccc8149b1b9d08c44e  PcsHmi.StationApp-1.1.19-win-x64-Release.zip
8b20f37e945095d25ba2e4eb531c3cf1f03d05cf3e12fbda55385adfe25479ec  PcsHmi.EdgeService-1.1.19-linux-arm64-Release.tar.gz
```

## 历史公开发布

- [1.1.12 四程序发布 · 2026-12-02](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261202-01)
- [1.1.10 四程序发布 · 2026-11-16](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261116-01)
- [1.1.7 四程序发布](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261105-01)
- [2026-10-30 四程序发布](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261030-01)
- [调试上位机 1.0.10](https://github.com/yycchar/PcsHmiRelease/releases/tag/pcshmi-app-v1.0.10)
- [2026-10-15 产物快照](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261015-01)
