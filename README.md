# Luce

**为连拍选片设计的 Windows 看图工具**　·　[English](README.en.md)　·　[更新日志](CHANGELOG.md)

导入几张存储卡里的照片，用方向键快速翻片，放大比较相邻帧。选好后，直接把五星照片整沓拖到交片文件夹。

### 下载 Luce 1.6.0

Windows 10 / 11 x64　·　简体中文　·　.NET Framework 4.8　·　2026 年 12 月 13 日

| 选择一种即可 | 大小 | 适合 |
| --- | ---: | --- |
| **[便携版 · Luce.exe](https://github.com/KyleFankx/Luce-Releases/releases/download/v1.6.0/Luce.exe)** | 20.5 MiB | 首次试用，下载后直接运行 |
| **[安装版 · Luce-1.6.0-x64.msi](https://github.com/KyleFankx/Luce-Releases/releases/download/v1.6.0/Luce-1.6.0-x64.msi)** | 11.7 MiB | 日常使用，在开始菜单添加入口，可从系统设置卸载 |

[查看最新发布](https://github.com/KyleFankx/Luce-Releases/releases/latest)　·　[文件校验值](https://github.com/KyleFankx/Luce-Releases/releases/download/v1.6.0/SHA256SUMS.txt)　·　[签名说明](#下载校验)

![Luce 看图界面，带有胶片带、星级与 RGB 直方图](screens/viewer.png)

## 从一组连拍里挑出一张

**打开照片。** 将照片或多个文件夹拖入窗口。打开单张时会列出同目录的照片。`Ctrl+A` 追加照片，`Ctrl+Shift+A` 追加文件夹。底栏显示当前文件夹，悬停可看完整路径。

**快速翻片。** 用 `←` 和 `→` 浏览，`1–5` 打星，`0` 清除。打分后停在当前画面。默认前后各预载 25 张，两个方向都可以在设置中调整到 0–100 张。

**对比细节。** 按住 `Ctrl` 点击缩略图，最多对比 6 张。滚轮放大单张，`Ctrl` 加滚轮联动缩放。每张都有独立直方图，按 `G` 显隐，`Shift+G` 切换通道。

![三张连拍并排比较，可分别检查构图、曝光和细节](screens/compare.png)

**复制入选照片。** 点击顶栏 HDR 右侧的叠层图标，或按 `Ctrl+Shift+G` 按星级分组，仅统计当前胶片带，包含照片已有的星级。把一组拖到资源管理器的文件夹即可复制，原片仍留在原处。来自不同文件夹的同名照片，请核对复制后的文件与 XMP 配对。

![按星级分组，将入选照片整组拖出](screens/ratings.png)

> **首次使用建议先试几张副本。** JPG 打星会更新原文件元数据，保留压缩图像数据。RAW 打星写入同名 `.xmp` 文件。已有的评分旁车文件会随照片一起复制。

## 预览与设置

- **RAW**　支持尼康 NEF / NRW、索尼 ARW、佳能 CR2 / CR3 和富士 RAF。优先显示机内预览，按 `Ctrl+R` 可解码当前原始数据。相机风格和其他编辑器的渲染效果可能不同。
- **色彩**　默认自动识别 ICC / EXIF，按显示器配置转换。可选择 sRGB、Adobe RGB、Display P3、ProPhoto RGB、Rec. 709 和 Rec. 2020。
- **快捷键**　`F1` 自定义键盘与鼠标，`I` 查看照片信息，`F11` 全屏，`Esc` 退出全屏。
- **压缩导出**　`Ctrl+S` 导出同像素尺寸的 JPEG 副本，可指定质量和大小上限。导出会去掉拍摄信息，RAW 不参与压缩。
- **可选 AI 审片**　普通看图在本地进行。只有主动开始审片时，才会把压缩预览和审片要求发送给你配置的服务。请先确认照片适合发送。

<details>
<summary>查看预览设置截图</summary>

![预览设置，包含色彩空间与前后预加载张数](screens/preferences.png)

</details>

**设置 → 关于 → 自动更新** 默认关闭。开启后，Luce 在启动时从 GitHub 检查稳定版，在后台下载并验证签名清单和包的 SHA-256。正常退出时应用已验证的更新。关闭开关会取消当前更新。检查更新不发送照片、路径或 AI 密钥。

## 下载校验

本版由 **KyleFankx** 自签名。Windows 默认不信任这张证书，可能提示未知发布者或阻止运行。请核实下载来源，保留系统安全防护。[公开证书](https://github.com/KyleFankx/Luce-Releases/releases/download/v1.6.0/Luce.cer)仅供核对，无需安装。

在下载文件夹打开 PowerShell，运行对应命令，将结果与 [SHA256SUMS.txt](https://github.com/KyleFankx/Luce-Releases/releases/download/v1.6.0/SHA256SUMS.txt) 中同名文件的值核对。

```powershell
Get-FileHash .\Luce.exe
Get-FileHash .\Luce-1.6.0-x64.msi
```

[本版完整源码](https://github.com/KyleFankx/Luce/tree/v1.6.0) · [构建说明](https://github.com/KyleFankx/Luce/blob/v1.6.0/docs/Build.md)。本版原创代码按 GPLv3 开源。GitHub 自动生成的 **Source code** 压缩包只含本页文档、许可和截图。下载软件请选择上方的 EXE 或 MSI。

[GPL-3.0-only](LICENSE)　·　[第三方组件和字体](THIRD_PARTY.md)　·　[历史版本](https://github.com/KyleFankx/Luce-Releases/releases)
