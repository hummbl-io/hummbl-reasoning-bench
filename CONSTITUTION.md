# CONSTITUTION.md — hummbl-reasoning-bench

**Status:** v0.2
**Steward:** HUMMBL Research Institute
**Approving human:** Reuben Bowlby
**Standard:** HUMMBL Repo Standard v0.1
**Source of record:** git

## 1. Identity

`hummbl-io/hummbl-reasoning-bench` — HUMMBL reasoning benchmark. Methodology and tools for evaluating AI reasoning capabilities.

- **Class:** library
- **Visibility:** public
- **License:** MIT OR Apache-2.0 (SF-036 dual license)

## 2. Scope

This constitution operates under the HUMMBL Repo Standard (`hummbl-io/hummbl-governance/docs/standards/HUMMBL_REPO_STANDARD.md`) (internal repo — fleet members only) and the operating-environment constitution on the host machine. This constitution may be stricter than both, never weaker.

## 3. Protected invariants

These invariants are constitutionally protected. They cannot be changed, weakened, or conditionally suspended without a constitutional amendment (Section 7), a KRINEIA receipt, and human approval.

1. **Dual license (SF-036).** The license is MIT OR Apache-2.0 per standing fact SF-036, unchanged. No proprietary license may be introduced. Amended v0.1→v0.2 under §7 with operator approval 2026-12-19 (decision 1A).
2. **Git as source of record.** Git history is the canonical record. No operator may rewrite history except via the documented `cut` operator.
3. **Receipt integrity.** The Krineia chain (`_receipts/krineia/primary.jsonl`) is append-only and SHA-256-chained. No operator may rewrite history except via the documented `cut` operator.
4. **No secrets in code.** All credentials must be provided via environment variables or approved secret managers. Committing secrets is a constitutional violation.
5. **Conventional Commits.** All commits must follow Conventional Commits format.
6. **No AI agent attribution.** AI agents may assist but must not be credited in Git commit authorship metadata or commit-message trailers.
7. **Model neutrality.** Root governance is model-, provider-, and vendor-neutral.

## 4. Normative files

The following files are normative. Edits require steward review:

- `CONSTITUTION.md`
- `KRINEIA.md`
- `hummbl.repo.yaml`
- `AGENTS.md`

## 5. Authority

- **Steward:** HUMMBL Research Institute
- **Approving human:** Reuben Bowlby
- **Agent operating contract:** `AGENTS.md`
- **Receipt manifest:** `KRINEIA.md`

## 6. Receipt-triggering changes

The following changes require a KRINEIA receipt before admission:

- Any edit to `CONSTITUTION.md`, `KRINEIA.md`, or `hummbl.repo.yaml`
- Any change to a protected invariant (Section 3)
- Any release or version bump

## 7. Amendment

Changes to this constitution require: a PR, a KRINEIA receipt, and human approval (Reuben Bowlby). Breaking changes bump this constitution's version (SemVer) and trigger a fleet re-audit of all repos consuming this repo's outputs.
