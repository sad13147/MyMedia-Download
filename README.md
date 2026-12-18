# MyMusic 下载仓库

**MyMusic** 是一个只做音乐搜索、播放与无损下载的软件：Windows 桌面版 + Android 版（下载 + 播放）。本仓库只放**安装包与更新清单**，源码仓库为私有。

## 下载

到 [Releases](../../releases/latest) 下载最新版（v2.2.3）：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows 10/11 x64 | `MyMusic-<版本>-win64.exe` | 免安装单文件，双击运行（需要系统自带 WebView2 Runtime）；带完整播放页、同步歌词与 4 种播放模式 |
| Android 8.0+ arm64 | `MyMusic-<版本>-arm64.apk` | 搜索 / 歌单 / 下载 / 账号，支持点播、全屏播放页、歌词与迷你播放条；下载自动保存到公共 Music/MyMusic |
| 校验 | `SHA256SUMS-<版本>.txt` | `certutil -hashfile <文件> SHA256` 对照 |

直链（v2.2.3）：
- Windows：`https://github.com/sad13147/MyMusic-Download/releases/download/v2.2.3/MyMusic-2.2.3-win64.exe`（镜像：`https://gitee.com/sad13147/MyMusic-Download/releases/download/v2.2.3/MyMusic-2.2.3-win64.exe`）
- Android：`https://github.com/sad13147/MyMusic-Download/releases/download/v2.2.3/MyMusic-2.2.3-arm64.apk`（镜像：`https://gitee.com/sad13147/MyMusic-Download/releases/download/v2.2.3/MyMusic-2.2.3-arm64.apk`）

## 更新清单

- `https://gitee.com/sad13147/MyMusic-Download/raw/main/update/manifest.json`
- `https://raw.githubusercontent.com/sad13147/MyMusic-Download/main/update/manifest.json`

清单里的 `assets` 给出文件名、下载地址（Gitee 优先、GitHub 兜底）、SHA-256 与字节数。

## 2.2.3 更新

- 安卓系统返回键改为应用内逐层返回：先收起弹窗 / 队列，再退出播放页、歌单详情回到上一页；首页再按一次才回到桌面，不再直接退出软件
- 安卓下载完成后自动保存到公共目录 `内部存储/Music/MyMusic`，文件管理里直接可见；旧版已下载文件首次打开下载页自动补存
- 界面全面重做：深色渐变玻璃质感，移动端悬浮底栏与迷你播放条、底部弹窗，歌曲 / 歌单 / 下载 / 账号改为卡片式布局，桌面端同步更新
- 下载列表显示实际保存位置，完成项可直接播放、查看位置或删除