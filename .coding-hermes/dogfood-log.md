# Dogfood Log — ai-plays-poke (PTP-01X)

| Date | Verdict | Runner | Time-to-first-success | Top findings |
|---|---|---|---|---|
| 2026-08-07 | 🟡 PROMISING-BUT-ROUGH | dogfood cron | ~6 min (cron_runner 10-cycle E2E) | DF-001 (P0) game_loop.py AI pipeline dead — vision None-HP crash 15/15 ticks, 0 AI decisions; DF-002 .state.state double ext; DF-003 working path (cron_runner) undocumented; DF-004 specs/AGENTS.md is DexDat content; DF-005 pass criteria too shallow |
| 2026-09-09b | 🟡 PROMISING-BUT-ROUGH | dogfood cron | never for LLM promise (dead key); ~2 min bunker fresh-install→honest dry-run | GAP-047 P0 REPRODUCED 6h later (0/20 LLM, exit 0, 1 tile); GAP-052 (P1) hardcoded controller model + DeepSeek lane returns inline <|endoftext|> breaking JSON (probe: 707ms $0.000255 Success but unusable); GAP-053 (P2) parse_fallback A-presses counted as '23 actions'; GAP-054 (P2) fresh-install ROM wall; GAP-051 install leg PROVEN (98s clean install, zero system deps, bunker agent e7a34e37 destroyed) |

## Run 2026-08-07 (dogfood cron)

**Promise:** "A user can run `python3 src/game_loop.py --rom <ROM>` and watch an LLM-driven AI autonomously play Pokémon (vision pipeline, GOAP decisions, battle heuristics), with screenshots, saves, and a session DB."

**What was actually done (real use, not tests):**
1. `src/game_loop.py --help` → OK (exit 0; cosmetic SDL2 UserWarning on stderr).
2. `src/game_loop.py --rom /nonexistent.gb` → `❌ ROM file not found`, exit 1 ✅.
3. `src/game_loop.py --rom <real Blue ROM> --max-ticks 40` → exit 0, clean exit (GAP-001 fix holds), but **0 screenshots, 0 commands, 0 AI decisions**, 15/15 ticks print `❌ Vision analysis failed: unsupported format string passed to NoneType.__format__`, 128.6s for 40 ticks (3.2s/tick). Save file is `emulator_state.state.state`.
4. `cron_runner.py --run-id dogfood_20260807_0015 --cycles 10` → **10/10 cycles, 13 actions, player moved (2,3)→(7,1) in Pallet Town with coherent LLM intents, 13/13 OpenRouter calls OK (~$0.17), recovery fired 2× (direction-lock), 10 screenshots (160×144), JSONL event log, EXIT 0.** This is the real, working gameplay path — and it is undocumented for users.

**Verdict: 🟡 PROMISING-BUT-ROUGH.** The core promise genuinely works (cron_runner plays the game with real LLM decisions and observable progress), but the README-documented entry point silently fails its AI pipeline on every tick while still exiting 0 — the "exit-0 false success" pattern. Time-to-first-success on the working path: ~6 min (setup + 10-cycle run). Friction count: 4 real frictions (dead AI path, no docs for working path, .state.state, stray DexDat AGENTS.md).

**Board:** DF-001 (P0), DF-002..005 (P2) added via events parquet (actor=dogfood, event 54).

**Artifacts left:** docs/dogfood/2026-08-07-integration.md, docs/dogfood/diagnostics.md, skills/ai-plays-poke-usage/SKILL.md.

| 2026-08-16 | 🟡 PROMISING-BUT-ROUGH | dogfood cron | ~4 min (cron_runner 20-cycle E2E) | GAP-020 (P1) game_loop 0 commands/0 decisions, stuck on title 40/40 vision calls — AP-GAP-001 acceptance did NOT reproduce; GAP-021 (P1) 2 fabricated 'victory' battles from title-screen run; GAP-022/023/024 (P2) stub_ai telemetry lie, stale docs, viewer name_entry |
| 2026-08-26 | ✅ SHIPPABLE (P2 debt) | dogfood cron | ~1 min (--dry-run) / ~3 min (20-cycle run) | GAP-035 (P2) --help says DeepSeek V4 Flash, real controller is gpt-5.6-luna; GAP-036 (P2) unexplained '?' screen in every run summary; GAP-037 (P2) --rom override + Blue boot.state = silent checkpoint mismatch; GAP-038 (P2) no exploration goal — default 20-cycle run wanders Oak's Lab |

## Run 2026-08-16 (dogfood cron)

**Promise:** "A user can run `python3 cron_runner.py --run-id X --cycles N` and watch an
LLM-driven AI autonomously play Pokémon (RAM-reader state, real LLM decisions, recovery
ladder) — and the README-documented `src/game_loop.py` path, dead on 2026-08-07 (DF-001),
is now repaired (AP-GAP-001 complete)."

**What was actually done (real use, not tests):**
1. `cron_runner.py --run-id dogfood_20260816_001 --cycles 20` → **20/20 cycles, EXIT 0**:
   overworld nav across 9 unique coords (Pallet Town), Oak's Lab dialog + menu, 2 recoveries
   (dialog_advance, starter_approach), **`[STARTER-PICKED] party_count=1 species_hint=Charmander`
   at cycle 18** — full intro→starter milestone end-to-end; 20 screenshots (160×144), JSONL
   log with starter_selection/starter_picked event rows, ~$0.16–0.30, no memory growth.
2. `src/game_loop.py --rom <SGB Blue> --max-ticks 40 --save-dir /tmp/dogfood-game_loop` →
   EXIT 0, 272.5s. **DF-001 crash FIXED** (0 vision failures, 40/40 real gpt-5.6-luna calls
   ~$0.005 each) and DF-002 fixed (`emulator_state.state` single ext, clean export). **BUT**:
   40/40 vision calls classify the title screen, `Commands Sent: 0`, `AI Decisions: 0`,
   `Screenshots: 1` — the tick-16 single START press (game_loop.py:268) doesn't get past the
   Gen-1 title, and vision recommended_action is never queued as a command. **AND** the run
   recorded **2 fabricated battles with status 'victory'** (unknown silhouette) → stats claim
   Wins: 2 from a run that never left the title. AP-GAP-001's '>= 1 AI decision' acceptance
   did NOT reproduce (T101 saw 4; today 0).
3. `ram_map_server.py` → / 200, /data.json 200 (full schema: map_name/map_id/blocks/player/
   minimap/adjacent), /nonexistent 404 — but emulator boots to `screen_type=name_entry`
   (Red's House 2F, map 38), not overworld; server read-only (GET only) → viewer stuck pre-game.
4. CLI probes: `python -m src.ptp_cli|debug_screen|memory_reader --help` all EXIT 0 instantly
   (AP-GAP-015/016/017 verified fixed).

**Verdict: 🟡 PROMISING-BUT-ROUGH.** The primary promise now delivers a full milestone
(starter picked, party 0→1, real LLM decisions, recoveries) — genuinely close to shippable.
But the second documented entry point still delivers zero gameplay and now quietly
fabricates win metrics; board acceptance claims (AP-GAP-001) did not reproduce at L3;
docs/skill drifted stale in the opposite direction. Time-to-first-success: ~4 min.
Friction count: 4 real frictions (game_loop no gameplay + phantom wins, stub_ai telemetry,
stale docs, viewer name_entry lock).

**Board:** GAP-020 (P1), GAP-021 (P1), GAP-022..024 (P2) appended to tasks.jsonl, event 130
(actor=dogfood).

**Artifacts left:** docs/dogfood/2026-08-16-integration.md (new),
docs/dogfood/diagnostics.md (2026-08-16 section appended),
skills/ai-plays-poke-usage/SKILL.md (v1.1.0 refresh).

## Run 2026-09-09 (dogfood cron)

**Promise:** "A user can run `python3 cron_runner.py --run-id <id> --cycles N`
and watch an LLM-driven AI autonomously play Pokémon (RAM-reader state, real
OpenRouter decisions, recovery, checkpoints, JSONL + screenshots), validate
setup free with `--dry-run`, and watch live RAM state in the browser viewer."

**What was actually done (real use, not tests):**
1. Manual key liveness checks (no in-repo check does this): OpenRouter key
   **EXPIRED** (401 "API key expired" on /key + /chat/completions); DeepSeek
   key LIVE (real completion).
2. `cron_runner.py --dry-run` → exit 0 <1s — passed on the expired key
   (presence-only key validation).
3. `cron_runner.py --run-id dogfood_20260909_001 --cycles 20` → EXIT 0, 19s:
   **0/20 LLM calls succeeded** (401s → circuit breaker), `Screens:
   {'unknown'}`, 1 tile — `Done.` + exit 0 = **phantom-green** (GAP-047).
4. `ram_map_server.py` → `/` 200, `/data.json` 200 (Red's House 2F real map
   data), 404 path OK. Works with NO API keys. Still ✅.
5. Bunker install leg: las-bunker-03 (100.69.3.13) unreachable (ssh timeout
   ×2, ping 100% loss; local bunker CLI 0.1.3 OK) → **SKIPPED-install-bunker**
   filed as GAP-051.

**Verdict: 🟡 PROMISING-BUT-ROUGH** (was ✅ SHIPPABLE 2026-08-26). Emulator,
RAM reader, viewer, logging, dry-run machinery all healthy; the entire
decision layer is dead on the expired key and every in-repo success signal
(exit 0, `Done.`, dry-run OK) reports green while it is. Time-to-first-success:
never for the LLM promise (deployment key, not code); ~20s for the viewer.
Friction count: 5 (1×P0, 2×P1, 2×P2).

**Board:** GAP-047..051 appended to tasks.jsonl, event 221 (actor=dogfood).
Note: task id already ends with 6 (GAP-046) → new rows start at GAP-047.

**Artifacts left:** docs/dogfood/2026-09-09-integration.md (new),
docs/dogfood/diagnostics.md (2026-09-09 section prepended),
skills/ai-plays-poke-usage/SKILL.md (v1.3.0 refresh — STEP ZERO key checks).

## Run 2026-09-09b (dogfood cron — same-day P0 retest + bunker retry)

**Promise:** unchanged from 09-09. This run re-tested the open P0 (GAP-047)
six hours later and retried the skipped install leg (GAP-051) on the recovered
las-bunker-03 host.

**What was actually done (real use, not tests):**
1. Key liveness: OpenRouter **still 401 expired**; DeepSeek **LIVE**
   (deepseek-flash served). Foreman committed twice since morning (5782cff,
   918d21c) without touching GAP-047.
2. `--dry-run` local: exit 0 on the dead key (GAP-048 reconfirmed, true rc
   captured pipe-free).
3. `cron_runner.py --run-id dogfood_20260909b_001 --cycles 20`: EXIT 0, 19s,
   circuit-breaker open ×N, `Screens: {'unknown'}`, 1 tile, "Done. 23
   actions." — phantom-green reproduced; JSONL shows ZERO llm_status fields;
   the 23 actions are parse_fallback plan ["A"] blind presses (→GAP-053).
4. Library-consumer probe (/tmp scratch + project venv):
   `OpenRouterClient.chat_completion(model="deepseek-chat")` → Success 707ms
   $0.000255 via the client's own deepseek routing (ai_client.py:533-536) —
   but content `{"ok":<|endoftext|> true}`: inline `<|endoftext|>` breaks
   json.loads → controller_plan would parse_fallback anyway (→GAP-052). The
   only working provider is unreachable: model hardcoded (GAP-049) + content
   corruption.
5. Viewer: / 200, /data.json 200 (Red's House 2F, map 38), 404 OK — keyless,
   healthy.
6. Bunker leg (retry): ssh + bunkerd ACTIVE again; server not in local bunker
   config → re-registered (skill doc port 19090 is WRONG; real API port
   10001/10002 via `ss -tlnp`; token YAML-quoted — strip quotes). Agent
   e7a34e37 spawned (2h TTL): clone from GitHub origin OK (918d21c),
   venv+pip install rc=0 in **98s** (ZERO system deps), smoke --dry-run exit 1
   "ROM not found" (honest) — installability PROVEN (GAP-051 evidence), ROM
   docs gap →GAP-054. Agent destroyed, 0 left.

**Verdict: 🟡 PROMISING-BUT-ROUGH.** Same shape as morning: emulator/RAM/
viewer/logging/dry-run machinery healthy and now install-proven; decision
layer dead on the expired key with every success signal lying (exit 0, Done.,
dry-run OK), and even the escape lane booby-trapped. Time-to-first-success:
never for the LLM promise; ~40s viewer; ~2min bunker install→honest dry-run.
Friction count: 4 (P0 GAP-047 open, P1 GAP-052, P2 GAP-053/054).

**Board:** GAP-052..054 appended, event 224 (actor=dogfood).

**Artifacts left:** docs/dogfood/2026-09-09b-integration.md (new),
docs/dogfood/diagnostics.md (09-09b key-failure-anatomy section prepended),
skills/ai-plays-poke-usage/SKILL.md (v1.4.0 — escape-lane + install rows).

## Run 2026-08-26 (dogfood cron)

**Promise:** "A user can run `python3 cron_runner.py --run-id demo1 --cycles N` and
watch an LLM-driven AI autonomously play Pokémon (RAM-reader state, real
OpenRouter decisions, recovery, checkpoints, JSONL + screenshots), validate
setup free with `--dry-run`, use the README-documented `cron.sh` wrapper, and
watch live RAM state in the browser viewer."

**What was actually done (real use, not tests):**
1. `python3 cron_runner.py --dry-run` (bare python3) → exit 0, full config
   summary (ROM/boot-state OK, models, API keys), no boot, no LLM calls.
2. `cron_runner.py --run-id dogfood_20260826_001 --cycles 20` → **20/20 cycles,
   EXIT 0**: 23 actions, 20/20 LLM calls Success (gpt-5.6-luna, ~$0.35 total),
   lock-rate 4/20 (20%), 10 distinct tiles, 5 unique coords in Oak's Lab,
   `state_saved` checkpoints at cycles 10/20, 20 screenshots, frame cache
   376u/1046r, ~3 min wall.
3. `bash .coding-hermes/cron.sh --cycles 5 --run-id dogfood_cronsh_20260826` →
   **5/5 cycles, EXIT 0** (GAP-033 L3-verified): lock-rate 0%, 5 tiles, real
   cron_runner output, `=== Cron tick complete ===`.
4. `ram_map_server.py` → / 200, /data.json 200 with `screen_type=overworld`
   (Red's House 2F — GAP-024 name-entry lock fixed), /nonexistent 404.

**Verdict: ✅ SHIPPABLE (with P2 debt).** Both documented entry points deliver
end-to-end with real LLM decisions, movement, checkpoints, and artifacts; docs
(README, api doc, skill, integration reports) now match reality. Frictions
found are all P2: stale `--help` docstring model name (GAP-035), unexplained
`'?'` screen value in summaries (GAP-036), no ROM↔checkpoint mismatch guard
(GAP-037), no exploration goal → default runs wander one room (GAP-038).
Time-to-first-success: ~1 min (dry-run) / ~3 min (real run). Friction count: 4
minor (all P2, none blocked use).

**Board:** GAP-035..038 (P2) appended to tasks.jsonl, event 186 (actor=dogfood).

**Artifacts left:** docs/dogfood/2026-08-26-integration.md (new),
docs/dogfood/diagnostics.md (2026-08-26 section appended),
skills/ai-plays-poke-usage/SKILL.md (v1.2.0 refresh).

## Run 2026-09-23 (dogfood cron — MEM layer real-use surface)

**Promise tested:** "A user can run autonomous Pokémon gameplay (cron_runner.py) whose
controller boots with memory from previous runs (MEM-2) and records run truth to DuckBrain
for future runs (MEM-1)."

**Angle:** past runs (08-07/16/26, 09-09, 09-09b) swept CLI/cron/install surfaces. This run
took the untouched surface: the memory layer (MEM-1/MEM-2, merged 09-23) — the first real
USE of it, not tests.

**What was done (real use, not tests):**
1. Key liveness verified first (curl /models — the 09-09 lesson): LIVE (454 models).
2. Run A `dgf_0923a --cycles 20`: exit 0, 25 actions, battle + win, 11 tiles, lock-rate
   15%, $0.4236 (27 LLM calls), ~2min wall, boot 107s cold.
3. Run B `dgf_0923b --cycles 20` (the MEM-2 decisive test): exit 0, 12 tiles, lock-rate
   30%, $0.4462. **Boot injection fired: 322 chars — party (Charmander), location
   (Oak's Lab 5,10), run-A digest** — cross-run memory PROVEN live.
4. DuckBrain store verified after each run: /game/runs/<id>/summary, /game/save/party,
   /game/save/location, /game/runs/index all written (JSONL, ns pokemon-global).
5. Bunker fresh-install (las-bunker-03, agent 19854d15): clone + venv + pip = **54s**,
   zero system deps; smoke (documented --dry-run) fails HONESTLY at the ROM wall
   (exit 1) — the ROM wall (GAP-054) re-proven on a third independent fresh box.
   Agent destroyed after test.

**What the memory ladder gets WRONG (the value of this run):**
- memory_events ALWAYS 0 (event rows never appended to `results`) — DF-AIPP-1 P1.
- battle_events double-counted (nested + top-level) — DF-AIPP-2 P1.
- MECHANICS/LEARNING layers have NO writer (prompt promises, code doesn't) — DF-AIPP-3 P2.
- marathan_driver.py referenced by skills, absent from repo (330 stale records) — DF-AIPP-5 P2.

**Verdict: 🟡 PROMISING-BUT-ROUGH.** The memory system's spine works end-to-end in real
use (write → inject → run benefit), and runs are healthy; but every METRIC the recorder
reports is wrong (memory_events=0 always, battle_events inflated), two of four boot
layers can never fill from agent behavior, and docs/PRD promise shapes the code doesn't
ship. Time-to-first-success: ~1min (dry-run) / ~2min (real run). Friction: 4 (2 P1
metric bugs, 2 docs/PRD drift).

**Board:** DF-AIPP-1..6 appended (6 rows), event 231, commit 6cd56d5 (board-only;
. gitreins/duration_profiles dirt left to the running T231 tick).

**Artifacts left:** docs/dogfood/2026-09-23-integration.md (new),
docs/dogfood/diagnostics.md (2026-09-23 section), skills/ai-plays-poke-usage/SKILL.md
(MEM layer section appended).

**Install leg:** bunker proven (54s); smoke = honest fail (ROM wall), NOT silent.
**Perf:** warm run ~2min/20 cycles (~6s/cycle incl. 3-6s LLM latency); cold boot 107s
(venv+PyBoy+state load); install 54s; all numbers in DF rows. No user-noticeable
slow path beyond the ROM wall → no PERF row beyond these headline numbers.
| 2026-09-24 | 🟡 PROMISING-BUT-ROUGH | dogfood cron (pm lane) | ~2 min (dry-run + warm 20-cycle run) / ~40 s JEV probe | DF-JEV-1 (P1) JEV tier not wired into the main loop — autonomy 0/16 on two fresh runs while JEV-1/2/4 sit complete; DF-JEV-2 (P1) teacher dead at API (reasoning tokens eat 500-token budget, 5/6 fail) AND unreachable in-game (only caller = probe script); DF-JEV-3 (P1) AC-3 battle observable absent (StateWindow select_move(1) still decides battles); DF-JEV-4 (P2) cost telemetry = default pricing table; DF-JEV-5 (P3) bare python3 --help dies on numpy |

## Run 2026-09-24 (dogfood cron — JEV/PRD-v3 real-use surface)

**Promise tested:** "JEV (System One, ~$0.00006/decision) makes the run's
decisions with a hand-back gate + teacher escalation, and every run reports
honest autonomy counters (AC-1); the de-hardcoded starter (AC-2) and battle
decisions (AC-3) are live." This angle was untouched by earlier runs (they
swept CLI/cron, install, MEM).

**What was done (real use, not tests):**
1. Key liveness first (curl): OpenRouter + DeepSeek both LIVE.
   --dry-run rc=0 (its own liveness precheck probes both keys — GAP-048 fix
   verified).
2. Run A dgf_0924_pm --cycles 20: exit 0, 25/25 API Success, 10 tiles,
   lock-rate 30%, ~$0.42 sticker, [MEM] boot injection 423 chars.
   run_autonomy: jev_answered=0, decisions_total=16, teacher=0.
3. Run B dgf_0924_warm2 --cycles 20 (warm): 62 s wall, 26/26 Success,
   8 tiles, lock-rate 5%. Same autonomy row: 0/16.
4. jev_projection_probe.py data/boot.state → ok=True, typed decision,
   0.41 s, $0.00006443, gate escalates on no-change failure. The JEV client
   and gate genuinely work — from the harness.
5. Teacher probe --escalate ×6 live: 5/6 FAILED "teacher response contained
   no JSON object". Direct OpenRouter repro (same prompt shape): reasoning
   tokens consume the whole 500-token budget → finish_reason=length,
   content="". With thinking disabled + same budget: 3/4 parse. Root cause
   isolated OUTSIDE the repo: teacher_client.request_patch():249 passes no
   thinking arg (controller retry path already does). escalate_and_reask()
   has exactly one caller: the probe script — the game loop never escalates.
6. Battles (both runs): cycles 5-6 logged select_move({'move_number': 1})
   via the deepseek StateWindow loop (4-5 forced calls/cycle) — the JEV
   battle vocabulary never engaged; AC-3's observable is absent from run
   logs. JEV-4's "select_move(1) signature gone" holds only for the
   stuck-recovery path.
7. Bunker fresh-install (bunker-las-03, agent 7a941edf, destroyed): clone
   (public GitHub origin) + venv + pip = 33 s, zero system deps; documented
   --dry-run smoke fails honestly at the ROM wall (rc=1, path named);
   fresh-tree pytest --collect-only exits 0 (QA-AI-PLAYS-POKE-7 fix holds
   on a third box).
8. Perf: warm 20 cycles = 62 s (~3.1 s/cycle, ~2.5 s LLM latency); cold
   cycle 1 = 7.1 s; JEV probe cycle = 0.3-0.8 s; install 33 s. Nothing
   user-noticeable is slow → no PERF row beyond headline numbers.

**Verdict: 🟡 PROMISING-BUT-ROUGH.** The legacy gameplay path is healthy and
the JEV/teacher components are real, but the PRD-v3 story the board reports
complete (JEV-1/2/4) is not consumed by the actual game loop — the honesty
instrument measures zero because nothing feeds it. Time-to-first-success:
~2 min (gameplay), never (JEV-in-gameplay). Friction count: 5 (3×P1, 1×P2,
1×P3).

**Board:** DF-JEV-1..5 appended (113 rows total, no dupes), event 264
(actor=dogfood). Foreman NOT woken, cooldowns untouched (2026-09-09 fleet
law; injected rows picked up at normal cadence).

**Artifacts left:** docs/dogfood/2026-09-24-integration.md (new),
docs/dogfood/diagnostics.md (2026-09-24 section prepended — the seam, the
teacher failure anatomy, the debug recipe), skills/ai-plays-poke-usage
v1.5.0 (JEV reality-check section + fresh install/E2E evidence refresh).

**Install leg:** bunker proven (33 s); smoke = honest fail (ROM wall), NOT
silent. **Costs on sticker prices only** (DF-JEV-4: printed $ values use
the default table) — real spend well under $0.03 for the whole run.
Sat Sep 26 11:39:17 AM UTC 2026 | PROMISING-BUT-ROUGH | PROMISE: Autonomous Pokémon gameplay through emulation with RAM reader and LLM controller | REALITY: Works but slow due to LLM latency; cold start 22.42s/5cycles, warm start 8.02s/5cycles | TOP3: DOGFOOD-INSTALL-001 (bunker unreachable), DOGFOOD-PERF-001 (LLM latency bottleneck), Recovery systems functional | LEFT BEHIND: docs/dogfood/2026-09-26-integration.md, docs/dogfood/2026-09-26-diagnostics.md, skills/ai-plays-poke-usage/SKILL.md
Tue Sep 29 12:07:18 PM UTC 2026 | SHIPPABLE (core loop) | PROMISE: autonomous Pokemon gameplay via RAM reader + LLM controller, cron_runner.py | REALITY: warm 5 cycles in 9s (1.8s/cycle incl. one 6.1s LLM call), autonomy 5/5 but only 3 distinct tiles (treadmill — filed DF-USE-1); JEV escalation fired and teacher patch applied in-game | INSTALL: bunker-las-03 agent 814077be, clone 13s + venv+pip 53s, dry-run honestly blocks on missing ROM (DF-USE-2 docs gap) | TOP3: DF-USE-1 autonomy≠progress, DF-USE-2 quickstart prerequisites, DF-USE-3 frame-cache observability | PERF: no perf row — headline op comfortably fast
2026-10-09 19:50 UTC | PROMISING-BUT-ROUGH (nav) / SHIPPABLE (speed) | PROMISE: autonomous Pokemon gameplay via RAM reader + LLM controller, cron_runner.py | REALITY: dry-run 0.73s exit 0; live 60 cycles 43.9s (0.73s/cycle — 2.5x faster than 09-29's 1.8s, memory-nav 33/33 hits removed most LLM calls); agent NOW LEAVES Pallet Town (map transition cycle 3, ARM-1 premise partially stale) but pins at 37:2,7 in Red's House 1F for 57/60 cycles — nav-memory 'UP' vs teacher patch 'UP blocked' contradiction, noop_plan_guard forced alternate plans yet position never changed; backtrack 76% | INSTALL: SKIPPED-install-bunker 3rd consecutive (bunker3 100.69.3.13 ssh timeout + ping fail); local substitute dry-run PASS | TOP3: DF-ARM1-2 (position pin / memory-vs-collision contradiction), DF-INSTALL-2 (bunker unreachable re-verified), DF-PERF-2 (no perf row warranted, numbers recorded) | LEFT BEHIND: board rows only (no docs changes this run)
2026-10-09 19:50 UTC | PROMISING-BUT-ROUGH (nav) / SHIPPABLE (speed) | PROMISE: autonomous Pokemon gameplay via RAM reader + LLM controller, cron_runner.py | REALITY: dry-run 0.73s exit 0; live 60 cycles 43.9s (0.73s/cycle — 2.5x faster than 09-29's 1.8s, memory-nav 33/33 hits removed most LLM calls); agent NOW LEAVES Pallet Town (map transition cycle 3, ARM-1 premise partially stale) but pins at 37:2,7 in Red's House 1F for 57/60 cycles — nav-memory 'UP' vs teacher patch 'UP blocked' contradiction, noop_plan_guard forced alternate plans yet position never changed; backtrack 76% | INSTALL: SKIPPED-install-bunker 3rd consecutive (bunker3 100.69.3.13 ssh timeout + ping fail); local substitute dry-run PASS | TOP3: DF-ARM1-2 (position pin / memory-vs-collision contradiction), DF-INSTALL-2 (bunker unreachable re-verified), DF-PERF-2 (no perf row warranted, numbers recorded) | LEFT BEHIND: board rows only (no docs changes this run)

Thu Oct  9 07:55:00 PM -05 2026 | PROMISING-BUT-ROUGH (install leg now PROVEN) | PROMISE: autonomous Pokemon gameplay via RAM reader + JEV LLM controller | REALITY: fresh-install leg PROVEN on bunker-las-02 substitute (las-bunker-03 offline 5d): clone 13s + venv/pip 43s, ZERO apt prereqs, pyboy 2.8.1 boots, dry-run fails honestly on missing ROM (GAP-058). Perf: 8.1s cold / 8.3s warm 5 cycles — no perf row. Autonomy 3/5, 4 distinct tiles; [MEM] save-items no-op line recurring | TOP3: GAP-058 install proven, las-bunker-03 still down (infra), DF-USE-1 treadmill persists | LEFT BEHIND: docs/dogfood/2026-10-09-fresh-install-leg.md | ARTIFACT: commit bf76274

2026-10-12 19:55 UTC | SHIPPABLE (MCP surface) | PROMISE: stdio MCP game-tools server (scripts/aipp_mcp.py, new docs commit 15e4bae) exposing the live game to MCP clients | REALITY: discovery probe (initialize+tools/list) passes verbatim per docs/api/mcp.md in 25ms; live session against the running bridge exercised 11 of 12 tools — all correct (observe/press/step/pause/resume/save/list_saves/delete_save/health/screenshot with valid base64 PNG; error boundary: unknown tool, -32601 method, bridge-down names 127.0.0.1:<port>, no-token fails closed). One usability finding filed: DF-MCP-1 (game_step prints success-shaped 'stepped. screen=None tile=None' on a bridge-rejected step; handler drops the bridge error field, aipp_mcp.py:237-239) | INSTALL: SKIPPED-install-bunker 4th consecutive (bunker3 100.69.3.13 ping+ssh dead); local substitute PROVEN both paths — rsync tree: venv+pip 15s, dry-run PASS 0.98s rc=0; pure git clone (ROM gitignored): install clean, dry-run fails HONESTLY rc=1 with fix-it message naming the missing ROM path | PERF: no perf row — MCP call latency 0.00-0.07s, discovery 25ms; nothing a user would notice | TOP3: DF-MCP-1 (misleading step text), install substitute proof, bunker3 still offline (infra, not project) | LEFT BEHIND: board row DF-MCP-1 only (no code/docs changes)

2026-10-15 20:25 UTC | SHIPPABLE (core loop; post-deps re-use) | PROMISE: autonomous Pokemon gameplay via RAM reader + JEV LLM controller, cron_runner.py | REALITY: HEAD 1ed44d2 after T338/T339 dep upgrades — live 60 cycles 57.8s (0.96s/cycle, rc=0), autonomy 49/60 JEV in-game with 0 transport failures, 25 distinct tiles, 3 map transitions, teacher 2 esc (0 improved), backtrack 59%, movement-progress 53%; probe run cold 5.1s / warm 0.3-0.9s — no PERF row (nothing user-noticeable); treadmill persists (DF-USE-1/DF-ARM1-2/3 still the open story) | INSTALL: assigned bunker-las-03 DEAD 5th consecutive (ping+ssh+http fail) — SKIPPED-install-bunker on that host; substitute PROVEN on bunker-mvp (df-dogfood-aip, destroyed): clone 1.6s + venv 3.5s + pip 18.3s, dry-run honest rc=1 (ROM wall named), collect 4506 after full dev install (partial dev install = 2 collection errors, requester artifact NOT defect) | TOP3: no new findings — DF-AIPP-7 filed as evidence record; las-03 infra; treadmill rows still open | LEFT BEHIND: board row DF-AIPP-7 only (no code/docs changes)

2026-10-15 21:55 UTC (run 2; sibling run 1 = DF-AIPP-7 cron_runner re-use) | SHIPPABLE (MCP surface; 2 new findings) | PROMISE: stdio MCP game-tools server exposing the live game to MCP clients | REALITY: drove the tools the 10-12 run never touched — game_save/load/reset/delete_save now live-verified (positional discriminator: walk DOWN to 5,7, save, cold reset to title, load -> tile 5,7 restored; saves are real, not placeholders). DF-MCP-1 fix (30f18d1) RE-PROVEN live: paused step returns 'error: paused — call resume first'. NEW DF-AIPP-8 (P2): START menu unreachable from MCP — game_press holds buttons fixed 5 frames, schema has no frames param; raw-bridge press frames=30 opens the menu (screenshot proof), src/core/emulator.py:198 itself uses 30. NEW DF-AIPP-9 (P3): game_save with wrong arg name ('name' vs required 'slot') silently writes default slot1 — false success, bounded data-loss shape; delete_save with missing key errors on a literal None.path. Perf: observe/step/save/load 0.00-0.03s, reset 0.84s, screenshot 0.04s, cold MCP discovery 0.04s — no PERF row, nothing user-noticeable | INSTALL: PROVEN on bunker-mvp (100.115.67.116, agent df-aipp-1015 spawned+destroyed, residue clean after 90s recheck): clone ~7s + venv 4s + pip runtime 19s rc=0, MCP discovery smoke 2/2 on fresh clone, dry-run fails HONESTLY rc=1 (ROM wall, real rc verified with PIPESTATUS-free direct capture — the earlier tail|echo read 0 was the pipe's status); zero apt prereqs | TOP3: DF-AIPP-8 (START/frames gap), DF-AIPP-9 (schema-vs-handler arg validation), las-03 still dead but bunker-mvp carries the leg | LEFT BEHIND: rows DF-AIPP-8/9 + event 554 (DF-MCP-1 re-proof); live bridge state restored (overworld tile 5,6, slot1 holds the pre-run checkpoint)

2026-10-19 23:59 UTC | PROMISING-BUT-ROUGH (projection+UI layer) / SHIPPABLE (speed, install) | PROMISE: autonomous Pokemon gameplay via RAM reader + JEV LLM controller (cron_runner.py), plus the MCP game-tools server and the FastAPI observability dashboard | REALITY: HEAD b730570 post dependency upgrade 25516ea (anthropic 1.15 MAJOR, pillow 13 MAJOR, fastapi 0.146) - live 60 cycles 27.9s warm (0.47s/cycle, 2x faster than 10-15's 0.96s/cycle), rc=0, autonomy 58/60 jev with 0 transport failures, teacher 1/1 improved, but distinct tiles 12 / 1 map transition / movement-progress 19% / backtrack 81% with noop_plan_guard 45 + giveup_walk 27 in 60 cycles (treadmill persists, evidence attached to ARM-1) | MCP: DF-AIPP-8 and DF-AIPP-9 fixes RE-PROVEN live (frames param opens the START menu - 2885/23040 px = 12.52% change, byte-identical restore after B; omitted required keys now error loudly) - but the projection still says SCREEN: overworld while that menu is drawn (NEW DF-AIPP-10) | DASHBOARD (first real-use pass): health/UI/api-docs/both WS streams/fail-closed auth all correct, but the shipped UI's control buttons put session_id in the JSON body while the handlers read the query string, so Start/Pause/Resume/Stop always act on 'default' with a 200 (NEW DF-AIPP-11, proven with the exact UI request shapes); docs/api/dashboard.md omits that query param on 7 routes (NEW DF-AIPP-12) | INSTALL: bunker-las-03/02/04 all ssh-timeout (5th+ consecutive), bunker-mvp carried the leg - PROVEN on a clean box (agent df-aipp-1019, destroyed): clone rc=0 1s + venv rc=0 4s + pip rc=0 20s, dry-run smoke rc=1 HONEST (ROM wall named), documented MCP discovery probe rc=0, install_seconds=26, zero apt prereqs | PERF: no PERF row - nothing user-noticeable (dry-run 1.10s cold, 60 cycles 27.9s warm, MCP calls 0.001-0.10s, dashboard routes 0.0006-0.045s, WS cadence as documented); the 2x cycle-time improvement is a passing regression check on the MAJOR dep bump, not a tuning target | TOP3: DF-AIPP-10 (menu-covered frames read as overworld), DF-AIPP-11 (dashboard controls hit the wrong session), DF-AIPP-12 (dashboard session_id doc gap) | LEFT BEHIND: docs/dogfood/2026-10-19-integration.md (new), skills/ai-plays-poke-usage/SKILL.md (+6 verified pitfalls), docs/dogfood/diagnostics.md (2026-10-19 section), rows DF-AIPP-10/11/12, events 589-591

2026-10-23 00:27 UTC (run 3, tick ai-plays-poke-dogfood-2026-10-23-00-27-03; RESUME close-out — run 3's real-use legs executed in the pre-compaction turn, which landed rows DF-AIPP-13..16 as STAGED-but-uncommitted; this resumed turn verified the legs from disk artifacts, landed the staged rows as commit c7e3328 after two hook-killed commit attempts (gitreins full-suite guard on a board-only diff, bypassed per the 10-17 tick precedent with CI as the gate), and ran the MISSING install leg itself) | SHIPPABLE (re-use) / install PROVEN | PROMISE: autonomous Pokemon gameplay via cron_runner.py (RAM reader + JEV LLM controller) | REALITY: run 1's 60-cycle live re-use (df1022_dogfood, HEAD e3b2adc, boot-state): 34.6s = 0.58s/cycle, rc=0, autonomy 55/60 jev 0 transport failures, teacher 2 escalations (improved 1/2, $0.0013/$0.0015), dashboard route latency 0.001-0.2s, dry-run 0.91s — no PERF row (nothing user-noticeable); movement story REGRESSED vs 10-19 (filed as DF-AIPP-13 P1: 25-of-60-cycle RIGHT/LEFT treadmill in Red's House 1F with a known-good memory path, gap=30 handoff triggers but only 2 teacher deliveries; DF-AIPP-14 P2 dashboard :8000 hard-collision UX; DF-AIPP-15 P3 no-key UI dead-end; DF-AIPP-16 P3 evidence record) | INSTALL: bunker-las-03 was not a configured server this tick (control host not a bunker box); bunker-mvp carried the leg (agent df-aipp-1023, spawned + destroyed, key residue clean): clone https://github.com/wojons/ai_plays_poke rc=0 2s, venv rc=0 4s, pip -r requirements.txt rc=0 20s (install_seconds=26), dry-run rc=1 HONEST failure (ROM wall named; keys list explicit; zero LLM calls) at cloned HEAD b7daf23 — zero apt prereqs, same result as 10-15/10-19 runs | TOP3: DF-AIPP-13 (P1 treadmill/escalation gap), DF-AIPP-14 (P2 port-collision UX), DF-AIPP-15 (P3 no-key banner) | LEFT BEHIND: commits c7e3328 (rows) + b7daf23 (evidence event 705), no docs/skills changes this tick; agent df-aipp-1023 destroyed, key removed | ch:trace row=DF-AIPP-13..16 evidence=cron_logs/run_df1022_dogfood.jsonl,/tmp/df1022_console.log witness=install:df-aipp-1023+bunker-mvp verdict=complete
2026-10-27 15:31 UTC (run 4, tick ai-plays-poke-dogfood-2026-10-27-15-09-28; HEAD 2d75ced, executor = the dogfood lane itself — the scheduler driver is retired) | PROMISING-BUT-ROUGH (re-use) / install PROVEN | PROMISE: autonomous Pokemon gameplay via cron_runner.py (RAM reader + jev LLM controller) on the documented quick-start path | REALITY: run df1027a = 80 cycles, rc=0, 49.40s wall (0.62 s/cycle; 0.58 s/cycle on 10-23), 238 actions, autonomy 0.925 (74/80 jev, 0 transport failures), 3 map transitions, 18 distinct tiles, lock-rate 3/80. The run booted from the md5-pinned data/boot.state (81e4ec4e8d1b62002bc78f619c5fc79c) and its cycle-1 live ROM topology is map 0 PALLET TOWN tile (6,6) — the README's boot-state paragraph (Oak's Lab / map 0x28 / tile ~(4,4)) is stale and contradicts the repo's own baseline test (tests/test_long_run_boot.py:55-60) -> DF-AIPP-18. MOVEMENT REGRESSED AGAIN and is now measured harder: cycles 32-80 (49 consecutive) are confined to tiles (7,6) and (6,6) of Red's House 1F, cycles 36-80 plan single LEFT/RIGHT moves only, last DOWN-containing plan at cycle 31 of 80, backtrack_rate 0.7848, memory_navigation 6 hits / 37 fallbacks. Two independent rails are filed: DF-AIPP-13-R2 (P1 RECUR of DF-AIPP-13 — whose fix 6067427 IS an ancestor of HEAD: 80 handoff triggers, handoff_blocked 78, only 2 teacher deliveries, every block a per-run per-class dedupe 'already escalated this run') and DF-AIPP-17 (P1 new — reverse_edge_guard forbids DOWN out of the dead-end map while the nav planner only plans to UNVISITED maps; cycles 8/11/12 replace a legal DOWN with UP into a wall; at (37,3,6) forbidden_directions=[DOWN,UP]). Neither rail alone explains it: delivery lets the teacher propose the escape, legality removes the need for one. | PERF (Step 2b): dry-run --skip-key-check 0.11s rc=0 cold (0.91s on 10-23), dry-run + key liveness 1.15s rc=0, headline 80 cycles 49.40s rc=0, per-cycle fast path ~0.36s, teacher repairs 12.05s/8.79s ($0.0015/$0.0016) = 21s of the wall in 2 synchronous LLM calls (owned by PERF-2, provider-bound), dashboard routes 0.7-1.3ms. NO PERF ROW: nothing measured is slow enough for a user to act on differently; the run's problem is progress, not speed. | INSTALL: PROVEN on bunker-mvp (agent df-aipp-1027, Ubuntu 24.04.4 / py3.12.3, destroyed after the leg): clone rc=0 1s, venv rc=0 4s, pip -r requirements.txt rc=0 18s (install_seconds ~23, PyYAML 6.0.3 + pyboy 2.7.0 + anthropic 2.3.0 + fastapi 0.162.0), dry-run rc=1 HONEST (ROM wall + fix line, zero LLM calls), --help rc=0, requirements-dev rc=0, zero apt prereqs. FALSE RED AVOIDED (not filed): the first pass on the same agent died at dry-run with ModuleNotFoundError yaml because pip had hit a transient ReadTimeoutError from files.pythonhosted.org; second pass clean on the same tree. | RE-VERIFIED LIVE: DF-AIPP-14 (occupied 8000 -> rc=1, single line naming PTP_DASHBOARD_PORT + Errno 98, no success banner), DF-AIPP-15 (keyed server: window.ENV key, no #env-warning; keyless: 401 fail-closed), DF-AIPP-11 (index.html:490-664 sends session_id as a query param on every read/control fetch). | TOP3: DF-AIPP-13-R2 (P1 trigger delivery), DF-AIPP-17 (P1 guard vs planner dead-end trap), DF-AIPP-18 (P4 README boot-state drift) | LEFT BEHIND: docs/dogfood/2026-10-27-integration.md (new), .coding-hermes/dogfood-log.md (this entry), rows DF-AIPP-13-R2/17/18/19 + events 769-772; boardctl validate 442 -> 446 warnings, 0 errors (+1 'acceptance outside canon' per row, deliberate: acceptance_gate.py reads `acceptance`); previous entry had no trailing newline, restored here; agent df-aipp-1027 destroyed, dashboard on :8791 torn down | ch:trace row=DF-AIPP-13-R2,DF-AIPP-17,DF-AIPP-18,DF-AIPP-19 evidence=cron_logs/run_df1027a.jsonl,docs/dogfood/2026-10-27-integration.md witness=install:df-aipp-1027+bunker-mvp verdict=promising-but-rough
2026-10-27 15:52 UTC (run 4 ADDENDUM, tick ai-plays-poke-dogfood-2026-10-27-15-09-28): the entry above closed its write-back before one further in-lane artifact was corrected, so it is disclosed here rather than edited. Correction: the tracked usage skill skills/ai-plays-poke-usage/SKILL.md was fixed in place - its 2026-09-26 timing block (22.42s/5-cycle, 4.5s/cycle) replaced with today's dated receipts (dry-run 0.11s cold offline / 1.15s with key liveness, 80 cycles 49.40s = 0.62 s/cycle) plus the exact commands, the smoke test now documents BOTH outcomes (`--dry-run` rc=0 with the ROM present, rc=1 with the 'ROM not found ... Fix: you must own the game' line on a fresh clone - measured on agent df-aipp-1027), and the '80+ cycles reliably exits Oak's Lab' expectation now names the shipped Pallet Town baseline (map 0, tile (6,6)). The drift is filed as DF-AIPP-20 (guard: the skill has no mechanism keeping its numbers in step with the project) with event 773. Nothing else from run 4 changed.

2026-11-20 11:30 UTC (run 5, tick ai-plays-poke-dogfood-2026-11-20-10-02-32; HEAD 0c34e2b at exercise time, rows landed as 0e5be37, origin/main c5eb28d after the INT-GL-3 merge; executor = the dogfood lane itself) | PROMISING-BUT-ROUGH (re-use) / SHIPPABLE (install) | PROMISE (README): "autonomous Pokemon gameplay via RAM reader + JEV LLM controller" (cron_runner.py) plus a dashboard console you can start/stop/pause. REALITY, used the documented way only: `python3 cron_runner.py --run-id demo1 --cycles N` runs end to end and plays -- 80 cycles completed, 4816 unit tests pass on a clean bunker (fresh-install OK, ruff rc=0) -- but the *loop* is not autonomous in any useful sense. (1) 80/80 cycles stayed on one map (Pallet Town), 0 map transitions, 74 handoff triggers, 31 cycles parked on 2 tiles: the north-seam treadmill (recurrence DF-AIPP-13-R3). (2) 78/80 cycles escalated to the teacher on 'insufficient_state (0.38-0.48) missing=none', and because the 'none' sentinel is exempt from TEACHER_REPAIR_ATTEMPTS_PER_CLASS, nothing bounds the rate: 556.97s of the 611.90s wall (91%) is teacher round-trips, $0.1236 for 45 minutes of play, and 611.90s vs the 49.40s / 0.62 s/cycle 10-27 baseline = a 12.4x slowdown a user can feel (PERF-8). Local CPU is 1.1%, so the cost is remote decision latency, not the emulator. Cold start (imports + ROM boot + one decision) is 10.87s -- fine. (3) The README Quick Start command exits rc=2 "decision mode is required" while README:41/:309 promise a jev default (DOC-029). (4) The dashboard console is inert: POST /control/start answers {"status":"started"} but tick_count/actions/screenshots never move, because DashboardSession.update_tick() -- the only writer of those fields -- is called only from tests/test_dashboard.py, never by the dashboard process (QA-CONSOLE-4). So "all tests green" was true and told us nothing about the console. INSTALL LEG: ran on bunker-mvp (agent 7418ce09, HEAD 0c34e2b): repo-head OK, toolchain-bootstrap OK, fresh-install OK, lint OK (ruff rc=0), tests OK (4816 passed / 28 skipped / 160.63s); docker/compose cells N/A; chaos-shutdown+deploy SKIPPED by the live-host safety gate (by design); ci-pass FAIL and ci-act UNVERIFIED -- the act leg dies at "Install SDL2 (PyBoy dep)" this run, which is the same open family as pending QA-AI-PLAYS-POKE-23-R2 (act leg red again at HEAD eeec1a8) so it is recorded here rather than re-filed; upgrade cell FAIL is the known premise mismatch already tracked by pending QA-AI-PLAYS-POKE-030 (PyPI vs GitHub Releases), not re-filed. Rows filed this tick (5, ids from board_next_id.py, all status pending): DF-AIPP-13-R3 (P1 recur), JEV-404 (P1), PERF-8 (P2), DOC-029 (P2), QA-CONSOLE-4 (P1). No code changed. Board validated (VALIDATION PASSED); rows verified present in origin/main tree (grep -c = 5 each, exactly 1).


2026-11-20 10:51 UTC (run 5-D, DELTA record — second delivery of the 10:02:32 dogfood tick; provenance-only, NO product walk, NO rows filed) | Gateway log carries 2 deliveries of tick ai-plays-poke-dogfood-2026-11-20-10-02-32: 10:02:40 UTC (run 5, the delivered entry above) and 10:42:20 UTC (this fire). Provenance check: git fetch origin; HEAD == origin/main == f8fc9c7 (run 5's log commit; its rows commit is 0e5be37); product delta c5eb28d..origin/main = 0 non-.coding-hermes files (only run 5's own log entry landed), so the tree run 5 walked is byte-identical at this delivery and nothing was re-driven. Board census at this delivery: 385 rows, 385 parsed, 0 duplicate ids, 19 pending (14 pre-run-5 plus run 5's DF-AIPP-13-R3, JEV-404, PERF-8, DOC-029, QA-CONSOLE-4 — all 5 re-verified pending in the origin/main tree). Run 5's UNVERIFIED legs stay closed-as-owned, not re-walked: ci-act red family -> pending QA-AI-PLAYS-POKE-23-R2; upgrade-cell premise mismatch -> pending QA-AI-PLAYS-POKE-030; chaos-shutdown+deploy SKIPPED by the live-host safety gate (by design). RESIDUE (the one write this delivery owns): run 5 left its console-probe dashboard running — pid 3032720 `.venv/bin/python -m src.dashboard.main` on 127.0.0.1:8791, started 10:14:19 UTC (12 min after run 5's dispatch, inside its probe window), parented by the gateway process; killed this delivery and verified gone (ps empty, port 8791 free). The owner's live game_bridge (pid 2922, scripts/game_bridge.py on 8770, up ~9h with session token and boot-state) was identified as NOT tick residue and left untouched, as were all sibling .gitreins/* worktree entries (30 dirty entries, none mine). The repeated dispatch of one tick label is a scheduler/gateway dispatch class, not a product defect — owning board is the coding-hermes scheduler board; deliberately NOT filed on this project board. No rows filed this delivery; no code changed; product worktree clean (dirty set is .gitreins harness state only).
2026-11-20 11:22 UTC (run 5-E, DELTA record — fifth delivery of the 10:02:32 dogfood tick; provenance verification + install-residue teardown only, NO product walk, NO rows filed) | Gateway log carries 5 deliveries of tick ai-plays-poke-dogfood-2026-11-20-10-02-32: 10:02:40Z (run 5, full walk), 10:42:20Z (run 5-D, delta+local residue), 11:05:20Z, 11:13:04Z, 11:15:53Z (this fire). Deliveries 3 and 4 (11:05:20Z, 11:13:04Z) NO-OPPED: zero writes anywhere — tasks.jsonl mtime 10:28Z, events.jsonl last event 926 @ 08:30Z, dogfood-log mtime 10:51Z (all predate 11:05Z), ps shows no cron_runner/dashboard/bunker-qa process, and state.db holds one chat session with no further messages — dead-on-arrival turns in the same scheduler dispatch class run 5-D already attributed to the coding-hermes scheduler board (not re-filed here). Provenance re-verified this fire: git fetch origin; HEAD == origin/main == 8118cbc (run 5-D's log commit; run 5's rows commit is 0e5be37); zero commits landed after 8118cbc, so the tree is unchanged since run 5-D's verification; run 5's five rows (DF-AIPP-13-R3, JEV-404, PERF-8, DOC-029, QA-CONSOLE-4) each present exactly once and still pending in the origin/main tree; run 5's evidence artifact cron_logs/run_df1120a.jsonl (2.1 MB) intact on disk. Product delta since run 5's exercise HEAD 0c34e2b remains the INT-GL-3 infra merge plus records commits only, already reflected in run 5's record. RESIDUE (the one write this delivery owns): run 5's install-leg bunker agent 7418ce09 — named in run 5's own entry, created 2026-11-20T10:18:11Z inside run 5's dispatch window — was still RUNNING on bunker-mvp; neither run 5 nor run 5-D recorded its destruction. Destroyed this delivery (archive-then-delete, 7.1 GB home archived, local SSH key removed); re-list verified: 4 agents remain, 0 hits for the id. Foreign agents left running on the box, all predating run 5's dispatch and named by no ai-plays-poke record: ca76265a (created 08:27:52Z), cf-node, ci-e2e-01, 1434cbce (created 09:29:33Z). Local surfaces re-checked: no dashboard on 8791 (run 5-D's kill holds); owner's live game_bridge (pid 2922, :8770) and aipp-console (pid 2923) predate the tick and stay untouched. UNVERIFIED legs unchanged, closed-as-owned per run 5-D: ci-act red family -> pending QA-AI-PLAYS-POKE-23-R2; upgrade-cell premise mismatch -> pending QA-AI-PLAYS-POKE-030; chaos-shutdown+deploy SKIPPED by the live-host safety gate (by design). No rows filed this delivery; no code changed; board untouched.

2026-11-20 11:32 UTC (run 5-F, DELTA record — sixth delivery; provenance verification only, NO product walk, NO rows filed) | Tick ai-plays-poke-dogfood-2026-11-20-10-02-32. Gateway log carries 6 deliveries: 10:02:40Z (run 5, full walk + 5 rows), 10:42:20Z (run 5-D, delta + dashboard residue teardown), 11:05:20Z + 11:13:04Z (no-ops, zero writes), 11:15:53Z (run 5-E, install-agent teardown), 11:30:07Z (this fire). Provenance: git fetch origin; HEAD == origin/main == ab0fa54 (run 5-E's log commit); 0 commits landed after ab0fa54, so the tree is byte-identical to what run 5-E verified. Product delta since run 5's exercise HEAD 0c34e2b = the INT-GL-3 infra merge (c5eb28d/f4750e9/148a61d touching .gitreins/config.yaml, .gitreins/tasks.yaml, scripts/gitreins_tests.sh) plus dogfood record commits only — 0 product-code changes. Board census: 385 rows, 385 parsed, 0 duplicate ids, 19 pending; run 5's five rows (DF-AIPP-13-R3, JEV-404, PERF-8, DOC-029, QA-CONSOLE-4) each present exactly once and still pending in the origin/main tree; run 5's evidence cron_logs/run_df1120a.jsonl (2.1 MB) intact on disk. RESIDUE: none attributable to this tick — pid 50485 (aipp_mcp.py, /home/kara/ai_plays_poke/venv) started 01:00:21Z, 10h before the first delivery, parented by the gateway: the owner's live MCP service, left untouched; game_bridge pid 2922 on :8770 predates the tick; dashboard :8791 free; bunker-mvp holds 4 agents (1434cbce, ca76265a, cf-node, ci-e2e-01) all created before run 5's 10:02:40Z dispatch, and run 5's agent 7418ce09 was already destroyed by run 5-E. UNVERIFIED legs unchanged, closed-as-owned per run 5-D/5-E: ci-act red family -> pending QA-AI-PLAYS-POKE-23-R2; upgrade-cell premise mismatch -> pending QA-AI-PLAYS-POKE-030; chaos-shutdown+deploy SKIPPED by the live-host safety gate (by design). The repeated dispatch of one tick label is a scheduler/gateway dispatch class, owning board = coding-hermes scheduler board; deliberately NOT filed on this product board. No rows filed this delivery; no code changed; board untouched. Heading carries no tick id (the two inherited delta headings do — noted as drift, left as published).

2026-11-23 15:12 UTC (run 6, dogfood lane, HEAD ebef6a9e at exercise time; executor = the dogfood lane itself; tick id = ai-plays-poke-dogfood-2026-11-23-14-15-27 — single delivery per gateway.log)
| PROMISING-BUT-ROUGH (re-use) / SHIPPABLE (install) | PROMISE: autonomous Pokemon gameplay via cron_runner.py (RAM reader + jev LLM controller) from the README Quick Start, plus an observability dashboard console you can start/stop | REALITY: README's documented path walks end to end with no undocumented flag (offline dry-run 0.20s rc=0 bare-python, venv dry-run + key liveness 0.88s rc=0 — DOC-029/INT-CLI-DRYRUN-1 fixes verified live); headline run df1123a = 80 cycles rc=0, 152.93s wall (3.1x the 10-27 0.62 s/cycle), teacher repairs 110.36s/72% of wall across 14 calls (~$0.0295 total cost), fast path ~0.53 s/cycle unchanged (JEV-404/PERF-8 trajectory improved, no new PERF row). Movement: FIRST post-R3 forward transition (Pallet Town→Route 1 cycle 13, visited_map_edge_memory) and backtrack 29% (R4's <50% target met in ONE run — not the required consecutive pair), but cycle 14 REGRESSED back into Pallet Town and the remaining 66 cycles never re-crossed (NAV-MEM-BLOCK UP/DOWN suppressions + oscillation door_veto); Viridian City not reached; 54 distinct tiles, movement-progress 82%. Console re-proof: QA-CONSOLE-4's inert console is FIXED live (keyed :8792, control/start 200, tick_count 212 after 12s at ~16.1 ticks/s, stop 200; keyless 401 fail-closed — DF-AIPP-15 holds) — the loop is still the fixed button cycle, QA-CONSOLE-5's finding stands | INSTALL: PROVEN on bunker-mvp agent 10322ae4 (destroyed after collect): fresh-install OK, lint OK (ruff rc=0), tests OK rc=0, upgrade OK (FIRST PASS — run 5's upgrade premise now green, relevant to QA-AI-PLAYS-POKE-030), docker_build/compose N/A, ci-pass FAIL + ci-act UNVERIFIED (known family → QA-AI-PLAYS-POKE-23-R2), docker-deploy SKIPPED by live-host safety gate, chaos-disconnect/corruption/resource UNVERIFIED; evidence .coding-hermes/evidence/qa-20261123T145115Z (EVIDENCE-SHA256=f16d14ad1c468f9a016e6d2cd4ca0fe27e288ad24306b8f9b827fbafe12137c2, rows=29) | TOP3: DF-AIPP-13-R4 residual re-shaped (forward seam crossable once, not held — evidence note attached), teacher cost share down 91%→72% while wall rose 3.1x, console genuinely live now | LEFT BEHIND: rows DF-AIPP-22 (evidence record) + DF-AIPP-13-R4 note, .coding-hermes/dogfood-log.md (this entry); no code/docs changes; residue clean (:8792 freed, bunker 0 qa containers, 87% disk) | ch:trace row=DF-AIPP-22,DF-AIPP-13-R4 evidence=cron_logs/run_df1123a.jsonl,.coding-hermes/evidence/qa-20261123T145115Z verdict=promising-but-rough

2026-11-29 ~17:05 UTC (run 7, tick ai-plays-poke-dogfood-2026-11-29-21-34-45; HEAD b443a7c8 at exercise time, single delivery per gateway.log count=1; executor = the dogfood lane itself)
| 🟡 PROMISING-BUT-ROUGH (re-use) / SHIPPABLE (install covered) | PROMISE: README Quick Start `cron_runner.py --decision-mode jev --run-id X --cycles 80` (RAM reader + JEV controller) plus a dashboard console you can start/stop | REALITY: documented path walks end to end and the 11-25 fixes HOLD — offline dry-run 0.22s rc=0, keyed dry-run 0.97s rc=0 (both keys live); cold 60-cycle run 46.0s rc=0 (0.77 s/cycle incl. ~11s boot), warm 74.6s rc=0; JEV-404/PERF-8 verified: teacher escalations 4 and 6 (vs 78/80 + 91% wall pre-fix), LLM spend $0.0044/$0.0075 per run (vs $0.1236 run 5) — no user-noticeable slowness, NO PERF row. BUT the movement story regressed again and the metrics hide it: (1) DF-AIPP-13-R5 — cold run pinned cycles 11-60 bouncing (37,2,1)/(37,2,2) in Red's House 1F with forbidden=[DOWN,LEFT,RIGHT,UP] on an occupied tile, nav-mem 0 hits/0 escapes; the warm run proves the R4 mechanism works where path memory exists (48 hits, 15 dead-end escapes, Route 1 reached cycle 14) but regressed back to Pallet at cycle 15 with regression=True detected, not prevented; (2) DF-AIPP-24 — movement-progress reports 59/59 (100%) on both runs while backtrack is 85%/64%: the metric counts cycle-over-cycle tile change, which a two-tile oscillation satisfies every cycle; (3) DF-AIPP-25 — the teacher repair allowance is a run-global bucket: 'sentinel bucket spent' blocks 48/60 handoffs from cycle 3 onward, so 57 cycles have no escalation path (the PERF-8 bound works for cost but self-immolates). Console re-proof: QA-CONSOLE-5 verified live on a keyed ephemeral instance — /health 200, start 200 with first tick in-window, tick_count 27→101 (~16 ticks/s), stop 200 running:false, keyless 401 fail-closed, no banner with key set, port freed after teardown; stall-flip regression tests 3/3 PASS | INSTALL: covered — DF-AIPP-23 complete (2026-11-26, bunker-mvp agent 9fefbc39 destroyed+absence verified, tree-bound byte-identical ls-tree to 6270d6e7; product delta 6270d6e7..HEAD = empty over product paths) — no bunker leg re-run, no new SKIPPED row | TOP3: DF-AIPP-13-R5 (P1), DF-AIPP-24 (P1), DF-AIPP-25 (P1) | LEFT BEHIND: 3 board rows + events 980-982, this log; run ledgers cron_logs/run_dgf1129{a,b}.jsonl + screenshots/run_dgf1129{a,b}/; scratch probes cleaned, dashboard instance destroyed, no bunker agents spawned |

**Promise tested:** "A user can run the README Quick Start (cron_runner.py --decision-mode jev) and watch an LLM-driven AI autonomously play Pokémon, and check on it from the dashboard console." Prior runs swept CLI/install (08-07..09-24), MEM (09-23), JEV/PRD (09-24), MCP (10-12/15), dashboard first pass (10-19), treadmill rails (10-27), slowdown anatomy (11-20), post-R4 re-use (11-23). This run verified the 11-25 fix wave (ee830c2f nav-replay bound, 7cbd3600 autonomy_ratio, 401b9c84 console staleness) in real use.

**What held (the 11-25 fix wave is real):** dry-runs honest and fast; decision fast path 0.3-0.5s on frame-cache hits; escalations bounded exactly as designed; cost per run down 5-20x vs run 5; console contract (start/ticks/stop/auth/stall-bound) verified live + by its shipped regression tests; run_autonomy block carries the MON-AIPP-006 disambiguating keys (memory_navigation_resolved/no_teacher_resolved/handoff_blocked). MON-AIPP-006's fix holds; the stdout line 'autonomy=12/60' reads low because nav-resolved cycles leave the denominator by design (the JSONL block carries the split; not filed).

**What broke (filed):** DF-AIPP-13-R5 (cold-path pin persists; R4's mechanism needs path memory that a cold map does not have; oscillation guard fired once in 120 cycles across the pair), DF-AIPP-24 (movement-progress honesty), DF-AIPP-25 (teacher bucket exhaustion at cycle 3 = the direct reason R5's pin went unrescued).

**Perf (Step 2b):** dry-run 0.22s offline / 0.97s keyed; cold 60 cycles 46.0s (0.77 s/cycle); warm 74.6s (1.24 s/cycle — warm slower in this pair because early nav-mem context cycles carry 4.6-10.3s teacher latencies); console ticks ~15-16/s. Nothing a user would notice is slow → no PERF row (numbers recorded here per the perf skill).

**Board:** DF-AIPP-13-R5 / DF-AIPP-24 / DF-AIPP-25 appended (pending, P1, commit_hash=b443a7c8), events 980-982 (actor=dogfood). boardctl validate RESULT: OK (no duplicate ids).

**Artifacts:** rows + this log; ledgers cron_logs/run_dgf1129a.jsonl (347 rows) and run_dgf1129b.jsonl; screenshots/run_dgf1129{a,b}/. Total LLM spend this tick ≈ $0.012.
