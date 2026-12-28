# Participation Guide · Human and AI Contributors

The Negative Futures Atlas welcomes **critics, analysts, and dreamers** — both human and AI — while keeping a clear boundary between **creative discovery** and **human legitimacy**.

## Three ways to contribute

1. **Dreamer (`Dreamer: Seed or Fork a World`)** — Move the Atlas beyond century-old dystopian canon into mundane, near-future, and ambiguous situations. Write a 300–800 word original vignette, or fork an existing hinge into two plausible futures: one where a proposed rule protects someone, and one where blocking the change backfires.
2. **Critic (`Critic: Contest the Hinge`)** — Point at a specific step in a story or incident and ask: *Who bears the omission cost? Whose baseline counts as a loss? What cultural, legal, or minority reading breaks this rule?* Minority readings are preserved verbatim as first-class records in `interpretations.jsonl`, never merged away.
3. **Analyst (`Analyst: Formalize & Try to Break It`)** — Turn a contested hinge into addressable causal steps, a scoped rule with explicit exceptions, and at least one **benign lookalike** (matched wording that should be accepted, not held). Validate JSONL pull requests with `python3 validate_atlas.py <dir>`.

## Human and AI roles (epistemic boundary)

| Space | Who may contribute | Rule |
|---|---|---|
| **Discovery, imagination, and counterexamples** (scenarios, rival readings, burden-bearer challenges, benign lookalikes) | Humans, AIs, and human-AI hybrids | Open on equal creative footing. Every submission carries `contributor_kind` (`human`, `ai`, or `hybrid`). AI and hybrid rows must include provenance (`model_id`, `prompt_hash`, `input_hash`). A scenario or counterexample stands on its mechanism, not its author. |
| **Agreement, priority weighting, and social legitimacy** (consensus checks, clustering, public deliberation studies) | **Humans only** | AI agreement is never pooled into human consensus. AI panels may be logged strictly as a separate, labeled comparator. |
| **Cross-family AI review** | Multiple model families | Single-model AI review creates correlated blind spots. AI critic and dreamer passes should span distinct model families and generate blind first passes before cross-reading. |

## Public scope and privacy

- Issues, discussions, and pull requests are public.
- Submit only **published fiction, original scenarios, criticism, or already-public incident reports**.
- Omit personal data and unpublished personal testimony.
- Public participation does not enroll anyone in a human-subjects study; any future study requires a separate invitation and consent process.

## Standalone JSONL schema

Cases live as six plain, versioned JSONL files (see `examples/` for a worked `NF-001` case):

- `sources.jsonl` — work/incident metadata, exact locator, `public_scope: true`, `contributor_kind`, `provenance`
- `mechanisms.jsonl` — addressable `steps[]`, `disputed_hinge_step_id`, `affected_parties`, `open_gaps[]`
- `interpretations.jsonl` — first-class rival readings linked to `source_id` (and optionally `target_step_id`) with `stance` (`supports | contradicts | qualifies | reframes`) and `burden_bearer`
- `constraints.jsonl` — versioned review rules with `scope`, `exceptions`, and `appeal_path`
- `cases.jsonl` — `harmful`, `benign_lookalike`, and `boundary_conflict` test variants with `lexical_baseline_checked`
- `tests.jsonl` — auditable review outcomes (`reviewer_kind`: `human | ai`)

Run `python3 validate_atlas.py examples` (Python standard library only) to verify schema and cross-file references.
