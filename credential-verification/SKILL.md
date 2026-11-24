---
name: credential-verification
description: "Verify API credentials by probing, not by reports."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [credentials, api-keys, preflight, verification]
    related_skills: [dev, evaluation]
---


# Credential Verification — keys that work, not just keys reported to work

Rotation status, counters, and dashboards can be stale. The only reliable signal
is a real request to the provider endpoint with the exact key.

## When to Use

- Preflight fails with 401/403 although a report shows credit.
- `.env` handling changed and keys must be updated without loss.
- Before a long run, confirm the keys work.

## When Not to Use

- A provider with no safe, cheap probe endpoint; use its documented status call.
- Production traffic as a test.
- Any check that would print or transmit a key in plain text to a third party.

## Probe matrix

| Result | Meaning | Fix |
|---|---|---|
| 200 + quota headers | Healthy | None |
| 401 invalid key | Bad or revoked | Rotate the key |
| 402 insufficient balance | Valid key, no credit | Top up or switch key |
| 403 scope/permission | Valid key, wrong scope | Fix permissions |
| Timeout/5xx | Provider or network | Retry later, check status page |

For LLM gateways, use the cheapest valid endpoint of that provider, not a
habitual one. Distinguish invalid key from insufficient funds.

## Procedure

1. Inventory key names and locations; never print values.
2. Pick one cheap probe per provider.
3. Probe each key; record status, quota headers, and timestamp.
4. Classify per the matrix.
5. Report which keys work, which do not, and the next action.

## Inventory schema

```json
{
  "name": "PROVIDER_API_KEY",
  "location": ".env | env | credentials file | skill text",
  "present": true,
  "probe": {"status": 200, "quota_remaining": "42", "observed_at": "..."},
  "state": "healthy|invalid|no-balance|no-scope|unknown"
}
```

## Presence ≠ integration

- **Credentials**: which keys exist and where.
- **Integration**: what the agent can call right now.

Do not say "integrated" because a key exists; say "available but not integrated"
or the reverse.

## Pitfalls

- A counter can be stale; trust the probe.
- A key can be valid for one endpoint and not another.
- A tracked `.env` overwrites on pull; back up before pulling and restore active
  keys after.
- A hardcoded key in documentation is a rotation risk.
- Never print a value, not even a prefix.

## Worked example

Inventory finds two keys. Probe A returns 200 with quota 12; probe B returns 402.
Report A healthy, B no-balance, and recommend rotating B, without printing either
value.

## Done criteria

- Every key has a probe result and a state.
- 401, 402, and 403 are distinguished.
- No key value appears in logs or output.
- The report separates availability from integration.
