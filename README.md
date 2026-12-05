# Jaoxuel's Dispatcher

**A good-looking system monitor for Windows, made for gamers.**
CPU, GPU, RAM, disk, temperatures, in-game FPS, internet quality, weather and music — all on one screen.
And a tiny pixel astronaut named **Jao** lives in the window and tells you when your PC is in trouble.

![Jaoxuel's Dispatcher — main screen](dashboard.png)

**[⬇ Download the latest version](https://github.com/ilakoval44-oss/jaoxuel-dispatcher/releases/latest)** · Windows 10 / 11 (64-bit) · Free · English, Русский, Українська

---

## Contents

- [Features](#features)
- [Download and install](#download-and-install)
- [First start](#first-start)
- [Hotkeys](#hotkeys)
- [In-game FPS overlay](#in-game-fps-overlay)
- [Jao the astronaut and the black hole](#jao-the-astronaut-and-the-black-hole)
- [Use it instead of the Task Manager](#use-it-instead-of-the-task-manager)
- [AI assistant](#ai-assistant)
- [Updates](#updates)
- [Uninstall](#uninstall)
- [FAQ and troubleshooting](#faq-and-troubleshooting)
- [Privacy](#privacy)

---

## Features

### 📊 Your whole PC at a glance
- **Live load** of the processor and memory with smooth graphs, disk read / write speed, GPU load.
- **Temperatures** of the CPU and GPU on a thermometer right in the header.
- **"This PC" card**: processor, graphics card, RAM, disk, Windows version, and a rating of how strong the PC is.
- **Process list** with app icons: who eats the CPU and memory. Click a column to sort.
- **Prepare for game** button: close everything that gets in the way of a game in one click
  (tick the programs once — your choice is remembered).
- **PC info page** (the **PC** button): hardware, Windows, disks, network, displays.

### 🎮 Made for games
- **FPS counter** in a small strip over the game. It turns on by itself when a game starts.
- **No hooks, nothing injected into the game**: frames are counted through Windows' own event tracing,
  so anti-cheat systems have nothing to complain about. Works with DirectX 9–12, Vulkan and OpenGL.
- Recognizes games **in fullscreen, borderless and windowed mode**, games from the Microsoft Store / Xbox app,
  and games made with Unity, Unreal, Source and other engines.
- **Game mode**: while you play, the dispatcher lowers its own priority and draws less, so it does not steal FPS.
- **After-game summary** (optional): how long you played, average and peak load, max temperatures, ping.
- Overlay modes: **Full** (FPS, CPU, GPU, RAM, ping, temperatures, game time, clock, music),
  **With astronaut**, **FPS + ping**, or **FPS** only. Pick the corner, size, colour and transparency.

### 🌐 Internet
- Download / upload speed, data used since start.
- **Ping, stability and packet loss**, with a plain verdict like *"Excellent — perfect for games and calls"*.
- Built-in **speed test**.
- Ping graph for the last minute.

### 🧑‍🚀 Jao, the astronaut
- Walks along the panels, climbs walls, flies on a jetpack, dances — and **reacts to your PC**:
  sweats when the CPU is at 85 %+, fans himself when it's hot, holds a gamepad while you play,
  sleeps when you're away, walks under an umbrella when it rains in your city.
- Grab him with the mouse — or shake him off.
- **Warnings from a black hole**: when the PC overheats, memory runs out or ping jumps,
  a black hole opens on the screen and Jao flies out to tell you — **even over a game**.
- **Ask Jao in a game**: press a hotkey, type a question (*"how do I raise my FPS?"*), and the AI answers in his speech bubble.

### 🎵 And more
- **Weather and time** for two cities.
- **Music player**: shows what's playing in Spotify, YouTube, SoundCloud and others; play / pause / skip,
  also from hotkeys while in a game.
- **Themes**: your own photo as a background (just drag it into the window), colours, transparency.
- **Phone page**: open your PC's numbers on your phone by scanning a QR code (local network only).
- **Startup apps**: see and switch off what starts with Windows.
- **Chat with friends**, private messages and stickers (needs an invite link from a friend).
- **Three languages**: English, Russian, Ukrainian.

---

## Download and install

1. Open **[Releases](https://github.com/ilakoval44-oss/jaoxuel-dispatcher/releases/latest)** and download
   **`JaoxuelDispatcher-vXX-update.zip`** (the `.sig` file next to it is only for automatic updates — you don't need it).
2. **Unzip** the folder somewhere permanent, for example `C:\Dispatcher`.
   *Avoid OneDrive and the Downloads folder* — OneDrive can stop syncing the `.dll` files, and then the app won't start.
3. Run **`dispatcher.exe`**. No installer, nothing else to set up.

> **Windows shows a blue window "Windows protected your PC"?**
> That's Microsoft SmartScreen. It appears for every new program that doesn't have a paid code-signing certificate —
> it does **not** mean a virus was found. Click **More info → Run anyway**. You'll see it only once.
>
> A Microsoft Store version (signed by Microsoft, no warning at all) is on the way.

Keep the `.dll` files next to `dispatcher.exe` — the app needs them.

---

## First start

![First start — two permissions](first-start.png)

On the first start the dispatcher asks for two things at once, and Windows shows **one** "Allow?" window — press **Yes**:

| Permission | Why |
|---|---|
| **FPS counter in games** | Windows lets a program read frame events only with this permission (it adds you to the *Performance Log Users* group). |
| **Ctrl + Shift + Esc opens the dispatcher** | Optional. Makes the dispatcher open instead of the Windows Task Manager. |

Untick anything you don't want. Press **Later** to skip — both can be turned on any time in Settings.

---

## Hotkeys

| Keys | What it does |
|---|---|
| **Ctrl + Alt + M** | Show / hide the dispatcher — from any program, even a game |
| **Ctrl + Alt + O** | Show / hide the FPS strip over the game |
| **Ctrl + Alt + J** | Ask Jao a question right over the game |
| **Ctrl + Alt + Space** | Music: play / pause |
| **Ctrl + Alt + → / ←** | Music: next / previous track |
| **Ctrl + Shift + Esc** | Opens the dispatcher (if turned on) |
| **Esc** | Minimize the window (in Settings / chat: back to the monitor) |

All of them can be changed in **Settings → Hotkeys** (or the **KEYS** button).
The show / hide hotkey keeps working **even after you close the window**: a tiny background helper holds it.

---

## In-game FPS overlay

- Appears by itself when a game is on the screen; **Ctrl + Alt + O** hides or shows it any time.
- Mouse clicks go **through** it — it never gets in your way.
- Visible over games in **windowed** and **borderless** mode.
  In **exclusive fullscreen**, Windows doesn't allow any window on top — switch the game to *Borderless*.
- If a game isn't recognized, turn the strip on once with Ctrl + Alt + O — the dispatcher remembers that game.
- Some games crash from any overlay (for example *Geometry Dash*); the dispatcher never draws over them.
  You can add your own in **Settings → Overlay → Not over these games**.

---

## Jao the astronaut and the black hole

![Jao the astronaut — settings](astronaut.png)

- **Settings → Astronaut**: size, character (calm / normal / fidget), whether he grabs your cursor, hair colour.
- **Settings → Alerts**: temperature, memory and ping limits, and how often to repeat a warning while it's still hot.
- **Settings → Black hole**: when Jao flies out (always / only in games / only on the desktop),
  how long he stays, his size, and **where** — press **Move him on the screen**, drag him anywhere with the mouse,
  use the mouse wheel to resize, and press Enter to save.

---

## Use it instead of the Task Manager

![Windows settings](windows-settings.png)

**Settings → Windows** makes the dispatcher feel like part of Windows:

- **Ctrl + Shift + Esc opens the dispatcher** — and so does *Ctrl + Alt + Del → Task Manager*.
  It works the same way as Microsoft's own Process Explorer (an *Image File Execution Options* entry).
- **Windows Task Manager → Open** — the original one is always one click away
  (also: right-click the tray icon → *Windows Task Manager*).
- **Hide from the taskbar** — when minimized, only the icon near the clock stays.
- **Start with Windows** — starts hidden and waits for your hotkey.

> **Before you delete or move the dispatcher folder, press EXIT** (top right).
> EXIT closes the background helper and gives Ctrl + Shift + Esc back to the normal Task Manager.

---

## AI assistant

The **Ask AI** button opens a chat that knows your PC's current load, temperatures and top programs —
ask *"why is my game lagging?"* or *"what can I close?"*. Chats are saved like in a messenger.

It needs **your own API key** (it's stored only on your PC):

- **Google Gemini** — free key in a minute at [aistudio.google.com](https://aistudio.google.com/apikey).
  The app shows step-by-step instructions with an *Open site* button.
- **Claude (Anthropic)** — paid key from [console.anthropic.com](https://console.anthropic.com).

Choose the provider and model in **Settings → AI**.

---

## Updates

When a new version comes out, an **UPDATE** button appears in the top-right corner.
Click it — the dispatcher downloads the new version, checks its digital signature, replaces its files and restarts.
Your settings, nickname, friends and chat history stay.

Click the version number (top right) to check for updates manually.

---

## Uninstall

1. Press **EXIT** in the dispatcher (top right). If Ctrl + Shift + Esc was taken over, Windows asks once — press **Yes**.
2. If *Start with Windows* was on, turn it off first in **Settings → Windows**.
3. Delete the folder. That's it — nothing else is left on the PC.

---

## FAQ and troubleshooting

<details>
<summary><b>The app doesn't start / "libraylib.dll was not found"</b></summary>

The `.dll` files must be next to `dispatcher.exe`. Unzip the whole archive again into a normal folder (not OneDrive).
</details>

<details>
<summary><b>The hotkey says "not active"</b></summary>

Another program or an old copy of the dispatcher holds that key combination.
Press **FIX** next to it (Settings → Hotkeys) — it closes old copies and takes the key back.
If it's still taken, pick a different combination.
</details>

<details>
<summary><b>FPS shows nothing</b></summary>

- Allow the FPS counter: **Settings → Overlay → FPS counter → Allow**, then **Yes** in the Windows window.
- In exclusive fullscreen Windows hides overlays — set the game to *Borderless*.
- Not recognized as a game? Press **Ctrl + Alt + O** once in that game — it will be remembered.
</details>

<details>
<summary><b>Ctrl + Shift + Esc opens the dispatcher, but I need the real Task Manager</b></summary>

Settings → Windows → **Windows Task Manager → Open**, or right-click the tray icon → *Windows Task Manager*.
To switch back for good, turn the option off or press **EXIT**.

If you already deleted the folder and Ctrl + Shift + Esc does nothing, run this in a Command Prompt opened *as administrator*:

```
reg delete "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\taskmgr.exe" /v Debugger /f
```
</details>

<details>
<summary><b>Does it slow down my games?</b></summary>

No. While a game is on the screen the dispatcher lowers its own priority and redraws only twice a second;
when it's minimized it doesn't draw at all. You can see how much it uses itself in *Settings → Games*.
</details>

<details>
<summary><b>Is it safe for games with anti-cheat?</b></summary>

Yes. Nothing is injected into games. FPS comes from Windows' own event tracing (ETW), the same source Windows tools use.
</details>

---

## Privacy

No accounts, no ads, no analytics. Everything about your PC stays on your PC.
Only what an enabled feature needs goes online: city names for the weather, chat messages with friends,
questions to the AI (with your own key). Full details: **[PRIVACY.md](PRIVACY.md)**.

---

Made by **Jaoxuel**. Found a bug or have an idea? [Open an issue](https://github.com/ilakoval44-oss/jaoxuel-dispatcher/issues).
