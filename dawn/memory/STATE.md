# Memory Subsystem — Current State

Read this before starting memory work. It holds where DAWN's memory stands against published
systems, why work paused where it did, what has already been tried and failed, and what's next.
History lives in git; design detail lives in the docs linked below.

**North star:** JARVIS/FRIDAY minus the sci-fi. The assistant knows the user, brings up the right
context as the conversation moves, and never makes things up. Benchmarks serve that; they don't
define it.

**Last updated:** 2026-11-27.

## Where it stands

LoCoMo `recall_generation`, leader-comparable: **0.7689** (2026-10-08), with Claude Haiku 5.5
as `[memory] extraction_model` and `extraction_effort = "medium"` (the setting arrived in dawn
PR #38). That is the recommended setup, not the shipped default: a fresh install extracts with a
local `qwen2.5:7b`, effort off, which hasn't been benchmarked.

On current code it measures lower: two fresh runs on 2026-10-14 scored 0.7552 and 0.7533
(mean 0.754). The extraction prompt changed in between (dawn PR #49 keeps a second email, phone,
job or home), and runs on the same code have spread up to 1.3pp, so whether the ~1pp gap is the
prompt or run-to-run spread is still open (What's next). Retrieval didn't change it: the memory
cleanup (dawn PR #54) gave byte-identical memory text on all 1,536 questions.

Haiku 4.5 extraction scored 0.7279 on the same protocol. Per-effort scores, categories, cost
and timing: dawn `benchmarks/README.md` § Claude Haiku 5.5 extraction.

| System | LoCoMo | vs DAWN |
|---|---|---|
| ByteRover 2.0 | 92.2% | +15.3pp |
| MemMachine v0.2 | 91.2% | +14.3pp |
| Hindsight (Backboard) | 90.0% | +13.1pp |
| Hindsight (Gemini-3) | 89.6% | +12.7pp |
| **DAWN** | **76.9%** | — |
| Letta | 74.0% | −2.9pp |
| Mem0 (self-reported) | 68.5% | −8.4pp |

Competitor sources: [COMPETITOR_LANDSCAPE.md](COMPETITOR_LANDSCAPE.md).

### Which numbers can be compared

Only `recall_generation` under the Mem0 protocol is comparable to published systems: generator
and judge `gpt-4o-mini`, `--prompt-style mem0`, `--with-source`, `--exclude-categories 5`,
n=1536. The bench prints `LEADER-COMPARABLE: YES|NO` and writes `leader_comparable` into the
results JSON; check it before quoting a number anywhere public. Run command: dawn
`benchmarks/README.md` § Comparing to published systems.

`recall_reach` (does top-K retrieval cover the gold dialog IDs) is an internal regression check.
It is not what ByteRover, MemMachine, Hindsight or Mem0 publish. An earlier version of this file
compared the two; that was wrong. Current internal numbers: LoCoMo reach 91.7%, LongMemEval R@5
97.0%, ConvoMem 99.0%. LongMemEval R@5 is the one reach figure others also publish.

## Retrieval program: paused

Retrieval tuning stopped on 2026-05-17. The score then was 0.7324 `recall_generation`,
leader-comparable, with Haiku 4.5 extraction; that figure is history. The baseline to compare
against now is the Haiku 5.5 one under "Where it stands" (0.7689; 0.754 on current code). A profile of where each gold answer's words appear in the memory text, run on
a 231-question LoCoMo smoke (generation, not the comparable n=1536 run), found them in facts for
30.3% of questions, in summaries for 7.8%, in source excerpts for 6.9%, and **nowhere for
52.8%**: the facts weren't extracted. These are shares of all 231 questions profiled (the 18
summary-resident answers are the 7.8%), not of wrong answers. On cat-2 alone the measure is over wrong answers: 19 of 22 (86%)
weren't in the memory text. No retrieval change can fix that, and the three retrieval-side
candidates queued at the time each measured at about 1pp of possible gain or less (see dead
letters below). They had been lined up on the assumption that the gap lay in ranking, memory
text shape or the query; the profile showed it lay in extraction recall, which none of them
touches.

The Haiku 5.5 result confirms it. Changing only the extraction model and its reasoning effort,
with retrieval untouched, moved generation +4.1pp (0.7279 → 0.7689; the comparison's own Haiku 4.5 run, not the May 0.7324), mostly on temporal questions (cat-2 0.676 →
0.779). Effort off scores lower than Haiku 4.5, so the reasoning is doing the work, not the
model. Cat-3 multi-hop (0.533) is still the weakest category.

How the May baseline was reached (BM25, extraction prompt v2, specificity rules):
[MEM0_ARCHITECTURAL_PARITY.md](MEM0_ARCHITECTURAL_PARITY.md).

**Resume only on a trigger:** real-use telemetry showing a new failure mode, a different model or
embedding ecosystem, or a user complaint that maps onto one of the items below.

### Untested candidate: per-turn plus end-of-session dual extraction

The one candidate aimed at extraction recall. Not from the Mem0 forensics; filed 2026-05-16 and
never built. Likely not worth building untested: the specificity rules (cat-1 +2.5pp) closed
most of the gap it targets, and it multiplies extraction calls 10–100×. Reopen if real use shows
facts mentioned in passing going missing.

- **Idea.** Session-end extraction sees the whole conversation (anaphora resolved,
  contradictions sorted, arcs followed) but can miss concrete things said in passing. A per-turn
  extractor catches every name, date and preference as it is said but can't resolve references
  across turns or corrections. Run both, deduplicate at storage, keep the union.
- **Cost.** Session-end is one call per conversation; per-turn is one per user turn (about 10× at
  ten turns), run asynchronously after each turn so chat latency doesn't change.
- **Shape.** Per-turn prompt: "name the concrete facts in THIS turn; no synthesis, no
  resolution, no anaphora" (~200 tokens in, ~150 out), facts tagged `source=per_turn`.
  Session-end prompt unchanged, tagged `source=batch`. Overlap is removed by the existing
  paraphrase-dedup gate at storage (`paraphrase_dedup_threshold`, cosine ≥ 0.92 by default).
- **Side benefit.** A fact said in turn 3 is retrievable in turn 5 of the same session.
- **Test protocol.** Three bench modes: (1) batch only, today's extraction; (2) per-turn only,
  a fresh re-extraction; (3) both, with dedup. The comparison that matters is (2) against (1):
  what does per-turn find that batch misses?
- **Gates.** Ship per-turn as a complement if (2)'s facts not found in (1) are ≥30% of (1)'s
  set; don't ship below 10%. Ship the combined mode (3) only if (2) clears 30% and (3) beats (1)
  by ≥ +2pp `recall_generation`, leader-comparable, overall.
- **Gate caveat (2026-10-22).** The extraction prompt ablation (below) found two batch runs of the
  same prompt lose 31–35% of each other's keep-tier facts on real conversations. Measure (2)'s
  unique share against a second batch run of (1), not against (1) alone, or batch-vs-batch churn
  passes the 30% gate by itself.

### Paused, same trigger rule

| Item | Notes |
|---|---|
| Reject speculative future-want phrasings in extraction | Facts like "the user may want a detailed forecast for a town" or "the user might be interested in X": ~1% of facts in a targeted check of the specificity prompt. Reopen if real use shows the rate rising. |
| LLM-judged contradictions during extraction | An inline model call for contradictions the entity graph can't catch: quantity changes, subtle negation, preference shifts without a clear opposite. Relation-driven supersede ([SYSTEM_DESIGN.md](SYSTEM_DESIGN.md) § S8) covers exclusive relations and contradictory pairs. Waits for per-fact calls to be cheap enough and for a real failure that needs it. |
| Seed tuning for sparse fact categories | Moot: fact categories and their classifier were retired (see Extraction prompt ablation, below). |

## Extraction prompt ablation (2026-10-22)

**Method.** DAWN's own extraction (the bench binary with the compiled prompt, or a variant
template from a file) ran on a fixed set of 40 real conversations into scratch databases, with
Claude Haiku 5.5 at medium effort. A judge model sorted each run's facts into keep tiers and
discard kinds, and a coverage pass marked each keep-tier fact of one run as covered, partial or
missing in another, so lost recall could be told from rewording. Tooling printed counts only.
The baseline was taken after the category field left the prompt (below), so every arm fed the
judge the same input. Each prompt section was removed in turn, then the droppable ones together;
a section could go only if its loss of keep-tier facts stayed inside the spread between baseline
runs and discard kinds didn't rise beyond it. The sycophancy and misattribution guard (the
assistant is not a source) and the expiry block (sent only when expiry is on) weren't ablated.
LoCoMo, Mem0 protocol, guarded the final prompt.

**Run-to-run variance is the finding that matters for further prompt work.** Three baseline runs
of the same prompt on the same 40 conversations lose 31–35% of each other's keep-tier facts.
Extraction on real conversations is that nondeterministic, so a single-section edit judged on
this set can only show a large effect; finer prompt tuning isn't measurable this way. The fix for
the churn is a look-up-before-write consolidation step, not prompt wording.

**Removed:** the fact-text content section (verbatim tokens, one assertion per fact with its
composite exception, no hedging), the fact-text examples, the output section (its title guidance
moved into the schema's title field: a label, not a sentence) and the confidence bullet. About 890
tokens, 21% of the prompt, sent on every extraction. 10.6% fewer facts stored.

**Kept because removing them hurt:** each remaining section, when removed alone, measurably
degraded extraction on the 40 conversations: more facts stored without a relation, more
interaction-event and transient-state junk, fewer timed relations, fewer preferences.

**LoCoMo:** `recall_generation`, leader-comparable (`leader_comparable: true`), Haiku 5.5 medium:
0.7702 before, 0.7689 and 0.7721 after (two scorings), inside the ~0.7pp re-run spread. One
measured cost, as recorded on 2026-10-22 for the variant without the four sections: cat-3
multi-hop fell from 0.500 to 0.446 on its first scoring while the overall score held.

**Not comparable to older numbers.** Since the same change, bench memory text carries each fact's
kind word (told, inferred, imported, noted and, since later work, remembered on request and
world), so generation numbers from these runs on aren't
comparable to the ones above them in this file (0.7552, 0.7533, 0.7279, the dead-letter deltas)
until the old configuration is re-baselined on current code. The 0.7702 / 0.7689 / 0.7721 arms
were both run with kind words, so they compare with each other.

**Fact categories retired.** The prompt asked the model to file every fact under one of eight
categories, and a centroid classifier and an LLM recategorize pass maintained them. Nothing read
the result: search discarded the filter, ranking and per-turn context never used it, the WebUI
and export didn't show it. The one real use proposed, handling sensitive facts on shared voice
surfaces, needs reliable labels these weren't; it needs its own design. The prompt field, the
classifier, `[memory.embeddings] category_threshold` and `dawn-admin memory recategorize-all` are
gone. (Preference categories, which key one value per kind of preference, are a different thing
and stay.)

## Dead letters: don't re-propose without new evidence

Each was measured or researched and lost. Reopen only with evidence that changes the reason.

| Idea | Why it's dead |
|---|---|
| Cross-encoder reranker as the main lever | OMEGA (LongMemEval #1, 95.4%) removed its `ms-marco-MiniLM-L-6-v2` cross-encoder: +5.2% from adding it in v2, +7.2% from removing it and fixing prompts and query augmentation in v3. MemReranker beats `bge-reranker-v2-m3` by only +4.4 MAP on LoCoMo retrieval, about 1–2pp of generation. A dominant-token heuristic shipped instead ([RERANKER_INVESTIGATION.md](RERANKER_INVESTIGATION.md), [RERANKER_HEURISTIC.md](RERANKER_HEURISTIC.md)). At most a second-tier lift once retrieval and memory text are solid. |
| RRF parallel-channel retrieval | −3.7pp, then −0.58pp on re-test after BM25 (0.7324 → 0.7266). Balancing the keyword channel didn't help: the entity graph and the composite scorer already carry what RRF would add. Code and `rrf_enabled` removed (dawn PR #54), with the LIKE keyword path, flat graph scoring and the verbose memory text that also lost. Reopen only with a fundamentally different keyword channel. |
| Mem0 scoring weights 0.40/0.60, over-fetch 40, spread-attenuated entity boost | −0.72pp on LoCoMo n=1536, isolated by three attribution runs to the keyword/vector weight shift 0.30/0.70 → 0.40/0.60: semantic still dominates on this corpus. Over-fetch (`HYBRID_FETCH_LIMIT` 10 → 40) was byte-identical to the baseline; retest only if the retrieval distribution widens. The boost's flips balanced out (568 of 1536 questions) and it duplicates the entity graph's 1-hop expansion, whose per-seed fan-out budget and cross-seed dedup already cap high-degree entities; that redundancy is architectural, not corpus-specific. All reverted ([MEM0_ARCHITECTURAL_PARITY.md](MEM0_ARCHITECTURAL_PARITY.md)). Reopen the weights only with evidence that changes channel balance, such as a different embedding model. |
| Mem0 no-echo extraction rule | Cat-4 −2.4pp on the full specificity-prompt run; removing that rule alone recovered cat-4 and kept cat-1's +2.5pp. DAWN's provenance and source excerpts already separate user from assistant. A deliberate non-adoption, recorded in dawn `NOTICE`. |
| Side-mention completeness extraction rule | −0.78pp (119 questions won, 132 lost), cat-3 −6.5pp, cat-1 −1.1pp: asking for extra facts about things mentioned in passing (a flower's kind, a photo's subject) added as much noise as signal. Reopen only in a different shape, such as a separate side-mention pass after the main extraction with its own prompt. |
| Per-question-type generation prompts | Leaders use one template (Mem0, ENGRAM, Hindsight); the LCQA paper keeps prompting the same across reasoning types to isolate the memory mechanism. Branching would break the comparable protocol. What lifts in published work is the answer instructions inside one template (echo timestamps, turn relative references into dates). |
| Entity-graph traversal past 1–2 hops | DualGraphRAG limits itself to 1-hop triples plus shortest-path summaries; StepChain GraphRAG walks breadth-first only after decomposing the question; performance plateaus or falls past 1–2 hops on dense graphs. DAWN's 1-hop expansion sits at that depth; DAWN's own 2-hop walk found LoCoMo's cat-3 holds few genuine multi-hop cases ([PHASE_2_GRAPH_RETRIEVAL.md](PHASE_2_GRAPH_RETRIEVAL.md)). The lift is in what triggers a hop, not its depth. |
| Shorter summaries in memory text | Summaries cut to 300 characters and their count from 5 to 3: memory text about half the size (52.8% smaller; unrelated to the 52.8% not-present share above), generation −1.3pp on a 231-question LoCoMo smoke (0.7229 → 0.7100, 6 lost, 3 won; not the comparable n=1536 run). Answers sit mid-summary because extraction writes chronological narrative: over the 18 summary-resident answers the character offset runs from 161, median 606, p75 732, to 871. A 300 cap covers 11% of them, 700 covers 67%, 1000 covers all but saves only ~10% of bytes, so no cap saves space without losing answers. |
| Temporal query-parser expansion | 19 of 22 wrong cat-2 answers (86%) weren't in memory text, and only 4 of 63 cat-2 questions carry a time window at all ("when did X happen" asks for the date itself). A perfect parser on the 3 ranking misses: +4.8pp cat-2, +1.3pp overall, against an earlier +10–20pp cat-2 guess. The existing temporal filter stays. Reopen only if cat-2's question mix changes. |
| Question decomposition before retrieval | Would fire on ~20–30% of queries but can't produce facts that weren't extracted; the entity graph's 1-hop expansion already covers most reachable multi-hop signal. ~1–3pp ceiling for a large change. Reopen only if real use shows a query shape it specifically unlocks. |
| Process-pool extraction in the bench | The thread-pool engine queue gave 6× with no pickling, no cache contention (the in-memory judge caches are GIL-atomic) and no merge step. A process pool adds complexity for no measured gain. |

## What's next

Extraction recall is the open problem; the candidates (per-turn extraction, with its test
protocol and gates under Retrieval program: paused; speaker attribution) and the rest of the
memory backlog remain open.

The extraction-prompt evaluation is done (above): four sections went, the rest earn their
tokens, and run-to-run variance rules out finer prompt tuning on real conversations. The ~1pp
question above is left open; any re-baseline now has to account for the kind words in bench
memory text.

## Keeping this current

When a benchmark number moves or a direction opens or closes, edit the section it belongs to and
change the date. Don't add history here; that's what git is for. How the subsystem
works: [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md).
