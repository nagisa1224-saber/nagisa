# Nagisa 悬浮歌词

Windows 桌面歌词叠加：QQ 音乐 / 网易云 / 酷狗 / Spotify / 系统 SMTC 播放器通用，支持 flow 滚动样式、扫码登录、中英双语界面与自动更新。

## 下载

到 [Releases](../../releases) 下载 `core.zip` 与 `manifest.json`，解压后双击 `nagisa.exe`。
首次启动会自动解除下载拦截、信任签名证书并生成 `data\config.json`。

## 功能

- **歌词源**：QQ 音乐 / 网易云 / 酷狗（KRC 逐字歌词，免登录）/ Spotify / 任意系统 SMTC 播放器，自动跟随当前在播的软件；也可锁定单一来源（各源互不兜底）；纯音乐自动识别并过滤 AI 字幕占位歌词
- **样式**：`flow`（整列滚动 + 上下渐隐，对齐参考视频）、`list`、`focus`、`single`，6 套主题；逐字卡拉 OK；换行动画流畅不卡；高分屏（150% 等缩放）自适应
- **双语界面**：面板右上角 `文` / `EN` 一键切换中英文，选择会记住
- **登录整合**：二维码直接显示在面板里，手机扫码即可登录 QQ 音乐 / 网易云 / 酷狗音乐
- **律动条**：悬浮歌词底部与面板主页显示一段线条式声波（一条主线 + 一条镜像淡线，与歌词列对齐、随行倾斜），随系统声音起伏；可在「主页」快捷开关或设置窗口「行为」页关闭
- **自动更新**：GitHub Releases，只下载变化的文件，覆盖前自动备份，失败自动回滚
- **轻量**：单 exe + `NAudio.dll` + 文件夹，内置 Node，根目录整洁

## 快速开始

1. 双击 `nagisa.exe`（需要 .NET Framework 4.8 与 PowerShell 5.1，Win10/11 自带）
2. 托盘出现图标后，双击打开控制面板（或 `Ctrl+Alt+B`）
3. 播放音乐，歌词自动出现在屏幕一侧

## 界面导航

| 页 | 内容 |
|---|---|
| 主页 | 登录（置顶醒目，含音乐软件与歌词源）、正在播放、快捷开关、当前歌词 |
| 对齐 | 位置微调、整句对齐、音频自动对齐 |
| 外观 | 主题 / 排版、立绘与背景 |
| 配置档 | 保存 / 切换 / 重命名配置 |
| 校准 | 点歌词行对齐 |
| 其他 | 热键、软件更新、托盘行为 |

## 文档

- [使用说明](使用说明.md) —— 面板各页、热键、配置档、常见问题
- [自动更新（发布流程）](自动更新.md) —— 打包、manifest、限流与回滚

## 技术说明

- .NET Framework 4.8 + WPF 单文件实现（`dev/src/Program.cs`），用 `csc.exe` 编译，无需 Visual Studio
- 歌词抓取由 `scripts/media-poller.ps1` 驱动，Node 脚本负责 QQ 音乐 / 网易云 / 酷狗接口（酷狗进度由 `scripts/kugou` 模块只读内存采集）
- 自动更新：`manifest.json` 里的逐文件 sha256 + 独立 `updater.exe` 完成替换

## AI 声明

本项目由作者与 AI 编程助手协作完成：

- **AI 生成**：程序代码（`dev/src/Program.cs`、`updater.cs`）、歌词抓取脚本、打包与发布脚本，以及大部分文档，由 AI 编码代理（DeepSeek Harness）生成并自测
- **人工负责**：需求定义、界面与交互取舍、验收测试与发布决策；发布内容的准确性由作者负责
- **提示**：AI 生成的代码可能存在未覆盖的边界情况，请自行评估后使用；发现问题欢迎提 issue
- 本声明适用于 v2.2.0 及之后版本

---

*This project is developed by the author in collaboration with an AI coding agent. AI-generated code may contain bugs; use at your own discretion.*
