<div align="center">

# 📺 Saviyt
### Self-Hosted, Privacy-Focused YouTube Frontend — Python, Flask & gevent

[![Python](https://img.shields.io/badge/Python-%E2%89%A4_3.13-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Jinja2-000000?style=flat&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![gevent](https://img.shields.io/badge/Server-gevent_WSGI-4B8BBE?style=flat)](https://www.gevent.org/)
[![SQLite](https://img.shields.io/badge/Storage-SQLite-003B57?style=flat&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Tor](https://img.shields.io/badge/Routing-Tor_optional-7D4698?style=flat&logo=torproject&logoColor=white)](https://www.torproject.org/)
![Platform](https://img.shields.io/badge/Platform-Linux_%7C_Windows-lightgrey?style=flat)
[![License](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)

<br/>

<p align="center">
  <b>A self-hosted, privacy-focused YouTube frontend.</b><br/>
  Browse and watch YouTube through your own local server, with configurable playback, interface and network settings, local subscriptions and playlists, and optional Tor routing.
</p>

</div>

---

## 📌 Executive Summary

**Saviyt** is a self-hosted YouTube frontend built around a Python server. It lets you access YouTube through a locally hosted interface instead of relying directly on the standard YouTube website: `server.py` runs a gevent WSGI server that maps URLs such as `http://127.0.0.1:8080/https://www.youtube.com/watch?v=…` onto its own Flask views, fetches the page data from YouTube server-side, and renders plain HTML from Jinja templates. Video streams, thumbnails and SponsorBlock data are proxied through the same server.

The project provides configurable playback preferences, interface customization, request routing and optional Tor integration, while subscriptions and playlists stay in local files instead of a Google account. The objective is a more customizable and locally controlled YouTube browsing experience.

Saviyt is built on [youtube-local](https://github.com/user234683/youtube-local) by user234683: the server, the data extractors, the templates and [`HACKING.md`](HACKING.md) come from that project, and the in-app bug-report link on error pages still points upstream. Saviyt adds its own branding in the page footer (version 0.2).

**Repository:** https://github.com/5aranx/Saviyt

---

## ✨ Key Features

### 🎬 Watching
- **Video playback:** default resolution from 144p to 2160p and a codec ranking for H.264, VP8/VP9 and AV1. At 360p and 720p the default prefers YouTube's integrated audio+video files; otherwise separate audio and video streams are merged in the browser through MediaSource (`av-merge.js`).
- **Player:** Plyr (default) or the browser's native player, seek-bar preview thumbnails from YouTube storyboards, optional autoplay, an optional default volume, and theater mode.
- **Subtitles:** default mode (off · manually created only · automatic when no manual track exists), preferred language, and a transcript table.
- **Downloads:** a download menu listing the available formats.
- **SponsorBlock support (optional):** skip segments are requested by a 4-character SHA-256 prefix of the video ID, through the local proxy.
- **Comments & related videos:** each can be always shown, shown on click or disabled; comments sort by top or newest.
- **Hotkeys:** keyboard controls for playback, seeking, fullscreen, captions and timestamp links (see Usage).

### 📚 Browsing & Local Data
- Search (with an OpenSearch descriptor for browser search bars), channel pages and tabs, playlists, comment pages, embed and Shorts URLs.
- **Subscription management:** local SQLite storage with tags, per-channel muting, optional automatic checking for new uploads and a Shorts toggle. Import from NewPipe JSON, Google Takeout JSON/CSV or OPML; export as Google Takeout JSON, NewPipe JSON or OPML.
- **Local playlists:** stored as JSON-lines text files, with their thumbnails downloaded to the data directory.

### 🔒 Privacy & Network
- **Self-hosted:** binds to `127.0.0.1` by default on a configurable port.
- **Tor integration:** route supported requests through a local Tor SOCKS5 proxy — everything except video, or video too. When YouTube answers `429` over Tor, Saviyt requests a new circuit through the Tor control port (`stem`) and retries.
- **Image routing:** thumbnails and avatars can be proxied through the server (`proxy_images`).
- **Configurable network:** port, Tor ports, and hidden switches for foreign addresses and foreign POST requests.

### 🎨 Interface
- Light, gray and dark themes, a choice of fonts, theater mode, and a settings page that writes straight back to `settings.txt`.

---

## 📐 System Architecture

```
┌────────────────────────────────── Browser ───────────────────────────────────┐
│ http://127.0.0.1:8080/https://www.youtube.com/watch?v=…                      │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ server.py — gevent WSGIServer, 127.0.0.1:port_number by default              │
│ site_dispatch: "/<domain>/<path>" → handler for the base domain              │
│ non-local POST requests → 403 unless allow_foreign_post_requests             │
└───────────┬───────────────────────┬─────────────────────────┬────────────────┘
            │ youtube.com           │ ytimg.com · ggpht.com   │ googlevideo.com
            │ youtube-nocookie.com  │ googleusercontent.com   │
            │ youtu.be              │ sponsor.ajay.app        │
            ▼                       ▼                         ▼
┌──────────────────────────┐  ┌──────────────────────┐  ┌──────────────────────┐
│ Flask yt_app             │  │ proxy_site           │  │ proxy_video          │
│ watch · search · channel │  │ thumbnails, avatars, │  │ Range requests,      │
│ playlist · comments      │  │ SponsorBlock API     │  │ retry when YouTube   │
│ subscriptions · settings │  │ passthrough          │  │ closes early         │
│ yt_data_extract · Jinja2 │  └─────┬────────────────┘  └─────┬────────────────┘
└───────────┬──────────────┘        │                         │
            ▼                       ▼                         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ util.fetch_url / fetch_url_response (urllib3) → YouTube, InnerTube API, CDNs │
│ optional Tor: SOCKS5h 127.0.0.1:tor_port · NEWNYM via control port on 429    │
│ local state: settings.txt · data/subscriptions.sqlite · data/playlists/*.txt │
└──────────────────────────────────────────────────────────────────────────────┘
```

YouTube responses arrive as "polymer" JSON. The `youtube/yt_data_extract/` package turns them into flat dictionaries, returning `None` for any field it cannot find instead of raising, so a layout change on YouTube's side degrades a page rather than breaking it. Continuation tokens for paging are built as protobuf messages in `youtube/proto.py`. [`HACKING.md`](HACKING.md) walks through the architecture in detail.

---

## ⌨️ Usage

Open **`http://127.0.0.1:8080`** — it redirects to the Saviyt home page with links to **Local playlists**, **Subscriptions**, the **Subscription Manager** and **Settings**. Any YouTube link opens through Saviyt when you prefix it with the server address:

```text
http://127.0.0.1:8080/https://www.youtube.com/watch?v=VIDEO_ID
```

Video hotkeys (`use_video_hotkeys`, on by default):

| Key | Action |
|---|---|
| `K` | Play / pause |
| `←` / `→` | Seek −5 s / +5 s |
| `J` / `L` | Seek −10 s / +10 s |
| `F` | Toggle fullscreen |
| `C` | Toggle captions |
| `T` | Copy a `youtu.be` link at the current timestamp |

---

## ⚙️ Configuration

Saviyt generates a `settings.txt` configuration file automatically on first start, filled with defaults. If a `settings.txt` already exists in the working directory it runs in **portable mode** (settings in `./`, data in `./data/`); otherwise it uses `~/.youtube-local/settings.txt` and `~/.youtube-local/data/`. The Settings page (`/youtube.com/settings`) edits the same file. The file is parsed with Python's `ast` module — only literal assignments to known settings are accepted, never executed code — and older settings files are upgraded in place.

### Network Settings

| Setting | Default | Description |
|---|---|---|
| `port_number` | `8080` | Server listening port |
| `route_tor` | `0` | Tor routing mode: `0` off · `1` on, except video · `2` on, including video |
| `tor_port` | `9150` | Tor SOCKS port |
| `tor_control_port` | `9151` | Tor control port used to request a new identity |
| `proxy_images` | `True` | Route images through the server |

### Playback Settings

| Setting | Default | Description |
|---|---|---|
| `default_resolution` | `720` | Preferred video resolution |
| `codec_rank_h264` · `codec_rank_vp` · `codec_rank_av1` | `1` · `2` · `3` | Codec preference order; ties go to the smaller file |
| `subtitles_mode` | `0` | Default subtitle mode: `0` off · `1` manual only · `2` automatic if manual unavailable |
| `subtitles_language` | `en` | Preferred subtitle language (ISO 639-1 code) |
| `autoplay_videos` | `False` | Automatic video playback |
| `use_sponsorblock_js` | `False` | Enable SponsorBlock |

### Interface Settings

| Setting | Default | Description |
|---|---|---|
| `theme` | `0` | Light (`0`), gray (`1`) or dark (`2`) theme |
| `theater_mode` | `True` | Theater mode |
| `comments_mode` | `1` | Comment visibility: `0` disabled · `1` always shown · `2` shown on click |
| `related_videos_mode` | `1` | Related video visibility: `0` disabled · `1` always shown · `2` shown on click |
| `video_player` | `1` | Video player selection: `0` browser default · `1` Plyr |

**Note:** The application creates default settings automatically. Refer to `settings.py` for the complete list of supported configuration options. Hidden settings — `allow_foreign_addresses`, `allow_foreign_post_requests` and `debugging_save_responses` — never appear on the Settings page and can only be changed in `settings.txt`.

---

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application |
| Flask + Jinja2 | Web application framework and HTML templates |
| Gevent | Concurrent networking and WSGI server |
| urllib3 | HTTP requests and connection pooling |
| PySocks | SOCKS proxy support |
| Stem | Tor integration (control-port `NEWNYM`) |
| Brotli | Compression support |
| defusedxml | Safe parsing of imported OPML files |
| cachetools | In-process TTL caches (channel metadata) |
| SQLite | Local subscription storage |
| Plyr 3.6.8 · vanilla JavaScript | Video player, MediaSource stream merging, hotkeys, SponsorBlock, transcripts |

---

## 🛡️ Security Considerations

- By default, the server listens only on `127.0.0.1`.
- Exposing the server to external networks requires additional security considerations: `allow_foreign_addresses` binds to `0.0.0.0`, and POST requests from non-local addresses are refused with `403` unless `allow_foreign_post_requests` is also enabled. Both are hidden settings and default to `False`.
- Avoid enabling foreign network access unless you understand the implications.
- Do not expose an unsecured instance directly to the public internet.
- Without Tor routing, requests to YouTube leave from your own IP address. The server prints `Tor routing is OFF - your Youtube activity is NOT anonymous` at startup when it is disabled.
- Keep dependencies updated.

---

## 🧪 Development

To install development dependencies and run the test suite:

```bash
pip install -r requirements-dev.txt
python -m pytest
```

`python -m pytest` (rather than plain `pytest`) keeps the top-level directory on the import path. `tests/conftest.py` blocks all network access during tests; `tests/test_util.py` covers the Tor exit-node retry logic against a saved `429` response. For contribution guidelines and architecture details, see [HACKING.md](HACKING.md).

`generate_release.py` builds a Windows release that bundles an embedded Python distribution (requirements: 7z and git, plus wine on Linux — see the script header and `HACKING.md`). It archives the `master` branch, while this repository's default branch is `main`, so adjust that line before building.

---

## 🗂️ Repository Structure

```
Saviyt/
├── server.py                      # gevent WSGI entry point: domain dispatch, image/video proxying, Range retries
├── settings.py                    # Settings schema + defaults, ast-based settings.txt parser, upgrades, /settings page
├── youtube/
│   ├── __init__.py                # Flask app (yt_app), theme and font injection, error pages
│   ├── watch.py                   # Watch, embed and Shorts pages; formats, captions, storyboards, transcripts
│   ├── search.py · channel.py · playlist.py · comments.py   # Search, channel tabs, playlists, comments
│   ├── subscriptions.py           # SQLite subscriptions: tags, mute, auto-check, import/export
│   ├── local_playlist.py          # Local playlists stored as JSON-lines text files
│   ├── util.py                    # fetch_url, Tor connection pool + new identity, InnerTube client definitions
│   ├── proto.py · proto_debug.py  # Protobuf continuation-token builders and a debugging helper
│   ├── yt_data_extract/           # Parsers that turn YouTube's polymer JSON into flat dictionaries
│   ├── templates/                 # Jinja2 pages (watch, channel, search, subscriptions, settings …) + shared.css
│   ├── static/                    # Light/gray/dark themes; av-merge, hotkeys, SponsorBlock, transcript scripts
│   │   └── modules/plyr/          # Bundled Plyr build + build instructions
│   └── opensearch.xml             # Browser search-engine descriptor
├── tests/                         # pytest suite (network disabled) + saved 429 response fixture
├── requirements.txt · requirements-dev.txt · pytest.ini
├── start_server.sh                # Linux launcher: creates/activates ./env, runs server.py in the background → server.log
├── run.bat                        # Windows launcher for a release bundle with an embedded .\python
├── generate_release.py            # Windows release builder (embedded Python distribution)
├── sync                           # Maintainer helper: commit all changes, pull --rebase, push
├── HACKING.md                     # Coding guidelines and architecture overview
└── LICENSE                        # GNU Affero General Public License v3
```

---

## 🚀 Quick Start Guide

### 1. Prerequisites

- **Python 3, up to 3.13.** `settings.py` still references `ast.Num`, `ast.Str` and `ast.NameConstant`, which Python 3.14 removed, so on 3.14 it fails as soon as it parses an existing `settings.txt`.
- Git
- pip
- A terminal or command prompt
- Optional: a running Tor client (SOCKS port 9150, control port 9151 by default) for Tor routing.

### 2. Clone the Repository

```bash
git clone https://github.com/5aranx/Saviyt.git
cd Saviyt
```

### 3. Create a Virtual Environment

**Linux / macOS:**

```bash
python3 -m venv env
source env/bin/activate
```

**Windows (PowerShell):**

```powershell
python -m venv env
.\env\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Start the Server

```bash
python server.py
```

The server uses port `8080` by default (`port_number` in `settings.txt`).

### 6. Open Saviyt

Visit **`http://127.0.0.1:8080`**. You can now access the locally hosted interface.

### 7. Linux Quick Start

Alternatively, after installing dependencies, you can use the included startup script. It creates `./env` if it is missing (without installing packages), activates it, launches the server in the background and writes output to `server.log`:

```bash
chmod +x start_server.sh
./start_server.sh
```

To inspect logs:

```bash
tail -f server.log
```

---

## 🙏 Acknowledgements

- **[youtube-local](https://github.com/user234683/youtube-local)** by user234683 — the upstream project behind the server, extractors, templates and `HACKING.md`.
- **[Plyr](https://github.com/sampotts/plyr)** — bundled media player build (3.6.8) in `youtube/static/modules/plyr/`.
- **[SponsorBlock](https://sponsor.ajay.app/)** — crowd-sourced skip-segment API. `sponsorblock.js` is adapted from the subscriptionfeed project on git.gir.st and embeds Geraint Luff's public-domain SHA-256 implementation.
- **[netfix](https://github.com/nickdesaulniers/netfix)** by Nick Desaulniers — the MediaSource buffering demo that `av-merge.js` is heavily modified from.

---

## 📄 License

Saviyt is distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

See [LICENSE](LICENSE) for the complete license text.

---

<div align="center">
  <sub>Built with Python — YouTube, served from your own machine.</sub><br/>
  <b>Maintained by Saransh Singh</b>
</div>
