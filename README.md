# zimux

**A Linux terminal for Android, with a complete Ubuntu. No root needed.**

zimux is a modern terminal, built with Kotlin, Jetpack Compose and Material 3. It is a real one, so ordinary Linux programs such as `vim`,
`htop`, `tmux` and `apt` behave the way they do on a computer. Around the terminal are the tools to go with it: a file manager, editors, a
browser, a gallery and more, all in one app. No ads, no account, no analytics.

[![Latest release](https://img.shields.io/github/v/release/wahyu6070/zimux?label=download)](https://github.com/wahyu6070/zimux/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

<p align="center">
  <img src="screenshots/terminal.jpg" alt="Terminal running uname -a as root" width="24%">
  <img src="screenshots/ubuntu.png" alt="Ubuntu in a tab of the terminal" width="24%">
  <img src="screenshots/home.png" alt="Dashboard of the file manager" width="24%">
  <img src="screenshots/editor.png" alt="Code editor with a Python file" width="24%">
</p>

---

## Download

| Channel | What it is | Link |
|---|---|---|
| **Stable** | The one to use | [Latest release](https://github.com/wahyu6070/zimux/releases/latest) |
| **Dev** | A test build now and then, which may break. Look at its date: a newer stable release has all that is in it | [`zimux-dev.apk`](https://github.com/wahyu6070/zimux/releases/download/dev/zimux-dev.apk) |

One APK for all phones (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`), **Android 8.0 or newer**.

> The two channels are signed with different keys, so one doesn't install over the other. Switching means uninstalling first, and that deletes
> the Ubuntu in the app too.

---

## Terminals

When zimux opens for the first time, it asks which one you want. The others can be turned on in **Settings > Terminal**. They run side by side,
each on a screen of its own.

| | Root | |
| --- | :---: | --- |
| **Zix Terminal** | no | The phone's own shell, with many more commands. There at once, nothing to download. `su` gives you root if the phone has it |
| **Ubuntu Proot** | no | A complete Ubuntu 26.04 with `apt`. You are `root` in it, without touching the phone |
| **Ubuntu Chroot** | yes | The same as real root, with `/data` and the rest of the phone |

Not sure? Take **Ubuntu Proot**. It downloads about 35 MB once and takes a few minutes to unpack. Then:

```bash
apt update && apt install -y git python3 nano
```

The phone's storage is at `/sdcard` in all of them.

### In the terminal

- **Tabs**, each with a session of its own. Hold one to name, move or close it
- **The keys that a phone's keyboard lacks**: Esc, Ctrl, Alt, Tab, arrows, Home, End, PgUp and PgDn. They go on while you hold them, and can be turned off
- **Hand over files**: a key opens your pictures, videos and files. Pick one or many, edit pictures first, and paste their paths. Handy for tools that look at pictures
- **How the phone is doing**: processor, memory, swap, storage and how fast the internet is just now, at a tap
- Pinch to change the size of the text. Links can be tapped, and programs can notify you
- "Open root folder" shows the files of Ubuntu in the file manager
- `zix-open <file or link>` opens it on the phone
- In Zix Terminal: BusyBox, 7-Zip (`7zz`), GNU tar and cpio, xz, zstd and brotli

| Action | How |
| --- | --- |
| New tab | **+** beside the tabs |
| Stop a program | `CTRL`, then `C` |
| Put it aside, and go on with it | `CTRL`, then `Z`; `fg` |
| Copy and paste | hold a word in the terminal |
| Another tool | the squares at the top or among the keys |

---

## The other tools

| | |
|---|---|
| **File manager** | Tabs, search, renaming many files at once, a recycle bin, checksums. Copying, moving and extracting go on in the background. `Android/data` with root, Shizuku, or Android's own permission where it still gives it |
| **Archives** | Look into them like folders, and change what is in them. Extract ZIP, RAR, 7z, TAR, ISO and more, create most of them, ZIP and 7z with a password if you like |
| **Private folder** | Encrypted (AES-256), opened with a PIN, a pattern, a password or a fingerprint. [Cryptomator](https://cryptomator.org) opens it on a computer. Any folder can be made one |
| **Code editor** | Colors for many languages, completion, hints, minimap, format code |
| **Text editor** | For plain text, whatever it is written in, with the open files in tabs |
| **Browser** | Tabs, bookmarks, incognito, ad blocker, translate, desktop mode, view source, secure DNS |
| **Gallery, image editor, video player** | Crop, filters, brush, text, shapes and emoji. Set as wallpaper. Films with subtitles and an equalizer |
| **PDF and HTML viewer** | Documents and pages, without another app |

They all are in the switcher, so you go from one to the other as you like.

### Addons

Small APKs that add to the app. Install them from **Settings > Addons**, where each can be turned on and off:
[Debian](https://github.com/zixchiver/debian-zixchiver-addon) (for the terminal, beside Ubuntu), [Git](https://github.com/zixchiver/git-zixchiver-addon),
[SSH](https://github.com/zixchiver/ssh-zixchiver-addon) (the files of your servers), [USB](https://github.com/zixchiver/usb-zixchiver-addon) (NTFS, exFAT, FAT32 and EXT4 without root),
[Gofile](https://github.com/zixchiver/gofile-zixchiver-addon), [Apktool](https://github.com/zixchiver/apktool-zixchiver-addon), [Codecs](https://github.com/zixchiver/codecs-zixchiver-addon) (the sound of films that
many phones can't play), [eBook Reader](https://github.com/zixchiver/ebook-reader-zixchiver-addon), [SQLite Editor](https://github.com/zixchiver/sqlite-editor-zixchiver-addon),
[Font Viewer](https://github.com/zixchiver/font-viewer-zixchiver-addon) and [Markdown Viewer](https://github.com/zixchiver/markdown-viewer-zixchiver-addon). All of them: [zixchiver/addons](https://github.com/zixchiver/addons)

### Languages and looks

English and Indonesian, and nearly everything also in Arabic, Chinese, Japanese and Russian. Light and dark, and colors from the wallpaper on Android 12 and newer. All settings
can be exported to a file and imported again.

---

## Good to know

- **Uninstalling zimux deletes its Ubuntu.** Copy what matters to `/sdcard` first.
- **All files access** is for the file manager. The terminal works without it.
- **Root** is optional, with Magisk, KernelSU or APatch. Only Ubuntu Chroot needs it.
- Phones with a 32-bit x86 processor have no Ubuntu, as there is no image for them. Zix Terminal works there.

## ZIXchiver

[**ZIXchiver**](https://github.com/wahyu6070/zixchiver) is the sister app: the same tools, but it opens with the file manager. Settings and addons
work in both.

## Privacy

zimux collects nothing and sends nothing about your files anywhere. It only goes online for what you do: what you run in the terminal,
installing Ubuntu, the browser and what belongs to it, downloads, the list of addons, and what an addon is for.
See [privacy.txt](privacy.txt).

## License

[MIT](LICENSE). zimux builds on excellent open source, above all the terminal of [Termux](https://github.com/termux/termux-app) (Apache-2.0),
[proot](https://github.com/termux/proot), [BusyBox](https://busybox.net/) and [sora-editor](https://github.com/Rosemoe/sora-editor). What else is in
the app is named in **Settings > General > About**.

## About this repository

This is the place for the downloads and for bug reports. The source code is in a private repository.

Found a bug, or missing something? Open an [issue](https://github.com/wahyu6070/zimux/issues) with the version of the app and of Android, your phone,
and what you did. A screenshot helps.
