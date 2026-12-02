# 🎵 NowPlaying

🇬🇧 English · [🇦🇷 Español](README.es.md)

Show the song you're listening to on your stream (or floating on your screen). Works with Spotify, SoundCloud, YouTube Music, Apple Music, Deezer, VLC and any app or browser that shows the Windows media controls.

**Overlay generator:** https://musica.zorginta.workers.dev (it has an ES / EN switch at the top right)

---

## How does it work?

It has two parts:

1. **Now Playing Bridge** (the program): runs on your PC, reads what's playing and offers it only to you, on your own computer.
2. **The generator** (the web page): this is where you choose how your overlay looks and copy the URL to use in OBS, or turn it on as an on-screen overlay.

Everything happens on your PC. Nothing is uploaded to any server and you don't need an account.

---

## 🚀 Installation (3 steps)

1. **Download** the `.zip` of the latest version from [Releases](https://github.com/Zorginta/NowPlaying/releases/latest), unzip it and open `NowPlayingBridge.exe`.
2. If Windows shows **"Windows protected your PC"**: click **"More info"** and then **"Run anyway"**. It appears because the program is not digitally signed (signing costs money), not because anything is wrong with it.
3. A pink icon with equalizer bars appears near the clock (sometimes inside the ^ arrow). Right-click it → **"Open the overlay generator"**.

> If your browser asks for local network access, click **"Allow"**.

By default the program starts with Windows (you can turn this off from the tray icon menu).

The program follows your Windows language (Spanish or English). To change it: right-click the icon → **"Idioma / Language"**.

---

## ✨ What's included

- **11 overlay styles** (Compact, Standard, Classic, Card, Matte, Discord-style bubble, spinning vinyl, waves, and more).
- **Automatic colors** taken from each song's cover art, or custom colors.
- **Fonts** of your choice: Google Fonts or any font installed on Windows.
- **App filter**: include only certain apps or exclude others (for example `chrome.exe`, `brave.exe`).
- **Real audio visualizer** (optional): bars, LED, mirror or wave. You can choose which audio output to listen to (useful with SteelSeries Sonar or virtual mixers). If you don't turn it on, it uses nothing.
- **Color palette** style: shows the cover's Vibrant / Muted / Dark / Light colors with their hex codes (click to copy).
- **Animations** in and out, and an option to show it only when the song changes.
- **On-screen overlay**: show the overlay floating over your screen, no OBS needed.

---

## 🎥 Using it in OBS

1. Build your overlay in the generator.
2. Copy your **overlay URL**.
3. In OBS: **Sources → + → Browser** → paste the URL and set the width and height shown by the generator.

The overlay only shows when music is playing.

---

## 🖥️ On-screen overlay (no OBS)

In the generator, **"On screen"** tab: choose the position, distance from the edges, size, and whether it should appear only when the song changes. Then click **"Show overlay"**. It can also be turned on and off from the tray icon menu.

- Needs Microsoft's **WebView2 Runtime** (included with Windows 11 and with Edge on Windows 10).
- It doesn't show over **exclusive fullscreen** games. Use windowed or borderless windowed mode.
- If something looks wrong, open an [Issue](https://github.com/Zorginta/NowPlaying/issues).

---

## 📋 Requirements

- Windows 10 (version 1809 or newer) or Windows 11, 64-bit.
- You don't need to install .NET: the program already includes it.

---

## 🔒 Privacy and security

- The program only listens on your own PC (`127.0.0.1`); it isn't open to the internet. It uses port `5757` and, if that's busy, tries only `5758` to `5767`.
- It only answers to the generator page, so other websites can't see what you're listening to.
- The visualizer only captures audio while someone asks for it and turns itself off after a few seconds.

---

## 🛡️ Does my antivirus flag it? (false positive)

Some antivirus programs (for example Avast) may flag the program by mistake. It isn't a virus: it happens because the program isn't digitally signed and does things that, seen automatically, look like what malware does: it opens a local server, reads what's playing in Windows, captures the output audio if you turn on the visualizer, and starts with Windows.

**What the program does and doesn't do:**
- It only reads the title, artist and cover art of what's playing, through the Windows media controls.
- It only answers inside your own PC (`127.0.0.1`). It doesn't send anything to the internet or to any server.
- The visualizer captures the audio coming out of your speakers, never the microphone, and only while it's turned on in the overlay.
- You can quit and turn off "Start with Windows" from the tray icon menu at any time.

**If your antivirus blocks it:** add an exception for `NowPlayingBridge.exe` (or its folder) and open it again. You can tell the antivirus it's a false positive through its support form.

**Verification (version 1.5.0):**
- [VirusTotal](https://www.virustotal.com/gui/file/111683cbf8ff526623495d7d674b2ec3c2d12b4e715b1cc453bec734ac2b38cd): **0 detections out of 68** antivirus engines.
- [Hybrid Analysis](https://hybrid-analysis.com/sample/111683cbf8ff526623495d7d674b2ec3c2d12b4e715b1cc453bec734ac2b38cd): **0 detections out of 27** antivirus engines. Its automated behavior score is 35 out of 100 ("Suspicious"): that comes from heuristics that react to things the program does on purpose (local server, audio capture for the visualizer, start with Windows), not from any antivirus detection.

You can scan your own copy on [VirusTotal](https://www.virustotal.com) and compare: the result should be the same. If it's different, the file probably isn't the one from this repository: download it only from [Releases](https://github.com/Zorginta/NowPlaying/releases/latest).

---

## ❓ Common problems

| Problem | Solution |
|---|---|
| The generator says "Can’t find Now Playing Bridge" | Open `NowPlayingBridge.exe` and allow local network access in the browser. |
| Port 5757 is busy | Nothing to do: the program uses another free port (up to 5767) and the generator finds it by itself. |
| My antivirus flags it as a virus | It's a false positive, see the antivirus section above. |
| The visualizer shows nothing | In the generator, choose the audio output where your music plays. |
| Music from a browser I don't want shows up | Use "Exclude these apps" (for example `chrome.exe`). |

---

Made with love by [Zorginta](https://github.com/Zorginta) 💚
