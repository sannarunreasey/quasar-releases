# Quasar Video Downloader

A Windows app by **Tech Random** for saving videos, MP3 audio and thumbnails from YouTube, TikTok, Facebook, Instagram and X.

[Download v2.4.0 for Windows x64](https://quasar-updates.sarunreasey.workers.dev/releases/QuasarVideoDownloader-2.4.0-win-x64.msi) · [Windows releases](https://github.com/sannarunreasey/quasar-releases/releases) · [Tech Random on Telegram](https://t.me/techrandomkh)

## Save your first video

1. Copy a video link and select **Paste**. Check the thumbnail, title, channel and duration.
2. Choose **Best**, **1080p**, **720p**, **MP3** or **LDPlayer MP4**. The available quality depends on the source.
3. Select **Change** to pick a folder, then **Download**. Quasar saves a JPEG thumbnail alongside the file when available.
4. When the download finishes, choose **Play** or **Open folder**.

## Screenshots from v2.4.0

| Larger controls for single videos | Scan results with Download All |
| :---: | :---: |
| <a href="screenshots/v2.4.0/ready.png"><img src="screenshots/v2.4.0/ready.png" width="320" alt="Main screen with larger Paste and Scan profile or playlist buttons"></a> | <a href="screenshots/v2.4.0/queue.png"><img src="screenshots/v2.4.0/queue.png" width="320" alt="Scan results with the full-width Download All button and larger Copy links and Discard buttons"></a> |

<a href="screenshots/v2.4.0/downloading.png"><img src="screenshots/v2.4.0/downloading.png" width="320" alt="Download in progress with larger Add to queue and Cancel all buttons"></a>

*Screenshots use demo data. Select an image to view it at full size.*

## Manage multiple downloads

1. Paste a supported profile, channel, or playlist link and select **Scan profile or playlist**.
2. Review the results. Select **Copy links** to keep the URLs or **Download All** to start the batch. Quasar saves the videos one at a time in a profile-named folder under your chosen destination.
3. Use **Cancel all** to stop the current download or scan and clear waiting videos. Completed files stay in your save folder.

While a download runs, you can still add individual links with **Add to queue**. Open **Queue** to remove a waiting item or view recent results. Closing Quasar clears the queue.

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

1. [Download the latest Windows x64 MSI](https://quasar-updates.sarunreasey.workers.dev/download) and close any running copy of Quasar.
2. Run the MSI. It installs Quasar, yt-dlp, FFmpeg and Deno for your Windows account.
3. Open **Quasar Video Downloader** from the Start menu.

The installer is unsigned, so Windows may show an unknown-publisher warning.

Quasar 2.3.0 and later check Cloudflare at startup. You can also open **Settings → About & updates → Check for updates**. Select **Download and install** to verify the MSI and open Windows Installer.

This repository hosts release notes. Cloudflare serves the current Windows installer.

Only download content you own or have permission to save.
