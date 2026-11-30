# AI企业流程编排系统

本仓库用于发布 **AI企业流程编排系统** 桌面客户端（Tauri 2）的安装包。

## 下载安装

前往 [Releases](https://github.com/wuyufeng6218/ai_flow_working/releases) 页面，下载最新版本中对应平台的安装包：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows x64 | `AI-Flow-Client_<版本号>_x64-setup.exe` | 推荐使用，NSIS 安装包， Win10 / Win11 |
| Windows x64 | `AI-Flow-Client_<版本号>_x64.msi` | MSI 安装包，适合企业批量部署 |
| macOS（Intel / Apple 芯片） | `AI-Flow-Client_<版本号>_macOS-universal.dmg` | 通用包，两种架构通用 |

> macOS 安装包未经 Apple 开发者签名，首次打开请右键点击应用 → **打开**，或在终端执行：
> `xattr -d com.apple.quarantine /Applications/AI流程编排系统.app`

安装后启动应用，右上角会显示当前版本号；发布新版本后，版本号按钮会出现红点提示，点击即可查看更新说明并跳转到本页下载。

## 版本说明

- 版本号遵循语义化版本（`vX.Y.Z`），与安装包文件名中的版本号一致
- 每个发行版的说明见对应 Release 页面
