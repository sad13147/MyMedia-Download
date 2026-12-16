# MyMusic 下载仓库

**MyMusic** 是一个只做音乐搜索、播放与无损下载的桌面软件（Windows 为主）。本仓库只放**安装包与更新清单**，源码仓库为私有。

## 下载

到 [Releases](../../releases/latest) 下载最新版：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows 10/11 x64 | `MyMusic-<版本>-win64.exe` | 免安装单文件，双击运行（需要系统自带 WebView2 Runtime） |
| 校验 | `SHA256SUMS-<版本>.txt` | `certutil -hashfile <文件> SHA256` 对照 |

Android 端（仅下载音乐的精简版）尚未发布。

## 更新清单

- `https://gitee.com/sad13147/MyMusic-Download/raw/main/update/manifest.json`
- `https://raw.githubusercontent.com/sad13147/MyMusic-Download/main/update/manifest.json`

清单里的 `assets` 给出文件名、下载地址（Gitee 优先、GitHub 兜底）、SHA-256 与字节数。
