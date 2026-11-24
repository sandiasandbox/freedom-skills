---
name: fmhy-tool-directory
description: "Find free tools and alternatives via FMHY directory."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [tools, directory, free, alternatives, fmhy]
    homepage: https://fmhy.net/
---


# FMHY — Free Media Heck Yeah Tool Directory

## Overview

FMHY is the largest repository of free tools on the internet, maintained by the community.
The repo is cloned locally at **`~/fmhy/`**, with all the Markdown lists and its own search tool.

Total content: ~2MB of Markdown organized into ~30 categories.

## Search Script

```bash
python3 ~/fmhy/fmhy-search.py "términos búsqueda"
python3 ~/fmhy/fmhy-search.py "términos búsqueda" --all   # no result limit
python3 ~/fmhy/fmhy-search.py                              # list categories
```

The script searches all categories at once, shows the section where it found each match, and limits results to 8 per category (use `--all` to see them all).

## Complete Index

Full index tree: **`~/fmhy/FMHY_INDEX.md`** (839 lines with all categories and subcategories).

## Main Categories

| Category | File | Size | Description |
|----------|------|------|-------------|
| AI | `ai.md` | 54KB | Chatbots, local models, TTS, voice, benchmarks |
| Audio/Music | `audio.md` | 87KB | Streaming, ripping, players, editors, plugins |
| Beginners Guide | `beginners-guide.md` | 12KB | Intro to piracy/free resources |
| Developer Tools | `developer-tools.md` | 103KB | IDEs, git, API, DB, hosting, reverse eng |
| Downloading | `downloading.md` | 18KB | Software sites, indexers, downloaders |
| Educational | `educational.md` | 171KB | Science, math, languages, coding, cybersecurity |
| File Tools | `file-tools.md` | 42KB | Managers, converters, encryption, cloud, PDF |
| Gaming | `gaming.md` | 102KB | Repacks, emulators, ROMs, browser games |
| Gaming Tools | `gaming-tools.md` | 116KB | Launchers, mods, homebrew, per-game tools |
| Image Tools | `image-tools.md` | 74KB | Editors, upscale, effects, compression |
| Internet Tools | `internet-tools.md` | 82KB | Browsers, extensions, search, email, VPN |
| Linux/macOS | `linux-macos.md` | 83KB | Software, audio, image, gaming for *nix |
| Misc | `misc.md` | 157KB | Food, travel, news, shopping, fun sites |
| Mobile (Android/iOS) | `mobile.md` | 142KB | Apps, mods, manga, YouTube, emulation |
| Non-English | `non-english.md` | 111KB | Content in non-English languages |
| Privacy/Adblock | `privacy.md` | 54KB | Adblock, tracker blocking, VPN, DNS |
| Reading | `reading.md` | 80KB | Books, comics, manga, audiobooks |
| Social Media Tools | `social-media-tools.md` | 68KB | YouTube, Twitter, Instagram, Reddit tools |
| Storage | `storage.md` | 41KB | Cloud storage, file hosts, encryption |
| System Tools | `system-tools.md` | 47KB | Windows/macOS utils, hardware, audio |
| Text Tools | `text-tools.md` | 48KB | Grammar, translation, OCR, writing |
| Torrenting | `torrenting.md` | 14KB | Trackers, clients, private trackers |
| Unsafe | `unsafe.md` | 8KB | High-risk sources |
| Video Streaming | `video.md` | 109KB | Streaming sites, anime, live TV |
| Video Tools | `video-tools.md` | 47KB | Downloaders, converters, players |

## Usage Tips

- **“I need X”** → run `python3 ~/fmhy/fmhy-search.py "X"` and use the results to find candidates.
- **“Is there anything for Y?”** → search FMHY first before assuming nothing exists.
- For services with pricing, limits, email sending, authentication, or usage policies, treat FMHY only as an index. Verify each candidate against its current official documentation before recommending it. A tool listed as free may only offer receiving, forwarding, a trial, or personal use.
- Original repo: https://github.com/fmhy/edit
- Website: https://fmhy.net/
- The repo is updated frequently (it's the largest wiki of its kind).
- The raw Markdown files are in `~/fmhy/docs/` if you want to read them directly.

## Update

The system crontab updates it automatically every Monday at 06:20 (`~/fmhy/update.sh`, log at `~/.cache/fmhy-update.log`). It fetches the latest snapshot and regenerates `FMHY_INDEX.md`. To force an update manually:

```bash
bash ~/fmhy/update.sh
```

Do not use `git pull --depth 1`: the clone is shallow, and the command fails with “Not possible to fast-forward”.

## Pitfalls

- The lists are community-curated; not all tools are 100% verified.
- Many URLs are Base64 redirects. If the script shows encoded URLs, decode them with `base64 -d`.
- The files are large (some >150KB); use `fmhy-search.py` instead of reading them in full.
- `unsafe.md` contains sites known to host malware or otherwise pose risks; be careful about recommending them.

## Done criteria

- The query is run and the relevant categories are covered.
- Each candidate is verified against its current official documentation.
- No unverified tool is presented as working.
