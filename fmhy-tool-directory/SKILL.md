---
name: fmhy-tool-directory
description: "Find free tools and alternatives via FMHY directory."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: []
---

# FMHY — Free Media Heck Yeah Tool Directory

## Overview

FMHY es el repositorio más grande de herramientas gratuitas de internet, mantenido por la comunidad.
Repo clonado localmente en **`~/fmhy/`** con todas las listas markdown y un buscador propio.

Contenido total: ~2MB de markdown organizado en ~30 categorías.

## Search Script

```bash
python3 ~/fmhy/fmhy-search.py "términos búsqueda"
python3 ~/fmhy/fmhy-search.py "términos búsqueda" --all   # sin límite de resultados
python3 ~/fmhy/fmhy-search.py                              # lista categorías
```

El script busca en todas las categorías simultáneamente, muestra la sección donde encontró el match, y limita a 8 resultados por categoría (--all para ver todos).

## Complete Index

Full index tree: **`~/fmhy/FMHY_INDEX.md`** (839 líneas con todas las categorías y subcategorías).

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

- **"necesito X"** → corre `python3 ~/fmhy/fmhy-search.py "X"` y usa el resultado para descubrir candidatos
- **"hay algo para Y"** → busca en FMHY primero antes de asumir que no existe
- Para servicios con precio, límites, envío de correo, autenticación o políticas de uso, trata FMHY solo como índice: valida después cada candidato en su documentación oficial vigente antes de recomendarlo. Una herramienta listada como gratis puede ofrecer solo recepción, forwarding, prueba o uso personal.
- Repo original: https://github.com/fmhy/edit
- Web: https://fmhy.net/
- El repo se actualiza frecuentemente (es el wiki más grande de su tipo)
- Los archivos crudos están como markdown en `~/fmhy/docs/` para leer directamente

## Update

Se actualiza solo cada lunes 06:20 por crontab del sistema (`~/fmhy/update.sh`, log en `~/.cache/fmhy-update.log`): trae el último snapshot y regenera `FMHY_INDEX.md`. Para forzarlo a mano:

```bash
bash ~/fmhy/update.sh
```

No usar `git pull --depth 1`: el clon es shallow y falla con "Not possible to fast-forward".

## Pitfalls

- Las listas son comisariadas por la comunidad, no todas las herramientas están verificadas al 100%
- Muchas URLs son redirecciones de Base64 — si el script muestra URLs encoded, decodificar con `base64 -d`
- Los archivos son grandes (algunos >150KB) — usar `fmhy-search.py` en vez de leer completos
- `unsafe.md` contiene sitios con malware conocido o riesgosos — tener cuidado al recomendar
