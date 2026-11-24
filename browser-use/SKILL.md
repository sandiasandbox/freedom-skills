---
name: browser-use
description: "Drive a browser with an LLM for multi-step tasks."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [browser, automation, llm, scraping]
    related_skills: [scrapling-web-scraping, blocked-page-recovery]
---

# Browser Use — browser controlled by an LLM

Browser automation for ad-hoc multi-step tasks (login, forms, downloads) without
writing selectors.

## When to Use

- A multi-step flow that has no API.
- Rapid prototyping of an extraction.
- Form automation.

## Requirements

- Python and an available Chromium browser.
- An LLM compatible with the library (local or remote).
- Install the tool and verify that the CLI responds before promising anything.

## Typical use

1. Install the library in an isolated environment.
2. Define the task in natural language.
3. Run in visible mode to debug; headless for production.
4. Validate the result; do not assume success from "no error".

## Rules

- Verify the actual installation and version, do not assume them.
- Do not put credentials in the prompt or in logs.
- Prefer the official API when it exists; reserve the browser for what does not
  have one.
- The pace and scope are set by the operator/harness; the browser does not
  configure them.
- If the site limits automated clients but serves the public, use a real browser
  with the available session and the pace of a normal user.
