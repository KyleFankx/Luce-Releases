# Luce · 更新日志

[返回下载页](README.md)　·　[全部发布](https://github.com/KyleFankx/Luce-Releases/releases)

## [1.6.0](https://github.com/KyleFankx/Luce-Releases/releases/tag/v1.6.0) · 2026-12-13

- 修复胶片带快速滚动时丢步、反向回弹和高 DPI 下自动跳回选中照片的问题。
- 「按星级分组」移到顶栏 HDR 右侧，保留 Ctrl+Shift+G。F5 提示改为「播放或暂停照片」。
- 设置 → 关于可开启自动更新。默认关闭，签名和文件校验通过后在正常退出时更新。
- 本版原创代码按 GPL-3.0-only 发布。[查看源码和构建说明](https://github.com/KyleFankx/Luce/tree/v1.6.0)

Rapid wheel input and reversals now scroll the filmstrip without snapping back. The toolbar has a rating stacks button. About offers opt-in verified updates. This release opens the original Luce code under GPLv3.

## [1.5.1](https://github.com/KyleFankx/Luce-Releases/releases/tag/v1.5.1)　·　2026-12-13

首次提供公开下载。看图、评分和照片处理功能与 1.5.0 一致。

- 便携版 EXE、安装包内的程序和 MSI 安装包均使用 KyleFankx 的 SHA-256 自签名。
- 提供公开证书和下载文件校验值。自签名证书默认不受 Windows 信任。

First public download. Both packages contain the same self-signed viewer. This release adds the public certificate and file hashes. Photo handling is unchanged.

## 1.5.0　·　2026-12-13

- 可追加多组照片和文件夹，底栏显示当前来源路径。
- 新增星级分组。按当前胶片带汇总并整组复制，保留已有 XMP。
- 预加载默认前后各 25 张，支持独立调整。慢速存储自动扩展为可选功能。
- 支持尼康、索尼、佳能与富士多种 RAW。可切换机内预览与原始解码。尼康 Z8 无损、HE、HE★ 均经过样片验证。
- 支持最多六张照片对比、联动缩放、独立直方图和自定义快捷键。

Introduced multi-folder browsing, rating stacks, adjustable preloading, camera RAW development, linked zoom and independent histograms for up to six photos.
