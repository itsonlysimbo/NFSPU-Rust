# Work board

The one place any agent (Claude, OpenCode, Codex, Cursor, ...) looks to see what is being worked
on, by whom, and exactly where it stopped. Read `AGENTS.md` first, then this file.

**Rules (short form; full rules in `AGENTS.md`, "Hand-offs"):**
- Claim a task by putting your agent name and branch in its row *before* you start.
- Every task has a **Next step** line: one concrete action the next agent can start on cold.
  Update it each time you commit, and always before you stop.
- Commit work in progress to the task's branch (`WIP: ...` messages are fine). Never end a
  session with uncommitted work.
- When a task is merged, move it to **Done** with the merge commit.
- **Tier** says how strong a model the task needs (see the bottom of this file).

## Active

| Task | Tier | Agent | Branch | State | Next step | Done when |
|---|---|---|---|---|---|---|
| (none) | | | | | | |

## Up next (unclaimed)
Highest first. The coordinator hands these to finished sessions automatically (AGENTS.md, "Auto-continue").

| Task | Tier | Notes |
|---|---|---|
| Oracle retail capture: record reference traces from retail in a copy of the install | Strong | Claude (oracle-capture-3) branch claude/oracle-capture-3 (continues -2), started 2026-10-27; builds on 60a5461. Mission car decoded (stock Boxster); cases use it, but the sim is ~11% slower than retail so they stay pending: next find why (physics). *oracle* task. Stop and ask if it needs an unsigned tool or patch. `docs/ORACLE.md` |
| Keep `docs/progress.md` current and rerun the progress tool | Light | After each merge. Last done 2026-11-02 (claude/progress-upkeep-2): career rows (evolution, factory, shops, save profiles) |
| Menu button light, cockpit hands, pause menu: confirm by playtest | User | `docs/PLAYTEST.md` |

## Done (recent)

| Task | Merged as |
|---|---|
| VictoryRoom prize-car screen: room, prize car, decline/practice run/info | merged 2026-12-10 (claude/victory-room cd82070); seen on screen headless, buttons not clicked in the window |
| Career run-through: Evolution 1950-2000 headless | merged 2026-11-02 (aac3643) |
| Career slice 3: footage comparison, test drive, era change message | merged (claude/career-footage-0cff4a d6be1df) |
| Career 3+4 slice 2: buy/sell, used lot, parts, paint shop | merged (claude/dazzling-bun-be66c4 b5b5eed) |
| Cockpit hands colour + front wheel steer smoothing | merged (88c747b); forearm slab skinning still open |
| Car lamp glow + 'covered'; location header flags | merged (b8ff395) |
| Collision audit + stuck recovery | merged (4842af9) |
| Oracle retail capture (first traces) | merged (510e2bd); continues as oracle-capture-3 in Up next |
| Factory Driver: on-screen pass over all missions | merged 2026-11-02 (claude/factory-screen 9daf622) |
| Evolution career: bonus race offer and laps | merged 2026-11-02 (claude/evo-career-3 33f4b6b); VictoryRoom prize screen not built |
| Race number polish: 3D check, all body styles | merged 2026-11-02 (claude/evo-shops-5) |
| Evolution career: tournament car lists, routes, prizes, era bonus races | merged 2026-11-02 (81fd490, 8acf958, a027104) |
| Career shops 3: custom colour palette, advanced repair list, race-number decal | merged 2026-11-02 (claude/evo-shops-4) |
| Car setup screen: sliders, test drive, save/load/default | merged 2026-10-30 (1bdc6b9) |
| Career shops 2: repair, parts inventory, paint package/trims, sell-car offers | merged 2026-10-30 (evo-shops-2, -3) |
| Save profiles: tournament progress from retail .sav | merged 2026-10-30 (fea563b); see docs/provenance |
| Factory Driver: remaining race missions (17,19,22,28,30-33), banner and cones | merged 2026-10-30 d9ee559; headless judged, mission 19 seen on screen |
| Collision: close edge slivers and open edges | merged 2026-10-25; edge_walls.rs wall strips, audit OPEN ~8000 -> 430; residue: coastal slice fractions, industrial PINCH; not tested in game |
| Career: later eras, prize tables, era progression | merged 2026-10-25; car rules enforced at race start, era-by-era prize/opponent check; not tested in game |
| Evolution shops vs retail footage (part resale 80%; other gaps listed in career.md) | 108c4e1 |
| Save profiles: read retail .sav career progress | merged 2026-10-25; save_import.rs starts a career from retail year, cash, cars (read-only); tournament progress not decoded; not tested in game |
| Handling feel vs retail (engine and gearbox) | merged 2026-10-25, docs only: shift speeds, time in gear, rpm drops match the footage within reading error; no code change |
| Career: showcase and car compare with real data | merged 2026-10-25; car setup sliders, 3D showcase car, compare second combobox left |
| Factory Driver screens and live missions | merged 2026-10-25: missions 0, 1, 12 (promotion), 16 pass headless; banner and cones not seen on screen |
| Pursuit in the game window | merged 2026-10-25: cops, light bars, siren, HUD via NFSPU_PURSUIT=1; on-screen chase not seen, no menu button |
| Quick knockout headless check | merged 2026-10-24: circuit-only, race_drive fails clearly on roads |
| Factory Driver (logic, headless) | merged 2026-10-24: factory.rs, RACE_DRIVE_FACTORY=1 ALL OK; screens and live missions not built |
| Pursuit (headless) | merge a193fe0: cop.rs, pursuit.rs, RACE_DRIVE_PURSUIT; rule values are guesses (pursuit.md) |
| Oracle runner | merged 38aef6a: ORACLE PASS on 10 cases (6 format, 4 self-reference sim, not retail); ORACLE PASS is now a merge condition |
| Knockout + quick knockout modes | merge 5e69472 |
| Cloud: race sound channels (rain, wet road, opponent skids/hits, Doppler, commentator) | `1695259` |
| Cloud: opponents and autopilot pass and brake for traffic | `8edda25` |
| AI route choice at junctions (verified against `.jnc` on 7 tracks) | `8d39abc` |
| Car paint sun highlight and lamp glow | `845babe` |
| Côte d'Azur water, smooth cockpit wheel | `510f236` |
| Retail race summary panel after the finish | `a50c753` |
| Damage zones, roll-over reset, spring suspension, damage option | `42ab8d9` |
| Body lean over planted wheels + cockpit arms and turning steering wheel (2026-10-22 user ask) | `opencode/lean-cockpit` (branch; merged into master) |
| Cote d'Azur sea/water planes (`WATER_MID2` index-less triangles) | `opencode/lean-cockpit` (branch; merged into master) |
| Verified the three merged session branches: build, 336 tests, `race_drive` ALL OK | master `4c9109a` |
| In-race sound: engine, announcer, skids, ambience, wind | `fb5a9a5` (branch), wired to Options levels on master |
| Options > Audio sliders, saved to `settings/audio.txt` | `6259450` (branch) |
| Work board and hand-off rules | `52d4f1e` |
| Progress treemap tool and checklist | `5844a8d` |
| Empty effect meshes (slab allocator errors) | `a415ff7` |
| Sun flare hidden behind terrain | `2ec0561` |
| Retail gravity, landings, body lean, wet grip | `f6ecc30` |
| Car smooth shading, full paint list, custom colour | `cf2d8fe` |
| Menu transitions, hover animation, dropdown fix | `70cf5ea` |

## Tiers: which model for which work

| Tier | Use for | Examples here |
|---|---|---|
| **Strong** (Sonnet, high effort; coordinator only on Opus) | Reading the decomp and deciding what retail does; physics and AI behaviour; rendering design; anything new across several systems; merges with conflicts | Traffic, damage, in-race sound mixing, career modes, matching handling to retail |
| **Mid** (Sonnet) | Building a feature whose retail behaviour is already written down in `docs/provenance/`; front-end screens from known layouts; fixing a bug with a clear repro | Results screen, roof drawing, options pages, a crash with a log |
| **Light** (Haiku-class, or any cheap agent) | Mechanical work with a clear check: running the tests and `race_drive` and reporting; updating docs, tables and `docs/progress.md`; format dumps and audits with existing examples; tidying warnings; captures and log summaries | "Run `race_drive`, report failures", "rerun the progress tool", "add the new branch to Done" |

A light agent that finds the task needs judgement (a retail behaviour question, a design choice)
writes what it found into the task's **Next step** and stops rather than guessing.

## Active: BLOCKED: footage-car needs local video measurements (Claude, branch claude/footage-car-7859f5)
- Done: `LEAN_LOOK` 0.6 -> 1.0 (356 footage 6-10 deg roll in hard corners). Notes in physics.md 7c, car.md.
- BLOCKED: the GT1 lean, cockpit hand positions and camera position/FOV/lag were never measured (physics.md 7c and car.md say "not measured"), and the videos exist only on the user's PC. The cloud session (2026-10-23) changed no values because it had no numbers to work from. Rerun on this branch with NFSPU_GAME_DIR=/opt/nfs5: `cargo test --workspace` 364 passed, 0 failed; handling_check flat runs: 8 spins, 9 slides in 30 runs (tracks: 39 spins); `race_drive` ALL OK (P1, 02:08.35).
- **Next step (local, needs the video):** from `C:\Users\CB\Videos\2026-10-23 11-00-02.mp4` measure GT1 roll/pitch (chase from ~2:20), cockpit hand pixels and forearm angle, and per-view car width in frame plus steer-to-follow lag. Then change `chase_cam.rs` and the `main.rs` arm skinning. Note: hands come from the model's own LeftHand/RightHand meshes (main.rs ~1235), so retail placement may already match.
