<!-- markdownlint-disable -->

<div align="center">

<img src="./src-tauri/icons/icon.png" width="120" alt="轻签图标">

# 轻签 LiteNote

轻量、可定制的本地待办桌面小部件<br>
基于 Tauri 2 + React 构建

[反馈问题](https://github.com/SeaZhusp/LiteNote/issues) · [上游发行版](https://github.com/SeaZhusp/LiteNote/releases) · [English](README_EN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![React 19](https://img.shields.io/badge/React-19-blue?logo=react)
![Tauri v2](https://img.shields.io/badge/Tauri-v2-%2324C8D8?logo=tauri)
![Rust Edition 2021](https://img.shields.io/badge/Rust-2021-%23000000?logo=rust)

</div>

---

## `codex/local-main` 维护分支

[`codex/local-main`](https://github.com/morty6688/LiteNote/tree/codex/local-main) 是 `morty6688/LiteNote` 的维护分支，以[上游 `main`](https://github.com/SeaZhusp/LiteNote/tree/main) 为基准。

### 差异点

- **Windows 跨窗口拖动待办**。可在完整模式下把进行中或已完成的待办拖到其他清单窗口。[上游 PR #36](https://github.com/SeaZhusp/LiteNote/pull/36)
- **Windows 快捷键冲突修复**。专注模式和窗口置顶快捷键只在获得焦点的清单窗口生效。[上游 PR #38](https://github.com/SeaZhusp/LiteNote/pull/38)
- **Windows 优先级外观**。在「设置 → 常规」调整圆环粗细，并为四档优先级选择预设色或自定义颜色。WebDAV 会同步颜色、粗细和恢复默认的操作。[上游 PR #39](https://github.com/SeaZhusp/LiteNote/pull/39)
- **Windows 窗口失焦行为**。点击桌面或其他窗口使 LiteNote 失去焦点时，自动取消待办选中高亮，并收起右键菜单和“备注与进度”面板。清单、设置和“稍后提醒”的下拉菜单也会收起，所在对话框和提醒窗口保持打开。[上游 PR #40](https://github.com/SeaZhusp/LiteNote/pull/40)

### 已合并

- **多个清单窗口**。可以同时打开多个命名清单，并从托盘创建、显示或删除清单。[上游 PR #26](https://github.com/SeaZhusp/LiteNote/pull/26)
- **优先级排序**。可按优先级自动排序，并在完整模式下拖拽调整优先级和置顶状态相同的待办。[上游 PR #28](https://github.com/SeaZhusp/LiteNote/pull/28)
- **窗口位置和尺寸恢复**。恢复副屏上的清单窗口位置，并在重启或退出专注模式后保留手动调整的完整模式窗口尺寸。[上游 PR #30](https://github.com/SeaZhusp/LiteNote/pull/30)
- **WebDAV 多设备双向同步**。按设备保存快照，合并清单、待办及删除记录，支持与兼容的 Android 端同步清单显隐。Windows 保存改动或切回轻签时也会尝试同步。[上游 PR #32](https://github.com/SeaZhusp/LiteNote/pull/32)
- **新待办草稿**。按 `Enter` 或移开焦点后保存有正文的待办，空白草稿自动丢弃。使用输入法选字时可以继续编辑。[上游 PR #32](https://github.com/SeaZhusp/LiteNote/pull/32)
- **矮窗口中的清单下拉菜单**。菜单内的清单可以滚动，底部的「新建清单」入口保持可见。[上游 PR #33](https://github.com/SeaZhusp/LiteNote/pull/33)

## 为什么选择轻签

很多待办工具功能越堆越多，体积也越来越大，并不适合「贴在桌面、随手记一笔」。轻签只做一件事：把待办放在你眼前。

- 数据默认保存在本机 SQLite，不登录、不依赖云端
- 无边框透明面板，常驻桌面，一键唤出或隐藏
- 托盘常驻，支持多个命名清单与窗口位置恢复
- 可选 WebDAV 同步，在没有云端需求时完全离线

## 功能一览

### 待办管理

- **本地待办** — SQLite 存储，支持新建、编辑、完成、删除和清空已完成，删除操作带二次确认
- **重要程度与置顶** — 普通 / 注意 / 重要 / 紧急四档（“普通”为无强调色），可置顶关键事项
- **截止时间与循环** — 支持今天 / 明天 / 本周末等快捷截止日期；循环支持每天、每周（多选星期）、每月（多选日期）并指定时间，到期自动进入下一轮
- **提醒** — 提前量 1–1440 分钟（默认 15 分钟），可选右上角弹窗或系统通知；弹窗不抢焦点，支持「我知道了」与 5 / 10 / 15 / 30 分钟及自定义「稍后提醒」
- **备注与进度** — 每条待办可添加备注和 0–100% 进度，列表中直接显示进度标签

### 视图与效率

- **进行中 / 已完成** — 两个视图切换；已完成待办按今天、近 3 天、近 7 天、近 30 天、30 天前分组折叠
- **周日历** — 周一到周日的日历条，可切换周次、点击日期筛选当天待办；红点表示有截止任务，橙点表示逾期任务
- **拖拽操作** — 拖拽排序；把待办拖到日历日期上即可设置截止时间（循环待办不支持拖到日历改日期）
- **复制与移动** — 可将待办复制到指定日期，或右键移动到其他清单。Windows 完整模式下，可以把进行中或已完成的待办拖到另一个清单窗口，等窗口高亮后松手。按 `Esc` 或在清单窗口外松手可取消。
- **专注模式** — 只显示未完成事项的极简悬浮窗，按条数自动调整高度，可随时切回完整模式

### 清单与窗口

- **多个桌面清单** — 点击窗口左上角清单名打开下拉列表：切换清单、行内重命名或删除；删除空清单会直接确认，删除有待办的清单才需要选择接收方。托盘「清单管理」也可新建、显示或删除清单
- **窗口恢复** — 重启后恢复上次显示的清单窗口及其位置；窗口被拖到屏幕外时会自动回到可见区域
- **托盘常驻** — 左键单击/双击托盘图标恢复窗口；托盘菜单可切换显示、专注/完整模式、窗口置顶和退出。macOS 下重新打开应用也会恢复窗口
- **桌面小部件体验** — 无边框透明面板、毛玻璃效果、面板透明度可调、窗口置顶、锁定防误拖、关闭即隐藏到托盘
- **时钟与农历** — 大字号时钟 + 农历 + 日期 + 星期，默认折叠，可在设置中开启

### 数据与同步

- **WebDAV 同步** — 内置坚果云预设。启用后每 5 分钟自动同步，亦可手动触发，两种方式都会合并清单、待办与删除记录。每台设备只上传自身的快照。旧备份导入和 Android 配置详见 [WebDAV 同步设置](#webdav-同步设置)。
- **导出待办** — 一键把当前清单导出为 txt，未完成与已完成分区列出

### 个性化

- **主题与外观** — 毛玻璃 / 深色 / 浅色三套主题；可设置自定义背景图片、面板透明度（15%–100%）
- **快捷键** — 显示/隐藏窗口、专注模式、窗口置顶均可自定义，留空即禁用。Windows 上仅显示/隐藏窗口全局生效
- **内嵌设置** — 常规、快捷键、同步三个分页都在主窗口内完成；支持语言（跟随系统 / 简体中文 / English）与开机启动
- **跨平台** — Windows（NSIS 安装包 + 绿色便携版）与 macOS（`.app` / `.dmg`）

## 快速上手

1. 在窗口底部点击「添加」新建待办，右键待办可设置颜色、截止时间、循环、备注与进度、复制或移动
2. 点击左上角清单名，在下拉列表里切换 / 新建 / 重命名 / 删除清单
3. 点击托盘图标显示窗口；托盘菜单可快速切换模式和清单
4. 在设置里调整主题、背景、透明度、提醒方式、语言和快捷键

默认状态：主题为毛玻璃，面板透明度 88%，提醒为弹窗且提前 15 分钟，时钟与周日历默认折叠，开机自启默认开启，语言跟随系统。

### 默认快捷键

| 功能 | Windows / Linux | macOS |
| --- | --- | --- |
| 显示 / 隐藏窗口 | `Ctrl+Shift+L` | `⌘+Shift+L` |
| 专注 / 完整模式 | `Ctrl+Shift+F` | `⌘+Shift+F` |
| 窗口置顶 | `Ctrl+Shift+P` | `⌘+Shift+P` |

<p align="center">
  <img src="docs/images/main.png" width="32%" alt="毛玻璃主窗口">&nbsp;
  <img src="docs/images/maoboli.png" width="32%" alt="毛玻璃效果">&nbsp;
  <img src="docs/images/qianse.png" width="32%" alt="浅色主题">&nbsp;
</p>

## WebDAV 同步设置

1. 打开「设置 → 同步」，启用 WebDAV 同步，填写服务器地址、账号、密码和远端文件路径。使用坚果云时可选内置预设。
2. 在每台设备上填写相同的服务器地址、账号和远端文件路径。若与 Android 同步，请使用支持按设备保存快照的版本。默认路径填 `/LiteNote/litenote.json`，设备快照会保存在 `/LiteNote/litenote.sync/`。
3. 点击「测试连接」，成功后点击「立即同步」，合并本机和远端数据。

Windows 升级后首次同步时，如果远端已有对应的 `.v2.json` 备份，会自动将它并入同步数据。「恢复迁移前的备份」会用迁移前的清单和待办覆盖本机数据。如果云端只有更早的备份，恢复操作会覆盖默认清单的待办。

## 应用场景

- 桌面常驻的轻量待办清单
- 游戏、看视频或工作时随手记一笔，或用专注模式只看当前事项
- 周期性提醒事项（每天喝水、每周例会、每月还款等）
- 有截止时间的事项提醒（弹窗 / 系统通知）
- 多设备之间通过坚果云（WebDAV）同步待办

## 下载安装

官方安装包见[上游 GitHub Releases](https://github.com/SeaZhusp/LiteNote/releases)。

Windows x64 维护版提供可直接运行的 EXE。[维护版 Releases](https://github.com/morty6688/LiteNote/releases)

`codex/local-main` 每次推送都会自动构建 Windows x64 版，也可以手动运行工作流。打开一条成功的构建记录，从 Artifacts 下载 `LiteNote-Windows-x64-<提交 SHA>`，解压后运行 `LiteNote.exe`。[Windows 构建记录](https://github.com/morty6688/LiteNote/actions/workflows/windows.yml)

> **Windows 用户注意：** 部分精简版 / 企业版 Windows 10 可能缺少 WebView2 运行时。安装包不会自动安装该运行时，若启动失败，请手动安装 [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。

## 从源码构建

### 环境要求

- [Node.js](https://nodejs.org/) 20.19+ 或 22.12+，以及 [pnpm](https://pnpm.io/)
- [Rust](https://www.rust-lang.org/tools/install) stable
- Tauri CLI 2（通过 `pnpm tauri` 调用，无需单独安装）

**Windows 额外需要：** Microsoft C++ Build Tools (MSVC) + Windows SDK

**macOS 额外需要：** Xcode Command Line Tools

### 步骤

```bash
git clone --branch codex/local-main https://github.com/morty6688/LiteNote.git
cd LiteNote

pnpm install

# 开发模式（Tauri + 前端热更新）
pnpm tauri dev

# 仅前端预览（无 Tauri API）
pnpm dev

# 构建安装包
pnpm tauri build
```

构建产物位于 `src-tauri/target/release/bundle/`。

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=SeaZhusp/LiteNote&type=Date&legend=top-left)](https://star-history.com/#SeaZhusp/LiteNote&Date)

## 贡献

欢迎通过 [Issue](https://github.com/SeaZhusp/LiteNote/issues) 反馈问题或提交 Pull Request。

## 许可证

本项目采用 [MIT](LICENSE) 许可证。
