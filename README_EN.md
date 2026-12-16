<h1 align="center">TrayWall</h1>

<p align="center"><img src="TrayWall_rollout.gif" width="800"></p>

<p align="center">Wallpaper rotation, live wallpaper and taskbar styling — three things in one small tray tool</p>

<p align="center"><a href="README.md">简体中文</a> | <b>English</b></p>

It lives in the system tray. No network, no drivers, no changes to system settings — everything it does is written to its own config. The main program is 218 KB, plus a separate process that renders video.

<h2 align="center">Download</h2>

- Installer (GitHub): https://github.com/MSY-HQY/TrayWall/releases/download/v1.0.3/TrayWall_1.0.3_Setup.exe
  (You can also find it under **Releases** in the sidebar. Note that the green Code → Download ZIP gives you the docs and screenshots in this repo, not the installer.)
- Quark drive: https://pan.quark.cn/s/241268d8fc0d
- Baidu drive: https://pan.baidu.com/s/1fek4lFHaBlT1gpt6H8IN6Q?pwd=Tray (code: `Tray`)

The drives hold one folder per version and new builds get added to it, so these links stay valid. Open an issue if one stops working.

<h2 align="center">Install</h2>

With the installer (`TrayWall_1.0.3_Setup.exe`) just click through:

- The first page asks for a language — Chinese and English are both there
- It installs into the current user's directory, no admin rights needed
- After the install directory there's an extra page asking where to keep your **wallpapers** (defaults to your Documents folder). It creates a `wallpaper` folder there with `StatiWallpaper`, `LiveWallpaper` and `InteractiveWallpaper` inside, and writes that location into the config so the program picks it up on first start
- Desktop shortcut and run-at-startup are yours to tick

If this machine already has a TrayWall config, the installer leaves it alone (so it won't overwrite your settings) and only writes one on a fresh install. You can change the location any time from "Wallpaper sources" in the menu.

Don't want to install? Use the portable build: unzip anywhere, double-click `TrayWall.exe`, and create the wallpaper folders yourself.

<h2 align="center">Demo</h2>

<p align="center"><img src="demo.gif" width="720"></p>

<p align="center">Full version: <a href="demo.mp4">demo.mp4</a></p>

<h2 align="center">Screenshots</h2>

<p align="center"><img src="screenshots/desktop-1.jpg" width="720"></p>

<p align="center"><img src="screenshots/desktop-2.jpg" width="720"></p>

<p align="center"><img src="screenshots/desktop-3.jpg" width="720"></p>

<h2 align="center">What it does</h2>

**Static wallpaper rotation**

- Presets from 1 minute to 1 hour, or custom (`45s / 10m / 2h / 1d`; a plain number means minutes; 5 seconds minimum, 7 days maximum)
- Three orders: random, by import time, by file name
- "Don't switch" is a toggle — click once to pause rotation, click again to go back to your interval
- Crossfade or hard cut

**Live wallpaper**

- Video is rendered by a separate process; when a video ends it moves on to the next. You can also switch on a fixed interval, or never switch and just replay the current one
- On a switch the new frame covers the screen first and the old one fades out, so the static wallpaper underneath never shows through
- If the renderer crashes, the main program restarts it and keeps playing — your desktop icons and taskbar are unaffected
- Smart pause: fullscreen window, maximized window, on battery, screen locked, remote desktop — five conditions, each with its own checkbox. Tick one to enable detection; it pauses when hit and resumes when the condition goes away

**Interactive wallpaper (coming soon)**

- Not done yet: right now it only lists entries in the menu and opens them in your browser — that isn't a wallpaper yet

**Taskbar style**

- The taskbar is split into seven scenes: desktop, window open, maximized window, Start menu, search, task view, battery saver
- Each scene gets its own look (restore / opaque / transparent / acrylic) and its own accent colour, with hue, brightness and opacity adjustable
- The thin taskbar line can be kept or hidden
- Every 0.4 seconds it works out which scene you're in and switches the style when it changes

**Other**

- Double-click empty desktop to hide or show desktop icons (double-clicking an icon doesn't count)
- Chinese and English, three themes: light / dark / follow system
- The About window opens the user guide and checks for updates

<h2 align="center">How to use</h2>

1. Unzip anywhere and double-click `TrayWall.exe` (Windows SmartScreen will warn you the first time — the program isn't signed; click "More info → Run anyway").
2. Right-click the tray icon for the menu.
3. Put your wallpapers in the sub-folders under the root folder and pick the matching wallpaper mode in the menu:

| Mode | Folder | Recognised files |
|---|---|---|
| Static | `StatiWallpaper` | .jpg .jpeg .png .bmp |
| Live | `LiveWallpaper` | .mp4 .mkv .webm .avi .mov .m4v .flv .wmv .ts |
| Interactive (coming soon) | `InteractiveWallpaper` | not done yet |

The root folder defaults to your Pictures folder; change `folder=` in `%AppData%\TrayWall\config.txt`.

The full guide is [使用说明.pdf](使用说明.pdf) — bilingual, 21 chapters.

<h2 align="center">FAQ</h2>

- **Taskbar style doesn't change**: the injected component lives inside Explorer; restart Explorer or sign out and back in.
- **Live wallpaper doesn't play**: check the video is in `LiveWallpaper`, the extension is right, and the file isn't 0 bytes.
- **Smart pause does nothing**: it only governs live wallpaper, only looks at the focused window, and a windowed (non-fullscreen) window doesn't count.
- **Desktop icons are hidden and I can't find the way back**: double-click anywhere on the desktop.
- **"User guide" doesn't open**: `使用说明.pdf` isn't next to the exe.

<h2 align="center">Known limitations</h2>

- The program isn't signed
- Taskbar styling works by injecting a small piece of our own code into Explorer; a major Windows update may break it, and some antivirus tools block it
- The table inside the injected component has no lock: the visual-tree callback thread adds and removes entries while the 500 ms timer thread walks it, and if the two collide the table can be corrupted — and what crashes is explorer.exe (your whole desktop and taskbar). **Not fixed yet**; planned as its own round
- After you quit, that injected code stays in Explorer (reading the style file every 0.5 s). The program writes the restore style on exit so the taskbar goes back to normal; to get rid of it completely, restart Explorer or sign out and back in
- Multi-monitor only handles the primary screen: a fullscreen window on a secondary screen won't trigger smart pause, and wallpaper switches there are a hard cut
- Live wallpaper costs GPU and battery; better on mains power
- Smart pause's screen-lock detection relies on system events, so if the screen was already locked when the program started, that one doesn't count

<h2 align="center">Source</h2>

https://github.com/MSY-HQY/TrayWall-src

<h2 align="center">Why we built it</h2>

Because commercial wallpaper apps drag along a huge bundled ecosystem, with junk running in the background — and because Windows' own wallpaper rotation is so poor.

<h2 align="center">Credits</h2>

- **HQY-MSY** (HaiQinYan) — co-creator.

<h2 align="center">License</h2>

Copyright © 2026 **MSY-HQY** (MarkSimon) and **HQY-MSY** (HaiQinYan).

GPL-3.0, see [LICENSE](LICENSE).

The renderer uses libmpv under the LGPL; the licence texts are in `第三方许可/`.
