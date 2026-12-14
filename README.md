# Quasar Video Downloader

A Windows app by **Tech Random** for saving videos, MP3 audio and thumbnails from YouTube, TikTok, Facebook, Instagram and X.

[Download Windows x64 installer](https://github.com/sannarunreasey/quasar-releases/releases/download/v2.2.0/QuasarVideoDownloader-2.2.0-win-x64.msi) · [Windows releases](https://github.com/sannarunreasey/quasar-releases/releases) · [Tech Random on Telegram](https://t.me/techrandomkh)

## Save your first video

1. Copy a video link and select **Paste**. Check the thumbnail, title, channel and duration.
2. Choose **Best**, **1080p**, **720p** or **MP3**. The available quality depends on the source.
3. Select **Change** to pick a folder, then **Download**. Quasar saves a JPEG thumbnail alongside the file when available.
4. When the download finishes, choose **Play** or **Open folder**.

## Screenshots

| Preview and quality selection | Progress, speed and time remaining |
| :---: | :---: |
| <img src="screenshots/ready.png" width="320" alt="Preview of a sample video with 1080p selected"> | <img src="screenshots/downloading.png" width="320" alt="Download at 62 percent with Add to queue and Cancel controls"> |
| **Download queue and recent results** | **Theme and sign-in settings** |
| <img src="screenshots/queue.png" width="320" alt="Active download, two waiting items and a completed video"> | <img src="screenshots/settings.png" width="320" alt="Light theme, auto-paste and per-site sign-in options"> |

*Screenshots use sample videos and settings. Select an image to view it at full size.*

## Manage multiple downloads

While a download runs, paste another link, choose its quality and folder, then select **Add to queue**. Quasar processes one item at a time. Each item keeps its own settings.

- Open **Queue** to remove a waiting item or review the last 20 results. Closing Quasar clears the queue.
- **Cancel** stops the active download. The next item starts automatically, even if the previous one failed.
- Quasar keeps unfinished files in a temporary folder and numbers new copies when a filename is already taken.

## Settings and tools

| Control | What it does |
| --- | --- |
| **Theme** | Follow Windows or choose Light or Dark. |
| **Auto-paste copied links** | Fill the link box with a supported link when you return to Quasar. |
| **Open folder when done** | Show the saved file in File Explorer. |
| **Sign-in cookies** | For videos you have permission to access, select a browser or import a cookies.txt or JSON export for that site. Keep cookie files private. |
| **Download engine → Update** | Update yt-dlp separately when a website changes. |
| **About & updates** | Check the installed version, look for a newer release, contact Tech Random or scan the optional ABA donation QR. |

## Install or update

1. [Download Quasar 2.2.0 for Windows x64](https://github.com/sannarunreasey/quasar-releases/releases/download/v2.2.0/QuasarVideoDownloader-2.2.0-win-x64.msi) and close any running copy of Quasar.
2. Run the MSI. It installs Quasar, yt-dlp, FFmpeg and Deno for your Windows account.
3. Open **Quasar Video Downloader** from the Start menu.

The installer is unsigned, so Windows may show an unknown-publisher warning. A [SHA-256 checksum](https://github.com/sannarunreasey/quasar-releases/releases/download/v2.2.0/QuasarVideoDownloader-2.2.0-win-x64.msi.sha256) is available for file verification.

Quasar checks for stable releases at startup. You can also open **Settings → About & updates → Check for updates**. To upgrade, close Quasar and run the latest MSI.

This repository hosts release information and downloads. GitHub’s automatically generated source archives do not contain the Windows application.

Only download content you own or have permission to save.
