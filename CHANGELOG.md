# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Entries are written for **end users** — LLM application developers using otelite
to debug their apps. Each bullet describes what users can now *do* (or no longer
have to work around), not implementation detail.

## [Unreleased]

## [0.1.163] - 2026-12-16

### Fixed

- The nightly Security workflow is green again: `serde_json` is updated to 1.0.157, clearing three advisories for parsing untrusted JSON (skipped validation when deserializing `RawValue` from a map, a stack overflow parsing deeply nested `Value`s, and a non-UTF-8 error message from `bool` map keys), and the yanked `serde` 1.0.229 family is bumped to 1.0.230.

## [0.1.162] - 2026-12-03

### Fixed

- Scheduled Security workflow no longer fails on `pin-project-lite` 0.2.17, which upstream yanked on crates.io; the lockfile now pins 0.2.19. No vulnerability was involved.

## [0.1.161] - 2026-11-24

### Fixed

- The nightly Security workflow is green again: `url` is updated to 2.5.9, clearing RUSTSEC-2026-0592 (a stack overflow in `Url::origin()` on deeply nested `blob:` URLs, a denial-of-service on untrusted input), and the informational unmaintained advisories for chrono and chrono-tz are acknowledged in the audit configuration while a migration to jiff is tracked separately.

## [0.1.160] - 2026-11-12

### Changed

- Building otelite from source now requires Rust 1.89 or newer (was 1.77), following rusqlite 0.41.

### Fixed

- The nightly Security workflow is green again: the bundled SQLite is upgraded to 3.54.1 (rusqlite 0.41), clearing the CVE-2026-119375 advisory (RUSTSEC-2026-0459) where a crafted database plus mismatched `-wal` file could leak uninitialized memory through query results, and rustix is bumped past the xattr unsoundness advisory (RUSTSEC-2026-0486).

## [0.1.159] - 2026-11-06

### Fixed

- Apply every trace filter on `/api/traces/export`, not just `start_time`, `end_time`, and `trace_id`. `session_id`, `conversation_id`, `model`, `attrs`, `search`, `service`, `resource`, and the structured `query` parameter now narrow the exported spans the same way they narrow `/api/traces`.

## [0.1.158] - 2026-11-06

### Fixed

- **Apple Silicon release binaries build again**: GitHub retired the
  `macos-14` arm64 runner image, which cancelled v0.1.157's
  aarch64-apple-darwin build and left that version without GitHub release
  binaries or a Homebrew update (it is on crates.io). That target now
  builds on `macos-15`, so releases ship all four binaries and the
  Homebrew formula again.

## [0.1.157] - 2026-11-06

### Fixed

- Export traces and logs for a time range. `start_time` and `end_time` on `/api/traces/export` and `/api/logs/export` are accepted as integers again.

## [0.1.156] - 2026-10-16

### Fixed

- TTFT reports no longer treat a `ttft_ms` of `0` as a genuine
  sub-millisecond first token: emitters use zero for failed or unset
  measurements, and those samples were flooring the cross-tool report's
  minimum and entering model-performance percentiles. An exactly-zero
  TTFT is now counted as invalid everywhere (capability report, latency
  stats, cross-tool TTFT, model-performance), while real sub-millisecond
  values still count (#276)

- `GET /api/help` no longer advertises a `GET /docs` Swagger UI endpoint
  that never existed, and points at the real OpenAPI JSON path
  (`/api/openapi.json`) (#277)

### Internal

- Release publishing is idempotent: when two `Release` runs fire for one
  tag (the v0.1.155 tag-push and dispatch race) or a run is re-executed
  after a partial publish, the second run uploads any missing artifacts
  instead of failing on "a release with the same tag name already
  exists", and the Homebrew formula commit skips when the formula is
  unchanged — no more red X on an otherwise healthy release (#278)

- Drop the unused `utoipa-swagger-ui` dependency: it was never mounted
  (there is no `/docs` route) and its `zip 1.x` transitive — every 1.x
  release is yanked — failed the security audit's yanked check, keeping
  the Security workflow red on main and parking release PRs (#277)

## [0.1.155] - 2026-10-15

### Added

- Ad-hoc `sqlite3` probes over LLM spans can now query the `llm_spans`
  view to get the fast partial-index plan without copying the long
  LLM-span predicate out of the schema DDL: manual questions like
  per-model duration over a window go from tens of seconds (or a timed-out
  full scan) to sub-second, read-only alongside the live daemon. See the
  new "Slow Manual sqlite3 Probes" section in docs/troubleshooting.md
  for probe-safe query shapes (#274)

### Fixed

- Cross-tool TTFT numbers are real first-token latencies again: spans
  whose `ttft_ms` is essentially the whole request duration (a buffering
  proxy that delivers the full response as the "first token") no longer
  show up as genuine TTFT in the TTFT report and model-performance
  diagnosis. Both read paths now use the same normaliser and quality
  classifier as the latency report, flag affected tools as
  "buffered (N%)" instead of presenting request duration as TTFT, and
  the model-performance JSON carries `ttft_degenerate_count` /
  `ttft_degenerate` per window (#273)

## [0.1.154] - 2026-10-07

### Fixed

- `otelite agents` works again when token or event metrics were stored in
  the double column: previously any `claude_code.token.usage` row (and, once
  they arrive, codex counters) stored as a double made the whole per-harness
  rollup fail with an "Invalid column type" API error (#270)

## [0.1.153] - 2026-09-18

### Fixed

- The daemon's query-planner statistics refresh (`ANALYZE`) now actually
  runs on always-active databases: the previous requirement for a 60-second
  silence in the ingest stream was never met on a busy machine, so the
  statistics stayed stale indefinitely and query performance silently
  degraded. Large databases now refresh in the nightly 02:00–04:30 window
  regardless of activity (writes during that window are briefly deferred
  and retried, as since v0.1.152), and the daemon logs when a refresh is
  pending but deferred instead of staying silent about it (#264)

## [0.1.152] - 2026-09-18

### Changed

- OTLP ingest is now bounded: the receiver caps concurrent exports in
  flight (default 1000, `ReceiverConfig::max_concurrent_requests`).
  Exports beyond the cap are rejected immediately with a retryable
  error (HTTP 503 / gRPC UNAVAILABLE) that OTLP exporters retry —
  previously a burst could hold unbounded request bodies, conversions
  and write batches in memory, and the write backlog stalled read
  queries (#256)

- While otelite cannot store telemetry (disk full, database corrupt,
  permissions lost), `/health` now reports 503 instead of healthy:
  three consecutive persistent write failures flip it, and the next
  successful write restores it. Transient failures (e.g. a busy
  database) do not count (#256)

- Unsupported or dropped telemetry is now reported instead of
  silently discarded: exponential-histogram points, unset metric
  values and histogram points with a `+Inf` overflow tail come back in
  the OTLP partial-success response as rejected data points, and the
  daemon logs "Stored X of Y metrics"; span links (which the internal
  span model cannot store) are counted and logged the same way (#256)

### Fixed

- Daemon log disk usage is now bounded: rotated daily log files are
  kept for 14 days, the unrotated base log file (launchd's stdout /
  stderr target) is truncated at every startup instead of growing
  without limit in a crash loop, and launchd restarts a failing daemon
  at most once every 10 s (#256)

- `POST /v1/otlp` now answers with an explicit 400 pointing at
  `/v1/traces`, `/v1/metrics` and `/v1/logs` per signal, instead of a
  trial decode that could mis-route or reject a valid payload (#256)

- Maintenance work no longer wedges ingest: database ANALYZE runs with
  a gate that makes writes fail fast with a clear retryable error
  during the window (previously they stalled on the 10 s busy timeout
  and 500'd), and purge failures are logged at error level instead of
  being swallowed (#256)

## [0.1.151] - 2026-09-18

### Changed

- Trace list (`otelite traces` / `/api/traces`): a trace now qualifies for a
  time window when its newest span *starts* inside the window, so long agent
  runs that cross the window's end are included instead of silently dropping
  out (#251)

- Daily tool mix (`/api/genai/daily_tool_mix`): time windows now apply at
  day granularity — the report's natural unit — so the first and last days of
  a window are counted in full (#251)

### Fixed

- Daily tool mix (`/api/genai/daily_tool_mix`): the per-day tool and model
  breakdown now reads small write-maintained daily rollups instead of
  re-scanning every metric datapoint and LLM span in the window — a 30-day
  query on a production-scale database drops from ~40 s to well under 1 s
  (#251)

- Trace list (`/api/traces`): selecting the most recent N traces now reads a
  write-maintained newest-span-per-trace rollup instead of walking spans
  newest-first through multi-million-span agent traces, and each listed
  trace's root-span name is a direct index seek — a 1-hour top-50 query drops
  from ~16 s to well under 2 s (#251)

- Database upgrade: the 0.1.149 "latest value per metric" backfill is now
  idempotent and every schema migration runs inside a transaction, so an
  interrupted upgrade (or two daemon processes upgrading at once) can no
  longer corrupt the migration state or crash-loop the daemon on startup
  (#251)

## [0.1.150] - 2026-09-18

### Fixed

- Token usage endpoint (`otelite usage` / `/api/genai/usage`): the four
  aggregates (summary, by-model, by-system, reroute analysis) are now
  computed in a single scan over the window's spans with in-memory
  aggregation, instead of four separate scans that re-evaluated the
  per-span JSON extractions four times (#251)

## [0.1.149] - 2026-09-18

### Fixed

- `otelite metrics list` and `/api/metrics` (all-time, no filter) no longer
  scan the entire metrics table to find each metric's latest point — a
  write-maintained latest-per-metric table makes the all-time list
  near-instant on a production-scale database (13 s → 0.2 s measured);
  windowed and filtered queries are unchanged (#251)
- The trace list no longer downloads every span of recent traces: the
  per-trace summary (root operation, duration, exact span count, error
  flag, services) is computed in SQL over a covering index, taking
  `/api/traces?limit=50` from ~14 s to well under a second on
  production-scale data (the top-50 1 h traces sat behind 2.7M spans).
  First start builds the index once (~2 min on a large database,
  announced in the log) (#251)

## [0.1.148] - 2026-09-18

### Fixed

- Double-valued counters (e.g. `claude_code.cost.usage`, USD cost sums) are
  no longer truncated to integers at ingest — fractional values are stored
  and read back exactly, and the CLI/API now render them with their decimals
  (a cost counter that read `$19.x` now shows its true value); UpDownCounter
  deltas (negative double sums) are preserved instead of saturating to zero
  (#252)
- `serve`/`import` now honour `OTELITE_DATA_DIR`, `OTELITE_RETENTION_DAYS`
  and `OTELITE_AUTO_PURGE_ENABLED` like the rest of the CLI: a
  service-installed daemon no longer ingests into `~/.otelite/data` while
  the configured environment points elsewhere (`--storage-path` still wins
  over the environment); `OTELITE_RETENTION_DAYS=0` now means "keep
  forever" and turns the daily purge off, as does
  `OTELITE_AUTO_PURGE_ENABLED=false` (#253)
- Retried span exports no longer duplicate rows: spans carry a unique
  `(trace_id, span_id)` identity and a re-ingested batch is dropped
  idempotently, so session token and cost totals no longer inflate when an
  OTLP exporter retries a batch whose first write committed after its
  timeout. Duplicates already present from past retries are removed once on
  the first start after upgrading (a one-time, log-line-announced cleanup;
  first start is slower on large databases) (#254)

## [0.1.147] - 2026-09-18

### Fixed

- OTLP/JSON ingest: histogram and summary exports with spec-compliant
  string-encoded 64-bit counts (`"count"`, `"bucketCounts"`, …) are now
  accepted — previously the entire export was rejected (opentelemetry-proto
  0.32); a non-numeric count string is rejected with a clear error (#255)

## [0.1.146] - 2026-09-17

### Fixed

- The daily tool-mix analytics (and the web Behaviour report built on it)
  no longer full-scans the metrics table on wide windows — a covering
  index on the tool scope makes the 30-day aggregation index-only (59 s →
  instant on a production-scale database) (#251)

## [0.1.145] - 2026-09-17

### Fixed

- OTLP/JSON ingest: integer values sent in the spec-compliant proto3 JSON
  string form (`"intValue": "42"`) are no longer silently dropped — log
  bodies, log/span attributes and metric data-point attributes now keep
  their integer values; a non-numeric string is rejected with a clear
  error (#247)

## [0.1.144] - 2026-09-17

### Added

- Web: the GenAI analytics page gains a **Context Composition** report —
  per-session fixed prompt prefix (system prompt, tool schemas, skills,
  estimated from minimum cache-read) vs peak context, and the growth
  between them, with median/max summary over the window (#244)
- TUI: the Usage view gains a context-composition panel — per-session
  fixed prompt prefix (min cache-read), peak context and growth over the
  last 7 days, same data as the web report (#245)

## [0.1.143] - 2026-09-17

### Fixed

- OTLP/JSON metric ingest: integer data points sent in the spec-compliant
  proto3 JSON string form (`"asInt": "42"`) are now stored with their real
  value instead of silently becoming 0; a non-numeric `asInt` string is
  rejected with a clear error (#233)
- Span kind is no longer off by one for ingested spans — server spans are
  reported as server, client as client, and so on (OTLP's enum ordering was
  previously used verbatim against the internal one). Kinds in data
  ingested before this fix remain shifted (#233)

## [0.1.142] - 2026-09-15

### Added

- `otelite usage --codex-subagents` shows how your Codex sessions use
  sub-agents: per-session sub-agent thread starts (the busiest sessions
  first), the spawn-role breakdown (reviewer, worker, ...), and a daily
  rollup of sessions/sub-agents/spawns/resumes — volume only, since Codex
  spans carry no usage attributes there is no cost figure yet (#184)

## [0.1.141] - 2026-09-15

### Added

- `otelite usage --context-composition` shows what makes up the context
  your AI agents replay: per session, the fixed prefix (the minimum
  cache-read across its requests — the system prompt, tool schemas, and
  skills re-sent on every call) and the in-session growth (conversation
  and tool results added over time) — the numbers you need to decide
  when to prune AGENTS.md, skills, or MCP config (#113)

## [0.1.140] - 2026-09-15

### Added

- New `otelite mcp` command exposes your telemetry to AI agents over the
  Model Context Protocol (JSON-RPC over stdio): Claude Code, Cursor, and
  other MCP clients can query logs, list and inspect traces, and get GenAI
  token usage without leaving the agent — add
  `{"mcpServers": {"otelite": {"command": "otelite", "args": ["mcp"]}}}` to
  the client's MCP config (#37)
- The JSON viewer in the log detail panel (attributes and bodies) now
  supports in-value search: the search box highlights every matching
  key or value, auto-opens the tree branches leading to a match, and
  dims everything else — finding a specific field in a large LLM
  request body no longer means scrolling a wall of text. The tree
  itself stays collapsible, with the first two levels open by default
  and deeper nesting folded (#47)

## [0.1.139] - 2026-09-15

### Fixed

- Wide-window GenAI reports no longer slow down as your database grows:
  the session quality and reasoning share reports are now served from
  two small dedicated indexes, so a 30-day session-quality query that
  took tens of seconds on a large database completes in well under a
  second; the session quality report also no longer fails on a corrupt
  attributes blob — such rows are skipped (#192)

## [0.1.138] - 2026-09-15

### Added

- TUI: `y` copies the selected log, trace, or metric to the clipboard
  as JSON, and shift+`s` saves it to
  `otelite-export-<timestamp>.json` in your working directory — the
  status bar confirms what was copied or saved (lowercase `s` keeps
  its auto-scroll binding) (#31)

### Fixed

- The Setup tab now shows your SDK snippets with the host you actually
  reached the dashboard from (previously hardcoded to localhost) and
  the server's real OTLP receiver ports — correct for remote browsing
  and for custom ports set via OTELITE_OTLP_GRPC_PORT /
  OTELITE_OTLP_HTTP_PORT (#73)

## [0.1.137] - 2026-09-15

### Added

- New Human Response Latency report: the gap between an assistant turn
  ending and your next prompt, per tool (p50/p90/p95) and per hour of
  day — a small p50 means your flow state is intact, and the hour
  heatmap shows when each tool slows you down. Gaps over 30 minutes
  (configurable via `max_gap_secs`) are treated as context switches,
  not thinking time; `otelite usage --human-latency` prints the
  per-tool table with each tool's busiest hours (#171)

## [0.1.136] - 2026-09-15

### Added

- New Rare Tool Sessions report: your occasional pi, deepseek, and
  experimental-harness sessions finally have a home — when each ran,
  how long it lasted, which model dominated, total tokens, cost, and a
  task hint from the dominant span name, with `otelite usage
  --rare-tools` as a table. Main tools (Claude Code, opencode, Codex,
  Bob) and busy tools (10+ sessions) stay out of the way (#176)

### Internal

- API tests now run against a static pricing cache (no background
  LiteLLM fetch), so cost assertions can no longer race the server's
  pricing refresher — the identified cause of the intermittent
  Coverage CI failures (#209)

## [0.1.135] - 2026-09-14

### Added

- New Code Efficiency report: what 100 lines of code cost you, per tool
  and model — lines added vs the LLM spend for that tool/model, sorted
  cheapest-first, with `otelite usage --loc-efficiency` as a table.
  Unpriced models read as —, never as free (#178)
- New Session Duration report: how long your sessions actually last, per
  tool — a length histogram (<5m … >60m) plus median/p95/mean, with
  `otelite usage --session-duration` as a per-tool table. opencode is
  measured from its own duration metric; the other tools from their span
  ranges. Spot sessions that end too fast (context failures, frustration)
  or drag on too long (inefficiency) (#183)

## [0.1.134] - 2026-09-14

### Added

- New Codex idle-ratio trend: the Codex Busy/Idle report gains an
  "Idle ratio trend" tab (and `otelite usage --codex-idle-ratio` prints
  the same data as a per-day table) showing how the model-wait share of
  turn time has moved day by day — a rising ratio means model latency is
  becoming the bottleneck, a falling one means your time is in tool
  execution (#181)
- New Session Chains report: resumed sessions rolled up into work threads —
  a `--continue`d session keeps its ID, so each thread's activity splits
  into segments at gaps beyond 2 hours; see which threads you sustain vs
  abandon (segments, turns, tokens, cost, first/last seen, span), with
  `otelite usage --session-chains` as a table and a
  `chain_window_secs` API parameter to tune the resumption threshold (#165)
- New Tool Switch Overhead report: what crossing a tool boundary mid-session
  actually costs — switch gaps and cold-start TTFT at each boundary, with a
  per-transition breakdown (e.g. "opencode → codex: 1,500 ms avg gap, +200 ms
  TTFT") and `otelite usage --tool-switch-overhead` as a table — see whether
  switching tools is worth it or a habit worth breaking (#166)

### Changed

- Guardian Reviews' action breakdown now sorts by most-denied action first
  (instead of most-reviewed) and the CLI table gains a Denied count column —
  "run_command denied 70% of the time" now sits at the top of both, where
  it belongs for tuning guardian policy (#182)

### Fixed

- Updated `rustls` to 0.23.45, patching RUSTSEC-2026-0285 (TLS 1.3
  handshake messages incorrectly accepted across encryption level
  boundaries) — the advisory landed while this release was in flight and
  turned the CI security audit red until the lock was updated

## [0.1.133] - 2026-09-14

### Added

- Bob Hook Overhead: `otelite usage --bob-hook-overhead` and a new
  report alongside the Codex one — per-hook-event invocation counts
  and latency. Bob does not emit hook telemetry yet (upstream request
  filed, tracked in #167), so the view renders an explanatory empty
  state today and activates as soon as the telemetry lands (#167)

## [0.1.132] - 2026-09-14

### Added

- New Time in Tool report: where your AI time actually went — active
  engagement per tool per day (the time between a session's LLM
  requests, counting gaps up to 5 minutes; longer gaps are context
  switches, not thinking time) with a stacked per-day chart and
  `otelite usage --time-in-tool` as a per-tool minutes/sessions/avg
  table — see which tools hold your attention and which get abandoned
  (#172)
- New Session Depth vs Cost report: median and p95 session cost per
  tool and turn-count bucket (1-5, 6-15, 16-30, 31-50, 51+), with
  `otelite usage --session-depth-cost` as a table — see at what turn
  count your sessions start costing disproportionately more, and which
  tool has the steepest curve (#180)

## [0.1.131] - 2026-09-14

### Added

- New Cost by Project report: which project drives the bill — per-project
  total cost with its share, expandable to the tool × model breakdown,
  plus `otelite usage --cost-by-project` as a cost-descending table.
  Codex/Claude Code spans carry no project label and group under
  "unattributed" — a known emitter limitation, documented in the UI
  (#173)

## [0.1.130] - 2026-09-14

### Added

- Cost projection: the Cost report now opens with an "At this rate"
  banner (~$X this month at the trailing 7-day average, top model
  called out), and `otelite usage --cost-projection` shows the monthly
  projection with a per-model table — see where the month is heading
  before the end of it, not after (#170)

## [0.1.129] - 2026-09-14

### Added

- New Productivity report in the web UI and `otelite usage --productivity`:
  commits, pull requests, and lines of code per tool per day, with that
  tool's cost for the day joined in so cost-per-commit is visible — spend
  with output context, not just spend (#177)
- Daily tool mix now shows per-tool LLM token volume and estimated cost
  per day: switch between requests, tokens, and cost views in the
  Behaviour report, or read the token table (with a daily cost column
  where pricing data applies) in `otelite usage --daily-tool-mix` (#179)

### Fixed

- `usage --efficiency` (and the efficiency API) now report the real
  pull-request count — it was hard-coded to 0 since the stats landed,
  while Claude Code has been emitting `claude_code.pull_request.count`
  all along (#177)
- Metrics export no longer fails with a 500 on large time ranges:
  `GET /api/metrics/export` responses bigger than the 8 MB cache buffer
  are now served uncached (streamed with the original status) instead of
  being refused, and the export endpoint is excluded from the response
  cache altogether (#197)
- The Traces list no longer depends on the SQLite query planner picking a
  favourable plan: selecting the newest traces always walks the start-time
  index newest-first and stops at the requested number, instead of a query
  whose plan could (depending on planner statistics) scan and sort the
  entire time window before returning the first row — which made a 1-day
  trace list take 2.7 s warm / 11.7 s cold on the 35 GB database (#196).
  Window semantics are unchanged, pinned by a regression test

### Internal

- Gitleaks config fixed: the keyword rules (generic-secret,
  generic-api-key, otelite-api-key) reported the keyword instead of the
  credential value as the "secret", so value-based allowlists and
  stopwords were silently inoperative; the value is now the captured
  group, and the documented RELEASE_PR_TOKEN secret name in the release
  workflow header is allowlisted (full-history scans were flagging it,
  blocking release branches)
- Release pipeline hardened after three consecutive stalls (v0.1.126/
  127/ 128): the Bump-and-tag wait loop now self-heals orphaned
  PR-only checks (force-pushes no longer idle the release out of its
  timeout), re-triggered release runs adopt the open PR instead of
  failing, the release PR can be authored with an optional owner token
  so its checks no longer park in action_required, and the Coverage
  job's flaky test startup deadlines are tolerant of instrumented
  builds

## [0.1.128] - 2026-09-12

### Changed

- **Skills** is now one report with ROI and activity sections (token
  efficiency vs sessions without each skill, then Codex injection counts)
  instead of the separate Skill Outcomes and Skills Activity reports — the
  GenAI set is now 21 reports
- **Thinking & Effort** is now one report with per-tool sections — Claude
  Code effort levels and opencode/Codex reasoning share — instead of the
  separate Effort Breakdown and Reasoning Token Share reports; each section
  names its emitter population and degrades independently
- The **Behavior** report now ends with the former Daily Tool Mix calendar
  (Claude Code / opencode / Codex activity per day) — "when do I use which
  tool?" is one report; the section degrades independently
- The **Reliability** report is now the whole failure story: it ends with
  the former Recent Errors list and Session Quality breakdown as sections,
  so "what failed, where, and in which sessions" is one report. Each new
  section degrades independently of the aggregate above it
- **Tool Failures** is now one report with per-ecosystem sections (MCP
  servers & tools, then opencode tools) instead of the separate MCP Health
  and Tool Failure Rates reports — "which integrations are flaky?" is one
  place again, with each section degrading independently
- First-token latency is now one **TTFT** report with per-tool sections
  (Codex histogram percentiles, and Claude Code / opencode / pi span data)
  instead of two separate reports — the sections stay independent, so a
  dead source blanks only its own block

## [0.1.127] - 2026-09-11

### Added

- Each GenAI report now ends with a row of "Related" chips — hand-picked
  follow-ups (Cost → Efficiency/Providers/Roles, Reliability → Recent
  errors/Session quality, …) — so the natural next question has a one-click
  answer at the foot of every report
- The Reliability and Latency reports now show their headline health
  numbers right in the report header — error rate + retried call count,
  and p95 latency — so "is anything broken right now?" is answerable
  without opening them; they refresh with the usual 30 s cycle and follow
  the time range and filters
- ⌘K / Ctrl+K command palette: from any view, press ⌘K, type a word you
  associate with the report you want ("retry", "ttft", "skill", …) and hit
  Enter to jump straight there — matches report titles, hints, group names
  and metric keywords, so it finds the same reports the filter box does
- GenAI reports are now URL-addressable: `#/analytics?report=reliability`
  (any of the 28 report ids) opens and highlights that report on load, and
  jumping to a report from the index or filter updates the URL, so positions
  are shareable and survive reload. The Overview page gained three
  reliability widgets — retried calls, error rate and truncated responses
  over the last 24 h — each linking straight into the Reliability report
- GenAI report index: an at-a-glance grid of all 28 reports (one column
  per group) above the report list — click any report to open and
  highlight it. The "Filter reports…" box now also matches metric keywords
  (type "retry", "truncation", "ttft", …) and jumps to the first match
  instead of just hiding the rest

### Changed

- The recent retry-incident list moved from the Cost report's retry-rate
  gauge into the **Reliability** report (it's a failure signal — the gauge
  stays in Cost as a cost multiplier), and the five GenAI report groups now
  carry question-form subtitles ("Where did the tokens go?", "What's
  breaking, and how often?", …) so the groups read as an index of questions

## [0.1.126] - 2026-09-10

### Added

- `otelite retries` — lists retried LLM calls (a failed first attempt that
  was retried, e.g. a dropped streaming response): when, which model, how
  many attempts, first-token time of the retry, and the session/trace ids
  for drill-down. The same list appears under the retry-rate gauge on the
  GenAI Analytics page (`/api/genai/retries`), with one-click jumps from
  each row to the session's traces and the trace detail (spans, logs,
  session report) — "when did my streaming retries happen" is one command
  instead of a bisection
- `otelite traces list --query` and `otelite logs list --query` now filter
  server-side — e.g. `--query 'attributes.attempt >= 2'` lists only traces
  with retried LLM calls, and several predicates can be joined with `AND`

### Changed

- GenAI analytics time filters now attribute each LLM call to when it
  *started* instead of requiring the whole call to fit inside the window.
  Sub-window stats (e.g. hourly) no longer silently miss long or retried
  calls that cross a boundary — you can now bisect "when did X happen"
  with per-hour ranges and the sums add up

### Fixed

- The Traces view search box (`/api/traces?search=...`) and `?service=`
  filter now actually filter instead of being silently ignored
- Query predicates comparing an attribute to a number (e.g.
  `attributes.attempt = 2`) now compare numerically; previously the stored
  text value never matched a number
- Malformed `--query` / `query=` expressions now return an error instead
  of being dropped

## [0.1.125] - 2026-09-08

### Internal

- Releases no longer require an admin-bypass credential: the version
  bump and changelog rotation now ship as an auto-merged release PR
  (`chore: release vX.Y.Z`) that goes through the normal
  protected-branch flow, then the merged commit is tagged and the
  binary release + crates.io publish are triggered. Override (an
  owner-key push to main) is reserved for bootstrap and incident
  recovery only (#188).


- Release pipeline fix: the auto-merged release PR flow now sets
  `GH_TOKEN` for the GitHub CLI (the first 0.1.125 attempt failed at
  the `gh pr create` step) and force-pushes the release branch so a
  re-run replaces a branch left behind by a failed attempt.
## [0.1.124] - 2026-09-08

### Fixed

- GenAI Analytics and Sessions views no longer take tens of seconds per
  report on large databases — the daemon now maintains SQLite query
  planner statistics automatically (ANALYZE in quiet maintenance
  windows), so report queries stay in the millisecond–second range as
  the database grows

## [0.1.123] - 2026-09-08

### Fixed

- The Recent Errors report on the GenAI Analytics page (and the
  `/api/genai/recent_errors` endpoint) no longer fails whenever a time
  window is applied

## [0.1.122] - 2026-09-08

### Fixed

- Three GenAI Analytics reports (Cross-Tool TTFT, Hook Overhead, Reasoning Token Share) that failed to load on every expand now work

## [0.1.121] - 2026-09-06

### Added

- GenAI Analytics reports are grouped into five collapsible categories (Cost, Latency, Reliability, Behaviour, Ecosystem & Diagnostics) — the page opens as five rows instead of a 28-section scroll
- Filter GenAI Analytics reports by name, description, or category name; matching categories open automatically and clearing restores your previous layout
- Pin GenAI Analytics reports to the top with the 📌 button — pins survive reloads and pinned reports open expanded

## [0.1.120] - 2026-09-04

### Added

- Per-PR changelog entry files: PRs now ship their release notes as
  `changelog/<PR-number>.md` instead of editing `CHANGELOG.md`, which ends
  the changelog conflicts between open PRs and every release rotation. The
  release workflow merges entry files into the next release section
  (canonical section order) and deletes them; a new `Changelog Entry` CI
  check on PRs enforces that notes ship with the change.

### Fixed

- CLI tables no longer render one character per column when the terminal
  reports no usable size (a pty without a winsize). Tables now only fit to
  the terminal when a real width is available; piped and sized output is
  unchanged.
- The daemon now flushes its buffered log lines to the rotating log file on
  clean shutdown (SIGTERM); previously, lines the non-blocking appender had
  not written yet were lost on exit.

### Internal

- `scripts/rotate-changelog.sh` gains `--selftest` (five cases) and the
  per-PR entry-file merge; unknown section headings fail loudly.
- The PR template checklist now points at the entry file, and CONTRIBUTING
  documents the flow.
- `nix.yml` runs on every PR (Flake Check is a required check and a
  never-running required check blocks merges); the flake check itself now
  self-skips when no flake input changed.
- Service-discovery integration tests run on ephemeral OTLP ports instead
  of the standard 4317/4318 — parallel test binaries (or a real daemon)
  holding the standard ports made the throwaway daemons die mid-test
  (flaky CI failures 2026-09-04).
- The rotating-log test's failure message now includes the spawned serve's
  `/proc/<pid>/limits`, open file descriptors, and data-dir file sizes —
  environment forensics for the Nix build sandbox.

## [0.1.119] - 2026-09-04

### Internal

- Test diagnostics: the two capabilities render tests now include the rendered table in their failure messages while the Nix sandbox failure is investigated. No user-visible behaviour change.
- Test fix: serialised the two integration tests that spawn throwaway daemons on the standard OTLP port 4317 — run in parallel they could race the bind and make discovery attribute the port to the wrong PID (flaky CI failure in the Coverage job).
- CI fix: the release workflow now pushes its bump commit with the dedicated RELEASE_TOKEN instead of GITHUB_TOKEN, so it keeps working once main requires changes via pull request (GITHUB_TOKEN pushes to a PR-protected branch are refused by design). No user-visible behaviour change.

## [0.1.118] - 2026-09-04

### Internal

- Nix flake check follow-up: the `lsof`/`procps` check inputs added for 0.1.117 were referenced without being declared `callPackage` arguments, which broke flake evaluation outright ("undefined variable 'lsof'"). Declared now, so `nix flake check` actually builds and the test suite runs with `ps` and `lsof` available.

## [0.1.117] - 2026-09-04

### Changed

- `otelite capabilities` pretty output now renders at natural width when piped or redirected instead of wrapping to a detected (or `tput`-fallback) terminal width — scripted consumers like `grep`/`jq` no longer see wrapped cell contents. Interactive terminal display is unchanged.

### Internal

- Nix flake check: provide `ps` and `lsof` in the check environment — the service-command tests shell out to them, and their absence made `nix flake check` fail in the sandbox.

## [0.1.116] - 2026-09-04

### Fixed

- Restored Homebrew formula publishing — the service-block injection step ran against the tap checkout, which doesn't contain the otelite script, so releases failed after the GitHub Release was already created. The formula is now post-processed at build time; this release's `brew install planetf1/tap/otelite` formula includes the `service do` block (`brew services start otelite` works).

## [0.1.115] - 2026-09-04

### Internal

- CI fix: repair invalid YAML in `release.yml` — an unindented Python heredoc (added in the Homebrew service-block commit) made the file unparseable, so GitHub's workflow definition lost its triggers and every binary release since v0.1.110 was blocked (no GitHub Release, Homebrew and crates.io stuck at 0.1.110). The service injection now lives in `scripts/inject-homebrew-service.py`. No user-visible behaviour change.

## [0.1.114] - 2026-09-04

### Internal

- CI fix: force GitHub to re-parse `release.yml` — its stored workflow definition had gone stale and binary releases (GitHub Release, Homebrew, crates.io) were failing with a dispatch 422. No user-visible behaviour change.

## [0.1.113] - 2026-09-04

### Internal

- Backlog issues filed for insight gaps identified from stored metrics analysis (#177–#184). No user-visible behaviour change.

## [0.1.112] - 2026-09-04

### Added

- **Recent Errors** — see the most recent error events from your LLM spans and logs in one place.
  Surfaces three sources: OTel ERROR-status spans, spans with `error` or `content_filter` finish
  reasons, and log records at ERROR level or above. Available via `GET /api/genai/recent_errors`
  (with optional `tool`, `limit`, and time-range query params), `otelite usage --recent-errors`,
  and a new Recent Errors accordion in the web analytics view. Messages are truncated to 200 chars.
  (#175)

- **Session Quality** — every session in `/api/sessions/costs` and the Sessions tab now carries
  a `clean` / `degraded` / `errored` quality badge derived from its spans: errored means an
  error-status span or a `content_filter` finish reason; degraded means truncation
  (`max_tokens` / `length`); clean means neither. Also available as an aggregate summary via
  `GET /api/genai/session_quality_summary`, `otelite usage --session-quality`, and a new
  Session Quality accordion in the web analytics view. (#174)

## [0.1.111] - 2026-09-04

### Added

- **Skill Outcomes** — see at a glance whether sessions that fired a Codex skill consumed
  more or fewer tokens than sessions without it; ratio &gt; 1 means the skill drives longer
  responses on average. Available in the web analytics accordion, `otelite usage --skill-outcomes`,
  and via `GET /api/genai/skill_outcomes`. (#168)

- **Model Selection Heatmap** — cross-tab of (agent role × tool × model) showing request counts
  and output-token share per cell; reveals whether sub-agents route to different models than the
  orchestrator. Available in the web analytics accordion, `otelite usage --model-selection-heatmap`,
  and via `GET /api/genai/model_selection_heatmap`. (#169)

## [0.1.110] - 2026-09-04

### Added

- **`otelite llm`** — new subcommand showing recent LLM requests with model, token counts,
  duration, cost, and finish status (✓ ok / ✗ error) in a colour-coded table. Supports
  `--since`, `--limit`, `--model`, `--session`, `--status ok|error` filters, and
  `--trace <id>` to drill into a specific trace's spans with `gen_ai.*` attributes inline. (#92)

- **CLI flags** for tool failure rates, daily tool mix, and skill activity:
  `otelite usage --tool-failures`, `--daily-tool-mix`, `--skill-activity` — all three panels
  are now reachable from the command line with colour-coded output and JSON export support.

- **TUI panels** for tool failure rates, daily tool mix, and skill activity: all three panels
  appear automatically in the Usage view when data is present.

### Fixed

- **`brew services start otelite`** now works: the release workflow injects a `service do` block into
  the generated Homebrew formula so `otelite serve` is managed correctly by `brew services`. (#104)

### Internal

- **End-to-end wiring test** (#83): `test_e2e_otlp_http_receiver_to_api_client` boots a real OTLP HTTP
  receiver and a real dashboard API on ephemeral ports, POSTs an OTLP JSON payload, and asserts the log
  round-trips through `otelite_client::ApiClient`. Catches receiver → storage → API router regressions.

- OpenAPI `schemas()` block updated to include `ToolFailureRow/Response`, `DailyToolMixRow/Response`,
  `SkillActivityRow/Response`.
- Integration test `test_filters_applied_echoed_on_all_genai_endpoints` now covers the three new endpoints.
- Guardian storage test now asserts `denied` field and `approval_rate` on the high-risk level row.

## [0.1.109] - 2026-09-04

### Added

- **Tool Failure Rates** (`GET /api/genai/tool_failure_rates`): see which opencode tools are failing
  and at what rate — `ram_memorize`, `edit`, `webfetch`, and others visible at a glance with
  red/amber colour coding. Surfaced as a new Analytics accordion section near the top.

- **Daily Tool Mix** (`GET /api/genai/daily_tool_mix`): stacked bar chart + table showing
  Claude Code / opencode / Codex activity day-by-day — answers "when do I use which tool" and
  makes tool-switching patterns immediately visible.

- **Skills Activity** (`GET /api/genai/skill_activity`): Codex skill injection counts by skill
  name and invoke type — shows which skills in your library actually fire vs sit idle, letting
  you prune or prioritise maintenance effort.

- **Guardian denial rate** enriched: risk-level and action tables in Guardian Reviews now show
  denied counts and deny % per row (computed from the `decision` attribute), making it easy to
  see what the guardian is actually blocking without querying SQLite.

- **Agent Role × Model routing matrix**: the Agent Roles section now appends a cross-tab showing
  what percentage of each role's tokens were routed to each model — makes routing strategy legible.

- **Cache zero-coverage alert**: Cost section now calls out models with zero cache reads/writes
  (e.g. Qwen) with an amber banner — flags where you're sending full context every turn and
  could benefit from enabling prompt caching.

- **Reasoning tokens** (`gen_ai.usage.reasoning_tokens`): span-level reasoning token counts from
  pi and other OTel-conformant emitters are now aggregated into the Reasoning Token Share view
  alongside the existing opencode and Codex histogram paths.

## [0.1.108] - 2026-09-03

### Added

- **Session × Model** (`GET /api/genai/session_model_breakdown`, `otelite usage --session-models`):
  token and cost breakdown per (session, model) pair — instantly answers "which session is burning
  my opus budget?" without querying SQLite directly. Sorted by estimated cost descending.

- **Speed / Effort distribution** (`GET /api/genai/speed_distribution`, `otelite usage --speed`):
  surfaces the Claude Code `speed` attribute (e.g. "normal", "extended") grouped by model — lets
  you verify whether extended-thinking mode is on and on which models it shows up.

- Both panels also appear in the web Analytics accordion and expose their data via the OpenAPI spec.

- **CLI coverage for existing analytics endpoints** — the following panels, already available via
  the web UI and REST API, are now also reachable from `otelite usage`:
  - `--effort-breakdown` — Codex reasoning-effort × token-type × cost breakdown
  - `--efficiency` — cross-agent tokens/commit and tokens/LOC (Claude Code + opencode)
  - `--reasoning-share` — thinking token % of output per model (opencode + Codex)
  - `--guardian` — Codex Guardian risk levels, action breakdown, approval rate
  - `--multi-agent` — Codex multi-agent spawn/resume topology by role
  - `--codex-ttft` — Codex first-token latency percentiles (p50/p90/p95) per model
  - `--codex-turns` — Codex turn busy/idle breakdown per model and project

- **Cross-tool TTFT comparison** (`GET /api/genai/cross_tool_ttft`, `otelite usage --cross-tool-ttft`,
  web Analytics accordion): first-token latency across all tools side-by-side (Claude Code, opencode,
  pi) derived from span-level `ttft_ms` attributes — min / avg / p90 / max per (tool, model).

- **Hook overhead** (`GET /api/genai/hook_overhead`, `otelite usage --hook-overhead`, web Analytics
  accordion): Codex hook invocation totals and averages per event type (PreToolUse, PostToolUse, …)
  from `codex.hooks.run.duration_ms` histograms — shows the real wall-clock cost of your hook
  configuration (e.g. > 3,000 seconds of PreToolUse time in a typical session window).

- **Reasoning token share** web panel (Analytics accordion, `reasoning_share` section): thinking
  tokens as a percentage of output tokens per model, plus a by-effort-level breakdown for Codex —
  sourced from `opencode.token.usage` counters and `codex.turn.token_usage` histograms.

## [0.1.107] - 2026-09-03

### Changed

- TUI status bars now include `?:Help` in the bottom keybind hint on every view — new users
  no longer need to discover the help screen by trial and error.

## [0.1.106] - 2026-09-03

### Internal

- Removed `grpc_compression` and `http_compression` fields from `ReceiverConfig` — they were
  never read by the receiver (decompression is unconditional, honouring `Content-Encoding`) and
  created a false impression that compression could be toggled at runtime.

## [0.1.105] - 2026-08-29

### Added

- **Effort Breakdown** (`GET /api/genai/effort_breakdown`): see how Claude Code token spend
  splits across effort levels (low / medium / high / xhigh) and models — understand whether
  you are paying for high-effort reasoning where quick responses would do.

- **Agent Efficiency** (`GET /api/genai/efficiency_stats`): tokens per commit and tokens per
  net line of code across Claude Code and opencode — a single cross-agent productivity ratio.

- **Codex TTFT** (`GET /api/genai/codex_ttft`): first-token latency percentiles (p50/p90/p95)
  per Codex model derived from the `codex.turn.ttft.duration_ms` histogram metric.

- **Project Rollup** (`GET /api/genai/project_rollup`): token activity and turn counts grouped
  by project (Codex `cwd` basename; opencode `project.id`) across all agents in a single view.

- **MCP Health** (`GET /api/genai/mcp_health`): per-server, per-tool call counts and error rates
  for every MCP integration tracked by Codex — instantly surfaces flaky servers like the
  rust-agent-memory server's elevated failure rate.

- **Guardian Reviews** (`GET /api/genai/guardian_stats`): Codex Guardian risk-level distribution
  and action breakdown across the review window — see approval rates and whether high-risk
  actions are being blocked at the expected rate.

- **Multi-Agent Topology** (`GET /api/genai/multi_agent_stats`): spawn and resume counts by
  sub-agent role — understand how many orchestration layers your Codex sessions are using.

- **Codex Busy/Idle** (`GET /api/genai/codex_turn_breakdown`): average busy (tool execution) vs
  idle (model wait) time per turn, broken down by model and project — shows where time goes
  inside a Codex session.

- All eight insights have dedicated accordion panels on the analytics web page (lazy-loaded
  on expand) and covering database indexes for fast queries.

- Model performance diagnosis documentation: the LLM observability guide
  now covers the canonical request population, the identity key
  (provider, requested model, emitter fingerprint), the comparison
  windows and baseline exclusion, percentile direction, materiality
  thresholds, the class vocabulary, and what the diagnosis will not claim
  (no live benchmarks, no decode-speed claims from complete duration,
  correlation not causation). The CLI reference documents
  `otelite model-performance`.

## [0.1.104] - 2026-08-29

### Added

- The TUI Usage view now includes a Model performance panel and the web
  analytics page a Model performance section: for each (provider, model,
  emitter) identity they show the exact current/preceding/rolling
  comparison intervals and timezone, per-metric baseline/current medians
  with deltas (percentage-unavailable stays unavailable, never zero),
  eligible sample counts, the deterministic class (typical/tail
  regression, workload-correlated, error-associated, mixed evidence,
  insufficient telemetry) and confidence. The web section links to the
  full JSON evidence for the selected model and interval.

## [0.1.103] - 2026-08-29

### Added

- New `otelite model-performance` command and
  `GET /api/genai/model-performance` diagnose how a model's duration,
  throughput, TTFT and error rate moved in an exact interval against the
  preceding interval and an optional rolling baseline: typical/tail
  regressions, workload-correlated and error-associated changes, mixed
  evidence, and insufficient telemetry are first-class states with sample
  counts and confidence — percentage-unavailable is shown as unavailable,
  never as zero, and TTFT conclusions are suppressed when TTFT is not
  reliable. The CLI's json-compact output deep-equals the API response.

## [0.1.102] - 2026-08-29

### Internal

- Deterministic model-performance assessment rules (classification classes,
  named materiality thresholds, 10-sample minimum with reported sample
  counts, mixed-evidence reporting, workload/error correlation labelling,
  TTFT trust gate) — the assessment layer for the #121 diagnosis; no
  user-visible change yet.

## [0.1.101] - 2026-08-29

### Internal

- Model-performance comparison query and response types (canonical
  request population, preceding/rolling baseline windows, per-metric
  eligibility and deltas with percentage-unavailable state) — the
  evidence base for the #121 diagnosis; no user-visible change yet.

## [0.1.100] - 2026-08-29

### Added

- The capability report now diagnoses LLM-ish spans no verified emitter
  signature matched: CLI, TUI and the analytics page show how many spans
  are missing which required attributes (names only — no values or
  identifiers), so an unrecognised client can be fixed by adding the listed
  attributes.

## [0.1.99] - 2026-08-29

### Internal

- Codex correlation edge-case integration matrix (cancellation-style and
  late-delivery joins, zero-token results, turn-level counters, deep
  nesting, the 64-hop walk cap) and a bounded-sample proof for the
  capability join — no user-visible change.
- One canonical TTFT normaliser shared by the capability report and all
  latency queries, so the two views can no longer disagree on unit
  handling, rejection or quality — no user-visible change.

## [0.1.98] - 2026-08-29

### Added

- `otelite capabilities` (CLI, TUI Usage panel, and the analytics web page)
  now shows Codex token usage: request timing and token counters arrive on
  separate Codex spans, so they are joined with a strict one-to-one rule and
  a new Correlation column reports matched/unmatched/rejected/ambiguous
  counts. Retries, concurrent sampling, and model mismatches are counted,
  never guessed into values; only counts and the rule name are exposed.

### Fixed

- Codex prompt-cache writes are now recognised: `gen_ai.usage.cache_write.input_tokens`
  counts as cache-creation tokens, so cache-write metrics no longer show as
  absent for Codex traffic.

## [0.1.97] - 2026-08-29

### Added

- Cross-signal navigation: the TUI log detail shows the log's trace ID as a
  link — press Enter to jump straight to the Traces view filtered to that
  trace; the trace detail now shows a "Related Logs: N" count; and
  `otelite logs show` suggests the matching `otelite traces show` command.

### Changed

- `--query` filters (on `logs list`, `traces list`, `metrics list`) now
  accept lowercase `and` between predicates and fractional seconds such as
  `duration > 1.5s`; second values that would overflow milliseconds now
  fail with a clear error instead of panicking.
- CLI exit codes are now stable for scripting: a missing resource (HTTP 404)
  exits 3, connection and request-timeout failures exit 2, and API, JSON,
  and invalid-argument errors exit 1. An unparseable `--endpoint` URL or
  `--timeout 0` now fails immediately with a clear message instead of
  failing per request.

### Fixed

- The API no longer panics on `GET /api/metrics/{name}/timeseries?step=0`
  or `GET /api/metrics/aggregate?bucket_size=0`: a zero or negative step
  now returns a 400 with a clear error.
- Malformed `gen_ai.response.finish_reasons` values (e.g. a truncated
  JSON array) now fall back to clean comma-separated reasons instead of
  leaking brackets and quotes into the displayed values.

## [0.1.96] - 2026-08-29

### Fixed

- v0.1.95 did not compile on Linux (a type error in the systemd
  service-install path that only exists in Linux builds). Linux users
  should use v0.1.96 or later; macOS v0.1.95 was unaffected.

## [0.1.95] - 2026-08-28

### Added

- `otelite service uninstall` removes the system service: it stops the
  service, removes the unit file, and leaves your data untouched.

### Changed

- `otelite service install` now loads and starts the service itself
  instead of printing manual `launchctl`/`systemctl` instructions; if a
  service was already loaded it is reloaded with the new definition.

## [0.1.94] - 2026-08-28

### Changed

- `otelite service install` now carries the `OTELITE_*` environment
  variables you have set (data dir, retention, purge schedule, OTLP
  ports) into the generated service definition and prints exactly what
  the service will inherit. Previously a service-managed daemon ran
  with built-in defaults even when your local instance was configured
  differently, and the mismatch was silent.

## [0.1.93] - 2026-08-28

### Added

- The `~/.config/otelite/config.toml` file (created on first run) is now
  actually read: `endpoint`, `timeout`, `format`, `no_color`, `no_header`
  and `no_pager` can be set there. Command-line flags still win, then
  `OTELITE_ENDPOINT`, then the file, then built-in defaults. The
  generated template now documents only what the CLI reads, and the
  config directory honours `XDG_CONFIG_HOME`.

### Fixed

- The TUI help screen (press `?`) no longer documents keys that do
  nothing (`/`, `c`) or bind auto-scroll to the wrong key (`a` — it is
  `s`), and it now lists the keys it was missing: `u` (usage view),
  `h` (help alias), `Ctrl+C` (quit) and PageUp/PageDown. Shipped in
  v0.1.93.

## [0.1.92] - 2026-08-28

### Fixed

- The REST API now returns the original OTLP `severity_text` (e.g.
  `"Information"`) instead of replacing it with the normalised severity
  level (`"INFO"`), preserving the text exactly as the emitter sent it.

## [0.1.91] - 2026-08-28

### Fixed

- The troubleshooting guide no longer recommends configuration and
  commands that do not exist (an `otelite.toml` file with
  `[limits]`/`[storage]`/`[pipeline]` sections, `otelite clean`,
  `otelite repair`, `--data-dir`). It now documents the real levers:
  `OTELITE_RETENTION_DAYS`, `POST /api/admin/purge`, `--storage-path`,
  and `RUST_LOG` for debug logging.

## [0.1.90] - 2026-08-28

### Fixed

- `otelite stop` no longer reports a spurious "exited or was replaced"
  error after the daemon has stopped normally. The wait loop now
  re-checks the process's identity (not just its PID) on every
  iteration, so a recycled PID — common on busy macOS machines — can
  no longer make a successful stop fail ten seconds later.

## [0.1.89] - 2026-08-28

### Fixed

- If the OTLP gRPC port (4317) is already in use, `serve` now fails
  immediately with a clear error instead of starting up, reporting a
  healthy status, and silently discarding all gRPC telemetry.
- Telemetry writes no longer fail with "database is locked" when a
  retention purge is running at the same time; the write waits for the
  purge instead, so exporters no longer retry (and duplicate) batches
  that overlapped a purge.
- Full-text search no longer returns logs whose text was changed or
  later purged: the FTS index is now kept in sync on delete and update,
  and existing databases are repaired automatically on the next daemon
  start (stale index entries are rebuilt from the stored logs).
- A telemetry export (batch of logs, spans, or metrics) is now stored
  atomically: if the write fails partway through, nothing from that
  batch is stored and the exporter's retry stores it exactly once,
  instead of duplicating the records that had already been written.
- The configured maximum message size (default 10 MB) is now actually
  enforced on both OTLP transports. Previously HTTP bodies were cut off
  at a hard-coded 2 MB and gRPC messages at 4 MB regardless of
  configuration; oversized exports are now rejected cleanly (HTTP 413 /
  gRPC size error) instead of being stored truncated or failing deep in
  the parser.
- OTLP/HTTP exports sent with `Content-Encoding: gzip` (or `deflate`)
  are now decompressed before parsing. Before, the header was ignored
  by a stub and every gzip-encoded export failed. Decompression is
  bounded by the configured message size (a compressed "bomb" that
  would inflate past the limit is rejected with 413), and unsupported
  encodings (br, zstd) are rejected with 415.
- Data purging (the dashboard's purge-all admin action and the
  storage API's dry-run purges) no longer blocks telemetry ingestion
  while it runs — the deletion happened on the same connection that
  stores incoming data — no longer fails with "database is locked"
  while the API has the database open (the post-purge VACUUM is now a
  WAL checkpoint), and dry-run purges over databases with more than
  10,000 matching rows now report the full count instead of hanging.
- A cancelled or crashed dashboard request no longer wedges that
  query for two minutes: when an in-flight API request is dropped
  (e.g. the browser tab is closed while a slow GenAI query is
  running), duplicate requests for the same query no longer sit
  waiting on the dead request — they re-run immediately, and a dead
  request can no longer be mistaken for a live one.
- The trace list now honours the session, conversation, model and
  attribute filters: before, the filters were applied to the spans
  but not to the selection of *which traces* were listed, so filtered-out
  traces could still appear on the traces page.
- `otelite start` no longer reports "started with PID X" when the
  daemon dies a few milliseconds later (e.g. the port is already in
  use): it now confirms the process is still alive, fails with a
  clear error pointing at the log, and removes the PID file. `start`
  also refuses to spawn a second daemon when one is already listening
  on the OTLP port but has no PID file (service-managed or hand-run).
- A corrupt PID file (half-written or stale) no longer makes
  `otelite status` fail with "Invalid PID" — the file is removed and
  discovery continues. PID files are now written atomically so a
  crash mid-write cannot corrupt them.
- `OTELITE_DATA_DIR` now also isolates the PID and log files, not
  just the database — running a second otelite instance (or pointing
  read-only commands at another database) no longer reads or writes
  the default instance's PID file.
- `otelite serve` now shuts down gracefully on SIGTERM and Ctrl-C:
  it stops accepting new telemetry, lets in-flight work finish (with a
  short bounded drain), and exits. Before, the signal was ignored and
  `otelite stop` had to wait out its 10 s timeout and SIGKILL.
- Daemon logs now rotate: `otelite start`, the launchd service, and the
  systemd user unit run the server with `--log-file`, so the daemon
  writes daily-rotated log files (`otelite.log.YYYY-MM-DD`) instead of
  appending to one file that grows without bound.
- **Breaking:** the OTLP receivers now bind to the same IP as the
  dashboard's `--addr` (a localhost-only dashboard no longer publishes
  OTLP on every interface). To keep the previous LAN-wide exposure,
  run with `--addr 0.0.0.0:<port>`.
- New `OTELITE_OTLP_GRPC_PORT` and `OTELITE_OTLP_HTTP_PORT`
  environment variables override the standard 4317/4318 OTLP ports
  (useful for running a second instance, or for tests). `status`,
  `stop` and the `start` collision check honour the override when
  discovering the local daemon.
- Fix a race in the purge lock: the lock was released from an async
  task spawned in the guard's destructor, so a purge started right
  after a previous one finished could briefly be rejected with
  "Purge operation already in progress" (and the release would panic
  if the guard was dropped outside a tokio runtime). The lock is now
  an atomic flag released synchronously.

## [0.1.88] - 2026-08-27

### Internal

- Fixed Linux CI compile and clippy failures in the service-management
  module (macOS-only imports, launchd-state tests, and unreachable
  returns in the shared unix status branch). No user-visible change.
  The #107 regression test now also drives `otelite status` and
  `otelite stop` end-to-end against a no-PID-file daemon.

## [0.1.87] - 2026-08-27

### Internal

- Follow-up to the v0.1.86 dependency sweep: pinned `quinn-proto` to
  0.11.15 (newest release without a yanked transitive, with
  RUSTSEC-2026-0185/0037 fixed) and updated `h2` to 0.4.19
  (RUSTSEC-2026-0258), so `cargo audit --deny warnings` is fully green.
  No user-visible change.

## [0.1.86] - 2026-08-27

### Internal

- Dependency security sweep: ratatui 0.29 → 0.30 (pulls `lru 0.18.2`,
  clearing RUSTSEC-2026-0253), `h2` 0.4.13 → 0.4.19 (RUSTSEC-2026-0258),
  and `quinn-proto` pinned to 0.11.15 (clearest RUSTSEC-2026-0185 /
  RUSTSEC-2026-0037 without pulling a yanked transitive crate). The
  Security workflow's `cargo audit` is green again. No user-visible
  change.

## [0.1.85] - 2026-08-27

### Fixed

- **`otelite status` and `otelite stop` now see daemons started without
  `otelite start`** — service-managed (launchd/systemd) and hand-run
  `serve` instances alike. Discovery falls back from the PID file to the
  process listening on the OTLP port (verified as otelite before any
  signal is sent), so a healthy service-managed daemon no longer reports
  as dead, and `stop` reaches it through its supervisor (launchd on
  macOS) instead of claiming there is nothing to stop. A stale PID file
  that no longer names the listening daemon is flagged and cleaned up
  rather than trusted.

## [0.1.84] - 2026-08-27

### Added

- **`otelite capabilities` — telemetry capability report per emitter.**
  Shows which metrics each observed provider/model/emitter identity
  actually provides — input/output/cache tokens and TTFT — with
  availability (`available` / `sparse` / `absent`), quality
  (`reliable` / `invalid` / `degenerate` / `not_assessed`) and derivation
  (`native` / `correlated` / `unavailable`), plus the valid/observed/
  eligible counts and the attribute keys each value came from. Duplicate
  OTLP deliveries are collapsed and counted, and a bounded sample is
  declared when older spans were excluded. Malformed or out-of-range TTFT
  values are reported as invalid rather than coerced to zero, and emitters
  without a verified token signature (e.g. Codex) stay timing-only instead
  of being guessed. `--start`/`--end` accept the same exact values as
  `otelite usage`; JSON output matches the API
  (`GET /api/genai/capabilities`) byte-for-byte, pinned by a versioned
  fixture. The web dashboard gains a "Telemetry Capabilities" analytics
  section and the TUI Usage view gains a matching panel, both presenting
  the same report (invalid/degenerate cells highlighted, absent metrics
  dimmed and never shown as zero).

## [0.1.83] - 2026-08-27

### Added

- **Daily output-throughput views in the web dashboard and TUI.** When the
  selected window spans more than one day, the web Latency section gains an
  "Output throughput by day" table (day × model with calls, the
  throughput-eligible sample, and tok/s p10/p50/p90) aligned to your local
  timezone; the TUI gains a matching daily throughput panel (aligned to
  `$TZ`, or UTC when unset). Weak samples (fewer than 10 eligible calls)
  are marked `†`, and both make clear that tok/s is derived end-to-end
  output throughput — span duration includes provider queue and network
  time, so it is not a provider-reported generation rate.
- **Versioned parity fixture for the throughput analytics family.** The
  API and CLI JSON for the latency/throughput panels is now frozen against
  a versioned fixture of spans (populated, low-sample, cached,
  missing-output, buffered-TTFT and rerouted cohorts), so the API, CLI and
  web surfaces stay byte-compatible. New `docs/throughput-analysis.md`
  documents the throughput formula, percentile estimator, outcome
  inclusion, model identity and the rolling vs calendar-day bucketing
  rules.

## [0.1.82] - 2026-08-27

### Added

- **Provider-aware model identity and rerouting visibility.** Model series
  are now grouped by `provider/model` (bare model name when no provider is
  recorded), so two providers serving the same model name no longer merge
  into one series. A provider's silent rerouting (requesting one model,
  served by another) stays in the requested model's series: the by-model
  table gains `Resp model` (dominant differing response model) and
  `Rerouted` (call count) columns when any rerouting is observed, and the
  model-drift view now honours all known attribute spellings. No
  canonicalisation or family grouping is applied — identifiers stay as
  recorded.
## [0.1.81] - 2026-08-27

### Added

- **Exact time ranges, repeatable model filters and throughput toggles for
  `otelite usage`.** `--start`/`--end` now accept exact values (`YYYY-MM-DD`,
  `YYYY-MM-DDTHH:MM:SS[.ffffff]` — UTC when no zone is given — or epoch
  seconds/nanoseconds) instead of only rolling `--since` durations. `--model`
  can be repeated; a plain value matches exactly, a value with `*` is a glob
  (`claude-opus-*`), and the pattern is applied to every panel — summary
  totals included — on the same cohort. `--latency-series` gains
  `--throughput` (per-bucket tok/s p10/p50/p90 + eligible-call count) and
  supports `--calendar-day`/`--timezone` like the percentile views.

## [0.1.80] - 2026-08-27

### Added

- **Calendar-day latency buckets with timezones.** The latency percentiles
  endpoint (and `otelite usage --latency-percentiles --calendar-day
  [--timezone Europe/London]`) can now bucket by local calendar day in any
  IANA timezone. DST days are correctly 23 or 25 hours, every day in the
  range is present (empty days show zero samples instead of vanishing),
  each bucket carries an explicit end timestamp, and calls are attributed
  to the day they started. The mode is explicit — the default rolling
  `--bucket-secs` grid is unchanged.

## [0.1.79] - 2026-08-27

### Added

- **Lower-tail throughput percentiles.** Latency stats (CLI `usage --latency`,
  GenAI latency table, TUI latency panel) and the bucketed latency percentiles
  now report derived end-to-end output throughput as p10/p50/p90 tok/s —
  lower-tail, median, upper-reference — with the throughput sample count
  (`N`) shown separately from total call count. Buckets with fewer than 10
  eligible calls are flagged (†) because the p10 is a weak estimate at that
  size. Duration/TTFT percentile series also expose the lower-tail p10.

### Changed

- Derived tok/s is now computed per call from the raw nanosecond span
  duration (previously integer-millisecond durations truncated
  sub-millisecond calls); values can shift slightly, and the label makes
  explicit that span duration includes provider, queue and network time —
  it is not pure generation throughput. p95/p99 throughput fields remain in
  the API responses during a compatibility period.

## [0.1.78] - 2026-08-27

### Fixed

- The GenAI view's Cost and Latency charts no longer fail to load with a
  `brushAttrs is not defined` console error; all four time-series charts
  render and support brush-to-focus zoom again.
- The cache hit rate endpoint no longer returns a 500 error on every
  request. The per-model cache hit rate panel (and the TUI panels that read
  the filter-wrapped GenAI list endpoints) work again.

## [0.1.77] - 2026-08-27

### Added

- **Brush-to-focus time zoom in GenAI analytics.** Drag across any
  time-series chart (cost, latency, percentiles, request volume) and every
  section refetches for the selected window — Grafana-style
  zoom-to-selection. A chip shows the zoomed range; its Clear button or
  <kbd>Esc</kbd> restores the previous window, and the zoomed window is
  written to the URL (`#/analytics?…&start=…&end=…`) so a zoomed view
  round-trips as a link. Clicks and sub-minute drags do not zoom, and
  auto-refresh keeps updating the zoomed window while you're in it.

### Changed

- The Tips &amp; shortcuts panels in the GenAI, Logs and Traces views are
  collapsed by default on every load (previously the Logs and Traces tips
  opened by default and the panel state was remembered between visits).

- **Global filter bar for GenAI analytics.** The GenAI tab and the Sessions
  tab gain a shared filter bar — agent (claude / opencode / codex), model,
  provider, project and session — that scopes every analytics section at
  once. The active filters live in the URL (`#/analytics?agent=claude&model=…`),
  so a filtered view round-trips as a link; Clear removes the filters but
  keeps the time window. Each section shows which dimensions its data
  actually honours — dimensions no loaded endpoint supports are greyed out,
  based on the `filters_applied` echo every GenAI endpoint now returns.
  Filter params an endpoint can't apply are ignored, never a 400. The
  Sessions list honours all five dimensions; sessions costs echoes none.

## [0.1.76] - 2026-08-27

### Added

- **Per-project usage: see which project drove the bill.** The GenAI tab
  gains a Projects section and the CLI gains `otelite projects` — per-project
  sessions, cost, token totals and the top models. opencode attributes
  activity by its `project.id` label; codex and claude emit no project label
  today, so their activity is grouped under a clearly-labelled
  `unattributed` row (opencode's own cost counter is `actual`; the rest is
  priced from tokens and marked `estimated`/`mixed`).

- **Latency percentiles: see the tail, not just the average.** The GenAI tab
  gains latency percentile charts (duration and time-to-first-token) with a
  model filter, and the CLI gains
  `otelite usage --latency-percentiles [--model <m>] [--bucket-secs <n>]` —
  p50/p90/p95/p99 per time bucket, all models and per model. TTFT includes
  the codex turn histogram, which is the only TTFT source for codex.

- **Distributions: the shape of any of five cohorts.** One new endpoint,
  `GET /api/genai/distributions?metric=<session_cost|tool_duration|llm_duration|ttft|output_tokens>`,
  returns binned values (linear or log-spaced, up to 100 buckets) plus
  min/mean/p50/p95/p99/max, and the CLI gains
  `otelite histogram <metric> [--since 24h] [--buckets 20] [--scale log]`
  with ASCII bars and the stats line. The GenAI latency section shows the
  request-duration distribution with a linear/log toggle.

- **Zoom into one session.** The Session Report modal now includes a
  session-context section: every span and log for the session (with totals
  when truncated), per-metric aggregates (counts, sums, min/max), and a
  merged timeline — plus "Spans → Traces" and "Logs → Logs view" cross-links
  that open the filtered views. The CLI gains
  `otelite sessions context <session-id> [--start <ns>] [--end <ns>]
  [--limit 500]` and the API gains
  `GET /api/sessions/{id}/context`. Coverage is reported honestly per agent:
  claude is full; opencode spans are partial (only llm/tool spans are
  session-labelled) and codex only exposes `mcp.tools.call` spans, its logs
  via `conversation.id`, and no per-session metrics. The report also fixes
  the GenAI latency percentiles' model filter and the distribution
  chart's scale toggle, which were never wired up.

## [0.1.75] - 2026-08-27

### Added

- **Session cost analysis: which sessions spent what, and which are
  outliers.** The Sessions page now shows each session's cost — opencode
  sessions use their own cost counter, Claude Code sessions are priced from
  token usage (their cost counter under-reports) — plus a log-spaced cost
  distribution chart. Sessions spending more than 3× the median session cost
  are flagged as anomalies. Also available from the CLI:
  `otelite sessions costs --since 24h` (top-cost sessions) and
  `otelite sessions cost-hist --since 24h` (distribution), and from
  `GET /api/sessions/costs` / `GET /api/sessions/cost-distribution`.

## [0.1.74] - 2026-08-27

### Added

- **Per-agent rollup: who did what, and what it cost.** One table for
  opencode, codex and claude — sessions, spend, tokens (input/output/cache/
  reasoning), tool calls and failed requests — with a cost-over-time chart
  per agent. `otelite agents --since 7d` (or `--format json`), the new
  `GET /api/genai/agents` endpoint, and an "Agents" section on the web UI's
  GenAI tab. opencode's spend comes from its own cost counter; codex and
  claude are estimated from tokens × pricing (their cost counters
  under-report), and the distinction is shown as "actual" vs "estimated".
  Sub-agent sessions and codex sub-agent threads are excluded from session
  counts.

## [0.1.73] - 2026-08-27

### Added

- **Reasoning ("thinking") token share by model and effort.** See how much
  of each model's output was thinking, and what that thinking costs —
  `otelite reasoning --since 7d` (or `--format json`), the new
  `GET /api/genai/reasoning_share` endpoint, and a "Reasoning share by
  model" section on the web UI's Cost tab (per-model share bars with a
  per-effort breakdown for codex). Reasoning tokens are billed at each
  model's output rate, so unpriced models show no cost rather than a
  guessed one.

### Changed

- **The web UI's "Analytics" tab is now "GenAI".** Every panel on that tab
  (tokens, cost, models, cache, reasoning, agents, parameters, sessions,
  context) is LLM-specific, and otelite itself stays a generic
  OpenTelemetry store — the tab name now says what it actually shows. The
  page heading and all endpoints are unchanged.

## [0.1.72] - 2026-08-27

### Fixed

- **Cache-economics token figures were inflated for some models.**
  0.1.70/0.1.71 counted a resumed opencode session's re-flushed
  (unchanged) cache counter as fresh usage, overstating cache reads —
  by up to three orders of magnitude for models whose sessions were
  resumed. Flat counters now contribute only their actual change.

## [0.1.71] - 2026-08-27

### Fixed

- **`otelite cache` and the cache-economics API flag.** The
  `by_model=1` form documented for `GET /api/genai/cache_hit_rate`
  (and sent by the web UI) was rejected in 0.1.70, which only accepted
  `by_model=true`. Both forms now work.

## [0.1.70] - 2026-08-27

### Added

- **Quantify what prompt caching is saving you.** The *Cache economics by
  model* section on the GenAI Analytics page (and `otelite cache --since 7d`)
  shows, per model: tokens served from cache vs tokens written to it, the
  read:write ratio (how long the cache pays for itself), the hit rate, and
  an estimated savings in dollars (`cache reads × (input price − cache-read
  price)`). Models without a known cache-read price show `—` instead of a
  fabricated number. `otelite cache --series` adds a time-bucketed
  read/write chart. The API exposes this as
  `GET /api/genai/cache_hit_rate?by_model=1` (the endpoint's original
  per-model hit-rate list is unchanged without that flag).

## [0.1.69] - 2026-08-27

### Added

- **See your provider × model mix at a glance.** The new *Provider Mix*
  section on the GenAI Analytics page (and `otelite providers`) shows a
  stacked token-share bar plus a per-provider, per-model table across
  opencode, codex and Claude Code — which provider served which model, with
  token breakdown, session counts and estimated cost share. When a single
  model is served by several providers its tokens are split across them by
  each provider's share of that model's usage (the response reports
  `method: token-share-split` when that happens). Codex emits no provider
  attribute, so its models are grouped under `(unknown)` rather than
  guessed; cost is estimated from tokens × the pricing table as before.

## [0.1.68] - 2026-08-27

### Added

- **See which sub-agent drove your spend.** The new *Agent Roles* section on
  the GenAI Analytics page (and `otelite usage --agent-roles`) breaks tokens
  and estimated cost down by opencode's `agent` label — orchestrator vs
  reviewer vs executor and friends — with per-role session counts, cache
  read/write and reasoning split, token share, and the top models each role
  used. Cost is estimated from tokens × the pricing table (opencode's own
  cost counter arrives zero-valued); local or unpriced models show "—".

## [0.1.67] - 2026-08-27

### Fixed

- **Session reports and the remaining analytics sections load in well under
  a second instead of 20–300 seconds.** Opening a session's report from the
  Sessions tab no longer takes a minute or more (session-id lookups now use a
  dedicated index instead of scanning and JSON-parsing every span), and the
  finish-reasons, tool-usage, tool-approvals, tool-errors, retrieval-stats and
  hour-of-day analytics sections no longer scan the whole time window (each
  now runs on a narrow partial index). A metric's timeseries also no longer
  loads unrelated metrics from the database, and no longer re-reads the whole
  metrics table just to check whether the metric exists.

## [0.1.66] - 2026-08-27

### Fixed

- **Metrics, Traces and Logs views load instantly instead of taking minutes.**
  The metrics sidebar no longer waits 15–110 seconds on first open (the name
  list and the latest-value-per-metric list now use a covering index instead
  of scanning the whole metrics table), the trace list in the Traces view no
  longer scans every span in the time window to find the most recent traces,
  and the resource-attribute typeahead in the left nav no longer JSON-parses
  every row in the database. Corrupt resource JSON is skipped instead of
  failing the typeahead query.

## [0.1.65] - 2026-08-27

### Added

- **Overview and analytics pages load in seconds instead of 30+ seconds.**
  GenAI analytics queries now run on dedicated read connections with a warm
  page cache and a partial index over LLM spans, so dashboard widgets return
  as soon as their data is ready instead of queueing behind one database
  connection. Short-lived response caching also means the 30-second
  auto-refresh almost always answers instantly.
- **Auto-refresh no longer blanks the charts.** While the dashboard refreshes,
  existing charts stay visible (dimmed) until the new data arrives; if a
  refresh fails, the previous data is kept with a staleness notice instead of
  being wiped.

### Fixed

- **Analytics no longer fails when a corrupt span sits inside the time
  window.** Span records whose attributes JSON is malformed are now skipped
  by GenAI analytics queries instead of failing the whole query with a
  "malformed JSON" error.

## [0.1.64] - 2026-08-18

### Added

- **See call volume trend over time in CLI and TUI.** Added a new `--calls` flag to the `otelite usage` CLI subcommand and rendered a new "Call Volume Trend" panel in the TUI Usage tab, achieving full parity with the web UI's calls-over-time bar chart.

## [0.1.63] - 2026-08-18

### Fixed

- **Trace exports now report rejected malformed spans.** OTLP clients, HTTP
  ingestion and file imports distinguish accepted spans from records rejected
  for invalid trace or span identifiers.
- **Corruption diagnostics no longer warn for absent resources or expose
  telemetry identifiers.** Valid empty resource values remain quiet, while
  malformed stored JSON reports only its structural field and record type.
- **Usage ratio labels now describe output versus full context.** Terminal and
  TUI latency views no longer imply cache tokens are excluded.

## [0.1.62] - 2026-08-18

### Fixed

- **Invalid OTLP trace identifiers are rejected before storage.** Oversized,
  undersized, and all-zero trace or span IDs can no longer create corrupt trace
  records; malformed parent IDs are omitted from otherwise valid spans.
- **Malformed stored telemetry JSON now raises diagnostics.** Read operations
  retain their existing fallback values while logging the affected field and
  record identity, making data corruption visible without exposing payloads.
- **New telemetry preserves instrumentation scope.** Newly ingested logs,
  spans, and metrics retain their scope name and version for reliable
  attribution; existing stored data is unchanged.

## [0.1.61] - 2026-08-18

### Fixed

- **OpenCode prompt-cache token aliases are recognised.** Cache-read and
  cache-creation usage now appears consistently in usage, analytics, and
  capability reports.
- **Output/context ratios now include prompt-cache tokens.** Latency and
  analytics views count uncached input, cache reads, and cache creation in the
  context denominator, so cached requests no longer appear falsely verbose.

## [0.1.60] - 2026-08-18

### Added

- **GenAI telemetry capability API.** `GET /api/genai/capabilities` shows which
  per-model metrics are native, unavailable, sparse, invalid, or degenerate,
  including their source attributes and duplicate-delivery count. This makes
  missing token or TTFT data explicit instead of silently estimating it.

## [0.1.59] - 2026-08-18

### Fixed

- **Model cost estimates now recognise Claude Code's `[1m]` context-window
  label.** Those requests use the underlying model's LiteLLM rate instead of a
  stale fallback rate, so usage reports no longer imply a false 1M-token price
  premium.
- **Buffered LLM responses no longer report completion time as first-token
  latency.** Latency tables, trends, and context-size views now label affected
  groups with the observed buffered share instead of presenting misleading
  TTFT percentiles.

## [0.1.58] - 2026-08-14

### Added

- **Codex CLI model calls now appear in Analytics.** Request counts and latency
  are derived from Codex’s native sampling-request spans without changing the
  raw trace view. Token and cost totals remain unavailable when Codex does not
  emit usage attributes.

### Fixed

- **`otelite status` and `otelite stop` now recognise macOS launchd services
  and locally run Otelite processes.** Service-managed daemons report their
  launchd supervisor instead of appearing stopped, and local `serve` processes
  can be stopped without a PID file.

## [0.1.57] - 2026-08-10

### Added

- **Latency diagnosis card** in the Analytics → Latency section: when TTFT (time-to-first-token) accounts for ≥ 85% of total response time, a plain-language card appears explaining that the wait is provider-side inference — not local tooling, context size, or network overhead — and suggests routing lighter turns to a faster model. Expands to show the per-model TTFT/duration ratio. Visible automatically with no new configuration required.

## [0.1.56] - 2026-08-10

### Internal

- Harden `release.yml` against Semgrep SAST: replace `curl | sh` rustup install with `dtolnay/rust-toolchain` action (no user-visible change).

## [0.1.55] - 2026-08-10

### Internal

- Pin all GitHub Actions `uses:` references in `release.yml` to full commit SHAs
  and replace `curl | sh` cargo-dist installer with a checksum-verified download
  (resolves remaining Semgrep SAST findings in the release workflow).

## [0.1.54] - 2026-08-10

### Internal

- Pin all GitHub Actions `uses:` references to full commit SHAs (supply-chain
  hardening; resolves Semgrep SAST mutable-tag findings across ci.yml,
  security.yml, bump-and-tag.yml, publish.yml).
- Update `quinn-proto` to 0.11.16 (fixes RUSTSEC-2026-0185 — remote memory
  exhaustion via unbounded out-of-order stream reassembly, severity 7.5 high).
- Update `anyhow` to latest (mitigates RUSTSEC-2026-0190 unsoundness warning).

## [0.1.54] - 2026-08-10

### Added

- **CLI `otelite usage`: five new flags for Claude Code analytics.**
  `--tool-approvals` shows the auto-accept / user / rejected decision breakdown.
  `--stop-reasons` shows the `stop_reason` distribution (tool_use vs end_turn).
  `--context-split` shows token usage grouped by `llm_request.context`
  (interaction vs sub_agent). `--tool-errors [N]` lists the top N failed tool
  executions by error message. `--hour-of-day` shows an activity-by-hour table
  (UTC, 0–23, LLM calls + tool calls).

- **Dashboard: five new analytics panels.** The Behavior section gains Tool
  Approval Decisions (auto-accept rate gauge + top rejected tools), Top Tool
  Errors table, and Activity by Hour of Day bar chart. The Reliability section
  gains a Stop Reasons bar chart (claude_code `stop_reason` attribute). The
  Cost section gains a Usage by Request Context table grouped by
  `llm_request.context`. All panels degrade gracefully when no data is present.

- **TUI Usage view: tool approvals, stop reasons, context type split, tool
  errors, and hour-of-day activity panels.** The Usage tab now shows five new
  panels: approval rate breakdown (auto/manual/rejected), stop reason
  distribution (tool_use vs end_turn), context type split with avg latency,
  per-tool error counts, and an activity-by-hour-of-day table. Panels are shown
  only when data is available; all fetches are best-effort so the view degrades
  gracefully when the server is not running these endpoints.

### Fixed

- **`query_hour_of_day` time-range filter now uses `end_time` column** (was
  accidentally using `start_time` for the upper-bound filter, causing wrong
  counts when a time window was specified).
- **`query_tool_errors` now matches boolean `false`** as well as the string
  `"false"` for the `success` attribute, so spans instrumented with a JSON
  boolean are included.

## [0.1.53] - 2026-08-10

### Fixed

- **Model Mix panel and all GenAI analytics now show Claude Code data.** Claude
  Code spans (`claude_code.llm_request`) use flat `model`/`input_tokens` attributes
  instead of the standard `gen_ai.*` markers. The LLM span guard now includes a
  span-name prefix match so every analytics query — Overview Model Mix, Cost,
  Latency, Reliability, Behavior — picks up Claude Code telemetry correctly.
  Add any vendor-specific span name prefix to `VENDOR_SPAN_NAME_PREFIXES` in
  `semconv.rs` to support future non-standard instrumentations without touching SQL.

## [0.1.52] - 2026-07-21

### Fixed

- **Sessions list: input/output token columns now show real values for Claude
  Code sessions.** The sessions list was always showing 0 tokens because it read
  token counts only from the root `claude_code.interaction` span, which carries
  none. Token counts are now aggregated from child `llm_request` spans, matching
  the fix already applied to the Session Report modal.

- **Token counts now populated for all instrumentations that emit bare attribute
  names.** `GenAiSpanInfo` previously only recognised OTel semconv names
  (`gen_ai.usage.input_tokens` etc.). Claude Code and other instrumentation
  libraries emit bare names (`input_tokens`, `output_tokens`,
  `cache_creation_tokens`, `cache_read_tokens`). Both forms are now accepted,
  semconv-prefixed names taking priority. This fixes zero-token display across
  sessions, diagnose, analytics, and the TUI for Claude Code traces.

## [0.1.51] - 2026-07-21

### Added

- **CLI `diagnose`: performance summary block.** `otelite diagnose <session>` now
  prints a summary before the per-interaction table: Total LLM time, p95 turn
  time, slowest turn, slow-turn count (>30 s), cold-start count, and a warning
  when total output exceeds 50 K tokens or p95 exceeds 60 s.

- **CLI `diagnose`: cache-state column.** The per-interaction table gains a
  `Cache` column showing `COLD` / `WARM` / `HOT` / `—` for each turn so you can
  quickly see which interactions rebuilt context from scratch.

- **TUI Latency table: o/i ratio p95 column.** The latency usage table now
  includes an `o/i p95 ⚠` column — rows where the p95 output/input token ratio
  exceeds 200× are highlighted yellow-bold, flagging generation-dominated turns
  as the likely slowness driver.

- **TUI Latency table: slow p95 highlight.** Rows where p95 duration exceeds
  30 s are highlighted amber so the slowest model tiers stand out at a glance.

- **Web Traces: "Slow >30 s" quick-filter button.** A one-click filter above the
  trace list lets you instantly narrow to traces longer than 30 seconds without
  typing an attribute filter.

- **Web Logs: session badge in log rows.** Non-LLM log entries now show a compact
  session ID pill in the collapsed header row; clicking it opens the Session
  Report modal for that session.

- **Web Analytics: session cell navigates to Session Report modal.** Clicking a
  session ID in the Top Spans or latency group tables now opens the full Session
  Report instead of jumping to raw logs.

- **Web Analytics: conversation nav in group table fixed.** Conversation cells
  in the Analytics group table now correctly navigate to traces-by-conversation
  (was navigating to logs-by-session for both sessions and conversations).

## [0.1.50] - 2026-07-21

### Added

- **Sessions list: Duration column.** Each session row now shows wall-clock
  duration (last − first event) so you can see at a glance how long a session
  ran without opening the detail modal.

- **Sessions list: Traces / Logs cross-nav buttons.** Hovering a session row
  reveals inline *Traces* and *Logs* buttons that jump directly to the
  respective view pre-filtered to that session — no need to open the Session
  Report first.

- **Traces list: slow-trace duration highlight.** Trace durations over 30 s now
  appear in amber so long-running traces stand out without scanning the numbers.

- **Traces list: session and model badges.** Trace rows now show colour-coded
  `session` and model-name pills when those attributes are present on the trace.

- **Waterfall: slow-span `slow` badge.** Any span taking more than 5 s in the
  waterfall now shows an amber `slow` badge and the duration value is
  highlighted, immediately drawing attention to the bottleneck spans.

- **Waterfall: LLM and tool badge colour coding.** The inline GenAI badge
  in waterfall rows is now indigo for LLM inference spans and green for tool
  calls, visually separating thinking time from tool execution time.

- **Waterfall: cache state pills inline.** LLM spans in the waterfall now
  show `COLD`/`WARM`/`HOT` cache state pills alongside the token counts so
  you can spot cold-start rebuilds without opening the span detail.

- **Span detail: trace_id is now a clickable link** to the Logs view
  pre-filtered to that trace, completing the span → logs navigation path.

- **Session modal now shows token counts per interaction.** Claude Code sessions
  previously showed blank input/output/cache columns in the interaction table
  because the session root span carries no tokens. Counts are now aggregated
  from child `llm_request` spans so every row shows real numbers.

- **Session modal: performance summary strip.** Clicking a session row now
  shows a chip row with Total LLM time, Slowest turn, p95 turn, and warning
  badges for slow turns (>30 s) and cold-start turns, plus Total output/input
  token counts. Slow interactions are highlighted amber inline.

- **Session modal: actionable findings panel.** Auto-generated diagnostic
  sentences appear below the summary strip when the session has notable issues:
  cold-start rebuilds, high output-token volume on slow turns, and a p95 >60 s
  overall.

- **Session modal: cache state badges.** Each interaction row in the session
  detail table now shows a `COLD` / `WARM` / `HOT` badge indicating how well
  the prompt cache was used that turn.

- **Analytics → Behavior: tool total-time sort.** The MCP/tool-call table is
  now sorted by total wall-clock time (not call count), and includes an inline
  bar so the costliest tools surface immediately.

- **Analytics → Latency: high output-ratio warning.** Rows where p95
  output/input ratio exceeds 200× are highlighted amber so generation-dominated
  latency is obvious at a glance.

- **Analytics → Top Spans: cache state badges.** Every span row now shows
  `COLD` / `WARMING` / `HOT` to identify cold-start requests across all models.

- **Overview: anomaly strip.** The Overview landing page now shows a horizontal
  strip of clickable alert chips whenever the last 7 days contain slow calls
  (>5 min), cold-start spans, high-ratio output events, or slow tools — with
  direct links to the relevant analytics view.

## [0.1.49] - 2026-06-22

### Added

- **Trace→log correlation endpoint.** `GET /api/traces/{id}/logs` returns all
  logs associated with a trace in a single call. AI agents and scripts can now
  fetch logs for a trace without a second round-trip to the logs endpoint.
  Internal: refactored `otelite traces logs` and `otelite diagnose` to use the
  consolidated endpoint. Closes #106.

## [0.1.48] - 2026-06-05

### Fixed

- **gRPC receiver no longer panics when the Python OTel SDK connects.** The
  `max_frame_size` was set to 16,777,216 (16 MiB), which is one byte over the
  HTTP/2 maximum of 16,777,215. The h2 crate asserts this limit on every new
  connection, crashing the worker thread before any data could be received.
  Value corrected to `(1 << 24) - 1`.

## [0.1.47] - 2026-06-05

### Fixed

- **Metrics API now rejects malformed `attrs` filters instead of ignoring them.**
  `GET /api/metrics?attrs=not-json` returns `400 Bad Request` with a clear
  message, so users no longer receive unfiltered metric results after a typo in
  the JSON filter parameter.

- **API time filters now reject invalid ranges.** Logs, traces, and metrics
  endpoints return `400 Bad Request` for negative timestamps or
  `start_time >= end_time` instead of silently returning an empty response;
  valid ranges with no data still return a normal empty `200 OK` response.

## [0.1.46] - 2026-05-28

### Internal

- Clarify bump-and-tag retry behaviour in AGENTS.md changelog discipline section.

## [0.1.45] - 2026-05-25

### Internal

- style: `cargo fmt` on `extract_ttft_secs` in `otelite-core` (trailing-newline fix missed in v0.1.44 release commit).

## [0.1.44] - 2026-05-22

### Fixed

- **TTFT values are now correct for Claude Code spans.** Claude Code emits
  `ttft_ms` (milliseconds); previous releases treated that value as seconds,
  displaying e.g. "1200.0s" instead of "1.2s" in `otelite diagnose`, the
  Session Report modal, and the `SessionDiagnoseResponse` JSON. The shared
  `extract_ttft_secs()` helper in `otelite-core` now converts `ttft_ms` to
  seconds; `gen_ai.server.time_to_first_token` (OTel spec, already seconds)
  is used as-is. Closes #98.

### Added

- **`otelite diagnose` shows cache-write spikes.** A new `Cache+` column in
  both the CLI table and the Session Report modal shows `cache_creation_tokens`
  per interaction — tokens written to the prompt cache that turn. A spike marks
  the interaction where context grew, explaining why subsequent requests became
  slower. Closes #99.

- **Escalation block includes request body size and proxy correlation ID.**
  For errored interactions, `otelite diagnose` and the Session Report modal now
  show `body_length` (bytes, with a rough token estimate) and `prompt.id`
  (LiteLLM's proxy-level correlation ID) — the fields proxy/cloud admins ask
  for first. Closes #100.

- **Session Report modal shows a timeout-fix suggestion.** When streaming stalls
  are detected the modal now recommends a stream-idle timeout value (longest stall
  + 200 s, minimum 500 s), mirroring `otelite diagnose --suggest`. Closes #101.

## [0.1.43] - 2026-05-22

### Added

- **Web: Sessions tab** — new top-level tab lists all sessions with span count, token
  totals, and duration at a glance. Click any row to filter the traces view to that
  session instantly.
- **Web: Overview landing page** — five summary widgets (recent traces, error rate,
  token usage, latency, top models) load lazily so the app feels fast even on large
  datasets. Default time window is now 1 day.
- **Web: Analytics accordion** — Usage metrics are now grouped into collapsible
  sections (Token Usage, Latency, Model/Provider breakdown) making the tab easier
  to navigate.
- **API: `GET /api/sessions`** — list endpoint returning all sessions with aggregate
  stats; backs the new Sessions tab and is usable from any HTTP client.

### Internal

- CI: fix parallel-test SQLite lock in receiver unit tests; recalibrate coverage thresholds.

## [0.1.42] - 2026-05-21

### Added

- **Web: Session Report modal in traces view.** When a trace is filtered by session,
  a "Session Report" banner appears above the list. Clicking it opens a modal with
  the full per-interaction table (input/cached/output tokens, TTFT, duration, status),
  context growth, streaming stall warnings, and an escalation block. Each trace ID
  links back to its waterfall.
- **Web: "Session Report" button on `session.id` span attribute.** The `session.id`
  row in any span's attribute panel now shows a "Session Report" button alongside the
  existing filter link — one click from any open waterfall, no intermediate navigation
  required.
- **API: `GET /api/sessions/:session_id/diagnose`** — server-side endpoint backing
  the session report. Returns `SessionDiagnoseResponse` with per-interaction breakdown
  and context growth; usable from any HTTP client.

## [0.1.41] - 2026-05-21

### Added

- **CLI: `otelite logs show <id> --full` dumps the raw body to stdout.** Useful when the body is a
  large JSON payload (e.g. a 324KB LLM request): pipe it directly to `jq`, `grep`, or a file
  without any formatting overhead. Example: `otelite logs show 171700000000000 --full | jq .messages[-1].content`
- **API + CLI: log bodies now report their original byte size.** `LogEntry` carries `body_length`
  (total bytes) and `body_truncated` (true when the list endpoint capped the body at 512 bytes).
  The single-entry endpoint (`GET /api/logs/:id`) and `logs show` always return the full body.
  Pretty output shows `Body (NNN bytes):` for large bodies so you know when to reach for `--full`.
- **Web: GenAI Usage page is split into four section tabs** — Overview, Performance, Quality, and
  Details. The earlier single-scroll page grew too long; now each concern is on its own tab. Tab
  selection persists across the 30-second auto-refresh.
- **Web: latency-over-time chart on the Performance tab.** Shows average and p95 latency per hour
  as a two-tone bar chart, grouped across all models.
- **Web: latency by context-size table on the Performance tab.** Breaks down average latency, p95,
  and max by input token bucket (0–1K, 1K–10K, 10K–50K, 50K–100K, 100K+) so you can see how
  request size drives latency.
- **CLI: `otelite usage --latency-context`** prints a per-(model, context-bin) latency table.
- **CLI/API: `--span-filter=all` on series endpoints** includes non-GenAI spans in latency and
  calls series queries, grouping by span name instead of model.
- **Traces: streaming stall detection.** `otelite traces show` marks spans where a stream started
  (TTFT present) but the span ended in error after >30 s as `[streaming stall]`.
- **CLI: `otelite diagnose <session-id>`** — one-shot forensic report for an LLM session. Lists
  every interaction with its token counts (input, cached, output), TTFT, duration, and error/stall
  status. Highlights context growth across the session, calls out streaming stalls with optional
  `--suggest` remediation advice, and prints a copy-paste escalation block with timestamps,
  response IDs, and trace IDs.
- **Docs: LLM observability guide** (`docs/llm-observability.md`). Covers end-to-end setup for
  Claude Code, Anthropic SDK, OpenAI SDK, and LiteLLM; explains every GenAI attribute; and walks
  through the investigation workflow from `otelite usage` down to `otelite diagnose`.

## [0.1.40] - 2026-05-21

### Fixed

- **Storage: database no longer corrupts on OS crash or power loss.** SQLite was
  configured with `synchronous=NORMAL`, which skips fsyncing WAL frames and can
  leave the database in an unrecoverable state after an unclean shutdown. Switched
  to `synchronous=FULL` — each committed frame is fsynced before acknowledgement.
  You may lose at most the last in-flight transaction on a hard crash, but the
  database will always open cleanly.
- **Storage: nightly retention purge no longer silently fails to reclaim space.**
  The scheduled purge was attempting `VACUUM` from a second connection while the
  main connection was open. `VACUUM` requires exclusive access and was failing
  silently every night. Replaced with `PRAGMA wal_checkpoint(PASSIVE)`, which is
  safe to run alongside an open connection and correctly flushes WAL frames after
  bulk deletes.

## [0.1.39] - 2026-05-15

### Fixed

- **Web: Status popover now shows the actual configured OTLP ports.** Previously
  the gRPC (`:4317`) and HTTP (`:4318`) values in the status popover were
  hardcoded strings. They are now read from the `/api/health` response, so if
  you run `otelite serve` with non-default ports the popover will reflect them.
- **CLI: `otelite usage --since invalid` now gives a clear error at parse time.**
  Previously the invalid format was silently accepted by clap and only failed
  later with a generic message. Now rejected immediately with
  `"Invalid time duration '…'. Use '1h', '24h', '7d', '30d'"` — before any
  network or storage work begins. Two smoke tests (`usage_since_invalid_format_rejected`,
  `usage_since_valid_formats_accepted`) guard this.

### Fixed

- **Web: API errors now surface as readable messages instead of an empty view.**
  Failed fetches (5xx, network errors) now show the server's error detail (e.g.
  "HTTP 500: database not initialized") rather than leaving the panel blank.
  The fetch wrapper in `api.js` parses the JSON error body; all view `catch`
  blocks pass the message through to the on-screen error banner.
- **Web: Loading and empty states are now visually distinct.** Logs, Traces,
  and Metrics views show a spinner while the initial fetch is in flight. Once
  the response arrives empty, the empty-state message ("No logs found", etc.)
  replaces it — so users can tell whether data is still arriving or genuinely
  absent.
- **Receiver: 11 edge-case conversion scenarios now have explicit tests.**
  Covers NaN gauge values, negative-integer counter wrapping, negative-float
  counter saturation (→ 0), ExponentialHistogram silent-skip, zero-bucket
  histograms, `u64::MAX` timestamp bit-reinterpretation, deeply-nested
  `ArrayValue`/`KvlistValue`, `None`-value attributes, and 120-attribute spans.
  All document existing behaviour so future changes to the casting logic are
  caught immediately.

## [0.1.38] - 2026-05-15

### Fixed

- **`otelite usage` no longer panics on every invocation.** A clap flag
  collision between the global `--format` and a duplicate local one in the
  `usage` subcommand caused `thread 'main' panicked: Mismatch between
  definition and access of 'format'` on any `otelite usage ...` call. All the
  analytics flags shipped in v0.1.33 (`--latency`, `--tools`, `--error-types`,
  `--model-drift`, etc.) were unreachable from the CLI as a result. Removed
  the duplicate flag and route through the global `--format` (which now
  accepts `pretty` / `json` / `json-compact` for `usage` like other commands).
- **`otelite usage` no longer panics with "Cannot start a runtime from within
  a runtime"** — `create_storage` was spinning a fresh tokio runtime inside
  `#[tokio::main]`. Now async, awaited normally.

- **Service no longer crashes on storage mutex poison.** Any panic inside a
  database operation previously poisoned a `std::sync::Mutex`, causing every
  subsequent call to fail with a `PoisonError` and terminate the process.
  Replaced with `parking_lot::Mutex` (no poison semantics) across all 38 call
  sites in the storage layer.
- **Retention purge no longer blocks queries.** The nightly purge task
  previously held the main database connection lock for the entire delete run
  (potentially millions of rows). It now opens a dedicated connection, so reads
  and writes continue unaffected during purge.
- **`GET /api/metrics/aggregate` returns 200 instead of 404 when the time
  window is empty.** Previously, requesting an aggregate for a metric that
  exists but has no data in the selected window returned 404, making it
  impossible to distinguish "unknown metric" from "no data here". Now returns
  200 with `count: 0, result: 0.0`; 404 is reserved for metric names that
  have never been ingested.
- **`GET /api/metrics?limit=N` is now bounded.** Passing an arbitrarily large
  `?limit=` value could exhaust server memory. Capped at 1000 (matching the
  traces endpoint). The CLI `--limit` flag and the API field description now
  document this cap.

### Added

- **CLI smoke tests** (`crates/otelite/tests/cli_smoke_test.rs`) — every
  subcommand and every `usage` flag combination must parse and `--help` must
  exit 0. These would have caught both regressions above immediately. Runs in
  ~0.5s in CI.

## [0.1.37] - 2026-05-15

### Changed

- **Docs catch up with shipped features** — `docs/cli-reference.md` `otelite usage` section
  now lists all 16 flags (was 5) with a panel table and worked examples;
  `docs/tui-quickstart.md` gains a Usage view section with panel descriptions and the `u` /
  `r` keybindings; `README.md` GenAI feature blurb surfaces the analytics range (cost, TTFT,
  error types, tool success, model drift, etc.) instead of just "token counts".

## [0.1.36] - 2026-05-15

### Internal

- `.fastembed_cache/` ignored by git (local artifact from RAM/embeddings tooling).

## [0.1.35] - 2026-05-15

### Internal

- Release CI now rotates `CHANGELOG.md` `[Unreleased]` → `[X.Y.Z] - DATE`
  automatically and fails the release if `[Unreleased]` is empty. Stops
  shipped versions from going undocumented (see `scripts/rotate-changelog.sh`,
  `AGENTS.md` → Changelog discipline).

## [0.1.34] - 2026-05-15

### Changed

- **CHANGELOG backfilled** — v0.0.1 through v0.1.32 now have user-facing release
  notes. Previously most releases shipped with no notes; entries reconstructed
  from git history, written from the user's perspective.

### Internal

- `AGENTS.md` Definition of Done now requires a `CHANGELOG.md` `[Unreleased]`
  entry for user-visible changes (gate enforced from v0.1.35 onward).

## [0.1.33] - 2026-05-15

### Added

- **Error type breakdown** — when LLM calls fail, see them bucketed into actionable
  categories (`rate_limit`, `timeout`, `context_length`, `content_filter`, `auth`,
  `server_error`, `unknown`) instead of a single error rate. Available in CLI
  (`otelite usage --error-types`), TUI Usage tab, web UI, and via
  `GET /api/genai/error_types`. Answers "why are my LLM calls failing?" at a glance.
- **Model version drift detection** — surface cases where a provider silently routed
  your request to a different model snapshot than you asked for (e.g. you requested
  `claude-3-5-sonnet`, got `claude-3-5-sonnet-20241022`). CLI flag
  `--model-drift`, TUI section, web UI panel, `GET /api/genai/model_drift`.
- **Per-tool success rate in CLI/TUI** — tool-call success/error counts and average
  duration are now visible in the CLI (`--tools`) and TUI Usage tab (the web UI
  already had this). Spot which tools your agent calls most and which fail.
- **TTFT (time-to-first-token) p50/p95 in CLI and TUI** — the latency tables in
  `otelite usage --latency` and the TUI Usage tab now include TTFT percentile
  columns. Renders `—` when the model isn't streaming.

## [0.1.32] - 2026-05-08

### Fixed

- **Usage page now scrolls** — the web UI Usage tab no longer cut off content when
  it was longer than the viewport.
- **Mellea setup snippet corrected** — quickstart copy-paste now uses
  `uv pip install` and one `export` per line so it actually works on first try.

## [0.1.31] - 2026-05-07

### Fixed

- **Metrics chart bucket options** — restored the missing 15-minute and 1-day
  bucket choices so you can pick the right granularity for short-window debugging
  and multi-day trend views.

## [0.1.30] - 2026-05-07

### Added

- **Auto-bucket selection on metrics chart** — the histogram bucket size now
  matches the selected time window automatically (1m buckets for an hour, 1h for
  30 days, etc.) so the chart isn't either flat or unreadably noisy.

## [0.1.29] - 2026-05-07

### Added

- **Filter Usage analytics by model** — the Usage page now accepts a model filter,
  so you can isolate cost/latency/error stats for a single LLM in a multi-model app.

## [0.1.28] - 2026-05-07

### Fixed

- **Top-N tab persists across auto-refresh** — the selected tab (cost / latency /
  errors) no longer resets every refresh interval.
- **Clearer finish-reason labels** — display text uses human terms (e.g.
  `max_tokens`) instead of internal enum names.

## [0.1.27] - 2026-05-07

### Fixed

- **Crash on malformed `finish_reasons`** — type guards added so unexpected
  attribute shapes from custom instrumentations no longer 500 the API.

## [0.1.26] - 2026-05-07

### Added

- **Cost in CLI usage output** — `otelite usage` now shows estimated $ spend per
  model (matching the web UI), so you can spot cost spikes from the terminal.
- **Top-N analytics tabs in web UI** — dedicated tabs for top spans by cost,
  latency, and other axes on the Usage page.

## [0.1.25] - 2026-05-07

### Changed

- **Unified time-range filter UI** — the Metrics page time picker now matches
  Logs / Traces / Usage so behaviour is consistent across the app.

## [0.1.24] - 2026-05-07

### Added

- **Bookmarkable tabs (URL hash routing)** — the active tab (Logs, Traces, Usage,
  Metrics) is now reflected in the URL, so you can bookmark and share specific views.
- **Date inputs prefilled with sensible defaults** — time-range pickers no longer
  start blank.

## [0.1.23] - 2026-05-07

### Changed

- **Costs computed server-side** — pricing is now centralized so CLI, TUI, and web
  UI always agree on what a span cost. Previously the web UI did its own math.

### Fixed

- **Usage page polish** — chart axis labels, empty-column handling, and "All time"
  default range.
- **Claude finish_reasons edge cases** — no longer 500s when response body or
  attributes are malformed.

## [0.1.22] - 2026-05-07

### Added

- **OpenInference span support** — agent conversations from OpenInference-instrumented
  apps (e.g. LlamaIndex, LangChain via OpenInference) now render as chat bubbles,
  with span-kind chips (LLM / tool / retrieval) and a RAG widget showing retrieved
  documents in trace detail.

## [0.1.21] - 2026-05-07

### Fixed

- **Latency endpoint route** — corrected `/api/genai/latency` path so the Usage
  page latency table loads.

## [0.1.20] - 2026-05-07

### Added

- **Generic LLM analytics (any provider)** — latency p50/p95/p99, time-to-first-token,
  error rate, tool-use frequency, and retry counts are now surfaced for *any* LLM
  provider that emits OpenTelemetry GenAI spans (Claude, OpenAI, Gemini, local models).
  Previously only cost was generic; everything else was Claude-specific.

## [0.1.18 – 0.1.19] - 2026-05-07

### Added

- **Mellea integration quickstart** — one-liner setup snippet and docs for using
  otelite as the observability backend for Mellea agents.

## [0.1.17] - 2026-05-07

### Added

- **Usage analytics page** — new `Usage` tab in the web UI with a cost-over-time
  chart, top-N spans by cost/latency, and a finish-reason breakdown (`stop`,
  `max_tokens`, `tool_use`, etc.) so you can see *why* generations stop.

## [0.1.16] - 2026-05-07

### Added

- **Full `gen_ai.*` attribute capture** — every OpenTelemetry GenAI semantic-convention
  attribute is now indexed and queryable (request/response models, token counts,
  tool details, finish reasons, etc.).
- **Server-side attribute filtering** — Logs / Traces / Metrics APIs now accept
  arbitrary attribute filters as query params; no more downloading and filtering
  client-side.
- **Filter by LLM model name** — across all data views.

## [0.1.15] - 2026-05-07

### Fixed

- **Span event wall-clock times** — events from claude-sdk, LangChain, and other
  instrumentations now line up correctly on the trace timeline.
- **Token / cost aggregation across instrumentation styles** — totals now sum
  consistently regardless of which OTel instrumentation library produced the spans.

## [0.1.14] - 2026-05-07

### Added

- **Prompt-turn aggregation** — group related LLM calls by user-defined boundaries
  (e.g. one logical conversation turn) to see end-to-end latency and token spend
  per turn instead of per HTTP call.
- **Cache-tier breakdown** — separate prompt-cache hits from live compute in cost
  views, so you can see how much your caching strategy is saving.
- **Cost estimation for major providers** — Claude, OpenAI, Gemini, and others
  computed server-side using current public rate cards.

## [0.1.13] - 2026-05-07

### Added

- **Click `session.id` to pivot** — clicking a session ID in any log/trace/metric
  detail view filters the rest of the app to that session, so you can trace one
  user's request end-to-end.
- **Local-time timestamps everywhere** — CLI and web UI both render
  `YYYY-MM-DD HH:mm:ss.SSS` in the local timezone.
- **Currency formatting for costs** — CLI shows `$0.0123` instead of raw floats.
- **Span status messages in trace detail** — error messages from failed spans are
  now shown alongside their status code.
- **Resource attributes (host / arch / OS) in traces view** — quickly see which
  machine produced a trace.
- **Cleaner attribute lists** — internal noise (`duration_ms`, `otel.scope.*`)
  filtered from the displayed attribute list.

## [0.1.12] - 2026-05-07

### Fixed

- **Logs and traces UI use local time** — timestamps no longer display in UTC.

## [0.1.11] - 2026-04-30

### Fixed

- **Traces with many spans no longer drop from the list** — the trace list view
  was previously paginating mid-trace and losing some.
- **Default data directory restored to `~/.otelite/data`** — reverts an accidental
  path change in 0.1.10.

## [0.1.10] - 2026-04-30

### Added

- **JSON rendering in web UI** — attribute values and log bodies that contain JSON
  are syntax-highlighted with collapse/expand toggles (▶/▼) and a `[raw]` button
  to switch back to the original string. Small JSON values (≤ 400 chars) auto-expand;
  large ones (LLM prompts, responses) auto-collapse.
- **Truncated-JSON repair** — values that look like truncated JSON (start with `{`
  or `[` but don't parse) are auto-closed and pretty-printed with a small amber
  `[truncated]` badge so you can still read the structure.
- **Log ↔ trace cross-navigation** — `trace_id` is a clickable link in both
  directions: from a log to the trace's spans, and from a trace back to its logs.
- **Filter logs by trace** — `GET /api/logs?trace_id=...` returns only logs for a
  given trace.

### Changed

- `GET /api/logs` response now includes `trace_id` and `span_id` per entry
  (already stored; now exposed).

## [0.1.9] - 2026-04-30

### Added

- **GitHub repo link** — dashboard footer and startup banner link to the otelite
  repository for docs and issue reporting.

## [0.1.5] - 2026-04-30

### Added

- **`otelite import <file>`** — ingest a JSONL telemetry file captured during a
  CI/CD run or saved replay, without needing a live OTLP receiver. Auto-detects
  signal types (logs / traces / metrics) and tolerates malformed lines with a
  diagnostic summary.
- **Homebrew install on macOS** — `brew install otelite`.

## [0.0.1 – 0.1.4] - 2026-04-23 to 2026-04-24

### Added

- **Initial public release** — local OTLP receiver (gRPC :4317, HTTP :4318),
  SQLite storage, CLI (`logs` / `traces` / `metrics` / `serve`), TUI, and embedded
  web UI on port 3000. Designed for LLM application developers debugging on their
  own machine.

### Internal

- v0.1.1 – v0.1.4 were release-pipeline plumbing (crates.io publishing, GitHub
  Actions workflow, cargo-dist setup) with no user-visible changes.

## [0.1.0-alpha] - 2026-04-17

### Added

- Initial alpha
- Project constitution and 7 core principles
- Workspace structure, dev environment scripts, testing infrastructure
  (cargo-nextest, cargo-llvm-cov, fixtures)
- Code-quality tooling (clippy.toml, rustfmt.toml, pre-commit hooks)
- Security tooling (gitleaks config, secret-detection pre-commit)
- Initial documentation (README, contributing, architecture, this changelog)
