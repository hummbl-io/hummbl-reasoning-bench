# Methodology

This document is the operating protocol for every experiment in this repo. Deviations require a documented amendment in the experiment's prereg, not silent change.

## 1. Pre-registration (mandatory)

Every experiment MUST have a prereg doc at `docs/prereg/<YYYY-MM-DD>-<slug>.md` committed BEFORE any data collection or run begins. The prereg specifies:

- **Hypotheses** (H1, H2, ...) — falsifiable statements with directionality
- **Counter-hypotheses** — what we'd see if the main hypothesis is wrong
- **Measurement protocol** — exact metrics, sampling method, seed, dataset version
- **Prediction** — what we expect to observe under H1, under counter-hypothesis
- **Decision rule** — what outcome counts as confirming, falsifying, ambiguous
- **Prior-art audit** — explicit grep for prior work on the claim being tested
- **Stop conditions** — when to abandon vs continue

Amendments mid-experiment are allowed but must be appended to the prereg with timestamp + reason, never silently edited.

## 2. Experiment registry (`_state/experiments.jsonl`)

Append-only JSONL. One line per experiment-state-change event. Krineia-aligned:

- Never edit, never delete
- Schema: `{ts, experiment_id, event_type, fields...}`
- Event types: `prereg`, `started`, `paused`, `resumed`, `amended`, `completed`, `falsified`, `abandoned`, `retracted`
- Receipt for every state change

## 3. Falsification log

When an experiment's prediction is falsified OR the methodology was wrong:

- File: `docs/falsified/<experiment-slug>.md`
- Content: what was predicted, what was observed, what went wrong, what we learned
- This is a first-class output, not a failure to hide. Mining failures is the highest-EV research.

## 4. Counterpoint discipline

Every test of a claim that HUMMBL prefers to be true MUST include a counter-hypothesis check. We do not run experiments that can only confirm priors.

## 5. Replication-first sequencing

- Replicate published claims under controlled conditions BEFORE running HUMMBL-original experiments
- HUMMBL-original work earns credibility by surviving the replication discipline first
- A failed replication of a published claim is a valuable output (not embarrassing — informative)

## 6. Reproducibility minimums

For any experiment that runs code or models:

- Fixed seeds documented in prereg
- Pinned dependency versions (`requirements.txt` or `pyproject.toml` with locks)
- Environment hashes (`pip freeze` output) in `docs/results/`
- Hardware + driver + CUDA version recorded
- Data version / commit SHA recorded
- Compute cost recorded (wall time, $ if paid API)

## 7. Honest-claim discipline

This repo applies `~/.agents/rules/claim-honesty-protocol.md`:

- Every public-facing claim has 4-field provenance (claim / source / source_quote / verified_date)
- Tier-A claims only in any public artifact
- Tier-C (inference) claims marked `[INFERENCE — must test]` explicitly
- No metric inflation, no fabricated specifics, no soft implication

## 8. Cross-substrate fairness

When comparing architectures (LLM-agent vs EBM vs JEPA vs classical):

- Equalize information access (if one gets tools, all do — explicit if not)
- Equalize compute budgets where possible (report when not)
- Use the same evaluation harness, not bespoke per substrate
- WIRED's flag on Kona Sudoku (LLM coding disabled) is the canonical anti-pattern this protocol prevents

## 9. License + use

(License TBD by operator. Until set, treat as proprietary; no redistribution.)

Datasets used must have permissive licenses documented in the experiment's prereg. PutnamBench: MIT. miniF2F: Apache 2.0. Verify each before use.

## 10. Connection to HUMMBL governance thesis

This repo's discipline IS the HUMMBL governance thesis applied to research:

- `experiments.jsonl` append-only = Krineia-aligned receipt chain
- Pre-registration = receipts-before-claims
- Falsification log = honest evidence trail
- 4-field provenance = methodology-as-IP

The lab dogfoods what HUMMBL sells. Every experiment is a worked example of governance-grade evidence emission.
