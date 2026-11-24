---
name: social-archive-research
description: "Recover historical social posts from web archives."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [social, archives, wayback, history, research]
    related_skills: [web-archive-recovery, blocked-page-recovery, research]
---


# Social Archive Research — historical posts without login

Reconstruct the public history of an account or brand from public pages and web
archives, without authentication and without inventing missing posts.

## When to Use

- Investigate the past public activity of an account or brand.
- Verify what was published and when.
- Recover content that is no longer live.

## When Not to Use

- Private accounts or content behind a login.
- Real-time monitoring; use `monitoring`.
- Establishing authorship of an unattributed post.

## Step 1 — Confirm the handle

Handles change and icons lie. Confirm the identifier against archived links from
the official site: `instagram.com/`, `x.com/`, `twitter.com/`, `facebook.com/`,
`rel=publisher`, `article:publisher`. Treat a handle as confirmed only when at
least two independent sources agree (site link plus a dated profile snapshot).

## Step 2 — Capture public profile metadata

From the live logged-out profile, record: display name, bio, follower and
following counts, post count, and the latest visible post URLs. Store the capture
timestamp.

## Step 3 — Capture individual posts

Public post pages often expose an embed or metadata endpoint with the text,
timestamp, and media. Extract from the embed, not from the rendered UI. If the
embed is unavailable, use the archived page.

## Step 4 — Use archives for older periods

For each year, request an archived copy of the profile or post and record the
snapshot timestamp. Archives are dated evidence, not current state.

## Evidence schema

```json
{
  "handle": "example",
  "platform": "instagram",
  "post_id": "C1a2b3",
  "url": "https://...",
  "published_at": "2016-04-02T10:00:00Z",
  "captured_at": "2026-01-01T00:00:00Z",
  "text": "...",
  "media": ["https://..."],
  "source_type": "archive",
  "snapshot_date": "2016-04-03",
  "confidence": "high"
}
```

## Pitfalls

- Renamed or lookalike handles; verify against the official site, not search.
- Archive services throttle; use one serial queue with backoff.
- A snapshot shows the page at capture time, not its current state.
- Deleted posts may survive only in embeds or third-party indexes.
- Follower counts from different dates are not comparable.

## Worked example

Confirm the handle from the archived site footer, capture the 2016 profile
snapshot, extract 12 post URLs, fetch each embed, and return a JSONL file with
`published_at`, `captured_at`, `snapshot_date`, and `source_type`.

## Done criteria

- The handle is confirmed by two independent sources.
- Every post has a source, a publication date if available, and a capture date.
- Missing posts are listed as gaps, not reconstructed by inference.
