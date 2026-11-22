# 推文助手 · 发布与自动更新源

本仓库**不放源码**，只用于分发安装包与客户端自动更新。

- 开发在私有仓库进行，这里只保留 README 与 Release 产物
- 客户端「检查更新」读的就是这个仓库的 Release
- 下载入口：右侧 **Releases** → 最新版

## 文件说明

| 文件名 | 说明 |
|---|---|
| `wechat-assistant.exe` | Windows 绿色版单文件，双击即用；**应用内自动更新下载的就是它** |
| `wechat-assistant-setup-vX.Y.Z.exe` | Windows 安装包（可选目录 / 桌面快捷方式 / 卸载器） |
| `wechat-assistant-macos.zip` | macOS `.app` |
| `SHA256SUMS.txt` | 各产物的 sha256，供下载后校验 |

## 校验下载文件

```powershell
Get-FileHash .\wechat-assistant.exe -Algorithm SHA256
```

把结果与 `SHA256SUMS.txt` 对照即可。

## 升级会丢数据吗

不会。更新只替换程序文件（`推文助手.exe`），同目录的配置（`.env`）、各平台登录态、
作品历史（`runs/`）、素材库（`materials/`）都原样保留。

## 系统要求

Windows 10 / 11 64 位；macOS 版见 `wechat-assistant-macos.zip`。
