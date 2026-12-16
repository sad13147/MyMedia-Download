# MyMusic 下载仓库

**MyMusic** 是一个只做音乐搜索、播放与无损下载的软件：Windows 桌面版 + Android 版（下载 + 播放）。本仓库只放**安装包与更新清单**，源码仓库为私有。

## 下载

到 [Releases](../../releases/latest) 下载最新版（v2.2.1）：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows 10/11 x64 | `MyMusic-<版本>-win64.exe` | 免安装单文件，双击运行（需要系统自带 WebView2 Runtime）；带完整播放页、同步歌词与 4 种播放模式 |
| Android 8.0+ arm64 | `MyMusic-<版本>-arm64.apk` | 搜索 / 歌单 / 下载 / 账号，支持点播、全屏播放页、歌词与迷你播放条 |
| 校验 | `SHA256SUMS-<版本>.txt` | `certutil -hashfile <文件> SHA256` 对照 |

直链（v2.2.1）：
- Windows：`https://github.com/sad13147/MyMusic-Download/releases/download/v2.2.1/MyMusic-2.2.1-win64.exe`（镜像：`https://gitee.com/sad13147/MyMusic-Download/releases/download/v2.2.1/MyMusic-2.2.1-win64.exe`）
- Android：`https://github.com/sad13147/MyMusic-Download/releases/download/v2.2.1/MyMusic-2.2.1-arm64.apk`（镜像：`https://gitee.com/sad13147/MyMusic-Download/releases/download/v2.2.1/MyMusic-2.2.1-arm64.apk`）

## 更新清单

- `https://gitee.com/sad13147/MyMusic-Download/raw/main/update/manifest.json`
- `https://raw.githubusercontent.com/sad13147/MyMusic-Download/main/update/manifest.json`

清单里的 `assets` 给出文件名、下载地址（Gitee 优先、GitHub 兜底）、SHA-256 与字节数。

## 2.2.1 更新

- 修复安卓端点播报错 `播放失败: Failed to load because no supported source was found.`
- 登录改为应用内登录窗口：桌面独立窗口 / 安卓全屏，登录成功自动识别并保存 Cookie，不再依赖系统浏览器
- 登录窗口支持悬浮「取消登录」、关闭取消、超时提示；手动粘贴 Cookie 保留为备用
- 安卓端补充 WebView Cookie（含 HttpOnly）读取 / 清理与第三方 Cookie 支持
