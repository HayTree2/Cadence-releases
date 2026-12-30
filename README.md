# Cadence

A music player for your own files and YouTube.

## Install (Windows 10 or 11)

1. Open the [latest release](https://github.com/HayTree2/Cadence-releases/releases/latest).
2. Under **Assets**, download the file ending in `-setup.exe`.
3. Run it. If Windows says it protected your PC, choose **More info**, then **Run anyway** (the installer is not certified by Microsoft).
4. Open **Cadence** from the Start menu.

**Updates:** when a new version is out, Cadence shows **Update and restart** when you open it.

## Install (Android 8 or newer)

1. On your phone, open the [latest release](https://github.com/HayTree2/Cadence-releases/releases/latest).
2. Under **Assets**, download the file ending in `arm64-v8a.apk`. On an older 32-bit phone, use `armeabi-v7a.apk`.
3. Open the downloaded file. If your phone asks, allow your browser to install unknown apps.
4. Press **Install**, then open **Cadence**.

### If your phone blocks the install

Android is starting to block apps from developers Google has not verified, including Cadence. It began on 30 September 2026 in Brazil, Indonesia, Singapore and Thailand, and is due elsewhere in 2027. There are two ways around it. Menu names can differ between phones.

**On the phone (one 24-hour wait):**

1. Turn on **Developer options**: in **Settings → About phone**, tap **Build number** seven times.
2. In **Developer options**, turn on **Allow Unverified Packages**.
3. Restart the phone, then wait 24 hours.
4. Confirm, and allow unverified apps for 7 days or indefinitely.
5. Install the file as above.

**From a computer (no wait):** turn on **USB debugging** on the phone, connect it by cable, and with [Android platform tools](https://developer.android.com/tools/releases/platform-tools) run:

```sh
adb install -r Cadence-1.2.0-arm64-v8a.apk
```

The Android version works, but expect some bugs. From 1.2.0 it tells you when a new version is out and gives you a **Download** button; install the file over the old one. If you have an older version, do that by hand once.

## Install (Linux, 64-bit PC)

The Linux version is early. From 1.1.0 it offers **Update and restart** like Windows. If you have 0.1.0, install 1.1.0 by hand once. Updating the `.deb` asks for your password.

### Which file for your system

| Your system | File to use |
|---|---|
| Ubuntu 24.04 or newer, Debian 13 or newer, Linux Mint 22, Pop!_OS 24.04 | `.deb` |
| Very new non-Debian systems, such as an up-to-date Arch or Fedora 44 | `.AppImage` |
| Older Fedora, Linux Mint 21, Ubuntu 22.04 or older | Neither file will run |

Only Ubuntu 26.04 has actually been tested. The rest follows from the system library versions the files need.

**The `.deb` file:** download the file ending in `.deb` from the [latest release](https://github.com/HayTree2/Cadence-releases/releases/latest), then in the folder you saved it:

```sh
sudo apt install ./Cadence_1.2.0_amd64.deb
```

**The `.AppImage` file:** download it from the same page, then run:

```sh
chmod +x Cadence_1.2.0_amd64.AppImage
./Cadence_1.2.0_amd64.AppImage
```

## Getting started

- **Your own music:** press **Add Folder** (the folder button on a phone) and pick the folder with your songs.
- **YouTube:** open **YouTube Search** and search, or paste a video or playlist link. No API key is needed; the first search takes a little longer.
- **Keep a song:** add it to a playlist or like it. Search results are not saved otherwise.
- **Fix a song:** right-click it and choose **Edit details** to change its title, artists, album, year or picture. Your files are not changed.

## Features

- **Lyrics:** press the mic button. They come from your song's own lyrics file or tags, otherwise from [LRCLIB](https://lrclib.net), which is sent the title, artist, album and length. Untick **Search online** to stop that.
- **Your week:** your top artist, song and album of the last 7 days, kept on your device
- **Android:** music controls in your notifications and on the lock screen, and pausing for calls and other apps
- **Wrapped:** your top songs, artists, albums and minutes. It counts January 1 to December 5 and opens on December 6, and everything stays on your device. Update before January 1 to count the whole year.
- Your library with album art, sorted by album, track number or release year
- YouTube search for songs, albums, artists and playlists, with artist pages
- Equalizer
- Last.fm scrobbling: connect your account in **Settings**
- Playlists with your own cropped pictures, drag to re-arrange, total time, liked songs and a queue
- Add to playlist, play next and more from the right-click menu
- Your own background picture, accent colours, dark or light theme
- Blossoms, fireflies or stars

Cadence is not affiliated with or endorsed by YouTube.

DM me for any suggestions or bugs.
