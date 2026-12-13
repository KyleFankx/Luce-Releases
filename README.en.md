# Luce

**A Windows photo viewer for culling bursts**　·　[简体中文](README.md)　·　[Changes](CHANGELOG.md)

Step through a shoot, zoom in on similar frames, then drag a stack of keepers into your delivery folder.

**[Download portable EXE · 20.5 MiB](https://github.com/KyleFankx/Luce-Releases/releases/download/v1.6.0/Luce.exe)**　·　**[Get the MSI installer · 11.7 MiB](https://github.com/KyleFankx/Luce-Releases/releases/download/v1.6.0/Luce-1.6.0-x64.msi)**

Version 1.6.0 · Windows 10/11 x64 · .NET Framework 4.8 · Simplified Chinese interface

Choose one file. The EXE runs directly. The per-user MSI adds a Start menu entry. Both contain the same signed viewer. [Latest release](https://github.com/KyleFankx/Luce-Releases/releases/latest) · [SHA-256 checksums](https://github.com/KyleFankx/Luce-Releases/releases/download/v1.6.0/SHA256SUMS.txt)

![Single image with filmstrip, rating and RGB histogram](screens/viewer.png)

## First pass

1. Drop files or folders together. Add more files with `Ctrl+A` or folders with `Ctrl+Shift+A`. Hover over the folder in the status bar for its full path.
2. Step with `←` and `→`. Rate with `1–5` or clear with `0`. The frame stays put after a rating. Luce preloads 25 previews on either side by default. Set each side to 0–100 in [preferences](screens/preferences.png).
3. Hold `Ctrl` and click thumbnails to compare up to six photos. Scroll over one image to zoom it, or hold `Ctrl` while scrolling to zoom together. `G` toggles histograms and `Shift+G` cycles channels.
4. Click the layers icon next to HDR or press `Ctrl+Shift+G` to group the current filmstrip by rating. Drag a stack to Explorer to copy the photos and their existing sidecars. Keep both copies if filenames collide and check RAW/XMP pairing.

![Three frames in the comparison view](screens/compare.png)

**Back up originals before rating.** JPEG ratings update file metadata. RAW ratings use a same-stem XMP sidecar. The rating panel includes existing ratings on the current files.

![Drag a rating stack into a folder to copy it](screens/ratings.png)

## Preview and privacy

Nikon NEF/NRW, Sony ARW, Canon CR2/CR3 and Fujifilm RAF use camera previews first. `Ctrl+R` switches to RAW development. Results can differ from camera styles. Luce supports monitor ICC conversion and manual source color spaces. `F1` opens shortcuts.

Browsing is local. `Ctrl+S` exports full-dimension JPEG copies without shooting metadata. RAW files are excluded from compression. Starting optional AI review sends compressed previews and your instructions to your chosen service.

**Settings → About → Auto-update** is off by default. When enabled, Luce checks GitHub at launch, downloads a newer stable build, verifies the signed manifest and package hash, and applies it on normal exit. Switching it off discards a pending update. No pictures, file paths or AI credentials are sent to check for updates.

## Before running

KyleFankx self-signed the EXE and MSI. Windows may warn or block execution because this certificate is not publicly trusted. Check the file hash against the [checksum list](https://github.com/KyleFankx/Luce-Releases/releases/download/v1.6.0/SHA256SUMS.txt) and confirm the source. Keep security protections enabled. The [public certificate](https://github.com/KyleFankx/Luce-Releases/releases/download/v1.6.0/Luce.cer) is for inspection only.

[Application source](https://github.com/KyleFankx/Luce/tree/v1.6.0) · [Build instructions](https://github.com/KyleFankx/Luce/blob/v1.6.0/docs/Build.md). This download site's automatic archives contain the download site's documentation, license and screenshots. Choose EXE or MSI to run Luce.

[GPL-3.0-only](LICENSE) · [Third-party notices](THIRD_PARTY.md)
