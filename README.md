# MyMusic 下载仓库

**MyMusic** 是一个只做音乐搜索、播放与无损下载的软件：Windows 桌面版 + Android 下载版。本仓库只放**安装包与更新清单**，源码仓库为私有。

## 下载

到 [Releases](../../releases/latest) 下载最新版（v2.1.0）：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows 10/11 x64 | `MyMusic-<版本>-win64.exe` | 免安装单文件，双击运行（需要系统自带 WebView2 Runtime） |
| Android 8.0+ arm64 | `MyMusic-<版本>-arm64.apk` | 下载优先版：搜索 / 歌单 / 下载 / 账号，点歌即下载 |
| 校验 | `SHA256SUMS-<版本>.txt` | `certutil -hashfile <文件> SHA256` 对照 |

直链（v2.1.0）：
- Windows：`https://github.com/sad13147/MyMusic-Download/releases/download/v2.1.0/MyMusic-2.1.0-win64.exe`（镜像：`https://gitee.com/sad13147/MyMusic-Download/releases/download/v2.1.0/MyMusic-2.1.0-win64.exe`）
- Android：`https://github.com/sad13147/MyMusic-Download/releases/download/v2.1.0/MyMusic-2.1.0-arm64.apk`（镜像：`https://gitee.com/sad13147/MyMusic-Download/releases/download/v2.1.0/MyMusic-2.1.0-arm64.apk`）

## 更新清单

- `https://gitee.com/sad13147/MyMusic-Download/raw/main/update/manifest.json`
- `https://raw.githubusercontent.com/sad13147/MyMusic-Download/main/update/manifest.json`

清单里的 `assets` 给出文件名、下载地址（Gitee 优先、GitHub 兜底）、SHA-256 与字节数。
