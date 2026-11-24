---
name: official-image-sourcing
description: "Source official images with provenance, not stock."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [images, provenance, official, editorial, verification]
    related_skills: [research, osint]
---


# Official Image Sourcing — official images with provenance

Get the image the organization itself published, with verifiable provenance,
instead of stock or unlicensed agency photos.

## When to Use

- An article or report needs the official image of an announcement.
- You must credit the author and date of an image.
- The official page is behind a technical wall but the asset is public.

## When Not to Use

- Replacing a missing image with a generic or stock photo.
- Unlicensed agency imagery (Getty, Reuters, AP, AFP, EFE).
- Images of private individuals without a clear public source.

## Rules

- Prefer the organization's own post or press asset.
- A real photo from a media outlet is acceptable for editorial coverage with
  visible credit and source URL.
- If only a low-resolution, unrelated, or unverified image exists, leave the slot
  empty rather than substitute a generic one.
- Record the license or terms when the source states them.

## Provenance schema

```json
{
  "url_origen": "https://...",
  "post_origen": "https://...",
  "fecha": "2026-01-01",
  "fuente": "official account",
  "credito": "Name / Organization",
  "resolucion": "2400x1600",
  "sha1": "...",
  "license": "official press use",
  "verified_subject": true
}
```

## Procedure

1. Locate the official publication: post, press release, or public API.
2. Extract metadata: original URL, parent post, date, resolution.
3. Download the original, not the thumbnail; compute `sha1` to deduplicate.
4. Inspect the pixels: confirm the subject matches the article. Filename and
   provenance do not prove visual relevance.
5. Record the schema above before using the asset.

## Verification

- Check dimensions and that the file opens.
- Compare the subject with the text and with a second source if possible.
- Confirm the image is not a stock placeholder or a re-crop from another story.
- If the image is a screenshot, note that it is a screenshot.

## Deduplication

Organizations reuse the same graphic. Group by `sha1`; keep one canonical entry
with every place it appeared.

## Pitfalls

- A press page may serve a thumbnail under the original filename.
- Hotlinking can break; store a local copy when the license allows.
- Watermarked agency images are not free to reuse.
- An official account can repost third-party images; check the original credit.

## Worked example

Official announcement → public API returns `media_url_https` and dimensions →
download `?name=orig` → `sha1` matches an earlier asset → reuse the existing
entry and add the new post URL.

## Done criteria

- Every asset has a source URL, date, credit, resolution, and hash.
- The subject is visually verified against the article.
- Unverified or low-quality candidates are omitted, not replaced.
