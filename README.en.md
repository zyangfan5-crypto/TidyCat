<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<h1 align="center"><img src="assets/tidycat.png" width="104" alt=""><br>TidyCat</h1>

<p align="center">
  <strong>Let a little cat tidy your Mac desktop.</strong><br>
  Select a few files and click the cat. It rides out on a robot vacuum and gathers them into a new folder on your desktop.
</p>

<p align="center">
  <a href="https://github.com/zyangfan5-crypto/TidyCat/releases/download/v0.1.9-beta/TidyCat-Preview.dmg"><img src="assets/download-en.png" width="248" alt="Download TidyCat v0.1.9 Beta for macOS"></a><br>
  macOS 14 or later · Apple silicon and Intel · <a href="https://github.com/zyangfan5-crypto/TidyCat/releases/tag/v0.1.9-beta">v0.1.9 Beta</a>
</p>

<p align="center">This beta has not been notarized by Apple. macOS may block it from opening. Keep your security settings in place.</p>

<p align="center">
  <img src="assets/TidyCat.gif" width="960" alt="The cat rolls down from the top of the screen and collects a song, a note and a photo. The folder at the lower left lights up with each delivery."><br>
  <em>Sped-up preview of the original TidyCat animation on a simulated desktop.</em>
</p>

## What’s new in 0.1.9

- **Launch at login** (登录时自动启动). Open TidyCat from Applications and enable this in the paw menu. No files move at login.
- **Notch alignment** (校准刘海位置). Preview the rounded tray and adjust its width and horizontal position for your display.
- **Permissions** (使用说明与权限). Check the running app’s path and Accessibility status. This ad hoc signed beta may need permission again after an update.

## Meet the cat

1. Open `TidyCat-Preview.dmg` and drag TidyCat into Applications. Eject the disk, then launch TidyCat from Applications.
2. Choose **先试动画** (Preview animation). The demo needs no permissions and moves no files. To replay it, click the paw in the menu bar.
3. Hover over the little capsule at the bottom of your main display for two seconds. You might catch a wink, a smile or a pair of heart eyes.

## Try your first cleanup

Start with two disposable files. To move files, TidyCat needs Accessibility permission to read your Finder selection and icon positions. Enable it in System Settings → Privacy & Security → Accessibility, then allow Desktop access when prompted.

1. Select both files on the desktop of your main display. Expand any stacks first.
2. Hover over the capsule. When you see **整理 2 项** (Tidy 2 items), click the cat. Choose **移入文件夹** (Move to folder) to confirm the first time. Subsequent clicks start moving files immediately.
3. Click the menu bar paw and choose **打开最近的整理文件夹** (Open latest folder) or **撤销上次整理** (Undo last cleanup) to move the files back.

Each batch gets a separate desktop folder, starting with `TidyCat 整理`, then `TidyCat 整理 2`, and so on. With six or more items, the cat reaches out less often and lets the vacuum sweep up some files as it passes.

## What happens to my files?

- **TidyCat moves the originals.** Regular folders move with all their contents. Keep the collection folders even if you uninstall TidyCat. If your Desktop syncs with iCloud, moves can sync to other devices.
- **You can stop mid-cleanup.** Click the stop icon in the menu bar. Files already moved stay in the new folder.
- **Undo covers the most recent batch that moved files.** The empty folder stays behind. If a name is taken or a file’s identity has changed, TidyCat skips it to avoid overwriting another file.
- **Only verified selections move.** TidyCat skips hidden items, volumes, app bundles, aliases, symbolic links and previous collection folders.

TidyCat works locally without an account. The undo record at `~/Library/Application Support/TidyCat/last.json` contains file names and identifiers for the most recent batch.

## Feedback and credits

[Report an issue](https://github.com/zyangfan5-crypto/TidyCat/issues/new) with your macOS version, chip type and steps to reproduce the problem. Hide personal file names in screenshots.

TidyCat adapts the Finder Accessibility code and motion design from [Tidybo v0.1](https://github.com/astapable/tidybo). The upstream project uses the [PolyForm Noncommercial 1.0.0 license](LICENSE.md).

Required Notice: Copyright (c) 2026 astapable (https://github.com/astapable/tidybo)
