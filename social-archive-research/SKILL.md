---
name: social-archive-research
description: "Recover historical social posts from web archives."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [social, archives, wayback, history, research]
    related_skills: [web-archive-recovery, blocked-page-recovery, research]
---

# Social Archive Research — recover historical posts without logging in

Reconstruct the public history of an account or brand from web archives, without authenticating or making anything up.

## When to Use

- Investigate the past public activity of an account or brand.
- Verify what was posted and when.
- Recover content no longer on the live web.

## Workflow

1. **Confirm the handle** against links on the archived official site; handles change, and icons can be wrong.
2. **Get public profile metadata** from the live version without logging in (description, followers, latest links).
3. **Get individual posts** from public pages or embed endpoints; validate the response body.
4. **Use web archives** for older periods (see `web-archive-recovery`).
5. **Record** the capture date and source type for each data point.

## Rules

- An archived copy is a dated snapshot; do not present it as the current state.
- Distinguish confirmed handles from similar accounts or accounts that have been renamed.
- Do not use unverified third-party captures as primary sources.
- Match the pace to what the service can handle: a serial queue with backoff.
