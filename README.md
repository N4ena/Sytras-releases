# Sytras

English | [日本語](README.ja.md)

**Listen to Apple Music together with friends, in sync, on Mac and Windows.**

Start a room, send your friends the 6-digit code, and everyone hears the same song at the same moment. Mac and Windows users can join the same room.

**[Download the latest version](https://github.com/N4ena/Sytras-releases/releases/latest)** (free for personal use)

![Sytras on a Mac: the song playing now, the queue, and the people in the room](images/home-en.png)

## What you can do

- **Share one queue**: anyone in the room can search for songs and add them
- **React as you listen**: send emoji and short comments that appear on everyone's screen
- **Follow the lyrics**: when timed lyrics are available, they scroll with the song
- **Hand over the room**: pass the host role to someone else, and the current song and queue carry on
- **Look back afterwards**: see what you played and which song got the most reactions, and save it as an image

![Highlights: the biggest hit, top artists, and the songs that were played](images/highlights-en.png)

![Sytras on Windows, in the same room as people on a Mac](images/home-windows-en.png)

## How it works

Sytras does not send any audio. Everyone plays the music in their own Apple Music app, and Sytras keeps the song and playback position in sync.

## Before you start

- **Everyone needs their own Apple Music subscription**
- The app is in English. To use it in Japanese, go to Settings → Appearance → **Language (言語)**, then open Sytras again
- Search uses the Apple Music catalog of your computer's region. If your Apple Music account is from another country, choose that country in Settings under **Search Country**
- On Windows with the Apple Music app, your library and playlists don't appear in Sytras, so pick songs from search. With iTunes, they do appear

## Download

Get the [latest release](https://github.com/N4ena/Sytras-releases/releases/latest) and choose the file for your computer.

| Computer | File |
| --- | --- |
| Mac (macOS 14 or later, Apple silicon or Intel) | `Sytras-Mac.dmg` |
| Windows 10 / 11 (64-bit) | `Sytras-Windows-Setup.exe` (installer) or `Sytras-Windows.zip` (extract and run) |

Files ending in `.sig` and `Sytras-Mac.zip` are used by automatic updates. You don't need to open them.

Sytras is not signed in a way that Apple or Microsoft has verified, so you will see a warning the first time you open it. The steps below show how to get past it. It won't appear again after that.

## Install on Mac

1. Open `Sytras-Mac.dmg` and drag `Sytras` to `Applications` (automatic updates won't work if you open it from anywhere else)
2. Open `Sytras` in your Applications folder
3. If a warning says it can't be opened, close the warning (don't click **Move to Trash**)
4. Open the Apple menu in the top-left corner of the screen → **System Settings** → **Privacy & Security**
5. Scroll down to the message saying Sytras was blocked, click **Open Anyway** next to it, and enter your password
6. If you are asked again, click **Open Anyway**
7. When you are asked whether Sytras can control Music, click **Allow**

To let Sytras automatically play songs that aren't in your library, turn on Sytras in System Settings → Privacy & Security → **Accessibility**.

## Install on Windows

First, install either the Apple Music app from the Microsoft Store or iTunes for Windows, and sign in.

### Use the installer (recommended)

1. Download `Sytras-Windows-Setup.exe`. If your browser stops it with a message such as "isn't commonly downloaded", open the downloads list and choose **…** → **Keep** (or **Save**)
2. Double-click the downloaded file
3. If a blue "**Windows protected your PC**" screen appears, click **More info**, then **Run anyway**
   - After you click **More info**, the publisher is shown as "Unknown publisher". This is because the app is not signed
4. Follow the on-screen instructions (no administrator password is needed)
5. If a firewall prompt appears the first time you host, click **Allow**

To uninstall, go to Settings → Apps → Installed apps → Sytras.

### Use the zip

1. Right-click `Sytras-Windows.zip` and open **Properties**. If there is an **Unblock** checkbox at the bottom, select it and click **OK**
2. Right-click the file again and choose **Extract All** (the app won't work if you open it from inside the zip)
3. Double-click `Sytras.exe` in the extracted folder
4. If the blue screen appears, click **More info** → **Run anyway**

### If Smart App Control blocks it

If Smart App Control is on in Windows 11, unsigned apps can't start, and you can't allow them one by one. Turning it off removes this protection for every app, so if you don't want that, please don't use Sytras.

## How to use

- **Host**: Choose **Host** → **Start Hosting**. Send the 6-digit room code that appears to your friends
- **Join**: Choose **Join a Host**, enter the room code, and click **Join**
- **Play a song**: Open **Search** on the left, find a song, and choose **Add to Queue** or **Play Now**

The room closes when the host quits Sytras. To keep it going, hand over the host role from the list of people on the home screen: on Mac, click the person and choose **Hand Over Host**; on Windows, click the crown next to their name. The room code changes, but everyone is reconnected automatically.

If you use the Apple Music app on Windows, keep its window open in the background instead of minimizing it. Sytras needs it to adjust the playback position.

## Updates

The app tells you when a new version is available. Click the button to download and install it.

## Need help?

Please [open an issue](https://github.com/N4ena/Sytras-releases/issues/new/choose).

## License

Sytras is free for personal use. You may not redistribute, modify, sell, or reverse engineer it without permission from the copyright holders ([LICENSE](LICENSE)). Notices for the libraries it uses are in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
