# Nagisa 悬浮歌词

Windows 桌面歌词叠加工具：把正在播放的歌词以悬浮层显示在屏幕上，适合全屏游戏、看电影、多屏办公时看词。

- **歌词源**：QQ 音乐（扫码登录，自带凭证续期）、网易云音乐（扫码登录）、播放器 SMTC、本地 `.lrc`
- **样式**：`flow`（整列滚动，对齐参考视频）/ `list` / `focus` / `single`，可切倾斜条、主题配色、描边与渐隐
- **对齐**：整句校准、偏移微调、音频自动对齐（实验功能）
- **识别**：自动跟随 QQ 音乐 / Spotify / 网易云 / Steam 播放器，按标题+歌手做相似度校验，避免串歌
- **独立运行**：不依赖任何开发环境，内置 Node 运行时，`nagisa.exe` 双击即用
- **自动更新**：启动自检 GitHub Releases，只下载变化的包，覆盖前自动备份、失败回滚

## 下载

到 [Releases](../../releases) 页下载最新版本：

| 资产 | 说明 |
|---|---|
| `nagisa.exe` | 主程序（需与 `NAudio.dll` 及目录结构一起使用） |
| `core.zip` | 程序本体分发包（自动更新用） |
| `manifest.json` | 更新清单（版本、文件哈希） |

完整安装包请从对应 Release 的 `core.zip` 解压，或使用发布时附带的完整压缩包。

## 快速开始

1. 解压后双击 `nagisa.exe` —— 首次启动会自动解除下载拦截、信任签名证书、生成 `data\config.json`
2. 托盘出现 ♪ 图标，双击打开控制面板（或按 `Ctrl+Alt+B`）
3. 播放音乐，歌词会自动出现在屏幕左侧

> 需要 .NET Framework 4.8 与 PowerShell 5.1（Windows 10/11 自带）。

## 登录

控制面板 → 其他 → 登录：点「扫码登录」，二维码直接显示在面板里，用手机 QQ / 网易云扫码确认即可。

## 文档

- [使用说明](docs/使用说明.md)
- [自动更新（发布流程）](docs/自动更新.md)

## 技术说明

- .NET Framework 4.8 + WPF 单文件实现（`dev/src/Program.cs`），用 `csc.exe` 编译，无需 Visual Studio
- 歌词抓取由 `scripts/media-poller.ps1` 驱动，Node 脚本负责 QQ 音乐/网易云接口
- 自动更新：`manifest.json` 里逐文件 sha256 + 分包 zip，替换由独立 `updater.exe` 完成

## AI 声明

本项目由作者与 AI 编程助手协作完成：

- **AI 生成**：程序代码（`dev/src/Program.cs`、`updater.cs`）、歌词抓取脚本、打包与发布脚本，以及大部分文档，由 AI 编码代理（DeepSeek Harness）生成并自测
- **人工负责**：需求定义、界面与交互取舍、验收测试与发布决策；发布内容的准确性由作者负责
- **提示**：AI 生成的代码可能存在未覆盖的边界情况，请自行评估后使用；发现问题欢迎提 issue
- 本声明适用于 v2.1.0 及之后版本

---

*This project is developed by the author in collaboration with an AI coding agent. AI-generated code may contain bugs; use at your own discretion.*
