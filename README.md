# Quasar Video Downloader

A Windows app by **Tech Random** for saving videos, MP3 audio and thumbnails from YouTube, TikTok, Facebook, Instagram and X.

[Windows releases](https://github.com/sannarunreasey/quasar-releases/releases) · [Tech Random on Telegram](https://t.me/techrandomkh)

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

When a Windows build is available, download the **Windows x64 ZIP** from [Releases](https://github.com/sannarunreasey/quasar-releases/releases). Extract the entire ZIP and keep the `tools` folder beside `QuasarVideoDownloader.exe`. Run the executable to start.

Quasar checks for new stable releases at startup. You can also select **Settings → About & updates → Check for updates**. Follow the release link, download the new ZIP and close Quasar before replacing the old version.

This repository hosts release information and downloads. GitHub’s automatically generated source archives do not contain the Windows application.

Only download content you own or have permission to save.
