# Luce · 更新日志

[返回下载页](README.md)　·　[全部发布](https://github.com/KyleFankx/Luce-Releases/releases)

## [1.8.3](https://github.com/KyleFankx/Luce-Releases/releases/tag/v1.8.3) · 2027-01-02

**跨文件夹配对**　在「设置 → 预览」开启「合并同名 JPG 和 RAW」及「允许跨文件夹配对」，再加入两个文件夹。同目录优先，跨目录只配对列表中同名 JPG 和 RAW 各一份的照片。确认胶片带显示 J+R 后，打星同步写入两份。按 `Ctrl+Shift+G` 选择「合并拖出」即可一起复制。

**按星级清零**　在星级分组中点击「清零」，确认后清除这一组的评分。配对照片按 JPG 星级归组，清零同时更新 JPG 和 RAW 的 XMP，即使拖出格式选了单一格式。此操作无法撤销。

**Cross-folder pairing** is opt-in under Settings → Preview. Same-folder matches take priority. Only unique JPEG and RAW names pair across folders. Check for J+R before rating or copying both files.

**Clear a rating stack** after confirmation. Pairs are grouped by JPEG rating. Clearing affects both members regardless of the copy filter and cannot be undone.

## [1.8.2](https://github.com/KyleFankx/Luce-Releases/releases/tag/v1.8.2) · 2026-12-27

**同一张照片，只翻一次**　在「设置 → 预览」开启「合并同名 JPG 和 RAW」。同一文件夹内唯一对应的一对原片共用一个位置。先看 JPG，需要看 RAW 时按 `Ctrl+J`，再按返回。两张原有评分不同也不会自动改写。按数字键打星时，Luce 同步更新 JPG 元数据和 RAW 的 XMP。

**选好再拖出**　按 `Ctrl+Shift+G`，选择「合并拖出」「仅 JPG」或「仅 RAW」。配对照片按 JPG 的星级归组，拖动整组会把已有的 RAW 评分文件一起带走。直接拖动配对照片也遵循格式选择，只复制照片。删除仅作用于当前显示的文件。

**安装位置可选**　双击 MSI，在「目标文件夹」点击「更改」，选择有写入权限的专用目录。安装成功后，向导会等待你点击「完成」。

JPEG-first paired culling, linked ratings, selective drag-out and a Chinese installer with a folder picker and explicit completion.

## [1.8.1](https://github.com/KyleFankx/Luce-Releases/releases/tag/v1.8.1) · 2026-12-23

- 默认用 RAW 内嵌数据校正畸变、暗角。可在「设置 → 预览」关闭，照片信息列出实际应用项。缺失或不支持的项目会跳过，直方图随渲染结果更新。
- 等图时忽略追加的方向键输入，松开长按即停。预加载、预渲染默认前后各 25 张，可设置缓存上限。资源充足时并行解码两张 RAW。
- 拖动胶片带上沿调整尺寸，双击复位。底栏增加拍摄时间和曝光参数。
- 新版仅检查并提示更新，点击红点前往 GitHub 手动下载。保留旧客户端读取的签名更新清单。

Embedded RAW lens correction is on by default. View the applied corrections with **I**, or disable them in Settings → Preview. The viewer now drops repeated input during waits, supports a cache budget and parallel RAW decoding, and adds a resizable filmstrip and exposure readout. Updates are notification-only in this build.

[验收与限制 · Tests and limitations](https://github.com/KyleFankx/Luce/blob/v1.8.1/docs/QA.md)

## [1.7.5](https://github.com/KyleFankx/Luce-Releases/releases/tag/v1.7.5) · 2026-12-20

- 在单图和对比视图中，可将适屏照片直接拖到桌面、文件夹或支持文件拖放的软件。拖到文件夹时复制原文件，原片留在原处。
- 放大后仍可拖动画面平移。直接拖动底部缩略图即可复制原片，保留当前缩放比例。
- 单张拖出只包含照片文件。需要一起复制 XMP 时请拖动星级分组。直连相机只读，拖出文件请使用读卡器。

Drag an original file from the main view, a comparison pane or the filmstrip. When zoomed in, drag the image to pan and the thumbnail to copy. A single drag sends just the photo. Rating stacks still include XMP sidecars.

## [1.7.4](https://github.com/KyleFankx/Luce-Releases/releases/tag/v1.7.4) · 2026-12-17

- **逐张翻片**　下一张解码完成再切换，当前画面和星级同步保留。修复快速换向时漏片和暂停播放后仍前进的问题。按 `Esc` 可取消等待，停在当前照片。
- **原图预渲染**　文件预加载与原图解码可分别设置，默认前后各 25 张。只有翻到相邻照片、等待超过约 450 毫秒时才显示细加载条。
- **相机与 RAW**　在「打开文件夹」或「添加文件夹」中选择「此电脑」下的相机目录，即可只读浏览。RAW 优先解码原始数据，使用机内预览时会标明来源。
- **色彩与评分**　优化大图 ICC 转换和 RAW、JPEG 混合浏览。修复多对象 XMP 可能读错星级的问题。批量应用 AI 建议前重新检查已有评分和拒片标记。

Luce now waits for the next full-resolution frame before advancing. Tune preloading and decoding separately, browse supported USB cameras read-only, and switch between RAW development and the camera preview. This release also improves ICC conversion for large photos and protects existing ratings and XMP rejection flags.

[全部修复记录](https://github.com/KyleFankx/Luce/blob/v1.7.4/CHANGELOG.md)　·　[测试与限制](https://github.com/KyleFankx/Luce/blob/v1.7.4/docs/QA.md)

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
