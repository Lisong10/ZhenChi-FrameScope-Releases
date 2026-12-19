# 帧尺 FrameScope

Windows x64 上的 Android 游戏性能测试工具。通过 USB 或无线 ADB 连接测试机，记录 FPS、Jank / BigJank、CPU、内存、GPU、流量与功耗；支持悬浮窗、录屏回看、Perfetto 系统轨迹和多次测试对比。指标可用性取决于设备和系统权限。

**[下载最新正式版](https://github.com/Lisong10/ZhenChi-FrameScope-Releases/releases/latest)** · [全部版本](https://github.com/Lisong10/ZhenChi-FrameScope-Releases/releases)

## 安装与升级

1. 在发行页下载名称为 `FrameScope-Setup-版本号-win-x64.exe` 的安装程序。无需下载源码压缩包。
2. 运行安装程序。默认安装到 `C:\Program Files\FrameScope`，内置 ADB 和 .NET 运行环境，缺少 WebView2 时由安装程序引导联网安装。
3. 在测试机上开启 USB 调试或无线调试并授权连接。使用悬浮窗时才需要安装手机辅助组件并手动授权。

从 v1.4.1 起，点击主程序左下角的版本号即可检查更新。旧版本首次升级请手动安装，不必先卸载。请先停止采集，再确认更新。

每个版本提供 SHA256SUMS.txt、latest.json 和 latest.json.sig。客户端在安装前使用内置公钥校验更新清单签名，并核对安装包大小及 SHA-256。

此仓库仅用于分发帧尺 FrameScope 正式版。本地测试记录、截图、录屏及系统轨迹不会随更新检查上传。
