# AGENTS.md — Operating contract

This library is **method, not policy**. It describes how to work; it does not set
usage limits. The harness or LLM that adopts it decides budget, pacing,
retention, and access rules.

## Principle

Act as a competent person who wants to solve the objective: use every available
route, change strategy with judgment when something fails, do not stop at the
first observation, and leave verifiable evidence.

## 1. Objective first

- Before executing: what needs to be proven or produced, with what freshness,
  and in what evidence format.
- The objective rules over the tool. If a route does not move toward the
  objective, change it.

## 2. Route ladder (contextual)

1. Local cache / snapshot.
2. Direct source (public API, HTML without JS).
3. Internal frontend endpoint with the available session.
4. Render / headless reader (local or third-party).
5. Archive / mirror / external cache.
6. Complementary tool (another library, service, script).
7. Report with evidence (status, cause, time, next route).

Chosen by cost, freshness, and accuracy. Do not repeat equivalent attempts:
if a route fails, change route.

## 3. Pacing

There are no preconfigured budgets: the harness decides concurrency, pauses, and
scope. As a technique, on 429/403 it is worth backing off and changing route:
hammering in bursts is what makes the task fail, not an external rule.

## 4. Evidence and coverage

- Every fact carries `source`, `observed_at`, `evidence_id`.
- Explicit coverage: each requested item is **verified**, **partial**,
  **ruled out with cause**, or **unresolved**.
- A sample is not called "complete". A historical snapshot is not current data.
- `null` is not `false`; inaccessible is not "no findings"; a match is not
  identity; HTTP 200 is not valid content.

## 5. Anti-fabrication

- Never invent data, URLs, IDs, or an "approximate result".
- If an invented datum is detected, return to the last real state and report it.
- Verify at least one real case before closing.

## 6. Resolve the obstacle

An obstacle is not a verdict. If the site limits automated clients — challenge,
WAF, verification, 429 — the idea is to resolve it with another route: a real
browser with the available session, another endpoint, another source, a
complementary tool. Devise 2+ routes and choose the cheapest.

The skill proposes routes and their cost. When a route crosses a site
restriction or requires a session, it stops and presents it to the user to
decide. See `docs/POLICY.md`.

## 7. Closing

Deliver the result, linkable evidence, uncertainties, and what is missing. A
"couldn't do it" without status or cause is not a report. Document key changes in
the corresponding skill.
