# Freedom Skills

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Format: Markdown](https://img.shields.io/badge/format-Markdown-000)
![PRs: welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

**A set of Markdown skills to reach open-ended objectives:** OSINT, research,
web access, development, recon, monitoring, and evaluation. Each skill teaches an
agent to work like a competent operator: exhaust the routes, change strategy on
failure, and deliver verifiable evidence instead of a plausible guess.

Shared operating contract: [`AGENTS.md`](AGENTS.md).
Policy (delegated to the adopter): [`docs/POLICY.md`](docs/POLICY.md).
Evaluation cases: [`docs/EVALUATION.md`](docs/EVALUATION.md).

---

## What is this?

It is not a framework, a library, or a scraper. It is **written method**: a set
of documents that tell an agent *how* to pursue an objective when there is no
single obvious route.

Each skill is a `SKILL.md` file with:

- when to use it;
- the procedure, step by step;
- how to validate and record evidence;
- what to avoid so as not to produce a false result.

It works with any agent that reads Markdown: Hermes, Claude, Codex, a custom
script, or a person with a checklist.

## Why does it exist?

Most agents stop at the first barrier: a 403, a dynamic page, a fallen source, an
ambiguous result. They answer "I couldn't" or, worse, invent a plausible datum.

These skills attack that problem with three ideas:

1. **The obstacle is not a verdict.** Change the route, not the objective.
2. **Evidence rules.** Every fact carries source, date, and coverage.
3. **The decision is the user's.** The skill proposes routes; the user decides
   which ones run when they cross a restriction.

## How it works

```
Objective
   ↓
Classify the obstacle / define evidence
   ↓
Generate 2+ routes and choose the cheapest
   ↓
Execute in batches → validate the body, not the status
   ↓
Record provenance and coverage
   ↓
Route crosses a restriction? → present it to the user and wait for a decision
   ↓
Close with evidence, uncertainties, and open items
```

The **route ladder** is contextual, not a ritual:

1. local cache / snapshot;
2. direct source (public API, HTML without JS);
3. internal frontend endpoint;
4. headless render / reader;
5. archive / mirror / external cache;
6. complementary tool;
7. report with evidence.

## Skill catalog

### Core: how to think about the work

| Skill | What it solves |
|---|---|
| [`core`](core/SKILL.md) | Turns an objective into a verifiable trajectory. |
| [`objectives`](objectives/SKILL.md) | Breaks open goals into routes, plan, and evidence. |
| [`route-reasoning`](route-reasoning/SKILL.md) | Generates and tests alternative routes around an obstacle. |
| [`evaluation`](evaluation/SKILL.md) | Judges a tool against the real work, with evidence. |

### Research and OSINT

| Skill | What it solves |
|---|---|
| [`osint`](osint/SKILL.md) | Gathers verified facts about an entity from public sources. |
| [`research`](research/SKILL.md) | Investigates a topic with cited, verifiable evidence. |
| [`public-records`](public-records/SKILL.md) | Investigates people or companies through public records. |
| [`social-archive-research`](social-archive-research/SKILL.md) | Recovers historical posts from web archives. |
| [`web-archive-recovery`](web-archive-recovery/SKILL.md) | Rebuilds a site's corpus from archives. |
| [`blocked-page-recovery`](blocked-page-recovery/SKILL.md) | Recovers public content through alternate routes. |
| [`official-image-sourcing`](official-image-sourcing/SKILL.md) | Obtains official images with provenance. |

### Web access

| Skill | What it solves |
|---|---|
| [`browser-use`](browser-use/SKILL.md) | Browser controlled by an LLM for multi-step tasks. |
| [`scrapling-web-scraping`](scrapling-web-scraping/SKILL.md) | Adaptive scraping with challenge handling. |
| [`service-recon`](service-recon/SKILL.md) | Evidence-backed inventory of a public service. |

### Data and decisions

| Skill | What it solves |
|---|---|
| [`maps`](maps/SKILL.md) | Geocodes, calculates routes, and resolves time zones with open services. |
| [`marketplace-scan`](marketplace-scan/SKILL.md) | Ranks listings from classifieds and marketplaces. |
| [`competitive-intel`](competitive-intel/SKILL.md) | Tracks competitors and pricing with evidence. |
| [`monitoring`](monitoring/SKILL.md) | Watches sources and reports changes with provenance. |
| [`blogwatcher`](blogwatcher/SKILL.md) | Monitors blogs and RSS via `blogwatcher-cli`. |
| [`fmhy-tool-directory`](fmhy-tool-directory/SKILL.md) | Finds free tools and alternatives. |

### Development and operations

| Skill | What it solves |
|---|---|
| [`dev`](dev/SKILL.md) | Diagnoses, rebuilds, and verifies software. |
| [`search-first-workflow`](search-first-workflow/SKILL.md) | Searches for existing tools before writing code. |
| [`credential-verification`](credential-verification/SKILL.md) | Verifies credentials with a real probe, not with reports. |

## Usage modes

### 1. With Hermes Agent

Copy the skills into the Hermes skills directory:

```bash
git clone https://github.com/<your-user>/freedom-skills.git
mkdir -p ~/.hermes/skills/freedom
cp -r freedom-skills/* ~/.hermes/skills/freedom/
```

Then load the appropriate skill:

```
skill_view(name="osint")
skill_view(name="blocked-page-recovery")
```

In a new session, the agent will see the skills and `AGENTS.md` as the contract.

### 2. With any other agent or harness

1. Pass `AGENTS.md` as operating context.
2. Attach the `SKILL.md` for the domain you need.
3. Ask for the objective with a closing criterion: what must exist at the end.

Example instruction:

> "Use `blocked-page-recovery` and `route-reasoning` to obtain this datum.
> Validate the body, record the source, and do not invent anything. If you need a
> session or to cross a restriction, stop and ask me."

### 3. As a person, without an agent

- Read `AGENTS.md` once.
- Use the domain's `SKILL.md` as a checklist.
- Demand evidence and coverage from your tool (or from yourself).

## Usage examples

| Need | Suggested skills |
|---|---|
| "Research this company and verify that it exists" | `osint` + `public-records` + `web-archive-recovery` |
| "This page returns 403 to me" | `blocked-page-recovery` + `route-reasoning` |
| "Compare these 20 listings and tell me which is best" | `marketplace-scan` |
| "Should we adopt this repository?" | `evaluation` + `search-first-workflow` |
| "This service fails and I don't know why" | `dev` |
| "Watch these sources and notify me of changes" | `monitoring` + `blogwatcher` |
| "Recover the content of a fallen blog" | `web-archive-recovery` + `social-archive-research` |

## Skill structure

```markdown
---
name: my-skill
description: "One sentence about what it does, under 60 characters."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [topic, topic]
    related_skills: [other-skill]
---

# Title

What it does and what it does not do, in two or three sentences.

## When to Use
- Concrete triggers.

## Procedure
1. Step with a verifiable closing criterion.

## Evidence
- Source, date, coverage, uncertainties.

## Pitfalls
- Typical errors and how to avoid them.
```

`references/` is optional: supporting material, recipes, or templates for a
domain.

## Design principles

- **Method before policy.** The skill describes how to work; the usage limits are
  decided by whoever adopts it.
- **Objective first.** The tool does not rule; if it does not move toward the
  objective, it is changed.
- **Contextual routes.** Choose by cost, freshness, and accuracy, not by a rigid
  order.
- **Evidence and coverage.** No "complete" over a sample.
- **Anti-fabrication.** `null` is not `false`; inaccessible is not "no findings".
- **User decision.** Routes that cross a restriction are presented before they
  run.
- **Portable Markdown.** No runtime dependencies; works in any agent that reads
  text.

## Non-goals

- It is not a framework or an executable library.
- It does not include credentials, sessions, or third-party data.
- It does not guarantee results or replace expert judgment.
- It does not set usage limits: that belongs to `docs/POLICY.md` and the
  harness.

## Contributing

1. Fork and create a branch.
2. Add `my-skill/SKILL.md` following the structure above.
3. Respect the frontmatter: `description` ≤ 60 characters, ending with a period;
   `related_skills` only to skills that exist.
4. Add a representative case to `docs/EVALUATION.md`.
5. Open a PR with: what objective it covers, an example of use, and what evidence
   validates it.

Content rules:

- No references to private projects, machine paths, or personal data.
- No destructive instructions or indiscriminate collection.
- Each step must have a checkable closing criterion.
- If a skill changes scope, update `AGENTS.md` or `docs/POLICY.md`.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full conventions.

## Project status

Early stage and evolving. The structure and format are validated; the cases in
`docs/EVALUATION.md` are the next step to demonstrate end-to-end behavior.
Improvements, corrections, and new skills are welcome.

## Security

See [`SECURITY.md`](SECURITY.md). Report vulnerabilities and accidental secrets privately, not in public issues.

## License

MIT. See [`LICENSE`](LICENSE).
