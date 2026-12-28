# PcsHmi 发布下载

## 当前发布版本 1.1.22 · 2026-12-28

[下载 PcsHmi 1.1.22](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261228-01) · [最新版本](https://github.com/yycchar/PcsHmiRelease/releases/latest) · [历史公开发布](#历史公开发布)

| 产品 | 安装包 | 大小 |
|---|---|---:|
| 调试上位机 | PcsHmi.App-1.1.22-win-x64-Release.zip | 50.84 MiB |
| 运维上位机 | PcsHmi.FieldApp-1.1.22-win-x64-Release.zip | 50.41 MiB |
| 部署上位机 | PcsHmi.DeployApp-1.1.22-win-x64-Release.zip | 92.66 MiB |
| 维护上位机 | PcsHmi.StationApp-1.1.22-win-x64-Release.zip | 50.23 MiB |
| 08B 边端服务 | PcsHmi.EdgeService-1.1.22-linux-arm64-Release.tar.gz | 32.34 MiB |

五个安装包均自带 .NET 10.0.12 运行时。四款上位机适用于 Windows x64，请完整解压 ZIP 到新目录并运行对应 EXE。边端服务适用于 Linux ARM64 的 08B，由部署上位机安装，目标板需具备兼容的系统库和系统 SQLite。

### 主要更新

- **3.5 MW 主控 FPGA V0.7 在线升级与维护端密码校验**：调试上位机直连、部署上位机与维护上位机经 08B 托管统一升级路由与传输引擎；维护上位机执行 DSP 批量升级与主控 FPGA 单机维护前需通过升级密码验证，运维上位机继续保持升级与部署入口隔离。
- **部署上位机内置安路 BW2026 与统一工作台**：部署上位机新增 FPGA Golden 烧写，随包内置精简版 UniFlash（TMS320F28377D + XDS100/XDS200）与精简版安路 `BW_Release_2026.1_SP2` 命令行组件，重构 JTAG 烧写、USB 探针/驱动检测与统一实时日志面板。
- **维护上位机与边端存储优化**：重构维护端会话管理、并发控制与版本区分策略；边端 `SqliteRecordStore` 复用数据库连接以降低查询与写入开销。
- **示波器与直连体验**：修复示波器组切换及通道持久化边界问题，保持三机型点表、故障录波与示波器波形字典同步。

### 连接与使用

调试和运维上位机均支持 3.5 MW、2.5 MW 和 630 kW。3.5 MW 默认连接 PCS01（`192.168.111.200:502`）和 PCS02（`192.168.111.201:502`），Unit ID 均为 1。2.5 MW 和 630 kW 参数连接默认使用 COM2、38400、无校验、8 数据位、1 停止位、RTU 从站 6。连接前请核对机型及设备参数。

运维上位机支持按配置下发参数、导出记录与录波。3.5 MW 可通过已授权的 08B 查看场站实时快照。安装包不含现场账号和厂家私钥。维护上位机选择调试包中的 `config/profiles/PCS_3.5MW` 作为共享配置目录。

### 验证与校验

从[源码提交 e193832](https://github.com/yycchar/PcsHmi/commit/e193832c2244cf8ee51dd7b4cb4f13ec8e18a0a7)构建。全量编译 0 警告、0 错误；8 个测试项目共 1074 项自动化单测在对应干净配置下全部通过。已核对五个压缩包的版本、架构、依赖、点表、配置、Linux 脚本编码/换行及 SHA-256，确认无 PDB 和现场运行数据。未连接真实 PCS 或 08B 进行实机验证。

下载后请将安装包的 SHA-256 与下表或 `SHA256SUMS.txt` 逐项核对。GitHub 自动生成的 Source code 压缩包仅含发布仓库文件。

```text
0022410b15254031e6ec5716a771f7d48246f0f7cc4a962fe702666efcb8fa1e  PcsHmi.App-1.1.22-win-x64-Release.zip
1a8db791305e0f7c9edbb134b13caf7a1c669c942f20d730beb356bd4589cfb0  PcsHmi.FieldApp-1.1.22-win-x64-Release.zip
3a752d0abc642def51af7ebff8e34b8948a479e4e54f77558340eb153f75a364  PcsHmi.DeployApp-1.1.22-win-x64-Release.zip
5ea20050fc1b724a32b81ca9d5583ae931d3c112e54b8c06df52e1f786e2889d  PcsHmi.StationApp-1.1.22-win-x64-Release.zip
798d97c07ec8262ff463fe793866395b47dd03baa3ae375a5b56dc7cc6d75a57  PcsHmi.EdgeService-1.1.22-linux-arm64-Release.tar.gz
```

## 历史公开发布

- [1.1.19 五程序发布 · 2026-12-17](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261217-01)
- [1.1.12 四程序发布 · 2026-12-02](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261202-01)
- [1.1.10 四程序发布 · 2026-11-16](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261116-01)
- [1.1.7 四程序发布](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261105-01)
- [2026-10-30 四程序发布](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261030-01)
- [调试上位机 1.0.10](https://github.com/yycchar/PcsHmiRelease/releases/tag/pcshmi-app-v1.0.10)
- [2026-10-15 产物快照](https://github.com/yycchar/PcsHmiRelease/releases/tag/release-20261015-01)
