<p align="center">
  <img src="assets/banner.png" alt="SUNDNCE Studio: radio automation and live playout for Windows" width="100%">
</p>

<p align="center">
  <a href="https://github.com/FredSpodder/sundnce-studio-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/FredSpodder/sundnce-studio-releases?style=for-the-badge&label=download&color=E6007E&labelColor=2A1050"></a>
  <img alt="Windows 10 and 11, 64-bit" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-1DC9BC?style=for-the-badge&labelColor=2A1050">
  <img alt="Languages: English and Dutch" src="https://img.shields.io/badge/UI-English%20%7C%20Nederlands-A35CF0?style=for-the-badge&labelColor=2A1050">
  <a href="https://github.com/FredSpodder/sundnce-studio-releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/FredSpodder/sundnce-studio-releases/total?style=for-the-badge&color=FFC36B&labelColor=2A1050"></a>
</p>

<p align="center">
  <b>SUNDNCE Studio</b> is the native Windows playout and automation suite built for
  <a href="https://sundnce.com">SUNDNCE</a>, the online dance station that broadcasts <i>Off the Dial</i>.<br>
  One app for the live DJ behind the desk and for the 24/7 automation that keeps the station on air when nobody is there.
</p>

<p align="center">
  <a href="https://github.com/FredSpodder/sundnce-studio-releases/releases/latest"><b>⬇ Download the latest version</b></a> ·
  <a href="#-features">Features</a> ·
  <a href="#-supported-formats">Formats</a> ·
  <a href="#-installation">Installation</a> ·
  <a href="#-screenshots">Screenshots</a>
</p>

---

## Contents

- [What it is for](#-what-it-is-for)
- [Highlights](#-highlights)
- [Screenshots](#-screenshots)
- [Features](#-features)
- [Supported formats](#-supported-formats)
- [System requirements](#-system-requirements)
- [Installation](#-installation)
- [Updates](#-updates)
- [Keyboard shortcuts](#-keyboard-shortcuts)
- [Your data and privacy](#-your-data-and-privacy)
- [Project status](#-project-status)
- [Credits and licences](#-credits-and-licences)

---

## 🎧 What it is for

SUNDNCE Studio covers the whole chain of an online radio station on one Windows PC:

| Who | What they do with it |
|---|---|
| **Live DJ / presenter** | Plays tracks on four players, fires jingles and sweepers from the cartwall, talks over beds with the microphone and builds a personal **Live** dashboard with exactly the tools they want. |
| **Music programmer** | Manages the music library, designs hour clocks with categories and rotation rules, plans days and weeks, and fine-tunes every song transition by hand in the hour planner. |
| **Station engineer** | Routes audio devices (including ASIO and Voicemeeter), sets up processing and loudness, and streams to Icecast and SHOUTcast servers with live titles. |
| **The station at night** | Runs unattended in **Automation**: it loads the scheduled hours, segues sample-accurately, plays listener requests that fit the hour, and keeps streaming. |

The workflow fits an online dance station: tight mixes, many jingles, genre-themed hours, and listener requests from the website. The app is not tied to SUNDNCE, though: every name, category, colour and rule can be configured.

---

## ✨ Highlights

- **Sample-accurate playout.** The audio engine runs on its own real-time thread. Crossfades, segues and fixed-time starts are timed in samples, not by UI timers.
- **Four players and modes.** **Live Assist**, **Automation** and **Semi-auto** modes, with NEXT, FADE & NEXT, HOLD, SKIP and EMERGENCY.
- **Cartwall.** Unlimited pages, simultaneous carts, exclusive groups, loop and fade modes, hotkeys, and ON AIR / OFF AIR / PFL modes.
- **Live page.** A drag-and-drop dashboard builder. Each DJ puts players, mixer, a mini cartwall, microphones, meters and more wherever they want, and saves the result as a named template to share.
- **Scheduler.** Clocks, day templates, a week schedule, special dates, rotation and separation rules, and timed events.
- **Hour planner.** Compose an hour by hand and set the overlap and fades of every single transition, with waveforms.
- **Broadcasting.** Microphones with ducking, a mixer, a processing chain (EQ, AGC, compressor, true-peak limiter) and encoders for MP3, AAC, Ogg Vorbis and Opus. It streams to **Icecast 2** and **SHOUTcast v1/v2** with titles, and reconnects automatically.
- **Listener requests.** A request form on the website feeds straight into the studio. Requests that fit the genre of the hour are added by themselves; anything else waits for the presenter to approve.
- **Website login.** Log in with your website account (the same one as the website's admin). The studio then fetches requests with your login and shows on the website what is on air, with the next track and the listener count.
- **Music library.** A SQLite database, built for 100,000+ tracks, with instant full-text search, EBU R128 loudness analysis, automatic cue points and duplicate detection.
- **Updates.** One-click updates from this page, verified with SHA-256 before installing.

---

## 📸 Screenshots

> The screenshots are taken from the app itself, rendered with generated test tones; that is why the titles read `sine_440Hz…`.

### Studio: on air
![Studio page while on air: playlist, players, now playing, meters, and the red ON AIR light](assets/studio.png)

### Live: your own dashboard
![Live page with the "Live DJ" template: clock, now playing, transport, microphones, meters, players, mini cartwall, mixer and playlist](assets/live.png)

<table>
  <tr>
    <td width="50%"><img src="assets/live-edit.png" alt="Live page in edit mode: add tools, drag to move, drag the corner to resize"><br><sub><b>Edit layout:</b> add tools from the palette, drag to move, drag the corner to resize. Everything snaps to the grid and never overlaps.</sub></td>
    <td width="50%"><img src="assets/live-compact.png" alt="Live page with the Compact template"><br><sub><b>Templates:</b> switch between named layouts, such as this "Compact" desk, and share them as a file.</sub></td>
  </tr>
  <tr>
    <td><img src="assets/cartwall.png" alt="Cartwall"><br><sub><b>Cartwall:</b> jingles, sweepers and effects under one key.</sub></td>
    <td><img src="assets/library.png" alt="Music library"><br><sub><b>Library:</b> search, filter, categories, smart playlists and batch editing.</sub></td>
  </tr>
  <tr>
    <td><img src="assets/scheduler-clock.png" alt="Scheduler clock editor"><br><sub><b>Scheduler:</b> the clock wheel with categories, request window and genres of the hour.</sub></td>
    <td><img src="assets/hourplanner.png" alt="Hour planner"><br><sub><b>Hour planner:</b> build an hour by hand, with a transition per song.</sub></td>
  </tr>
  <tr>
    <td><img src="assets/broadcast.png" alt="Broadcast page"><br><sub><b>Broadcast:</b> streams, metadata, mixer, processing and inputs.</sub></td>
    <td><img src="assets/requests.png" alt="Listener requests"><br><sub><b>Requests:</b> listener requests from the website, ready to approve.</sub></td>
  </tr>
</table>

---

## 🧰 Features

<details open>
<summary><b>🔊 Audio engine</b></summary>

- Dedicated high-priority engine thread (MMCSS *Pro Audio*). The UI only sends commands and reads state snapshots, so a busy screen never stutters the audio.
- Internal format **48 kHz, 32-bit float, stereo**, with high-quality resampling when files are decoded.
- Files are decoded ahead into buffers on worker threads: no disk or network access in the audio path.
- Gapless start-next, crossfades with S-curve, linear, logarithmic and equal-power fade curves, fade-in and fade-out markers, and seamless loops.
- Cue points per track: Cue In/Out, Intro, Outro, Fade In/Out, Loop In/Out, Start Next and more (13 markers).
- Buses for **Program, PFL/Preview, Aux, Monitor and Encoder**. PFL never reaches Program or the stream; an automated test guards this.
- Peak and RMS meters, clip detection, and live loudness (momentary and short-term LUFS).
- Output drivers: **WASAPI shared and exclusive, ASIO, DirectSound and MME**. Works with physical cards and **Voicemeeter** virtual devices.
- Handles device loss: if a USB device is unplugged or Voicemeeter restarts, the engine keeps running on its own clock and reconnects by itself.
- Waveforms are generated once and cached on disk.
</details>

<details>
<summary><b>▶️ Playout and automation</b></summary>

- Four players by default; the number is configurable.
- **Live Assist:** the presenter starts every item, and the next one is cued automatically.
- **Automation:** loading, linking, transitions and advancing all happen by themselves.
- **Semi-auto:** runs automatically until a break or stop marker.
- **Controls:**
  - NEXT, FADE & NEXT, STOP AFTER CURRENT, HOLD and SKIP;
  - **EMERGENCY PLAY** from a folder or playlist.
- **Fixed-time items:**
  - hard and soft fixed times with a timing column;
  - the next hour is loaded from the schedule automatically.
- **Editing the playlist:**
  - break and stop markers;
  - undo/redo and a lock;
  - copy, cut and paste (also between two copies of the app);
  - drag and drop, also onto a player.
- **Resilience:**
  - automation carries on past a missing file;
  - you can edit future items while on air without interrupting playback.
- **Cue editor:** zoomable stereo waveform, every marker draggable, preview on PFL, auto-detection from silence and level.
- **Mix editor:** two lanes with draggable overlap and fade curves, previewed through the real engine.
</details>

<details>
<summary><b>🎛️ Live page: dashboard builder</b></summary>

- A page per DJ, built from **15 tools**:

  | Tool | What it shows |
  |---|---|
  | Player | One player (A–D) with waveform, timers and transport |
  | All players | All players side by side |
  | Playlist | The running order |
  | Transport | Mode, NEXT, fade, stop after current, hold, skip, emergency |
  | Cartwall | A cartwall page in compact form: a fixed page, or following the Cartwall page |
  | Mixer | Faders and meters of players, cartwall and inputs |
  | Clock | Studio clock with seconds ring |
  | Now playing | Title, remaining time and intro countdown |
  | Next up | What starts next |
  | Microphones | Mic on/off, push-to-talk, levels |
  | Output meters | Program, PFL and monitor meters with master volume |
  | Hour timeline | The coming hour as coloured blocks |
  | Library | Search and drag tracks into the playlist |
  | Requests | Listener requests to approve |
  | Files | Browse folders and drag files in |

- **Edit layout:** drag a tool to move it and drag its corner to resize it. Everything snaps to a 24-column grid, and tools that are in the way move down, so nothing ever overlaps.
- **Named templates:** create, duplicate, rename, delete, export and import them (`.sundnce-dashboard`). The app starts with two templates: **Live DJ** and **Compact**.
- Everything is saved automatically, one file per template.
- Every tool is the real thing: the same players, carts and faders as the other pages, not a copy.
</details>

<details>
<summary><b>🎹 Cartwall</b></summary>

- Unlimited pages with free rows and columns. Buttons can span cells and have labels, colours and icons.
- Several carts can play at once. Carts in an **exclusive group** stop each other.
- Play modes: stop, fade, restart and loop.
- **ON AIR / OFF AIR / PFL** modes, with routing per cart (Program, Aux or PFL).
- Hotkeys that work on every page, and **STOP ALL CARTS** (Ctrl+Shift+Esc).
- The visible page is preloaded, so carts start instantly. Progress bars and remaining time are shown on each button.
- Drag and drop from the library or Explorer.
- Save and load complete cart sets (`.carts`). The app starts with ready-made pages: Station IDs, Jingles, Sweepers, Promos, Music Beds, Sound Effects, Weekend and Emergency.
</details>

<details>
<summary><b>📚 Music library</b></summary>

- **Database:** SQLite (WAL) with schema migrations. Cue points, gain and every field survive a restart.
- **Fields:**
  - artist, title, album, year, genre, label, composer, ISRC, BPM, musical key, energy, explicit;
  - rating, rotation priority, category, comments, custom fields;
  - availability by dates, weekdays and hours.
- **Import:** folder scanning and synchronisation, with automatic file watching for new, changed, renamed and deleted files.
- **Housekeeping:** missing-file detection, relocation of moved files and duplicate detection.
- **Search:** instant full-text search (prefix and accent-insensitive), tested at 100,000 tracks, plus advanced filters, smart playlists and virtual folders.
- **Default categories:** A Power Rotation, B Current, C Recurrent, D Gold, E New Music, F House, G Weekend, J Jingles, S Sweepers, P Promos, BEDS Music Beds. All editable, with colours.
- **Audio analysis:**
  - **EBU R128** integrated loudness and loudness range, sample peak and true peak;
  - silence detection and automatic cue suggestions, which never overwrite cues you set by hand;
  - non-destructive gain.
- **Never touches your files:** tags are read, never written, and audio files are never modified.
- **Backups:** automatic daily backup, online backup and restore, integrity check and search-index rebuild.
</details>

<details>
<summary><b>🗓️ Scheduler and hour planner</b></summary>

- **Clocks:** category slots, fixed tracks, break and stop slots, hard and soft fixed positions, optional slots, a filler category and automatic jingles (every 2–3 songs by default).
- **Visual clock wheel:** drag categories onto the wheel and reorder by dragging.
- **Calendar:** day templates, a week schedule, and special dates, seasons and holidays (yearly, with priority).
- **Rules:**
  - artist, title and album separation (90 min artist and 4 h title by default), featured artists;
  - max per hour or day, genre and category separation;
  - BPM and energy jumps, explicit-content hours and availability.
- **How rules apply:** rules are hard or soft, with a relax order, and conflicts are reported per item and per hour. Track choice is weighted random by rating, priority and rest time.
- **Generating:** hour length fitting, then generate a day or week, regenerate, lock hours or re-pick a single track. It is DST-safe and handles midnight crossings.
- **Hour planner:** compose an hour or a whole day by hand with the library alongside. Set the transition per song (overlap, fade-in, curve) or open the mix editor.
- **Events:** once, every N minutes, hourly, daily, weekly, monthly or on specific dates. Actions include playlists, jingles, player control, automation on/off, cart sets, HTTP requests, generating playlists and switching to an internet stream.
- Every event runs exactly once, even across restarts. Missed events are logged.
</details>

<details>
<summary><b>📡 Broadcasting and streaming</b></summary>

- **Inputs:**
  - microphone, line, aux or an external mixer;
  - via WASAPI, WASAPI loopback, ASIO or MME, with a channel offset and mono/stereo;
  - drift-compensating resampling.
- **Microphones:**
  - on/off with fade, push-to-talk, a **MIC LIVE** light and an on-air timer;
  - **ducking** while the mic is on, or voice-activated.
- **Monitoring:** a monitor output for the studio speakers, muted while the mic is live.
- **Mixer:** gain, mute, solo-to-PFL, balance and mono per channel.
- **Processing:** high-pass filter, gate, 8-band EQ, AGC, compressor, stereo width and **true-peak limiter**, with presets and bypass.
- **Streaming:**
  - encoders through FFmpeg: **MP3, AAC-LC, Ogg Vorbis and Ogg Opus**; HE-AAC when your FFmpeg build includes it;
  - servers: **Icecast 2** (HTTP PUT, legacy SOURCE, TLS) and **SHOUTcast v1 / v2**;
  - several streams at once, each with its own connection.
- **Titles:** a template such as `%artist% - %title%`, suppressed per item type (no jingle titles), keep the last song title, and an idle text. Ogg streams carry titles in-stream.
- **Reliability and monitoring:** listener counts, automatic reconnect with backoff, and recording of the encoded stream to a file.
- **Security:** stream passwords are stored with Windows DPAPI and never written to log files.
</details>

<details>
<summary><b>💬 Listener requests</b></summary>

- Listeners send a request through a form on the station website, and the studio picks it up automatically.
- Per clock (hour template) you choose whether requests are allowed and which **genres** fit that hour.
- Matching is fuzzy: case, punctuation, versions, "feat." and "Artist - Title" typed in one field.
- **Rules:**
  - if the request fits the genre of the hour, it is **added after the next song**;
  - if it is from another genre, not found, played recently or already queued, it **waits for the presenter**, who can accept, pick a different version, or reject.
- Requests are marked in the playlist and logged as played when they go on air. Played and rejected requests are reported back to the website.
</details>

<details>
<summary><b>🌐 Website login and now playing</b></summary>

- Log in with your **website account** (the same accounts as the website's `/admin`), from the top bar or Settings → Website & requests.
- Your password is only sent to log in and is **never stored**. The studio keeps a personal session, encrypted for your Windows user, valid for 90 days after its last use. *Log out* ends it on the website too.
- When the session is ended on the website, the studio asks you to log in again. Without internet it keeps the session and works offline.
- Requests are fetched only when your role may handle requests.
- **Now playing:** every item that starts on air (not in PFL) is sent to the website with artist, title, length, album, type, the next track and the listener total. The website decides which types it shows.
</details>

<details>
<summary><b>🖥️ Interface</b></summary>

- **Look:** a dark broadcast theme in the SUNDNCE colours, with one stage colour per player that you see everywhere: playlist, now playing, mixer.
- **Status at a glance:** a status capsule for mode, audio and streams with state lights; an **ON AIR** light that glows red while on air; a big studio clock.
- **Language:** English and Dutch, switchable in Settings.
- **Layout:** resizable panels and full screen (F11).
- **Settings:** audio devices, players and routing, automation and transitions, cartwall, requests, updates and backup. Import and export as JSON.
</details>

---

## 🎵 Supported formats

### Audio files (playback, library, cartwall)

| Format | Extensions | Decoded by | Notes |
|---|---|---|---|
| MP3 | `.mp3` | built in (NAudio) | |
| WAV | `.wav` | built in (NAudio) | PCM and float |
| FLAC | `.flac` | Windows Media Foundation | |
| AAC / MPEG-4 audio | `.aac` `.m4a` `.mp4` | Windows Media Foundation | audio track of `.mp4` |
| Ogg Vorbis | `.ogg` `.oga` | FFmpeg | |
| Opus | `.opus` | FFmpeg | |
| AIFF | `.aif` `.aiff` | built in (NAudio) | |
| Windows Media Audio | `.wma` | Windows Media Foundation | |
| MPEG Layer II | `.mp2` | FFmpeg | |

If Windows cannot decode a file, SUNDNCE Studio automatically falls back to FFmpeg. Every format is resampled to the internal 48 kHz / 32-bit float when it is decoded. Ogg, Opus and MP2 need **FFmpeg**, which the installer can download for you (see [Installation](#-installation)).

### Playlists

| Format | Extensions | Open | Save |
|---|---|---|---|
| SUNDNCE playlist (keeps cue points, markers and transitions) | `.sundnce` | ✅ | ✅ |
| M3U / M3U8 (UTF-8) | `.m3u` `.m3u8` | ✅ | ✅ |
| PLS | `.pls` | ✅ | ✅ |

### Streaming

| | Supported |
|---|---|
| **Servers** | Icecast 2.4+ (HTTP PUT with 100-continue, legacy `SOURCE`, TLS) · SHOUTcast v1 · SHOUTcast v2 (legacy source mode with stream ID) |
| **Codecs** | MP3 (LAME) · AAC-LC · Ogg Vorbis · Ogg Opus · HE-AAC (only with an FFmpeg build that contains `libfdk_aac`) |
| **Metadata** | Icecast admin `updinfo` (MP3/AAC, UTF-8) · SHOUTcast `admin.cgi` · in-stream Ogg comments |
| **Listener stats** | Icecast `status-json.xsl` · SHOUTcast v2 `/stats` · SHOUTcast v1 `/7.html` |

### Audio devices and drivers

| Driver | Output | Input |
|---|---|---|
| WASAPI shared | ✅ | ✅ (also loopback) |
| WASAPI exclusive | ✅ | — |
| ASIO | ✅ | ✅ |
| DirectSound | ✅ | — |
| MME (WaveOut / WaveIn) | ✅ | ✅ |
| No device (internal clock, for stream-only operation) | ✅ | — |

Works with physical sound cards, USB interfaces, ASIO drivers and **Voicemeeter** (Banana / Potato) virtual devices.

### SUNDNCE Studio's own files

| File | Extension | What it is |
|---|---|---|
| Playlist | `.sundnce` | Running order with cue points, markers and per-song transitions |
| Cart set | `.carts` | A complete cartwall: pages, buttons, colours, hotkeys |
| Live dashboard template | `.sundnce-dashboard` | A Live page layout to share with another DJ |
| Settings export | `.json` | All settings (passwords and tokens are never exported in plain text) |
| Database backup | `.db` | A copy of the music library database |

---

## 💻 System requirements

The "recommended" column is a guideline, not a measured benchmark.

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit | Windows 11 64-bit |
| **CPU** | Dual-core x64 | Quad-core or better (several stream encoders plus processing) |
| **Memory** | 4 GB | 8 GB or more (large libraries) |
| **Disk** | ~200 MB for the app, plus ~200 MB for FFmpeg | SSD for the music library and waveform cache |
| **Audio** | Any Windows audio device | A dedicated interface or ASIO; Voicemeeter for virtual routing |
| **Network** | Only for streaming, the website and updates | Stable upload for your stream bitrates |

You do not need to install .NET: it is included.

---

## 📦 Installation

1. Download **`SundnceStudio-Setup-x.y.z.exe`** from the [latest release](https://github.com/FredSpodder/sundnce-studio-releases/releases/latest).
2. Run it and choose a setup type:
   - **Full:** the app, FFmpeg (downloaded and checked during setup) and the manual.
   - **Compact:** only the app.
   - **Custom:** choose the components yourself.
3. When setup finishes, the full Dutch user manual opens.

**Notes**
- **Per user or for everyone:** setup asks whether to install for you alone (no administrator rights needed) or for all users of the PC.
- **FFmpeg:** the official LGPL build is downloaded from the FFmpeg builds project and its SHA-256 checksum is verified. You can retry or skip if the download fails.
- **SmartScreen:** the installer is not code-signed yet, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**.
- **Portable:** `SundnceStudio-x.y.z-portable.zip` runs without installing. Unzip it and start `SundnceStudio.exe`. Portable copies do not update themselves.
- **Checksums:** every release includes `SHA256SUMS.txt` so you can check the downloads.

**Uninstalling** removes the program. Your music library, settings and logs are **kept**, unless you choose to remove them yourself.

---

## 🔄 Updates

SUNDNCE Studio checks this page for a new version at startup and every 6 hours.

1. When a newer release is out, a **"New version available"** window shows what's new, and an **Update** button appears in the top bar.
2. **Install now** downloads the installer and checks its **size and SHA-256** against the release information.
3. The studio closes, updates in place and starts again by itself.

If something is on air, you get a warning first, and you can always choose **Later**.

You can turn the automatic check off, or check right away, in **Settings → Updates**.

---

## ⌨ Keyboard shortcuts

| Key | Action |
|---|---|
| <kbd>F12</kbd> | NEXT |
| <kbd>F1</kbd> – <kbd>F4</kbd> | Play / pause player A–D |
| <kbd>F11</kbd> | Full screen on/off |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Y</kbd> | Undo / redo |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>X</kbd> / <kbd>V</kbd> | Copy / cut / paste in the playlist |
| <kbd>Delete</kbd> | Remove the selected items |
| <kbd>Ctrl</kbd>+<kbd>O</kbd> / <kbd>Ctrl</kbd>+<kbd>S</kbd> | Open / save playlist |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Esc</kbd> | Stop all carts |
| <kbd>Space</kbd> (in the editors) | Preview on PFL |
| Cart hotkeys | Configurable per cart; they work on every page |

---

## 🔒 Your data and privacy

- **Where your data lives:** in `%APPDATA%\SUNDNCE Studio\`: the music database, settings, logs, waveforms, cart sets, dashboard templates and backups. Never in the program folder.
- **Updates and uninstalling** never delete or reset that folder.
- **Passwords and tokens** (stream passwords, the website session) are encrypted with **Windows DPAPI** and never written to log files. Your website password is never stored at all.
- **Your audio files are never changed:** tags are only read.
- **Network traffic:** the app only goes online for streaming, the website (login, requests, now playing), update checks on this page and the optional FFmpeg download during setup. There is no telemetry.

---

## 🚧 Project status

SUNDNCE Studio is under **active development**. Versions are numbered `0.x` until all planned modules are complete.

| Area | Status |
|---|---|
| Audio engine, players, Live Assist / Automation | ✅ Built and covered by automated tests |
| Cartwall, music library, scheduler, hour planner | ✅ Built and tested |
| Broadcasting: mixer, processing, Icecast / SHOUTcast | ✅ Streaming verified against a real Icecast 2.5 server |
| Live dashboard and templates | ✅ New in 0.2.0 |
| Listener requests and now playing via the website login | ✅ New in 0.3.0; tested against the API, first live use pending |
| Voice tracking, recorder, remote API, MIDI / hardware controllers | 🛠️ Planned |
| Advertising manager, stream monitor | 🛠️ Planned |

Hardware controllers (MIDI and USB I/O) are only marked as supported after they have been tested with real equipment.

---

## 🙏 Credits and licences

SUNDNCE Studio is © SUNDNCE. The SUNDNCE name and logo are the station's property.

It is built with excellent open-source components:

| Component | Licence | Used for |
|---|---|---|
| [.NET](https://dotnet.microsoft.com) / WPF | MIT | Runtime and interface |
| [NAudio](https://github.com/naudio/NAudio) | MIT | Audio devices (WASAPI, ASIO, DirectSound, MME), decoding |
| [FFmpeg](https://ffmpeg.org) (LGPL build, separate program) | LGPL-2.1+ | Decoding Ogg/Opus/MP2, stream encoding |
| [SQLite](https://sqlite.org) via Microsoft.Data.Sqlite | Public domain / MIT | Music library |
| [Dapper](https://github.com/DapperLib/Dapper) | Apache-2.0 | Data access |
| [TagLib#](https://github.com/mono/taglib-sharp) | LGPL-2.1 | Reading tags (read-only) |
| [CommunityToolkit.Mvvm](https://github.com/CommunityToolkit/dotnet) | MIT | Interface architecture |
| [Serilog](https://serilog.net) | Apache-2.0 | Logging |
| [Inter](https://rsms.me/inter/) typeface | SIL OFL 1.1 | Interface font |
| [Inno Setup](https://jrsoftware.org/isinfo.php) | Inno Setup licence | Installer |

FFmpeg is not built into the app. The installer downloads the official, unmodified LGPL build together with its licence files. No GPL-only or non-free encoders are included.

---

<p align="center">
  <img src="https://img.shields.io/badge/SUNDNCE-Off%20the%20Dial-E6007E?style=flat-square&labelColor=110A1C" alt="SUNDNCE: Off the Dial"><br>
  <sub>Made for the night shift · <a href="https://sundnce.com">sundnce.com</a></sub>
</p>
