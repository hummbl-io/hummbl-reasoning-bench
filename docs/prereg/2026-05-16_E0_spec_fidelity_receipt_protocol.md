# E0 Pre-Registration: Spec-Fidelity Receipt-Emission Protocol

**Experiment ID**: `E0-spec-fidelity-receipt-protocol-2026-05-16`
**Date**: 2026-05-16
**Status**: PREREG (no data collected yet)
**Owner**: claude-code (Anvil)
**Lab**: hummbl-reasoning-bench

---

## 1. Strategic context

Formal theorem-provers like Aleph (Logical Intelligence), Goedel-Prover-V2, AlphaProof, and DeepSeek-Prover-V2 produce Lean proofs that are mechanically checkable. **A mechanically-checkable proof of a formal statement is NOT a proof of the original informal claim** unless the formal statement faithfully captures the informal one. This gap — **spec fidelity** — is the load-bearing weakness in citing formal-proof results as evidence of reasoning correctness.

HUMMBL is positioned as the governance layer over reasoning substrates. Governance evidence (Krineia receipts) must certify something measurable. Spec fidelity is one of the load-bearing measurement primitives that needs receipt-emission protocols.

## 2. Prior-art audit (per Methodology §1)

Pre-grep on 2026-05-16 surfaced the following prior work. **The fidelity audit itself is not novel.** What is novel is the receipt-emission protocol:

| Source | Contribution | Where it falls short |
|---|---|---|
| **Aleph (Logical Intelligence) Jan 2026** | Reported 15 formalization corrections submitted to PutnamBench team; verified externally | Scattered findings, not a methodology; no audit-receipt format; not reproducible by third party |
| **PutnamBench team (Tsoukalas et al. 2024)** | Manual annotation for robust formalizations | Manual, costly, non-scalable; no machine-readable receipt artifact |
| **IndiMathBench (Dec 2025, arXiv 2512.00997)** | Human-in-the-loop autoformalization pipeline retaining 72.09% before manual verification | Workflow-focused, not receipt-focused; not Krineia-aligned |
| **BEq (Bidirectional Equivalence)** | Logical-equivalence method between formal and informal statements | Method exists; no standard receipt envelope; no portability across audits |
| **miniF2F-Lean Revisited (arXiv 2511.03108)** | Documents limitations + path forward for Lean formalization benchmarks | Diagnostic; doesn't propose receipt format |

**Honest framing**: This experiment does NOT claim novel discovery of "formalization fidelity matters." It claims novel contribution on the **receipt-emission protocol** — a Krineia-aligned, append-only, machine-verifiable audit-trail format for fidelity verdicts that is portable across audits and consumable by downstream governance systems.

## 3. Hypotheses

**H1 (primary, methodology)**: A receipt-emission protocol with the following properties is achievable in this experiment:
- (a) Receipt schema captures: problem_id, lean_statement_hash, english_source_hash, verdict, evidence, auditor_id, timestamp, signature_or_chain_ref
- (b) Verdicts are constrained to {MATCH, PARTIAL, MISMATCH, AMBIGUOUS, UNVERIFIABLE} with explicit decision rules
- (c) Receipts are reproducible: given the same Lean statement + English source + decision rules, two independent auditors produce verdicts that agree ≥80% of the time on the same 5 problems

**H2 (secondary, demonstration)**: On 5 randomly sampled PutnamBench Lean 4 problems (seeded sample, documented), at least 1 verdict is non-MATCH (PARTIAL, MISMATCH, or AMBIGUOUS), based on Aleph's reported ~2% (15/672) error rate prior + the population semantic-accuracy gap reported for autoformalization (compilation success significantly exceeds semantic correctness — Claude Opus 4 cited at 77.9% compile vs 21.5% semantic per IndiMathBench-adjacent literature).

**Counter-hypothesis (H1-CH)**: The receipt protocol fails inter-auditor agreement (<80% on 5 problems), indicating verdict criteria are too subjective for the protocol to be useful as governance evidence.

**Counter-hypothesis (H2-CH)**: All 5 sampled problems verdict as MATCH, suggesting either (a) PutnamBench has been cleaned post-Aleph corrections such that the residual error rate is well below 2%, or (b) our sample missed the error-prone subset.

## 4. Measurement protocol

### 4.1 Sample selection (reproducibility)

- **Source**: trishullab/PutnamBench Lean 4 formalizations
- **Sampling**: 5 problems selected via deterministic seed (Python `random.seed(20260516); random.sample(problem_ids, 5)`)
- **Seed**: `20260516` (today's date, integer)
- **Problem-id list source**: PutnamBench GitHub repo `lean4/src/` directory listing as of commit pinned in `_state/experiments.jsonl` at experiment-start event

### 4.2 Audit procedure (per problem)

For each problem:
1. Retrieve Lean 4 statement from PutnamBench
2. Retrieve English problem text from the Putnam Competition canonical source (William Lowell Putnam archive or PutnamBench's referenced source)
3. **Auditor reads both, independently of any existing annotation**
4. Auditor records verdict + evidence:
   - **MATCH** — Lean statement faithfully captures English problem; no quantifier inversions, type errors, missing constraints, or conflated conclusions
   - **PARTIAL** — Lean captures the core but omits or modifies non-essential constraints (e.g., omits "positive" when problem is symmetric, etc.). Specify exact gap.
   - **MISMATCH** — Lean materially differs from English (different theorem, wrong quantifier scope, wrong types, missing essential constraint). Specify what differs.
   - **AMBIGUOUS** — English problem itself admits multiple readings; Lean picks one without flagging
   - **UNVERIFIABLE** — Auditor lacks domain expertise to render verdict (acceptable; flag and continue)
5. Record verdict in receipt format (§5 below)
6. Append receipt to `_state/experiments.jsonl`

### 4.3 Inter-auditor protocol

For H1 (≥80% inter-auditor agreement):
- This session: claude-code (Anvil) is auditor #1
- Second auditor: deferred to next session OR operator-routed to codex/gemini/operator
- Agreement metric: exact-verdict-match on the 5-problem set (k of 5)
- Threshold: k ≥ 4 (80%) supports H1; k ≤ 3 falsifies H1

If second auditor not available in this session: ship auditor-#1 receipts + flag H1 status as PENDING-2ND-AUDITOR rather than fabricating.

## 5. Receipt schema (Krineia-aligned)

```json
{
  "experiment_id": "E0-spec-fidelity-receipt-protocol-2026-05-16",
  "event_type": "fidelity_audit_verdict",
  "ts": "2026-05-16T<HH:MM>Z",
  "problem_id": "putnam_<year>_<letter><number>",
  "lean_source_url": "https://github.com/trishullab/PutnamBench/...",
  "lean_statement_sha256": "<hash>",
  "english_source_url": "<canonical putnam source>",
  "english_statement_sha256": "<hash>",
  "auditor_id": "claude-code-anvil",
  "verdict": "MATCH|PARTIAL|MISMATCH|AMBIGUOUS|UNVERIFIABLE",
  "evidence": "<3-5 sentence justification>",
  "duration_seconds": <int>,
  "prereg_id": "E0-spec-fidelity-receipt-protocol-2026-05-16",
  "prior_audit_known": true|false,
  "prior_audit_source": "<aleph-correction-list|none|...>"
}
```

Hashes are SHA-256 of UTF-8 NFC-normalized strings. Receipts append to `_state/experiments.jsonl`; no edit, no delete. Krineia property: any later disagreement produces an additional receipt event, never a mutation of prior receipt.

## 6. Decision rules

- **H1 supported** if inter-auditor agreement ≥ 80% (4/5) on verdict
- **H1 falsified** if agreement ≤ 60% (3/5)
- **H1 inconclusive** if 70% (exactly 3.5 rounds to neither — n/a with 5 problems) — n/a; with n=5 rounds to either 4 or 3
- **H2 supported** if ≥1 verdict ∈ {PARTIAL, MISMATCH, AMBIGUOUS}
- **H2 falsified** if all 5 verdicts = MATCH
- **Either falsification** → falsification log `docs/falsified/E0-spec-fidelity.md` written. Falsified is NOT failure; it's information about the protocol's calibration.

## 7. Stop conditions

- Auditor cannot find English source for ≥2 problems → abandon, document why, sample-replace from same seed extension
- PutnamBench repo is unreachable → abandon for this session, retry next
- Audit time per problem exceeds 30 min → flag UNVERIFIABLE and move on

## 8. Deliverables

This session ships:
- ✅ This prereg doc (you are reading it)
- ⏳ E0 first-auditor receipts (stretch — if time allows)
- ⏳ E0 inter-auditor agreement check (deferred to next session)
- ⏳ Receipt-protocol spec doc `docs/results/E0_receipt_protocol_v0.1.md` (stretch)

Next session ships:
- Second-auditor pass (codex/gemini/operator)
- H1/H2 verdict + experiments.jsonl `completed` event
- If falsified: `docs/falsified/E0-spec-fidelity.md`
- If supported: `docs/results/E0_receipt_protocol_v0.1.md` finalized + memory pin for the receipt format

## 9. Anti-patterns to avoid (per Methodology §4)

- Confirming-only test: avoided by §3 counter-hypotheses
- Goalpost moving: avoided by §6 decision rules locked before runs
- Verdict bias from prior knowledge: §4.2 step 3 enforces independent read; auditor #1 may have seen Aleph's correction list (claude-code has read it this session) — flag `prior_audit_known: true` in receipt for transparency
- Inflated claim: §1 explicitly disclaims novelty on the audit; novelty is the receipt protocol only

## 10. Connection to HUMMBL

If H1 supported: this protocol is a concrete demonstration of Krineia receipt-emission for a real reasoning-evaluation question. Pitchable. Referenceable. Reproducible.

If H1 falsified: HUMMBL learns that verdict criteria need tightening before this protocol is governance-grade — and that's a load-bearing finding for product development.

If H2 falsified: we learn PutnamBench is cleaner than the literature suggested. Adjusts the strategic positioning around "spec fidelity gap" — possibly significantly.

All three outcomes are useful. None is failure.

---

## Prereg lock

This prereg is locked at commit time. Amendments must be appended below as dated sections; the section above this lock must not be silently edited.

**Locked**: 2026-05-16 (pending commit hash)
