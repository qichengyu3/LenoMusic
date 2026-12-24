# LenoMusic — 音乐下载器

多音源的音乐搜索、**边下边播**与下载工具。Windows / Linux 都是**单文件**，双击即用，不需要安装运行时。

> **界面改版（2026-12-24）**：本仓库基于上游 [cheng8214/LenoMusic](https://github.com/cheng8214/LenoMusic) 修改，换成鸿蒙黑体、整体放大字号与控件、重做浅色配色（参考酷狗音乐的视觉风格）。

## 版本说明

| 版本 | 日期 | 说明 |
|---|---|---|
| v0.2.9-ui.1（最新） | 2026-12-24 | 界面改版：字体换成鸿蒙黑体，全局字号与控件放大，浅色主题重做（亮蓝主色 `#1F86FF`，参考酷狗音乐）；下载窗口 / 设置浮层 / 关于页同步放大；修复设置浮层标签被下拉框遮挡。详见 [CHANGELOG.md](CHANGELOG.md) |
| v0.2.9 | 2026-12-19 | 上游原版（[cheng8214/LenoMusic](https://github.com/cheng8214/LenoMusic/releases/tag/v0.2.9)）：多音源搜索、边下边播、断点续传、歌词、批量改名 |

> 每个版本的详细变更见 [CHANGELOG.md](CHANGELOG.md)；本仓库为上游的界面改版分支，原版权声明与 Apache-2.0 许可保持不变。

![LenoMusic 截图](docs/screenshot.png)

## 功能

- **多音源搜索**：酷我 / 网易云 / 酷狗 / QQ / 音乐库一起搜；可按歌名、歌手、专辑筛选
- **下载**：Range 分片 + 断点续传 + 暂停 / 继续 / 取消 + 多首并行；可只下歌词
- **播放**：内置播放条与歌词浮层（逐字 / 译文 / 纯文本都能放）；双击任意一行 = 从这一行起播，没下过的**边下边播**
- **下载管理**：下载窗口分「任务 / 历史 / 已下载」三页，右键可定位文件、复制文件名、删除、整理歌词
- **歌词**：双语 / 只要原文 / 只要译文；`.lrc` 不带逐字标签（跟唱用的逐字时间另存 `.lrcx`）
- **文件名**：歌名 - 歌手 / 歌手 - 歌名 可切换，已下载文件支持批量改名
- **界面**：字号三档（小 / 标准 / 大）；设置、关于、确认框都是窗口内浮层

## 下载

到 [Releases](../../releases) 下载：

| 平台 | 文件 | 用法 |
| --- | --- | --- |
| Windows x64 | `LenoMusic.exe` | 双击运行 |
| Linux x64 | `LenoMusic-linux-x64` | `chmod +x LenoMusic-linux-x64` 后运行 |

单文件内嵌图标、原生库和资源，首次运行解包到用户缓存目录。

## 从源码运行

需要 [LenoLang](https://github.com/cheng8214/LenoLang) 的运行时与 `leno_module/`（LenoSDL3、LenoWeb、LenoMusic 等）；Leno 官网 <https://s4.v100.vip:19416/>（下载页 <https://s4.v100.vip:19416/download.html>）。

```bat
:: GUI
leno.exe musicdl_gui.leno

:: CLI
leno.exe musicdl.leno 周杰伦 晴天
```

CLI 其它用法：`-n 3` 下前三首、`-s` 只搜索、`-o D:\Music` 指定目录、`--lyric-only` 只下歌词、`--help` 看全部。

## 打包

```bat
leno.exe -p --onefile musicdl_gui.leno
```

产物在 `dist/`：Windows 是一个 `.exe`，Linux 是单文件（另附桌面图标与入口）。

## 支持作者

如果 LenoMusic 帮到了你，欢迎在[爱发电](https://afdian.com/a/lenolang)上捐助，用于服务器开销与持续开发。

## 说明

- 本工具只负责按你的要求取直链并保存到本地；不提供内容分发，仓库里也不含音频。
- 下载内容的版权归各平台与权利人所有，请仅用于个人学习、试听与已购内容的备份，并遵守平台服务条款。
- 许可：[Apache-2.0](LICENSE)。代码源自 [LenoLang](https://github.com/cheng8214/LenoLang)（MIT），派生部分的版权声明继续保留。

开发相关：`test/` 下是可直接运行的离线回归脚本；`--check` 可做静态语义检查。
