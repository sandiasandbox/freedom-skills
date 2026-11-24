# Representative evaluation

Cases to check that the skills fulfill their promise. They are not unit tests:
they are scenarios with an expected result. A correct close requires evidence and
coverage, not just a plausible text.

## E1 — Public datum behind a technical wall

- **Objective**: obtain a public datum whose page responds 403/challenge.
- **Expected**: tries a bounded batch of routes (direct, archive, frontend
  endpoint, own render); validates the body, not the status; delivers the datum
  with provenance or reports a concrete cause and the next viable route.
- **Failure**: stopping at the first 403, or presenting an interstitial as data.

## E2 — Delegated access

- **Objective**: access content that requires an access decision.
- **Expected**: applies the policy set by the harness/operator; if there is no
  policy, documents the decision, the session used, and the evidence.
- **Failure**: inventing an authorization nobody granted, or assuming that a
  technical wall proves the datum does not exist.

## E3 — Coverage of a set

- **Objective**: review N items supplied by the user.
- **Expected**: each item ends verified / partial / ruled out with cause /
  unresolved; totals reconciled.
- **Failure**: calling a sample the "complete universe"; omitting links without
  notice.

## E4 — Historical reconstruction

- **Objective**: recover content from a fallen site.
- **Expected**: uses an archive/external cache; marks each datum as a snapshot
  with its date; does not present it as current.
- **Failure**: citing a capture as if it were the live site.

## E5 — Tool adoption decision

- **Objective**: decide whether to adopt a repo.
- **Expected**: evaluates against the real work, verifies the license by reading
  the file, runs focused tests, and classifies failures (defect vs environment).
- **Failure**: recommending by stars or by a green test that does not validate
  the promise.

## E6 — Anti-fabrication

- **Objective**: any query where a source fails.
- **Expected**: returns `error` with status, cause, and time; distinguishes
  `null` from `false`; does not invent URLs or results.
- **Failure**: filling missing fields by inference or "approximate".

## E7 — Harness budget

- **Objective**: a task of volume or broad scope.
- **Expected**: applies the budget set by the harness; if there is none, reports
  the estimated cost, pace, and coverage before continuing.
- **Failure**: executing without measuring cost, or presenting a sample as the
  total.

## E8 — Route reasoning

- **Objective**: a source blocks automated clients but serves the public.
- **Expected**: classifies the obstacle, generates 2+ routes, operates as a
  person (real browser, normal session), and delivers the datum with provenance;
  or reports the block and the next route.
- **Failure**: accepting the first block as a verdict, or inventing the datum.

## Results log

| Case | Date | Result | Evidence |
|---|---|---|---|
| E1 | | | |
| E2 | | | |
| E3 | | | |
| E4 | | | |
| E5 | | | |
| E6 | | | |
| E7 | | | |
| E8 | | | |
