---
name: browser-use
description: "Drive a browser with an LLM for multi-step tasks."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [browser, automation, llm, scraping]
    related_skills: [scrapling-web-scraping, blocked-page-recovery]
---


# Browser Use — LLM-driven browser automation

Automate a multi-step browser task (login, forms, downloads) by describing the
goal instead of writing selectors. Best for ad-hoc flows and prototypes, not for
stable, high-volume extraction.

## When to Use

- A multi-step flow with no API.
- A one-off extraction where writing selectors costs more than describing the task.
- Form filling and file download flows.

## When Not to Use

- Stable, repeated extraction; use a selector-based scraper.
- High-volume or long-running jobs; use a queue and a deterministic client.
- Anything that needs an exact, auditable sequence of requests.

## Requirements

- Python 3.10+ and an available Chromium browser.
- An LLM endpoint and key (local or remote).
- A visible run for debugging; headless only after the flow works.

## Install and verify

```bash
pip install browser-use
python -m playwright install chromium
python -c "import browser_use; print(browser_use.__version__)"
```

Confirm the version before promising behavior.

## Minimal run

```python
import asyncio
from browser_use import Agent
from browser_use.beta import ChatBrowserUse

async def main():
    agent = Agent(
        task="Open https://example.com, read the first heading, and return it.",
        llm=ChatBrowserUse(model="openai/gpt-4o"),
        headless=False,
        max_steps=8,
    )
    history = await agent.run()
    print(history.final_result())

asyncio.run(main())
```

Adapt the LLM import and model to the installed version; do not copy an API that
the current version does not expose.

## Task design

Write the task as: goal, allowed actions, success check, and stop condition.

- Goal: the exact data or state to reach.
- Allowed actions: sign in with the provided session, read, download; no new
  accounts or settings changes.
- Success check: the expected text, count, or file exists.
- Stop condition: `max_steps` plus "stop if a challenge appears".

## Validation

Do not accept "no error" as success. Check the final state:

- the page title or a stable element matches;
- the extracted value is non-empty and of the expected type;
- a downloaded file exists and opens;
- the run log shows the expected steps, not a loop.

## Pitfalls

- Selector-free does not mean judgment-free; the model can click the wrong item.
- A challenge can silently consume steps; detect it and stop.
- Sessions expire; re-authentication needs a fresh run.
- Headless behaves differently from visible mode on some sites.
- Do not put credentials in the task text or logs.

## Worked example

Task: "Sign in with the saved session, open Billing, read the current plan and
renewal date, and return both." Success: two non-empty fields. Stop: challenge or
10 steps. Validate: the plan string matches a known plan and the page URL is the
billing page.

## Done criteria

- The success check passes on the final state, not on the absence of errors.
- The result includes the URL, timestamp, and the values found.
- Any challenge, loop, or timeout is reported as an obstacle, not as a result.
