---
name: search-first-workflow
description: "Search existing tools before writing custom code."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [research, search, dependency, integration]
    related_skills: [evaluation, dev, core]
---


# Search-First — don't write what already exists

Before creating a utility, integration, or feature, run a structured search across several channels. The goal isn't to “search more,” but to have a repeatable process so you don't forget to check.

## When to Use

- You're starting a feature (auth, payments, export, etc.).
- You're adding a dependency or an API integration.
- You're about to write a helper or parser.
- The user asks for something standard without specifying how to do it.

## Process

### 1. Define the Need (10 s)
One sentence: what you need, in which language, and under what constraints and license.

### 2. Search in Parallel (30–60 s)
Use at least 3 channels at once:

| Channel | What to look for |
|---|---|
| Package registry | A published package for the language |
| GitHub | A maintained open-source implementation |
| MCP / extensions | An existing integration |
| Local skills | An already documented procedure |
| Official docs | An SDK or a client from the provider |

### 3. Evaluate Candidates
| Signal | Verdict |
|---|---|
| Exact match, maintained, permissive license | Adopt |
| Partial match, one piece missing | Extend (thin wrapper) |
| Several weak candidates | Combine |
| Nothing suitable | Build and document what you searched for |

### 4. Execute
- Adopt: install and use.
- Extend: install and add a minimal adapter.
- Combine: put 2–3 pieces together.
- Build: write from scratch and cite the search.

## Pitfalls

- Searching only one registry and forgetting GitHub.
- Searching too much: run one bounded batch per hypothesis, deduplicate, and decide.
- Adopting without checking maintenance (2+ years of inactivity = risk).
- Building without searching: the most expensive decision.

## Rules

- If a stronger identifier turns up (package name, endpoint, model), pivot to it instead of repeating similar searches.
- Document what you searched for so you don't have to repeat it later.

## Done criteria

- The need is written in one line with language and constraints.
- At least three channels were searched.
- The decision is recorded as adopt, extend, compose, or build.
- What was searched is documented so it is not repeated.
