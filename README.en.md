<h1 align="center">Luce</h1>

<p align="center"><strong>A keyboard-first photo viewer for culling bursts on Windows</strong></p>

<p align="center"><a href="https://github.com/KyleFankx/Luce-Releases/releases/download/v1.8.3/Luce-1.8.3-x64.msi">Installer · MSI</a>　·　<a href="https://github.com/KyleFankx/Luce-Releases/releases/download/v1.8.3/Luce.exe">Portable · EXE</a>　·　<a href="https://github.com/KyleFankx/Luce-Releases/releases/tag/v1.8.3">What’s new</a>　·　<a href="https://github.com/KyleFankx/Luce">Source</a>　·　<a href="README.md">简体中文</a></p>

<p align="center"><sub>v1.8.3　 /　 Windows 10 &amp; 11 x64　 /　 .NET Framework 4.8　 /　 Simplified Chinese interface</sub></p>

Choose the **installer** (12.0 MiB) for a Start menu shortcut, or the **portable app** (20.6 MiB) to try Luce without installing it. Both have the same features.

![The selected frame, a pedestrian with a red umbrella, above the filmstrip](screens/viewer.png)

## Pick a frame from a burst

**Browse in sequence.** Drag folders into one filmstrip, sorted naturally by folder and filename. Use the arrow keys to move through a burst. The current image, filename and rating stay together until the next frame is ready. Extra presses during a wait are ignored. Release a held key to stop, or press Esc to cancel a single pending step.

| Compare the details | Copy your picks |
| :--- | :--- |
| ![Three frames side by side as a pedestrian steps into the light, each with its own histogram](screens/compare.png) | ![The current filmstrip grouped into one five-star pick and two four-star alternatives](screens/ratings.png) |
| **Ctrl-click** thumbnails to compare up to six frames. Scroll to zoom one, or hold **Ctrl** and scroll to inspect the same spot across all frames. | Press **1–5** to rate or **0** to clear. Open rating stacks with **Ctrl+Shift+G** and drag a stack into a folder to copy the files and their XMP sidecars. |

**One exposure, one frame.** Enable JPG + RAW pairing under Settings → Preview. Luce pairs one JPEG and one RAW with the same stem in the same folder by default. Enable cross-folder pairing for separate cards. Local pairs take priority and only unique matches across the open list qualify. Browse JPEGs first and press `Ctrl+J` to switch to RAW or back. Pairing preserves existing ratings. A new rating updates JPEG metadata and the RAW sidecar together.

**Choose which files to copy.** Open rating stacks with `Ctrl+Shift+G` and select both formats, JPEG only or RAW only. Pairs use the JPEG rating. Drag a stack to include existing RAW sidecars, or drag a pair directly for photos only. Confirm Clear to reset the entire stack, including both members of each pair. Delete affects only the displayed file.

**Choose your installation folder.** Double-click the MSI and select 更改 on the destination page. Choose a writable folder dedicated to Luce. The installer waits for you to click 完成 after success.


## Getting started

- **Add photos.** Use `Ctrl+A` for files and `Ctrl+Shift+A` for folders. Press `G` to toggle histograms, `Shift+G` to cycle channels or `F1` to customize shortcuts.
- **Preloading.** Tune file reads and full-resolution decoding separately in Settings → Preview. Each defaults to 25 photos on either side, adjustable from 0 to 100. Settings shows how many images are ready and what limits the window.
- **Cache budget.** Set a limit in GiB or use 0 for automatic sizing. Visible frames take priority. Decoder scratch buffers, thumbnails and the interface need additional memory.
- **Filmstrip and metadata.** Drag the top edge to resize thumbnails. Double-click to reset. The footer shows capture time, focal length, aperture, shutter speed and ISO when available.
- **Camera access.** Open a USB camera under This PC for read-only browsing. Use a card reader to rate or drag out files.
- **Check RAW files.** Luce supports a range of Nikon, Sony, Canon and Fujifilm cameras. It prefers sensor data and labels embedded previews when used. Press `Ctrl+R` to switch when both are available. Display colors follow the monitor ICC profile.
- **Lens correction.** Enabled by default under **设置 → 预览 → RAW 镜头配置文件校正**. Luce uses supported distortion and vignetting data embedded in NEF, ARW, RAF and some DNG files. Each correction is applied independently. Press `I` to check the current frame. The original file, JPEGs and in-camera previews are untouched.
- **Ratings write to disk.** JPEG metadata changes preserve the compressed image data. RAW files use a same-stem `.xmp`. Other formats append `.xmp` to the full filename. Back up important files. When names collide across folders, check that RAW files and sidecars stay paired.
- **JPEG export.** Press `Ctrl+S` to save an sRGB copy at the original dimensions, with adjustable quality and an optional size limit. Shooting metadata is stripped. RAW files are excluded.
- **Optional AI review.** Everyday photo review stays local. Only after confirmation does Luce send the instructions and JPEG previews to the selected provider. Previews omit shooting metadata and measure at most 1536 pixels on the long edge. RAW files use embedded previews only. Visible content can still be sensitive. Provider fees may apply.

<details>
<summary>Preview settings · Chinese interface</summary>

![Preview settings · Chinese interface](screens/preferences.png)

</details>

## Installation and updates

Uninstall the MSI through Windows Settings. Keep the portable app in a writable folder. Both store preferences in your user profile.

In 1.8.3, **设置 → 关于 → 自动检查更新** (Settings → About → Check for updates) is off by default. If enabled, Luce checks GitHub at startup. Click the red dot by Settings to open the release page and choose a download. Earlier versions with automatic updates enabled may still download this upgrade.

KyleFankx signs these builds with a self-signed certificate. Windows may warn or block execution. Check the [file hashes](https://github.com/KyleFankx/Luce-Releases/releases/download/v1.8.3/SHA256SUMS.txt) and [certificate fingerprint](https://github.com/KyleFankx/Luce/blob/v1.8.3/docs/Build.md#signing). You do not need to install the certificate.

<details>
<summary>Verify your download</summary>

In PowerShell, run the command for your download and compare the result with its entry in SHA256SUMS.txt.

```powershell
Get-FileHash .\Luce-1.8.3-x64.msi
Get-FileHash .\Luce.exe
```

</details>

[Download the matching source](https://github.com/KyleFankx/Luce-Releases/releases/download/v1.8.3/Luce-1.8.3-source.zip) for the app and build scripts. GitHub’s automatic source archives for this downloads repository contain only documentation, licenses and screenshots.

---

[Changelog](CHANGELOG.md)　·　[Shortcuts](https://github.com/KyleFankx/Luce/blob/v1.8.3/docs/Shortcuts.md)　·　[Build](https://github.com/KyleFankx/Luce/blob/v1.8.3/docs/Build.md)　·　[Testing and limitations](https://github.com/KyleFankx/Luce/blob/v1.8.3/docs/QA.md)　·　[Third-party notices](THIRD_PARTY.md)　·　[GPL-3.0-only](LICENSE)

© 2026 KyleFankx · Original Luce code since 1.6.0 is available under GPLv3 without warranty. Third-party components retain their own licenses.
