---
name: official-image-sourcing
description: "Source official images with provenance, not stock."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [images, provenance, official, editorial, verification]
    related_skills: [research, osint]
---

# Official Image Sourcing — Official Images with Provenance

Obtain the image the organization itself published, with verifiable provenance, instead of using stock images or images from agencies you are not licensed to use.

## When to Use

- An article or report needs the official image for an announcement or press release.
- An image's authorship and date need to be verified.
- A technical barrier prevents access to the official page, but the information is public.

## Workflow

1. **Locate the official publication** (post, press release, public API).
2. **Extract metadata**: original URL, source publication, date, resolution.
3. **Download the original** (not the thumbnail) and calculate a hash for deduplication.
4. **Inspect the image itself**: confirm that the subject matches the content. Provenance and the filename do not prove visual relevance.
5. **Record**: `url_origen`, `post_origen`, `fecha`, `fuente`, `crédito`, `resolución`, `sha1`.

## Rules

- Prefer the official image; avoid stock images and images from agencies you are not licensed to use.
- If the only available image is low-quality, unrelated, or unverified, leave the space blank rather than substituting a generic image.
- Do not present an image retrieved from an archive as current.
- Preserve the credits and the link to the source.
