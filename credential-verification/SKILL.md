---
name: credential-verification
description: "Verify API credentials by probing, not by reports."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [credentials, api-keys, preflight, verification]
    related_skills: [dev, evaluation]
---

# Credential Verification — keys that work, not just keys reported to work

## Principle

Rotation status, counters, and dashboards can be out of date. The only reliable signal is a **real request** to the provider's endpoint using the exact key.

## When to Use

- The preflight fails with 401/403 even though a report shows available credit.
- `.env` handling has changed, and you need to update without losing keys.
- Before a long run, confirm that the keys work.

## Probe

- Make a minimal request to the provider's endpoint using the key.
- `200` + quota headers = healthy.
- `401` = invalid or revoked key.
- `402` = valid key, no balance. The fix is different.

For LLM gateways, use the provider's cheapest valid endpoint, not the one you reach for out of habit. Distinguish an invalid key from insufficient funds.

## Inventory without leaking secrets

Never print values. Extract only names and status:

- Local `.env` files.
- `<VAR>_FILE` variables (indirect references to files).
- Keys embedded in documentation: flag them as a rotation risk.

## Presence ≠ integration

- **Credentials**: which keys exist and where.
- **Integration**: what the agent can call right now.

Don't say “it's integrated” just because a key exists. Say “it's available but not integrated,” or vice versa.

## Rules

- Test all keys before diagnosing the pipeline.
- Do not print key values.
- If an `.env` file is tracked, back it up before a pull and restore the active keys afterward; do not roll back credential rotation at runtime.
