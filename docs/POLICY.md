# Policy — delegated to the adopter

This repository **includes no usage limits**: no concurrency caps, no request
budgets, no retention rules, no access policy. The harness or LLM that adopts
these skills decides, case by case:

- time and request budget;
- concurrency and pacing;
- retention and data handling;
- which sources and sessions are admissible;
- legal compliance and authorization.

The skills describe method and quality; they do not grant authorization and are
not legal advice. If the harness imposes limits, the skills respect them; if it
imposes none, the skills add none.

Technical recommendations (not restrictions): back off on 429/403, validate the
response body, record provenance and date.

When a route crosses a site restriction or requires a session, the skill presents
it to the user and waits for their decision before executing it.
