# MyMusic 下载仓库

**MyMusic** 是一个只做音乐搜索、播放与无损下载的软件：Windows 桌面版 + Android 版（下载 + 播放）。本仓库只放**安装包与更新清单**，源码仓库为私有。

## 下载

到 [Releases](../../releases/latest) 下载最新版（v2.2.2）：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows 10/11 x64 | `MyMusic-<版本>-win64.exe` | 免安装单文件，双击运行（需要系统自带 WebView2 Runtime）；带完整播放页、同步歌词与 4 种播放模式 |
| Android 8.0+ arm64 | `MyMusic-<版本>-arm64.apk` | 搜索 / 歌单 / 下载 / 账号，支持点播、全屏播放页、歌词与迷你播放条 |
| 校验 | `SHA256SUMS-<版本>.txt` | `certutil -hashfile <文件> SHA256` 对照 |

直链（v2.2.2）：
- Windows：`https://github.com/sad13147/MyMusic-Download/releases/download/v2.2.2/MyMusic-2.2.2-win64.exe`（镜像：`https://gitee.com/sad13147/MyMusic-Download/releases/download/v2.2.2/MyMusic-2.2.2-win64.exe`）
- Android：`https://github.com/sad13147/MyMusic-Download/releases/download/v2.2.2/MyMusic-2.2.2-arm64.apk`（镜像：`https://gitee.com/sad13147/MyMusic-Download/releases/download/v2.2.2/MyMusic-2.2.2-arm64.apk`）

## 更新清单

- `https://gitee.com/sad13147/MyMusic-Download/raw/main/update/manifest.json`
- `https://raw.githubusercontent.com/sad13147/MyMusic-Download/main/update/manifest.json`

清单里的 `assets` 给出文件名、下载地址（Gitee 优先、GitHub 兜底）、SHA-256 与字节数。

## 2.2.2 更新

- 登录页不再跳手机版/下载客户端页：应用内登录窗口强制桌面版 UA 与视口；QQ 音乐、网易云用桌面版登录页，汽水音乐用抖音桌面网页登录
- 点击「登录账号」直接打开应用内登录窗口，登录成功自动识别并保存 Cookie；保留取消按钮与手动 Cookie 备用
- 歌单支持真正导入并保存到本机：歌单页或搜索框粘贴链接即可导入，完整曲目快照保存本地，离线可打开/播放/下载
- 支持刷新歌单（失败保留本地）与删除本地歌单；修复歌单列表显示为空的问题
- 包含 2.2.1 安卓音源代理修复，解决点播「Failed to load because no supported source was found」