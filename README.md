# CloudPier Studio

**1.0.0 正式版 · Windows 10 / 11 x64**　[发布说明](https://github.com/yxmzlyr/cloudpier-update/releases/tag/v1.0.0)

集中管理服务器与云服务。在地球或地表白模上切换资源，检测端口、连接 SSH、查看 Linux 运行状态，并跟踪到期与额度提醒。启用 CloudPier Pocket 后，还可以在配对手机的浏览器中确认云主机开关机。

[**下载安装包**](https://github.com/yxmzlyr/cloudpier-update/releases/download/v1.0.0/CloudPier-Studio-Setup-1.0.0.exe) · [免安装 EXE](https://github.com/yxmzlyr/cloudpier-update/releases/download/v1.0.0/CloudPier-Studio-1.0.0.exe) · [使用与手机配对指南](https://github.com/yxmzlyr/cloudpier-update/releases/download/v1.0.0/CloudPier-Studio-Guide-1.0.0.md) · [SHA-256](https://github.com/yxmzlyr/cloudpier-update/releases/download/v1.0.0/SHA256SUMS.txt)

- 安装版与免安装版二选一。需 .NET Framework 4.8 或更新版本、Microsoft Edge WebView2 Runtime。Windows EXE 未附 Authenticode 发布者证书。
- 手机端为 PWA，需要运行中的电脑控制服务、可信的内网 HTTPS 及已配置的云实例。手机端不保存云平台密钥。
- Studio 和下方的云栈 4.x **独立安装、独立更新**。旧版可通过加密备份迁移；恢复前请先备份目标清单。点击 Studio 左上角 CloudPier → 版本与更新，可检查 [Studio 专属签名清单](studio/latest.json)。
- 为保持旧客户端的更新兼容性，仓库的通用 Latest 入口继续指向云栈 4.x。下载 Studio 请使用本节链接。

---

# 云栈 CloudPier

Windows 桌面服务器与云服务管理工具。可以在地图上定位服务器、打开 SSH、查看端口检测记录，也可以跟踪额度、到期日和重置提醒。

[下载最新正式版](https://github.com/yxmzlyr/cloudpier-update/releases/latest) · [历史版本](https://github.com/yxmzlyr/cloudpier-update/releases) · [版本清单](https://github.com/yxmzlyr/cloudpier-update/releases/latest/download/latest.json)

## 安装与升级

适用于 Windows 10 / 11 x64。安装程序会检查 .NET Framework 4.8 和 Microsoft Edge WebView2 Runtime。

- 首次使用请下载发布页中的 `CloudPier-Setup-版本号.exe`，按照向导安装。
- 从 3.0 或更早版本升级，建议先导出加密备份，完全退出旧版后运行安装包，沿用原安装目录。
- 从 3.1 开始，可在「设置 → 软件更新」中检查新版本。启动时检查默认关闭。下载和安装均需确认。

## 更新验证

客户端只从此仓库的正式发布获取版本清单，用内置公钥验证清单的 RSA-SHA256 签名，并在下载后和启动安装前核对文件大小与 SHA-256。

手动下载时，可在 PowerShell 中用 `Get-FileHash -Algorithm SHA256 .\CloudPier-Setup-版本号.exe` 计算摘要，与同一发布中的 [SHA256SUMS.txt](https://github.com/yxmzlyr/cloudpier-update/releases/latest/download/SHA256SUMS.txt) 对照。请将文件名换成下载的实际版本。当前安装程序没有 Windows Authenticode 代码签名。

此仓库只用于分发正式版本。检查更新时无需 GitHub 账号，云栈不会上传你的服务器清单、凭据或备份。
