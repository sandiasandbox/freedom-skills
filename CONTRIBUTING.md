# Contributing

Thank you for contributing. This is a Markdown skill pack: the unit of work is a
`SKILL.md`, plus the shared contract and guides.

## Ways to contribute

- Add a new skill.
- Improve a procedure, an evidence schema, or the done criteria.
- Fix an error, a broken link, or an unclear step.
- Add an evaluation case to [`docs/EVALUATION.md`](docs/EVALUATION.md).
- Report an issue or propose a safer wording.

## Conventions

### Frontmatter

```yaml
---
name: my-skill
description: "One sentence, under 60 characters, ending with a period."
version: 1.0.0
author: Original Author (upstream), Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [topic, topic]
    homepage: https://example.com   # only when documenting a third-party tool
    related_skills: [other-skill]
---
```

- `name` matches the folder, lowercase with hyphens.
- `description` ≤ 60 characters, ends with a period, states when to use it.
- `related_skills` points only at skills that exist in this repository.
- `platforms` lists what the procedure actually supports.

### Body

Follow the pack's structure, in English:

- `When to Use` and `When Not to Use`.
- `Inputs` or `Requirements`.
- `Procedure` or `Workflow`, each step with a checkable completion criterion.
- An evidence or output schema (JSON) when the skill produces structured data.
- `Pitfalls`.
- A short `Worked example`.
- `Done criteria`: what must exist for the task to count as finished.

### Content rules

- No machine-local paths, no secrets, no personal data, no origin traces.
- No destructive instructions or indiscriminate collection.
- Keep the shared principles from [`AGENTS.md`](AGENTS.md): objective first, two
  or more routes, evidence with source and date, explicit coverage, no
  fabrication, and a user decision before a consequential action.
- Do not re-encode usage limits; that belongs to [`docs/POLICY.md`](docs/POLICY.md).

## Process

1. Fork the repository and create a branch.
2. Make the change.
3. Add or update a representative case in `docs/EVALUATION.md`.
4. Verify: frontmatter parses, `description` ≤ 60, `related_skills` resolve,
   no untranslated passages, no broken relative links, `git diff --check` clean.
5. Open a pull request stating: the objective it covers, an example input, and
   the evidence that verifies the result.

## Attribution

If a skill documents a third-party tool or service, credit the upstream author in
`author` and add `homepage` in the metadata.
