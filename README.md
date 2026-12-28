<p align="center"><img src="docs/screenshots/xplayer-logo.png" alt="XPlayer logo" width="84" height="84"></p>

<h1 align="center">XPlayer</h1>

<p align="center">
  <strong>Your music. Your space. Your people.</strong><br>
  A local-first Windows music player with a beautiful desktop interface, powerful audio tools,<br>
  personal discovery, and shared listening with friends.
</p>

<p align="center">
  <a href="https://github.com/SAMURASA/Xplayer/releases/latest"><img alt="Latest published release" src="https://img.shields.io/github/v/release/SAMURASA/Xplayer?sort=semver&amp;label=Release&amp;style=flat-square&amp;color=829fff"></a>
  <a href="https://github.com/SAMURASA/Xplayer/releases/latest"><img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-2675CA?style=flat-square&amp;logo=windows&amp;logoColor=white"></a>
  <img alt="Desktop player" src="https://img.shields.io/badge/Desktop-Electron-47848F?style=flat-square&amp;logo=electron&amp;logoColor=white">
  <img alt="English and Russian" src="https://img.shields.io/badge/Interface-EN%20%2F%20RU-6C7487?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/SAMURASA/Xplayer/releases/latest"><strong>⬇ Download for Windows</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/SAMURASA/Xplayer/releases">Release notes</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/SAMURASA/Xplayer/issues">Feedback</a>
  &nbsp;·&nbsp;
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <img src="docs/screenshots/classic-live.png" alt="Classic now-playing view with snow" width="100%">
  <sub>Classic · music in focus, with nothing in the way.</sub>
</p>

> Screens and features on this page show the redesigned XPlayer 2.11 series. Older releases may not include every feature; see the release notes for your version.

## A player that feels like yours

XPlayer brings your local collection, online metadata search, audio effects, visual experiences, listening history and Discord integration together in one app. Choose the minimal **Classic** layout or the elegant **Glass** layout, and tune the interface to your music and hardware.

| Classic | Glass |
| :--- | :--- |
| A clean, centered now-playing view with the essentials within reach. | A layered interface, customizable translucency and a compact, interactive music workspace. |

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/classic.png" alt="Classic theme"><br><strong>Classic</strong><br><sub>Centered playback and artwork.</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/glass.png" alt="Glass theme"><br><strong>Glass</strong><br><sub>A flexible workspace with translucent panels.</sub></td>
  </tr>
</table>

## Explore your collection

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/library.png" alt="XPlayer Hub music library"><br><strong>Music Library & Hub</strong><br><sub>Search, favorites, playlists and your queue.</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/album-wall.png" alt="Album Wall artwork collection"><br><strong>Album Wall</strong><br><sub>Explore the collection through its artwork.</sub></td>
  </tr>
</table>

- **Library & playlists** — scan a local music folder, drag and drop tracks, search, like, shuffle, repeat and organize your collection.
- **Smart Collections & Smart Queue** — build playlists from rules and add intelligent suggestions without replacing your hand-picked queue.
- **My Wave & Personal Discovery** — personalized recommendations based on your library and listening habits; choose between familiar and fresh tracks and adjust the mood using tempo and measured audio level where available.
- **Blind Discovery** — listen to a mystery preview from available local or cached audio before revealing the track.
- **Listening Map & Mood Journey** — explore measured tempo and signal level, select points on the map, and shape a mix around an energy curve. Audio analysis is indicative, not a genre or emotion detector.
- **YouTube** — search metadata, open links and use the player's available media playback and local cache functions for content you are allowed to use.

## Tune the sound

<p align="center">
  <img src="docs/screenshots/audio-lab.png" alt="XPlayer Audio Lab with stereo field, peak meters and limiter" width="100%">
  <sub>Audio Lab · shape your listening experience.</sub>
</p>

| Tool | What it does |
| :--- | :--- |
| **Local crossfade & Smart Mix** | Smooth local-track transitions, configurable fade settings, cue points and tempo-aware mixing where compatible. |
| **Playback effects** | Normal, Slowed, Nightcore and Reverb, with adjustable speed and sound parameters. |
| **Equalizer & Audio Lab** | Tune frequency response, stereo width, mono, limiter and monitor the audio signal. |
| **Sound Check** | Optional loudness normalization for supported local and cached media, with analysis-based gain and peak protection. |
| **Lyrics Studio** | Edit and time your own synchronized lyrics, adjust offsets and import or export LRC. |
| **Mix Battle** | Explore two independent local-track decks, manual crossfade and mix recipes. |

## See the music

<p align="center">
  <img src="docs/screenshots/beat-playground-live.png" alt="Beat Playground with interactive artwork, a video background and snow" width="100%">
  <sub>Beat Playground · interactive particles, video background and snow.</sub>
</p>
<p align="center">
  <img src="docs/screenshots/cinema-karaoke-live.png" alt="Cinema+ synchronized karaoke lyrics over video" width="100%">
  <sub>Cinema+ · immersive fullscreen karaoke over video.</sub>
</p>

- **Cinema+** — press <kbd>H</kbd> for a dedicated listening view: cover, available video or synchronized karaoke lyrics. Clip-fill controls help reduce black bars.
- **Reactive visuals** — tune cover movement and bass glow, visualizer intensity, accent colors and per-track or per-playlist visual presets.
- **Beat Playground** — interactive cover-centered particles that respond to bass and cursor movement.
- **Make it personal** — optional snow, background dimming, menu transparency, theme settings and Profile Studio cosmetics.
- **Mini player** — keep playback controls in a compact, separate window while doing something else.
- **Potato Mode** — reduce demanding animations, reactive graphics and other expensive visual work when performance matters.

## Rediscover your listening history

| Feature | Explore |
| :--- | :--- |
| **Moments & Track Memory** | Bookmark musical moments, repeat a selected A/B segment and attach personal notes to timestamps. |
| **Music DNA** | Explore monthly changes in taste, known artists, repeated plays, shared tracks and measured audio traits. |
| **Time Capsule & Recap** | Look back at saved listening periods, rankings and historical mixes. |
| **Year Stories** | View annual listening highlights in a story-style presentation. |
| **Music Quest & Profile Studio** | Unlock listening challenges, badges, achievements and cosmetic rewards. |
| **Session Resume** | Restore the previous supported track, position and queue after reopening the player. |

Listening insights are calculated from available local records. Older periods may have incomplete detail, and tracks without measurements are not assigned invented BPM or genre values.

## Music with friends

### Party / Listen Together

Create a room with up to six active listeners, a shared queue and synchronized play, pause and seek. Party attempts direct WebRTC peer-to-peer connections before TURN fallback. It also supports local-media transfer where needed and supported.

<details>
<summary><strong>How to configure Party</strong></summary>

1. Create a project in the [Metered Realtime dashboard](https://dashboard.metered.ca/).
2. Copy its client-side **publishable key** (the `pk_live_...` key).
3. Open **Settings → Advanced network settings** in XPlayer and paste the key.
4. Save the setup, then create or join a room. Discord integration is optional.

Metered handles signalling; media transport uses WebRTC. Do not enter or share secret server-side keys, tokens or cookies. Only share media with room participants if you have permission to do so.

</details>

### Discord Rich Presence

With Discord Desktop running, XPlayer can display your track, artist, artwork, playback position, Radio or Party status, and supported join actions. Privacy controls let you choose which information is shown. Display of artwork and buttons also depends on Discord.

### Radio / HypeFM

Switch to a dedicated radio interface without mixing its controls with the normal playback queue or lyrics panel.

## Download & first start

**Windows x64 · desktop application · English / Russian**

1. Open [**Latest release**](https://github.com/SAMURASA/Xplayer/releases/latest).
2. In **Assets**, download `XPlayer-Setup-<version>.exe`.
3. Install and launch the app.
4. Choose your music folder during first-run setup, or drag local audio files into the app.
5. Open **Settings** to choose Classic or Glass, tune visuals and audio, and enable optional integrations.

> **Installer signing:** current builds are distributed without a code-signing certificate. Windows may show an unknown-publisher or SmartScreen warning. Use only the official release page, and verify any checksum provided there before running a file.

Common supported local formats include **MP3 · M4A · AAC · OGG · Opus · WAV · FLAC · WebM · MP4**. Actual file compatibility depends on its codecs and the playback stack.

<details>
<summary><strong>Frequently asked questions</strong></summary>

**Do I need internet or Discord?**  
No for normal local playback. Online media, metadata, Radio and Party require connectivity. Discord Desktop is needed only for Rich Presence and applicable social features.

**Why are some online results unavailable?**  
Online access can depend on the source, authentication, region and media availability. The player uses available integrations and cached audio; discovery previews do not promise access to every new search result. Only use media you have permission to access.

**Will XPlayer run on a modest PC?**  
The interface and visual quality are adjustable. Enable Potato Mode to reduce the visual workload while retaining core playback.

**Why is an old month or year missing listening time?**  
Detailed monthly recording was introduced in newer XPlayer versions. Older history might contain starts or recent dates without per-track duration and complete rankings.

**Can I build the application from this repository?**  
This public repository is the release and project information hub. Download the available distribution from Releases; it does not contain the full application source tree.

</details>

## Privacy & feedback

XPlayer stores your library index, playlists, listening statistics, profile and preferences on your PC. External integrations require some data to leave the device:

- YouTube / yt-dlp for supported online media and metadata requests.
- Metered Realtime for Party signalling and WebRTC or TURN for peer communication; room peers may receive playback metadata and shared media.
- Discord Desktop for optional presence and social information.

Use the relevant privacy settings, and never post credentials or cookie exports in issues.

Have an idea or found a bug? [Report a bug](https://github.com/SAMURASA/Xplayer/issues/new?title=Bug%3A%20) · [Request a feature](https://github.com/SAMURASA/Xplayer/issues/new?title=Feature%3A%20). Include your XPlayer version, Windows version, reproduction steps and a screenshot if helpful, without private information.

Distribution and licensing details are provided with the relevant release. The gallery includes both demonstration media and real interface screenshots supplied by the project author. Artwork, video and lyrics belong to their respective rights holders.

---

<p align="center">
  <strong>XPlayer</strong><br>
  <sub>Made for people who live with music.</sub><br><br>
  <a href="https://github.com/SAMURASA/Xplayer/releases/latest">Get XPlayer</a> ·
  <a href="https://github.com/SAMURASA/Xplayer/issues">Share feedback</a> ·
  <a href="README.ru.md">Русский</a>
</p>
