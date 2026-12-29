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
