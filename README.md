# hummbl-reasoning-bench

**Substrate-neutral empirical lab for cross-architecture reasoning evaluation.**

This repo tests claims about reasoning architectures (LLM-agent, energy-based, JEPA/world-model, formal-verifier hybrid, classical solvers) under controlled, pre-registered conditions. Replicates published claims, builds HUMMBL-original receipt-emission protocols, and produces the measurement primitives HUMMBL governance receipts certify.

**Mission**: Governance over reasoning requires substrate-neutral measurement primitives. Without them, governance receipts certify nothing measurable. This lab is what the receipts are FOR.

## Status

- Scaffold + E0 prereg: 2026-05-16 (this commit)
- First experiment (E0): receipt-emission protocol for Lean formalization fidelity audit
- See `docs/prereg/` for active pre-registrations
- See `_state/experiments.jsonl` for the append-only experiment registry

## What this repo is NOT

- Not a JEPA-only effort (see `hummbl-jepa` for that — sibling repo)
- Not a paper-reading swarm (see `hummbl-learning-mechanics` for that pattern)
- Not a substrate competitor (HUMMBL is positioned as the governance layer OVER substrates)
- Not a benchmark-glamor chase — failed experiments are first-class outputs

## Methodology discipline

See `docs/research/METHODOLOGY.md` for the full protocol. Summary:

1. **Pre-registration**: every experiment has a `docs/prereg/<date>-<slug>.md` BEFORE any run
2. **Falsification log**: `docs/falsified/<slug>.md` when predictions miss — failures are not buried
3. **Krineia-aligned registry**: `_state/experiments.jsonl` append-only — no edits, no deletes
4. **Counterpoint discipline**: every claim test includes counter-hypothesis check
5. **Replication-first**: external claims tested before original work

## Strategic position

HUMMBL is the **governance layer over reasoning substrates**, not a substrate competitor. This lab exists to define WHAT governance receipts certify — the substrate-neutral measurement primitives.

## Related

- `hummbl-jepa` — JEPA-specific reproduction track (codex sole-owner, T1B training in flight)
- `hummbl-learning-mechanics` — research-paper swarm pattern
- `~/_internal/research/2026-05-16_post_llm_intel/` — intel brief + bibliography that triggered this lab

## License

Dual-licensed under MIT OR Apache-2.0 — see [LICENSE](LICENSE), [LICENSE-MIT](LICENSE-MIT), and [LICENSE-APACHE](LICENSE-APACHE).
