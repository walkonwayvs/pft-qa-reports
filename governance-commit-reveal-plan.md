# Governance Commit-Reveal — Reuse Plan (G.6.3)

**Repository:** postfiatorg/validator-scoring-sidecar (commit `e6907faa5bb554199fcd2102a5ec1e7fbec8db90`)
**Core module:** `src/validator_scoring_sidecar/scoring/_vendor_source/commit_reveal.py`
**Scope:** Plan how governance rounds commit and reveal a G.6.2 hash set by reusing the scoring commit-reveal machinery. Analysis and plan only — no code changes.
**Author:** walkonwayvs (validator-scoring-sidecar operator)

This continues the G.6.1 discovery plan (task_1fdb2cbc). It decides, per symbol, what governance reuses as-is versus needs a parallel version, traces salt durability and idempotency in the real code, and defines how the G.6.2 hash set binds to the commitment.

**Path correction:** the brief lists `scoring_service/services/commit_reveal.py`. The actual path at this commit is `src/validator_scoring_sidecar/scoring/_vendor_source/commit_reveal.py`, with the commit/reveal submission orchestration in `src/validator_scoring_sidecar/commit.py` and `reveal.py`, and persistence in `state.py`. The plan is written against those real paths.

---

## 1. Reusable vs. needs-parallel (per symbol)

### Share as-is (pure, protocol-neutral logic)

- `canonical_json_bytes` (commit_reveal.py:168) and `canonical_sha256` (:176) — deterministic JSON→bytes→SHA-256. No scoring-specific content; governance must hash identically. **Share, do not fork.**
- `is_sha256_hex` (:180), `is_salt_hex` (:184), `SALT_HEX_LENGTH = 64` (:35) — generic validators. **Share.**
- `build_commitment_preimage` (:188), `compute_commitment_hash` (:222), `compute_reveal_commitment_hash` (:245), `reveal_matches_commit` (:257) — the salt+payload→hash and reveal-equivalence logic. Governance commits a different *payload set* but the hashing algorithm is identical. **Share the hashing core; feed it governance payloads** (see §3).
- `LedgerPosition` (:159), `CommitRevealValidationError` (:45) — generic. **Share.**

### Needs a parallel governance version

- Payload type constants `VALIDATOR_COMMIT_TYPE` / `VALIDATOR_REVEAL_TYPE` / `COMMITMENT_PREIMAGE_TYPE` (:20-22) — these are scoring-specific memo strings (`pf_dynamic_unl_validator_commit_v1`, etc.). Governance needs its own set, e.g. `pf_governance_validator_commit_v1` / `..._reveal_v1` / `..._commitment_preimage_v1`, matching the governance memo spec. **Parallel constants.**
- `OutputHashes` (:50) and the fields `MODEL_RESPONSE_HASH` / `VALIDATOR_SCORES_HASH` / `SELECTED_UNL_HASH` / `OUTPUT_HASH_FIELDS` (:25-28) — these encode the *scoring* three-fingerprint result. Governance commits the **G.6.2 five-member hash set** (`judge_draw`, `exam_outputs`, `disqualification_verdicts`, `grading_defects`, `final_grades`) instead. **Parallel: a `GovernanceHashSet` payload type** carrying those five members.
- `CommitPayload` (:77) / `RevealPayload` (:117) and their `signing_payload` / `signing_bytes` — structurally reusable but embed the scoring type string and output-hash shape. **Parallel governance payload dataclasses** that reuse the shared hashing core and `binding_key` shape.
- `RoundAnnouncement` (:64) — scoring announcement; governance uses its own announcement (from G.6.1). **Parallel** (already handled in G.6.1).

### Orchestration — parallel path, shared discipline

- `commit.py` `submit_commit` and `reveal.py` `submit_reveal` — reuse their **persist-then-submit** and **idempotency** discipline (§2) but as a governance path (`governance/commit.py`, `governance/reveal.py`), so the scoring flow stays untouched.
- `state.py` `record_commit` — reuse the pattern; store governance commit/reveal state on the `sidecar_governance_rounds` row from the G.6.1 plan rather than the scoring `sidecar_rounds` row.

---

## 2. Salt durability and idempotency (traced in code)

### (a) Salt durability across the commit→reveal gap

The salt is the only secret that can open the commitment, so it is written to the SQLite round-state row **before** the on-chain commit is broadcast. `state.py record_commit` (:503) persists `salt`, `commitment_hash`, validator identity, and all four window fields while the round is still `SCORED` with no `commit_tx_hash` — this is the "durability half of persist-then-submit." Its own docstring: the salt "must be on disk before the transaction is broadcast — a process kill after broadcast can then still reveal, because the salt survives and the on-chain commit is recovered by the idempotency scan on a later pass." At reveal, `reveal.py _load_committed_round` (:201) reads the salt back from state and refuses to open a commitment whose stored outputs and salt do not reproduce the committed hash.

**Storage location:** the round-state SQLite row (columns include `salt`, `commit_tx_hash`, `commitment_hash`, `commit_opens_at/closes_at`, `reveal_opens_at/closes_at` — state.py:54-66).
**Governance:** persist the governance salt + commitment + windows on the `sidecar_governance_rounds` row, same persist-then-submit ordering.

### (b) Idempotency / no duplicate records

Two layers:

1. **Binding key.** `CommitPayload.binding_key` / `RevealPayload.binding_key` (commit_reveal.py:87, :128) return the tuple `(protocol_version, network, round_number, input_package_hash, validator_master_key)`. `reveal_matches_commit` (:257) requires the reveal's binding key to equal the commit's. (Note: the brief described this as "(round, account, protocol, type, hash)" — the actual tuple is the five fields above; governance's binding key should mirror this shape with the governance package hash in the hash slot.)
2. **Recoverability gate.** `commit.py _recoverable` (:142) only records an on-chain commit as `COMMITTED` when local state can still build the matching reveal — salt, commitment, identity, and both windows are persisted **and** the local commitment equals the one on chain. An interrupted submit stays eligible for `get_rounds_pending_commit` (still `SCORED`, no `commit_tx_hash`) so retry reuses the same stored salt rather than generating a new commitment. A salt-less or mismatched round is refused rather than advanced, preventing a stranded/duplicate state.

**Dedup key:** the `binding_key` tuple `(protocol_version, network, round_number, input_package_hash, validator_master_key)`, backed by the single per-round state row keyed on `(network, round_id)`. Governance reuses this: one governance round row, binding key with the governance package hash, retry reuses the stored salt.

---

## 3. G.6.2 hash-set → commitment binding, and window rules

### Binding

The G.6.2 step produces a five-member governance hash set and a `hash_set_hash` (canonical SHA-256 over the members `judge_draw`, `exam_outputs`, `disqualification_verdicts`, `grading_defects`, `final_grades`). G.6.3 commits this by feeding it through the shared hashing core:

1. Build a governance commitment preimage (parallel to `build_commitment_preimage`) over `{governance hash-set members, salt, round identity, governance commit type}`.
2. `commitment_hash = canonical_sha256(preimage)` — the same function scoring uses, so the commitment is `SHA-256(canonical_json(hash_set + salt + binding fields))`.
3. Commit publishes only `commitment_hash` (the sealed envelope). Reveal later publishes the hash-set members **and** the salt; verifiers recompute the preimage and require it to reproduce the committed `commitment_hash` (the governance analog of `compute_reveal_commitment_hash` + `reveal_matches_commit`).

So the G.6.2 `hash_set_hash` is bound into the commitment as the payload the salt seals — the commit proves the validator fixed its five governance results before the reveal window, without disclosing them during the commit window.

### Window rules

The four window fields (`commit_opens_at`, `commit_closes_at`, `reveal_opens_at`, `reveal_closes_at`) come from the governance announcement (G.6.1) and are persisted at commit time. Enforcement mirrors scoring:

- A commit is accepted **only inside** `[commit_opens_at, commit_closes_at]`. Outside it, the sidecar does not broadcast (round not eligible / rejected).
- A reveal is accepted **only inside** `[reveal_opens_at, reveal_closes_at]`, and only for a round already durably `COMMITTED` with the salt on disk.
- Persist-then-submit plus the recoverability gate mean an interrupted commit retries within the same commit window using the stored salt, and the matching reveal is only attempted once the reveal window opens.

---

## 4. Where new code is needed

- **New governance payload types & constants:** `pf_governance_validator_commit_v1` / `_reveal_v1` / `_commitment_preimage_v1`, plus a `GovernanceHashSet` payload carrying the five G.6.2 members (parallel to `OutputHashes`).
- **New governance payload dataclasses:** `GovernanceCommitPayload` / `GovernanceRevealPayload` with `binding_key` mirroring the five-field tuple, reusing `canonical_sha256` / `build_commitment_preimage` unchanged.
- **New governance orchestration:** `governance/commit.py` + `governance/reveal.py` replicating the persist-then-submit and `_recoverable` discipline against the governance round row.
- **State extension:** governance salt/commitment/window/tx-hash columns on `sidecar_governance_rounds` (from the G.6.1 plan), plus governance analogs of `record_commit` and `get_rounds_pending_commit`.
- **Shared, unchanged:** `canonical_json_bytes`, `canonical_sha256`, salt validators, the preimage/commitment/reveal-match hashing core.

---

## Acceptance criteria

- Governance commit produces `commitment_hash = canonical_sha256(preimage(hash_set, salt, binding))` using the shared hashing core, not a forked hasher.
- Salt is persisted on the governance round row before broadcast; a process kill after broadcast still reveals via the idempotency scan.
- Re-running commit for an already-committed governance round reuses the stored salt and does not create a second commitment; a salt-less or mismatched round is refused, not advanced.
- Commit is rejected outside the commit window; reveal is rejected outside the reveal window or without a durable prior commit.
- Reveal reproduces the committed `commitment_hash` from the revealed hash set + salt, or is refused.

## Risks and notes

- The governance memo type strings must match the governance memo spec exactly; isolate them as constants.
- Keep the scoring commit-reveal path untouched — governance is a parallel path sharing only the pure hashing/validation core.
- The brief's symbol list had two inaccuracies (file path, and the binding-key description); this plan is written against the verified source at the pinned commit.
