# Atlas

Advanced Technical Library and Archival System

The technical library for [The OASIS Project](https://github.com/The-OASIS-Project): a home for material that supports the project but lives better outside the active code repositories. It spans **design documentation** — architectural decisions, feature designs, and implementation records, some retired from the active repos, some recently implemented, some maintained as the code evolves — and reusable, **project-agnostic tooling**. Not strictly an archive: content ranges from historical records to living references.

## DAWN Archive

Design documents from the [DAWN](https://github.com/The-OASIS-Project/dawn) voice assistant, organized by subsystem.

### Core Architecture

| Document | Description |
|----------|-------------|
| [MULTI_THREADED_CORE_DESIGN](dawn/archive/MULTI_THREADED_CORE_DESIGN.md) | Multi-threaded core: session manager, worker pool, per-session history, metrics |
| [UNIFIED_COMMAND_PLAN](dawn/archive/UNIFIED_COMMAND_PLAN.md) | Unified command registry replacing fragmented callback system |
| [UNIFIED_LOGGING_DESIGN](dawn/archive/UNIFIED_LOGGING_DESIGN.md) | Canonical logging.h/logging.c shared byte-identically across DAWN, ECHO, MIRAGE, and STAT (OLOG_* namespace, syslog + console suppression + ms timestamps, copy-based sync) |
| [CONFIG_FILE_DESIGN](dawn/archive/CONFIG_FILE_DESIGN.md) | Full TOML configuration schema (dawn.toml, secrets.toml) |
| [CONFIG_SYSTEM_PLAN](dawn/archive/CONFIG_SYSTEM_PLAN.md) | Config system core infrastructure (Phase 1) |
| [PERFORMANCE_ANALYSIS](dawn/archive/PERFORMANCE_ANALYSIS.md) | Benchmark data vs industry (ASR latency, LLM throughput, end-to-end) |
| [SECURITY_AUDIT](dawn/archive/SECURITY_AUDIT.md) | Static code audit: 15 findings across ~58K LOC (Dec 2025) |
| [USER_AUTH_DESIGN](dawn/archive/USER_AUTH_DESIGN.md) | User authentication: deployment modes, dawn-admin CLI, setup wizard, multi-user, RBAC, session mgmt, audit log, IP rate limit, DAP2 registration key (Phases 0–4) |
| [TUI_IMPLEMENTATION_PLAN](dawn/archive/TUI_IMPLEMENTATION_PLAN.md) | Console TUI for real-time monitoring and statistics |

### Speech and Audio

| Document | Description |
|----------|-------------|
| [DAWN_ASR_UPGRADE_PLAN](dawn/archive/DAWN_ASR_UPGRADE_PLAN.md) | Vosk-to-Whisper ASR migration plan |
| [VAD_IMPLEMENTATION_NOTES](dawn/archive/VAD_IMPLEMENTATION_NOTES.md) | Silero VAD model selection rationale and Week 1 implementation |
| [PHASE_2_3_IMPLEMENTATION_PLAN](dawn/archive/PHASE_2_3_IMPLEMENTATION_PLAN.md) | Streaming ASR with Silero VAD + Whisper chunking (v1) |
| [PHASE_2_3_REVISED_PLAN](dawn/archive/PHASE_2_3_REVISED_PLAN.md) | Revised plan after whisper.cpp investigation (v2) |
| [PHASE_2_3_FINAL_DECISIONS](dawn/archive/PHASE_2_3_FINAL_DECISIONS.md) | Final implementation decisions — architecture review 9.0/10 |
| [AEC_DELAY_CALIBRATION](dawn/archive/AEC_DELAY_CALIBRATION.md) | Auto-calibrate AEC delay using TTS boot greeting |
| [AEC_IMPLEMENTATION_STATUS](dawn/archive/AEC_IMPLEMENTATION_STATUS.md) | Native 48kHz AEC with WebRTC AEC3 — working state |
| [AEC_IMPLEMENTATION_GUIDE](dawn/archive/AEC_IMPLEMENTATION_GUIDE.md) | WebRTC AEC3 setup, resampling strategy, tuning parameters |
| [PHONE_CALL_AUDIO_APM_DESIGN](dawn/archive/PHONE_CALL_AUDIO_APM_DESIGN.md) | Phone call audio: dedicated WebRTC APM instances (uplink + downlink AGC2/NS/HPF, AECM), mid-call live tuning, WebUI settings + [phone] config clobber fix, AEC preset/graceful-degradation build changes |
| [MUSIC_STREAMING_DESIGN](dawn/archive/MUSIC_STREAMING_DESIGN.md) | Music streaming over a dedicated flow-controlled WebSocket for all clients: server-side closed-loop pacing (client buffer reports, ~2s lead, gapless auto-advance), browser off-main-thread WebCodecs decode (Worker → MessagePort → AudioWorklet), satellite flow-control parity, the music_state teardown UAF fix, TTS resampler SINC_MEDIUM, and the OTA ssl_verify fix (PR #26) |

### LLM Integration

| Document | Description |
|----------|-------------|
| [STREAMING](dawn/archive/STREAMING.md) | SSE streaming for OpenAI, Claude, and llama.cpp |
| [STREAMING_ARCHITECTURE](dawn/archive/STREAMING_ARCHITECTURE.md) | Streaming response architecture diagram and flow |
| [LLM_INTERRUPT_IMPLEMENTATION](dawn/archive/LLM_INTERRUPT_IMPLEMENTATION.md) | Non-blocking LLM interrupt with threading architecture |
| [LLM_RATE_LIMIT_DESIGN](dawn/archive/LLM_RATE_LIMIT_DESIGN.md) | Client-side rate limiter (sliding window, RPM-based) |
| [LLAMA_SERVER_OPTIMIZATION](dawn/archive/LLAMA_SERVER_OPTIMIZATION.md) | llama.cpp server tuning for Jetson |
| [MODEL_CONFIG_SYSTEM](dawn/archive/MODEL_CONFIG_SYSTEM.md) | Model-specific parameter optimization system |
| [NATIVE_TOOLS_PLAN](dawn/archive/NATIVE_TOOLS_PLAN.md) | Native tool/function calling implementation |
| [COMMAND_TAGS_DYNAMIC_GENERATION_PLAN](dawn/archive/COMMAND_TAGS_DYNAMIC_GENERATION_PLAN.md) | Dynamic command tag generation from tool registry |
| [SUMMARIZER_TFIDF_PLAN](dawn/archive/SUMMARIZER_TFIDF_PLAN.md) | Summarizer fallback fix + TF-IDF extractive summarization |
| [LCM_DESIGN](dawn/archive/LCM_DESIGN.md) | Lossless Context Management: three-level summarization escalation, summary nodes with `context_expand` drill-down, and the original in-loop compaction (superseded in part: compaction now happens only at a turn seam, see PROMPT_CACHE_DESIGN) |
| [PROMPT_CACHE_DESIGN](dawn/archive/PROMPT_CACHE_DESIGN.md) | Prompt caching across Anthropic, OpenRouter, OpenAI, Gemini and llama.cpp: one append-only request per conversation (frozen prefix, appended turn context, tools frozen by value, compaction at the turn seam, reasoning replayed verbatim), thinking-binding controls, measured per-provider cache behavior, warm-miss detection and cache stats (P0–P4) |
| [TOOL_RESULT_VIEWS_DESIGN](dawn/archive/TOOL_RESULT_VIEWS_DESIGN.md) | Large tool results: bounded structure-preserving views sized to the context window, the full result stored per conversation behind a handle, the `result_read` tool (read/path/grep/count/distinct), with prior art and a controlled A/B |

### WebUI

| Document | Description |
|----------|-------------|
| [WEBUI_DESIGN](dawn/archive/WEBUI_DESIGN.md) | WebUI architecture and feature documentation |
| [WEBUI_AESTHETIC_PLAN](dawn/archive/WEBUI_AESTHETIC_PLAN.md) | "Stark-Grade" visual overhaul plan |
| [WEBUI_SETTINGS_PLAN](dawn/archive/WEBUI_SETTINGS_PLAN.md) | Settings panel implementation |
| [WEBUI_VISION_DESIGN](dawn/archive/WEBUI_VISION_DESIGN.md) | Vision/image upload support design |
| [WEBUI_VISION_NEXT_STEPS](dawn/archive/WEBUI_VISION_NEXT_STEPS.md) | Vision feature implementation status |
| [WEBUI_IMAGE_STORAGE_DESIGN](dawn/archive/WEBUI_IMAGE_STORAGE_DESIGN.md) | Image storage strategy (replacing inline base64) |
| [CONVERSATION_HISTORY_DESIGN](dawn/archive/CONVERSATION_HISTORY_DESIGN.md) | Per-user conversation history UI |
| [CONVERSATION_EXPORT_DESIGN](dawn/archive/CONVERSATION_EXPORT_DESIGN.md) | JSON conversation export |
| [WEBUI_ALWAYS_ON_PLAN](dawn/archive/WEBUI_ALWAYS_ON_PLAN.md) | Always-on continuous voice listening (server-side VAD, wake word, unified action button) |

### Satellite and Protocol

| Document | Description |
|----------|-------------|
| [DAP2_DESIGN](dawn/archive/DAP2_DESIGN.md) | Dawn Audio Protocol 2.0 — full design (Phases 0-4) |
| [PLEX_INTEGRATION_DESIGN](dawn/archive/PLEX_INTEGRATION_DESIGN.md) | Plex Media Server music streaming integration |
| [SMARTTHINGS](dawn/archive/SMARTTHINGS.md) | SmartThings OAuth integration (blocked at AWS WAF) |

### Memory Subsystem

Memory has its own subdirectory at [`dawn/memory/`](dawn/memory/) — see the [memory README](dawn/memory/README.md) for an annotated index. Entries below are the canonical pointers from the top-level Atlas index.

| Document | Description |
|----------|-------------|
| [STATE](dawn/memory/STATE.md) | **Living snapshot.** Current state of the memory subsystem — recently shipped, benchmark position, short/medium/long-term workstreams in priority order. Read first when starting memory-focused work. |
| [SYSTEM_DESIGN](dawn/memory/SYSTEM_DESIGN.md) | Persistent memory: entity graph, relations, facts, semantic embeddings, hybrid search, contacts, entity merge, retrieval benchmarking (Phases 1–6.7 + S4 + 13) |
| [INJECTION_FILTER](dawn/memory/INJECTION_FILTER.md) | Memory injection filter: shared blocklist module with Unicode normalization (homoglyphs, accents, fullwidth, invisible chars), ~118 patterns across 17 categories, data-marking framing, all-path coverage (tool/extraction/import), 137 unit tests |
| [EMBEDDING_UPGRADE](dawn/memory/EMBEDDING_UPGRADE.md) | bge-small-en-v1.5-int8 model swap + tech-debt cache-invalidation fix + ID-based extraction filter + per-user embedding recompute worker (schema v41). Lifted LoCoMo overall +7.9pp, LongMemEval R@5 +1.4pp. Cross-encoder reranker was Feature 2 of the original plan — investigated and reverted (see RERANKER_INVESTIGATION). |
| [CAT2_TEMPORAL](dawn/memory/CAT2_TEMPORAL.md) | Cat-2 temporal extraction collapse (LoCoMo): failure-mode taxonomy (A1/A2/B/C/D/E), Phase 1 = conversation anchor injection (schema v42 `conversations.anchor_date`), live result `recall_generation` cat-2 0.022 → 0.321 (+29.9pp), overall +7.1pp. Phase 2 (`event_when` field) re-scoped after Phase 1 exceeded the original L1+L2 mid-projection. Companion: [CAT2_TEMPORAL_INVESTIGATION_PLAN](dawn/memory/CAT2_TEMPORAL_INVESTIGATION_PLAN.md) |
| [RERANKER_INVESTIGATION](dawn/memory/RERANKER_INVESTIGATION.md) | Cross-encoder reranker investigation: implemented (ms-marco-MiniLM-L-6-v2 int8 ONNX with CUDA EP, integration across memory + RAG paths, 5 config keys) then reverted after empirical results and literature review showed no net benefit on conversational data and only marginal lift on LongMemEval at 10× latency. Kept artifacts: shared WordPiece tokenizer (`memory_embed_tokenizer`), `rerank_shootout.py` test harness |
| [LOCOMO_CAT3_PROFILING](dawn/memory/LOCOMO_CAT3_PROFILING.md) | LoCoMo cat-3 failure-mode profiling, session-neighbor boost (Tier 2 quick win, +3.0pp dialog overall / +20.0pp cat-3), and memory-pipeline bench mode (Tier 1, Phase 0/1/1.5): end-to-end LoCoMo evaluation against extracted memory at production parity, `recall_reach` metric, Haiku 4.5 result of 0.742 / 0.646 cat-3 (+9.3pp / +20pp over dialog baseline). Identifies retrieval vs answer-support framing for closing the gap to leaders |
| [COMPETITOR_LANDSCAPE](dawn/memory/COMPETITOR_LANDSCAPE.md) | Frozen reference of published numbers and methodology observations from competing memory-retrieval systems on LongMemEval, LoCoMo, and ConvoMem. No DAWN-side numbers — durable competitor research that doesn't rot with shipments. Includes the MemPalace methodology audit and the retrieval-vs-end-to-end-QA distinction. |

### RAG (Document Search)

| Document | Description |
|----------|-------------|
| [RAG_DESIGN](dawn/archive/RAG_DESIGN.md) | Document search / RAG: chunking, embeddings, hybrid semantic+keyword search, WebUI Document Library, admin management, `document_index` URL tool. Sibling to memory — shares `embedding_engine.c` but operates on `document_chunks`, not `memory_facts`. |

### Scheduler and Tools

| Document | Description |
|----------|-------------|
| [SCHEDULER_DESIGN](dawn/archive/SCHEDULER_DESIGN.md) | Timers, alarms, reminders, scheduled tasks — fully implemented |
| [USER_TIMEZONE_DESIGN](dawn/archive/USER_TIMEZONE_DESIGN.md) | Each user's times in their own zone: `tz.c` (named-zone clock times on libical, one RFC 5545 DST rule, `tz_parse`), `user_tz(user_id)`, the settings migration, everything Friday reads, says and schedules in the user's zone; repeating events on the owner's clock (v108), and the scheduler work it surfaced (every ring ends, one owner for the speaker's sound) |
| [TOOL_PLAN_EXECUTOR_DESIGN](dawn/archive/TOOL_PLAN_EXECUTOR_DESIGN.md) | Plan executor DSL: multi-step tool orchestration, conditionals, loops, variable binding, safety controls, sleep step |
| [WEB_IMAGE_SEARCH](dawn/archive/WEB_IMAGE_SEARCH.md) | Image search tool: SearXNG, curl_multi concurrent fetch, SSRF DNS pinning, magic byte validation, LRU cache, WebUI lightbox |
| [CALDAV_DESIGN](dawn/archive/CALDAV_DESIGN.md) | CalDAV calendar integration (multi-account, RFC 4791, Google OAuth, RRULE) |
| [EMAIL_DESIGN](dawn/archive/EMAIL_DESIGN.md) | Email integration (IMAP/SMTP, Gmail REST API, multi-account, 10 LLM actions) |
| [SCHWAB_STOCKS_DESIGN](dawn/archive/SCHWAB_STOCKS_DESIGN.md) | Charles Schwab stocks tool (read-only): quotes, portfolio + unrealized P/L, price history/analytics, fundamentals, and recent transactions. Account-hash indirection, a leg-and-sign transaction classifier pinned from a live-capture spike of the undocumented schema (dividend payer only in prose, fees as legs), account/memo PII masking, and the deferred MWR/daily-snapshot follow-ups. OAuth via the shared client; weekly re-link |
| [MUSIC_SEARCH_REDESIGN](dawn/archive/MUSIC_SEARCH_REDESIGN.md) | Music search redesign: genre/year tag extraction (local + Plex) with a genre-erasure fix, and a relevance-ranked structured query core (music_db_query + pure music_rank scorer) shared by every surface. Breadth-by-default free text vs word-boundary fielded artist/title precision; path dropped from matching. Shelved-with-triggers: FTS5 (Phase 2b), semantic mood (Phase 4), browser filter UI (Phase 3) |
| [TWO_STEP_TOOL_PATTERN](dawn/archive/TWO_STEP_TOOL_PATTERN.md) | Two-step tool pattern: load guidelines then execute (used by render_visual) |
| [VISUAL_RENDERING_TOOL](dawn/archive/VISUAL_RENDERING_TOOL.md) | Visual rendering tool: inline SVG/HTML diagrams via LLM tool calling, progress indicator investigation |
| [STAT_TELEMETRY_DESIGN](dawn/archive/STAT_TELEMETRY_DESIGN.md) | System telemetry (`system_status` tool): ingest the STAT sensor daemon's MQTT feed into a mutex-guarded live cache (leaf service in `src/core/`) + downsampled history in a self-contained `stat.db`; answers live + historical temperature/battery/load/fan. Compile-time gated; untrusted-MQTT hardened. Includes the companion tool-description truncation fix (registry-read + MCP UTF-8 sanitize) and the system-prompt tools-schema debug surface. |

### Coding Harness (Code Projects + MCP Bridge)

| Document | Description |
|----------|-------------|
| [CODING_HARNESS_DESIGN](dawn/archive/CODING_HARNESS_DESIGN.md) | Code-projects subsystem: HTTP+SSE **MCP bridge** to an operator-launched cbm (`codebase-memory-mcp`) code-graph server, in-process **libgit2** clone/fetch/checkout, per-project name-translation boundary, WebUI Coding popover + dawn-admin CLI. Phase 1 (clone-and-index) + Phase 2 (branch tracking, link-local repos, refresh-vs-rebuild, multi-project namemap, cbm sharing with Claude Code). Default-OFF (`DAWN_ENABLE_CODE_PROJECTS`); no-subprocess invariant CI-enforced. Consolidates the Phase 1 plan, Phase 2 plan, and cbm-sharing note. |

## Claude Code Agents

Project-agnostic Claude Code review and planning subagents used across OASIS repos — and portable to any codebase. They derive project specifics (conventions, target platform, error scheme, attack surface) from the target repo's own docs at runtime, so the same agents review DAWN, ECHO, MIRAGE, or anything else without edits — put your conventions in the target repo's `CLAUDE.md`/style guide, not in the agents. Drop them in `~/.claude/agents/` (all projects) or a repo's `.claude/agents/`. This directory is the canonical copy. Full detail and per-agent setup knobs: [claude-agents/README.md](claude-agents/README.md). MIT-licensed.

| Agent | Lens |
|-------|------|
| [architecture-reviewer](claude-agents/architecture-reviewer.md) | Macro structure, coupling, layering, threading model |
| [correctness-reviewer](claude-agents/correctness-reviewer.md) | Logic bugs: state-ordering, boundaries, contract-vs-impl, invariants, error paths |
| [security-auditor](claude-agents/security-auditor.md) | Memory corruption, injection, protocol/attack surface, crypto, privilege |
| [embedded-efficiency-reviewer](claude-agents/embedded-efficiency-reviewer.md) | Resource/perf on embedded targets (Jetson/ESP32/RPi/x86 profiles) |
| [coding-standards-auditor](claude-agents/coding-standards-auditor.md) | Compliance with the project's own documented style; phased remediation |
| [reuse-pattern-reviewer](claude-agents/reuse-pattern-reviewer.md) | Extract-when-it-helps refactoring (not blind dedup) |
| [master-code-reviewer](claude-agents/master-code-reviewer.md) | Polyglot all-in-one reviewer (memory/efficiency/scope/correctness/UI/security) |
| [master-plan-reviewer](claude-agents/master-plan-reviewer.md) | Deep design/plan review: SOTA research, gap analysis, phased rollout |
| [ui-design-architect](claude-agents/ui-design-architect.md) | UI/UX design + accessibility review (fires only when UI is present) |
