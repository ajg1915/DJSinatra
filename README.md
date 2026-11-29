# 🎙️ DJSinatra

Instrumental MP3 player for every device — TV, PC, tablet and phone. Songs play right in the app.
It's a website you can also **install as an app** (no app store needed), hosted free on GitHub Pages.

## What it does
- 🎵 Library of instrumentals — **MP3 only** (anything else is rejected), newest songs first
- 🎬 Videos — put an MP4 (or MOV / MKV / WEBM) in your songs folder and the app shows the video while it plays ("🎬 Hide video" keeps just the sound)
- 🏷 Categories — make your own (Christmas, Ballads…) and tag songs; saved on each device
- ▶ Built-in player with ⏮ ⏯ ⏭ and **■ Stop** (closes the player)
  - TV remote: **Back** stops and closes the player; play/pause, next, previous and stop keys work too
  - **▶ Play all** plays the current list (or category) from the top
- ⬇ Download any MP3
- ⤒ Upload MP3s from any device (saved on that device), or **Publish to GitHub** so every device gets them
- 📲 *Install app* button (Android, Chrome/Edge on PC; on iPhone: Share → Add to Home Screen)
- 📺 TV-remote friendly (arrow keys / D-pad move between songs)

## Put it on GitHub (one-time, ~5 minutes, all in the browser)
1. Sign in at **github.com** → **+** → **New repository** → name it `DJSinatra` → **Public** → **Create repository**.
2. Click **uploading an existing file**, then drag in **everything inside this `DJSinatra` folder**
   (`index.html`, `app.js`, `style.css`, `sw.js`, `manifest.webmanifest`, `tracks.json`, and the `icons`, `tools` folders) → **Commit changes**.
3. The `.github` folder is hidden from drag-and-drop on Windows, so create it by hand:
   **Add file → Create new file**, name it `.github/workflows/deploy.yml`, paste the contents of
   `.github/workflows/deploy.yml` from this folder → **Commit changes**.
4. **Settings → Pages → Build and deployment → Source: GitHub Actions**.
5. Upload your music: open the `tracks` folder on GitHub → **Add file → Upload files** → drag MP3s in
   (max 25 MB each, 100 files per upload) → **Commit**.
6. Wait ~1 minute (watch the **Actions** tab). Your app is live at
   **`https://<your-username>.github.io/DJSinatra/`** — open that link on your TV, PC, tablet and phone.

Every time you add MP3s to `tracks/`, the site rebuilds itself automatically.
Inside the app, **☁ Publish to GitHub** takes you straight to that upload page.

## ➕ Adding / removing songs
**On this PC (easiest):** put songs in the `instrumenatls` folder (or delete them), then double-click
**`Sync Songs.bat`** in that folder. It:
- converts WAV / M4A / MP4 / FLAC / AAC / OGG / WMA to 320k MP3 (needs FFmpeg: `winget install Gyan.FFmpeg`)
- videos are also uploaded as a video (shrunk to 720p only if needed to fit GitHub's 100 MB limit)
- adds new songs, asks before removing songs you deleted
- pulls in anything you uploaded on the GitHub website (copied into your folder)
- uploads to GitHub — website and TV app update in about a minute

**Fully automatic:** double-click **`Turn On Auto Sync.bat`** once. From then on, whenever you add or
delete songs in the folder, they upload by themselves about a minute later (a pop-up says when).
It restarts every time you sign in to Windows. `Turn Off Auto Sync.bat` stops it.
Log: `%LOCALAPPDATA%\DJSinatra\auto-sync.log`.

**From any device:** in the app tap **☁ Publish to GitHub** → drag in MP3s → *Commit changes*.

## 📺 Android app (APK) — Chromecast with Google TV, Android TV, Fire TV, phones
GitHub builds the APK automatically (see `.github/workflows/android.yml`). Newest version, always:
**https://github.com/ajg1915/DJSinatra/releases/latest/download/DJSinatra.apk**

Install on a **Chromecast with Google TV** (or Google TV Streamer):
1. Install the free **Downloader** app (by AFTVnews) from the store.
2. Turn on developer mode: **Settings → System → About → Android TV OS build** — click it 7 times.
3. **Settings → Apps → Security & restrictions → Unknown sources** → turn on **Downloader**.
4. Open Downloader, type the APK link above, download, and tap **Install**.
5. DJSinatra appears in your apps row. Pick a song → it plays in the app. Press **Back** on the remote to stop it.

**Auto-updates — you never reinstall:**
- **New songs:** the app loads the live website, so songs you add to `tracks/` show up on their own
  (when you reopen the app, and every 5 minutes while it's open).
- **New app versions:** on start-up the app checks GitHub Releases; if a newer APK exists it asks
  *"Update available → Install"*. The first time, Android asks you to allow installs from DJSinatra.

Every APK is signed with the permanent key in the `ANDROID_SIGNING` repo secret (kept outside this repo,
in `DJSinatra-signing-key`). Don't lose it — a different key means updates can't install over the old app.
(The original puck-style Chromecasts without a remote can't install apps — use the website and *Cast* instead.)

## Test it on this PC
```powershell
powershell -ExecutionPolicy Bypass -File tools\update-tracks.ps1   # rebuild the track list
powershell -ExecutionPolicy Bypass -File tools\serve.ps1           # then open http://localhost:8080
```

## ⚠️ About the music
A public GitHub repo/site lets **anyone** stream and download the files. Only publish instrumentals
you made or have the rights to share — commercial karaoke/backing tracks can get the repo taken down
under a DMCA notice. For a private library, keep the songs in the app's on-device upload instead.
