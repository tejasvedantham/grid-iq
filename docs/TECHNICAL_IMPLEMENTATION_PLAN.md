# grid-iq | Technical implementation plan

**Companion to the [product requirements](./PRD.md) · Local NFL film analysis · December 12, 2026**

This is a build specification for an implementing agent. The repository starts with documentation. Paths, commands, API routes and schemas below are proposed contracts to create. The reference checks were calculated from source data outside the repository. No application, model weights, film or licensed data are assumed to be present.

## 1. How to execute the plan

Read the PRD first. Work by dependency and verify each phase before relying on its outputs. Record commands run, fixture versions, observed results, failures and skipped checks. Keep the smallest independently testable change for each capability. A missing external dataset or API key should block only the checks that require it. Keep offline tests runnable with deterministic synthetic inputs.

| Phase | Prerequisites | Outcome | PRD coverage |
|---|---|---|---|
| 0 | Clean checkout | Reproducible local project and tests | OPS-1–3 |
| 1 | 0 | Licensed demo, indexes, reference tracking and comparison data | LIB-1, LIB-4, O2, O12, O14 |
| 2 | 1 or its synthetic contract fixtures | Top-down replay and player telemetry | FILM-1–5, O4, O6, D7 |
| 3 | 0 | MP4 jobs, YouTube references and accurate media clock | LIB-2–3, FILM-1 |
| 4 | 2 and 3 | Video tracks, projection and alignment | LIB-5, FILM-1–4 |
| 5 | 1 and 2, then 4 for video estimates | Two-sided analysis, tactical overlays and grading | O1–2, O4, O6, O12, O14, D1, D3–4, D6–7, D14, COACH-1–3, COACH-5 |
| 6 | 3–5 | Local questions, optional Astra video/chat and visual suggestions | COACH-1–5, FILM-5, OPS-1–3 |
| 7 | 1–6 | End-to-end evaluation with explicit limitations | All required behaviors |

Run reference reconstruction and video extraction as independent efforts. They meet at the time and field coordinate contracts. Keep predictions separate from evaluation truth even when the application has both sources.

## 2. System design

### Proposed repository layout

```text
docs/                           Product and technical documentation
apps/web/                       Angular desktop film room, Canvas renderer
apps/api/grid_iq/               FastAPI routes, settings, SQLite migrations, job control
packages/engine/grid_iq_engine/ Python ingestion, timelines, vision, metrics, coaching
tests/fixtures/                 Synthetic examples and source manifests only
tests/integration/              Cross-module and persistence checks
tests/e2e/                      Browser tests and visual baselines
scripts/                        Bootstrap, imports, local launch, evaluations
```

Use Angular and TypeScript with a native HTML video element, Canvas 2D, accessible DOM controls and a single playback state. Start with Canvas to avoid a second rendering framework. Keep the renderer behind a field-to-screen interface. Render at display refresh rate, independent of framework rerenders and analysis frame rate.

Use Python, FastAPI and Pydantic for validation, a separate local worker for FFmpeg, OpenCV and inference, and SQLite for durable jobs, metadata, notes and cost accounting. Use Parquet for immutable normalized samples and DuckDB for aggregate queries. Put local media, weights, research files and generated artifacts in a configurable ignored data root outside tracked source. No hosted service is required for the local path.

### Core records and invariants

| Record | Required fields and constraints |
|---|---|
| Source | ID, type, origin, retrieval time, SHA-256 when file-backed, rights, attribution, local-use, export and cloud-use permissions. Deny unknown permissions by default. |
| Play | Internal UUID, optional league game and play IDs as a unique pair, quarter, game clock, down, to-go, spot, offense, defense, direction, result, drive ID and source. Unknown fields are nullable. |
| Media | Source ID, content hash, duration, rotation, decoded dimensions, frame presentation timestamps, local handle or YouTube video ID. A remote reference is never a local path. |
| Alignment | Play, media, segment, snap presentation time, optional second anchors, residual error, validation status and method. A cut invalidates the preceding camera model. |
| Track | Play, origin, segment, local ID, team, optional verified athlete ID, jersey and position, identity confidence. Keep identity mappings separate from track IDs. |
| Sample | Track ID, presentation time when available, snap-relative time when available, box in source pixels, field position in yards when supported, visibility, confidence, calibration ID and error. |
| Analysis | Run ID, inputs, source hashes, pipeline/model versions, settings, status, timestamps, available capabilities and reasons for omissions. Runs are immutable after completion. |
| Evidence | Stable ID, run, source, player IDs, time interval or aggregate query, measurement, units, sample size and uncertainty. |
| Finding | Side, scope, kind, text, evidence IDs, confidence reason, assumptions, alternatives, suggested action and optional drawing ID. |
| Drawing | Play, anchor space, segment, time range, normalized image points or yard coordinates, author, style and version. |
| Usage | Unique request ID, reserved amount, provider usage, pricing version, settled cost and reconciliation state. |

**Clock.** Decode source presentation timestamps (PTS) in seconds relative to the first displayed frame. Set `t_snap = t_media − snap_pts` for a validated single-speed segment. Negative values are pre-snap. Use a segment-specific mapping for edited or retimed video only when independent anchors validate it. Keep the broadcast game clock as metadata. Handle variable frame rates using the actual PTS index.

**Field.** Use yards, x from the left goal line toward the right goal line, including end zones from −10 to 110. Define y from the top sideline down to 53⅓. Store source orientation and the reversible transform. Validate each provider’s axes and offsets against lines and direction before projection. Retain raw values privately. Rotate both axes for a canonical attacking view. Clamp the line to gain at the goal line. Fit the canvas by aspect ratio with equal yard scales. A screen resize must not change any stored distance.

**Provenance.** Every output identifies play log, reference tracking, video estimate, coach drawing or model hypothesis. Mark samples of unknown visibility as unknown. A provider’s track-level on-camera fraction does not establish visibility at a particular frame. Never join measurements from different plays, sources or clocks without an explicit mapping.

### Proposed local API

Prefix routes with `/api/v1`. Generate TypeScript types from the OpenAPI schema. Use stable errors with code, message, recoverability and optional job ID. Resolve artifacts by internal ID.

| Operation | Contract |
|---|---|
| `GET /plays` and `GET /plays/{id}` | Filter, paginate and return source availability, play context, supported capabilities and reasons for missing ones. |
| `POST /imports/mp4` and `POST /imports/youtube` | Accept a multipart file or a validated URL. Return 202 with job ID for analysis, or a playback-only library record. |
| `GET /jobs/{id}`, `POST /jobs/{id}/cancel` and `POST /jobs/{id}/retry` | Report current stage, progress and issue details. Reuse completed compatible artifacts on retry. |
| `GET /media/{id}` | Serve authorized local bytes with HTTP range support and correct content type. |
| `GET /plays/{id}/tracks` | Require an origin, support start and end times, and return timeline, identities, samples and quality flags. |
| `GET /plays/{id}/analysis` and `GET /comparisons` | Return versioned findings and evidence. Resolve aggregate filters from a typed allowlist. Provide a licensed export option. |
| `PUT /plays/{id}/drawings` | Validate points, anchor space and revision. Reject stale writes with 409. |
| `POST /plays/{id}/questions` | Accept side, question, active run, selected track, time and permitted mode. Return an answer with evidence and allowlisted UI actions. |
| `GET /usage` and `DELETE /imports/{id}` | Expose budget state. Delete owned originals, derived files, answers and indexes, preserving shared source files still in use. |

## 3. Phased implementation

### Phase 0 — Local foundation and contracts

1. Pin compatible Node, Angular, Python and FFmpeg versions in the checkout. Commit dependency lockfiles. Use a root Python workspace with uv and a locked npm install for the web app. Verify FFmpeg, ffprobe and the selected decoder on macOS. Provide a CPU execution path.
2. Create the modules above, configuration validation, schema migrations, health endpoint and a local launch command. Bind to loopback. Serve UI and API through a same-origin development proxy. Limit allowed origins and hosts, validate mutating requests and avoid logging keys, prompts or raw frames.
3. Add synthetic fixtures for a straight-line run, crossing receivers, a disappearing player, a mirrored field, a cropped view, a camera cut and a known variable-frame-rate clip. Keep reference and predicted paths in separate fixture namespaces.
4. Implement a persistent queue with `queued → running → ready | partial | failed | cancelled`. Use leases and atomic file promotion. Recover expired jobs after restart. Key reuse by content, pipeline version, settings, model and source permissions.

**Tests and exit.** Bootstrap from a clean checkout. Start with no key and egress disabled after setup. Check health, reload migrations twice, enqueue duplicate work concurrently, interrupt a running worker and restart. Assert one committed output, no orphaned temporary file, no cloud request and a visible recoverable state. Verify a permission change invalidates cached eligibility.

### Phase 1 — Sources, research library and baselines

#### Source manifest

Keep a manifest of retrieval links, versions, hashes and terms. Supply a setup command that prepares allowed assets and verifies checksums. Support an offline directory of already authorized files. Never require the author’s home directory or the earlier prototype.

| Source | Use and restrictions |
|---|---|
| [nflverse play-by-play](https://github.com/nflverse/nflverse-data/releases/tag/pbp) | Use the 2018 and 2020 seasonal CSV gzip files for indexes, results and comparisons. Retain [CC BY 4.0](https://github.com/nflverse/nflverse-data/blob/main/LICENSE.md) attribution, source links and transformation notes. |
| [StatsBomb NFL catalog](https://github.com/hudl/amf-open-data/blob/main/data/games.json) | Find the two game IDs below. Load permitted local high-frequency JSON gzip files for private research. Read the [public data agreement](https://github.com/hudl/amf-open-data/blob/main/LICENSE.pdf) before use. Keep raw tracks and restricted derivatives out of shared fixtures, exports and cloud inputs. Respect publication attribution and logo requirements. |
| [Buffalo–Chicago run by Ryan Dickey](https://commons.wikimedia.org/wiki/File:Devin_Singletary_touchdown_(51394753691).webm) | Preload the NFL sample from the authorized source during setup. Preserve [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) attribution, link and conversion notice. Derive a silent 720p, 30 fps MP4 for the demo. No college clip. |
| [Super Bowl LV](https://www.youtube.com/watch?v=arcwCWZBY8Q) and [Super Bowl LIII](https://www.youtube.com/watch?v=4kRSu_Eb4L4) | Store official viewing references with the correct game IDs. Do not download broadcast footage. |
| [NFL Helmet Assignment](https://www.kaggle.com/competitions/nfl-health-and-safety-helmet-assignment/data) and [Player Contact Detection](https://www.kaggle.com/competitions/nfl-player-contact-detection/data) | Candidate independent multi-view evaluation sources. Confirm access, allowed uses and alignment before use. Helmet labels cannot substitute for full-body boxes or foot positions. Do not assume commercial or cloud-processing rights. |

The [AFMOT research dataset](https://huggingface.co/datasets/rinost081/AFMOT) is gated and outside the NFL demo set. It is not a build dependency. No training or commercial transfer is implied by access to any source.

#### Import steps

1. Validate checksums, schema, team aliases, field units and sampling frequency. Quarantine mismatched files and explain how to reimport. Preserve complete play-by-play rows for possession analysis before filtering.
2. Select rows with `play_type` in `run, pass`, downs 1–4, and neither `qb_spike` nor `qb_kneel` set to 1. Keep sacks classified as the provider records them. Match `(game_id, play_id)` to `(nfl_game_id, gsis_play_id)` after lossless numeric ID normalization. Reject duplicate keys. Record exclusions and unmatched rows. Preserve a playable log-only index when tracking is absent.
3. Flatten `plays[].tracks[].steps[]` from StatsBomb. Use `time_since_snap` and `x, y` in yards. Do not substitute `ngs_x, ngs_y`. Preserve game direction and player IDs. Both source files declare 30 Hz. Check sample times for duplicates, non-finite values and gaps.
4. Compute conversions where `first_down == 1` or a nonempty `td_team` equals `posteam`. Use the same eligibility filters for team and league. Third-and-long means third down with at least seven yards to go. For the league filter to season 2020 and `season_type == REG`. Show counts alongside percentages.
5. Implement run/pass shares and defensive results allowed. For red-zone efficiency group full records by game, possession and drive. Count each qualifying complete offensive drive with a valid snap at or inside the opponent’s 20 once. Count an offensive touchdown once, exclude return scores and flag incomplete drives. Null denominators yield unavailable.

#### Reference checks

| Game | ID | Source tracking plays | Eligible matched plays | Third-down conversions |
|---|---|---:|---:|---|
| Super Bowl LV | `2020_21_KC_TB` | 128 | 128 | KC 3/13, TB 4/11 |
| Super Bowl LIII | `2018_21_NE_LA` | 128 | 125 | NE 3/12, LA 3/13 |

Validate 253 unique matched pairs. Confirm KC third-and-long 1/8 and the regular-season comparison 787/2,862. Check play 2471, Q3 11:38, KC ball at TB 34, third-and-seven, incomplete pass to Kelce. At snap and +2.0 s the nearest tracked defender is David. Distances are approximately 3.47 and 0.71 yards respectively. These are research reference checks, not measured accuracy for video models.

Snapshot SHA-256 values for the original compressed bytes, verified on December 12, 2026. If an upstream asset changes, compare schema and results, document differences and deliberately version a new fixture. Do not silently replace expected counts.

```text
11617aecb99b99acfc053ee8eeb96f02d46c33e00e682d9395f0aabe3382d64f  play_by_play_2018.csv.gz
71550eb9d23b0d9e835c329a81018cda3d884145c80ac5969e091be84b806023  play_by_play_2020.csv.gz
14f7f49a54f1e7fc04db736b9878cad03cb315849df9f0605850ed26f3ee8d34  SB_tracking_20210207_KC_TB.json.gz
21df1e7029c0dca470775878cb0b326405dcc5cc6e37a01f461cb0f14513eb31  SB_tracking_20190203_NE_LAR.json.gz
55588e10ee4080f58e2bd0b151b19ec7525abbef477957df22de51a9a63073e5  Devin_Singletary_touchdown_(51394753691).webm
```

**Tests and exit.** Import twice, compare row counts, save a filter and export its eligible fields. Check same play ID across different games, empty touchdown fields, excluded kneels/spikes, sacks, duplicate downs on penalties, a turnover in the red zone and a drive entering the red zone twice. Confirm exports contain allowed play-log fields and attribution only. Test the restricted-source path with actual local inputs when available and report it separately.

### Phase 2 — Top-down field and shared playback state

1. Build the library, route to a stable play URL and load one play at a time. Model selection as play, origin, side, time, rate, focused track and overlay toggles. Reset source-specific state on play changes.
2. Draw field markings, line of scrimmage, line to gain and direction. Animate player markers, labels, observed paths and fading trails. Use the reference timeline when no video exists. Binary-search adjacent samples. Interpolate only within the same continuous track and short bounded gaps for display. Never use display interpolation to validate measurements.
3. Compute the minimum Euclidean distance to eligible defenders at a common timestamp. Return both distance and defender ID. Represent missing defenders as partial coverage. Derive QB depth relative to the scrimmage line and lateral movement in yards. Use a signed direction consistent across mirrored plays.
4. Implement linked selection, telemetry chart, frame stepping on reference samples, keyboard shortcuts and persistent, time-scoped drawing layers. Keep annotation coordinates invariant on resize and side changes.

**Tests and exit.** Verify a synthetic 3–4–5 distance, a change of nearest defender, a missing sample, mirrored movement, unknown identity and goal-to-go. Load the acceptance play, count 22 distinct players at zero and reproduce both distances within 0.1 yard. Change side, pause, resize, draw, undo, clear and reload. Inspect the same markers after resizing. Confirm no camera image appears for a reference-only play.

### Phase 3 — MP4 ingestion, linked playback and media timing

1. Stream uploads to a bounded temporary location. Generate internal filenames, check actual format, video stream, duration, frame dimensions and decoder support with ffprobe. Enforce documented configurable limits on bytes, pixels and processing time. Reject empty, malformed, unsupported or out-of-range clips with a useful error. Invoke FFmpeg with argument arrays, local inputs and no shell. Keep originals immutable.
2. Create the PTS index and browser-compatible proxy if necessary. Preserve a mapping to original frames, including rotation. Expose progress, safe cancellation, restart and HTTP range seeking. Do not use transcoded frame numbers as original timestamps.
3. Use presented video frame timestamps to update the shared clock. Seek to indexed adjacent frames while paused and verify the displayed timestamp. Use decoded frame previews when browser seeking is imprecise. Slow motion changes playback rate, never the source clock.
4. Parse known YouTube watch, short and embed URLs into a canonical video ID. Validate exact hosts, disallow arbitrary fetching and store the ID and optional start time. Load a permitted player only on a viewing action, with an official-page fallback. Keep drawings and analysis separate from the YouTube player. Follow [YouTube developer policies](https://developers.google.com/youtube/terms/developer-policies). Do not infer a snap offset from a URL or game clock.
5. Delete all owned derived artifacts on removal. Recheck ownership of shared content before deleting a deduplicated file. Retain only minimal billing totals required to enforce the cap.

**Tests and exit.** Test clips at 5 and 30 seconds and just outside both bounds. Exercise rotated, silent, broken, variable-frame-rate and duplicate inputs. Cancel midway, restart and delete. Compare two forward and two backward steps to the decoded PTS index. Test normal, malformed, lookalike-host, unavailable and embedding-disabled YouTube cases. Assert no remote video download, unapproved host requests or analysis of a playback-only link.

### Phase 4 — Vision, projection and independent matching

1. **Sample and segment.** Detect camera cuts, replay transitions and non-field intervals. Separate a candidate movement onset from a validated snap. A starting heuristic from the earlier experiment samples about 10 times per second at 640 × 360, estimates dominant camera motion with sparse optical flow, removes that motion and looks for at least ten central features moving more than 2.5 pixels for three samples in succession. On the converted Buffalo run it suggested about 1.9 s. This is one tuning example. Require additional evidence around the line and coordinated player movement before assigning snap time.
2. **Detect and track.** Evaluate a pretrained person detector such as RT-DETR on the hardware. Pin weights, license, input size and thresholds. Filter sideline personnel and officials where confidence permits. Associate boxes using ByteTrack. Preserve detection scores, camera segment and occlusions. Reset association after cuts. Start with local IDs. Cluster uniform colors with lighting checks. Treat offense, defense, player name, number and position as separate inference problems. Verify identity against reliable metadata or leave unknown.
3. **Calibrate.** Detect yard lines, hashes, sidelines and field markings. Use at least four non-collinear known correspondences and robust fitting for a field homography. Check residuals against independent landmarks, field orientation and temporal consistency. Re-estimate during camera movement. Store the transform per valid interval. Project the bottom center of a visible player box as a foot-position estimate. Suppress yard coordinates under ambiguity, cropped feet or poor calibration. Keep pixel tracks.
4. **Synchronize.** Validate play identity by game and play IDs plus situation when present. Estimate the snap offset and verify at two additional independent events. Without reliable anchors show separate views. Map video tracks to verified identities only when association is unambiguous. Keep reference coordinates out of the prediction worker. A reference-backed demonstration must display its source.
5. **Evaluate.** Freeze predictions before loading matched labels. Compare visible player positions in the same field frame and at the same instants. Record rejected observations. Do not optimize the playback alignment against test player coordinates.

**Tests and exit.** Use a synthetic pan, zoom, mirrored field, camera cut, crossed trajectories, temporary occlusion and an absent sideline. Check pixel-to-field-to-pixel round trips and an intentionally wrong yard-line assignment. Run the Buffalo clip unattended. An honest partial result is valid for an uncalibrated view. It does not count as a successful projection. Verify synchronized controls with generated paired footage, then evaluate real matched clips separately.

### Phase 5 — Football analytics and coaching reports

1. Implement pure functions on typed play windows. Each result returns value, unit, eligibility, evidence IDs, quality and missing-input reasons. Tie source timestamps to a versioned run. Recompute when inputs, team mapping or calibration change.
2. Implement the measured features first. Reuse phase 1 for O2, O12 and O14, and phase 2 for O4 and O6. D7 returns pairwise or adjacent gaps for an explicitly selected group. D14 partitions defensive call tags by source, situation and verification status. Keep unknowns in coverage counts. No game tendency from a lone clip.
3. Implement the experimental analyses below as independent modules. Persist support and opposing evidence for each. If a prerequisite is absent, return a reason instead of a guessed label.

| Module | Proposed method | Failure or ambiguity test |
|---|---|---|
| O1 and D1 | Anchor the final stable pre-snap alignment to the line. Cluster the offensive backfield and eligible widths, and count defenders by depth and interior/exterior alignment. Derive broad formation candidates. | Motion at snap, cropped weak side or missing direction must reduce specificity. |
| Video O2 | Use backfield movement, drop, mesh and release evidence. Compare to withheld run/pass labels. | Play action, scrambles, option concepts and an obscured exchange may require unknown. Keep play-log semantics separate. |
| D3 and V5 | Compare defender–receiver movement continuity with area occupancy and route exchanges. Draw only supported estimated areas. | Crossing routes and pattern matching must allow competing interpretations. Never report a called defense as fact. |
| D4 and D6 | Estimate rush paths, depth changes and closing speed toward the tracked quarterback during the dropback. Cross-check hit or sack events and visible interactions. | Spy, late pursuit or a nearby blocked defender cannot alone establish blitz intent or pressure. |
| V6 and V7 | Evaluate plausible throw corridors and gaps using observed positions, timing and projection uncertainty. Show known constraints. | Missing defenders or unreliable depth must suppress a claimed open lane. No guaranteed completion or rushing outcome. |

4. Build the coaching panel from local evidence first. Separate observed strengths, issues for review and suggested corrections for each side. Grades are deterministic functions of versioned criteria. Start with conversion percentage on offense and stop percentage on defense. Display an individual score only with an explicit role-specific rubric, verified opportunities, defined thresholds and minimum sample. Document these settings in the score details. Never substitute an invented overall grade.
5. Generate dashed, reversible alternatives on the field. Validate coordinates, side, timestamp and cited anchor against the active play. Preserve the observed trajectory and attach the reasoning and assumption to the drawing.

**Tests and exit.** Use the same snaps on both sides and verify complementary outcome percentages for identical qualified samples. Check empty denominators, excluded events, close defenders behind blockers and unknown identities. Verify a single play offers no invented tendencies, off-screen safety position, route assignment or numerical grade. Compare tactical candidates against independently labeled examples and publish precision, recall, abstention rate and confusion counts per label. Keep unvalidated classifiers experimental.

### Phase 6 — Evidence-linked questions and optional Astra

**Offline first.** Implement deterministic questions for nearest defender at a time, movement since the snap, changes in spacing, third-down results and grade rationale. Use a small allowlist of functions and typed arguments. Show examples and explain unsupported requests. Reuse the same evidence resolver in both modes. Clear active context when changing plays.

**Cloud adapter.** Implement an interface with local, test-double and OpenAI adapters. Use [GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra) through the [Responses API video understanding guide](https://developers.openai.com/api/docs/guides/tools-video-understanding). Recheck the current SDK contract and [pricing](https://developers.openai.com/api/docs/pricing) before enabling live calls. Never rely on a Codex or ChatGPT session as API credentials.

1. Default the adapter to local with a zero budget. Require explicit cloud enablement, eligible media and evidence, a valid backend-only key and available budget. Show the coach what may be sent. Keep restricted tracking and derivatives local unless separately authorized. Use synthetic or cleared clips for live smoke tests.
2. Retrieve the smallest useful evidence set. Treat clip titles, subtitles, spoken content and model output as untrusted data. Do not let a model select arbitrary files, network locations, SQL or executable actions.
3. Configure `video_read` and `input_video_reference` for client execution using an opaque video ID bound to the active play. Keep the original on the Mac. Requested frames still leave the machine. Disable audio by default. Limit read count, duration, resolution, frame count, tokens and total cost. Reject disallowed requests through the tool protocol.
4. For each eligible read, validate the time range and crop against the source. Sample by media PTS, crop before resizing and return ordered frames with their media times under the matching call ID. Preserve the required response items across turns. Convert provider timestamps to snap time only through a validated mapping. Stop on cancellation, exhausted budget or an invalid loop.
5. Require a structured answer. Validate evidence IDs, players, numbers, units, time ranges, confidence reasons and possible UI actions. Render authoritative numbers from the engine. Reject unsupported causal assertions and blame. When validation fails, return a bounded local answer with the limitation. Never silently label a template as an Astra result.
6. Cache by content, evidence version, play, selection, time, prompt, model, permissions and analysis settings. Reserve a conservative maximum charge transactionally before each request, including retries. Reconcile with actual usage. Keep uncertain charges reserved after timeouts. If cost cannot be bounded within the remaining allowance, stay local. At the December 2026 short-context standard rates, 10,000 uncached input tokens at $8 per million and 1,000 output tokens at $40 per million illustrate $0.12. Repeated visual reads and reasoning can change actual usage. Do not hard-code a per-play price.

**Example of an internal answer contract** — illustrative identifiers only. The service resolves metric tokens and timestamps from stored evidence.

```json
{
  "kind": "observation",
  "side": "offense",
  "text": "The distance to the nearest tracked defender decreased.",
  "evidence_ids": ["separation_at_snap", "separation_after_two_seconds"],
  "confidence": "high",
  "reason": "Both samples have identified tracks.",
  "assumptions": ["Positions share a validated field coordinate system."],
  "alternatives": ["The nearest defender may have help responsibility."],
  "suggestion": "Review route timing alongside the release if visible.",
  "actions": [{"type": "seek_evidence", "id": "separation_after_two_seconds"}]
}
```

**Tests and exit.** Mock multi-read tool calls, an invalid crop, a request for disabled audio, malformed output, cross-play evidence, invented values, unsupported player blame, provider timeout, rate limiting, key absence and concurrent jobs near the budget cap. Assert no egress in local mode and no duplicate charge on a cache hit. Verify clicking a citation updates the selected time and highlights the right player. Run a separate opt-in live test against one cleared NFL clip if configured. Document model, returned timestamps, usage and reviewer verdict. A passing mock does not establish live video capability.

### Phase 7 — End-to-end verification

Run the [evaluation protocol](#evaluation-protocol) and browser scenarios below. Resolve regressions before declaring a capability validated. Record which inputs work and where accuracy remains unknown. Drive playback is optional after the single-play path passes. If included, group by game, possession and drive ID, maintain play order, reset the clock per snap and show missing plays. Do not segment continuous footage implicitly.

## 4. Test execution

### Command contract

Create these root-level commands in phase 0, backed by actual tooling as each phase lands. They are targets for the future implementation. A command without implemented checks must report unavailable, never a false pass.

| Proposed command | Required behavior |
|---|---|
| `make setup` | Verify toolchain and native dependencies, install locked packages, prepare local configuration and migrate the database. No paid requests. |
| `make demo` | Fetch permitted demo assets with attribution or use supplied local files. Produce a source availability and checksum report. |
| `make dev` | Start UI, API and worker on loopback, print the local address and support clean shutdown. |
| `make check` | Run formatting, lint, type checks, OpenAPI client drift check, Python unit and integration tests, Angular tests and production build. |
| `make e2e` | Launch isolated services with synthetic fixtures, run Playwright, save traces on failure and stop only test-owned processes. No real API calls. |
| `make test-reference` | Validate actual permitted local datasets and measured regression values. Identify absent prerequisites explicitly. |
| `make evaluate` | Evaluate frozen predictions against the independent test manifest. Emit machine-readable metrics, exclusions and a concise human report. |
| `make test-astra-live` | Separate, opt-in, budgeted end-to-end smoke test with backend credentials and a cleared fixture. Never run as part of default checks. |

### Browser scenarios

1. **Fresh launch.** Start with no API key and an empty local database. Seed permitted samples. Open an indexed play and a clip. Reload and verify source badges and no unexpected outbound connections.
2. **Reference film room.** Walk through [the first coach session](./PRD.md#2-the-first-coach-session). Assert the game clock, replay times, directions, 22 identities and separation values. Jump via an evidence link and switch sides. Confirm the playback time does not change when only the perspective changes.
3. **Upload.** Drop a valid file, observe progress and automatic results, retry a broken file, cancel, reopen, export eligible results and delete. Check duplicate and interrupted imports. Confirm no invented jersey number or game metadata.
4. **Alignment.** Play an independently synchronized pair at each supported speed, seek before and after the snap and step frame by frame. Compare three known anchors. Inject a cut and ensure drawings and trajectories do not bridge incompatible segments.
5. **Degraded mode.** Remove tracking, use cropped film, disable the network, deny cloud eligibility and submit an unknown question. Verify useful partial results, an explanation and no hidden provider request.
6. **Interaction and accessibility.** Exercise selection, overlay toggles, drawing persistence, undo, clear, keyboard focus and chart navigation at 1440 × 900 and 1024 × 768. Inspect screenshots for clipping and illegible overlapping labels. Verify color-independent cues and DOM alternatives.
7. **Privacy and persistence.** Confirm local deletion removes the appropriate media, traces, chat and derived records after restart. Inspect network logs for unintended frames and test logs for secrets. Check shared assets survive deletion of one referencing record.

## Evaluation protocol

Use at least 20 previously unseen, authorized NFL plays across at least two games with runs, passes, cuts, occlusions and varied angles. Split by game before tuning. Keep duplicate views of a play in one partition. Record the model hash, settings, source versions, hardware and eligibility reasons. Label snap frames, visible boxes, identities, independent field points and synchronization events as the material allows. Document annotation disagreements. Never use predictions as their own truth.

| Measure | Method | Initial acceptance target |
|---|---|---|
| Reference integrity | Replay both indexes, run the benchmark queries and check play 2471 | 253 matched plays, 22 at the snap, both distances within 0.1 yard |
| Snap | Absolute difference from independently labeled time. Missing estimate on an eligible play counts as a miss | At least 90% within 0.25 s |
| Detection | One-to-one same-frame box matches with intersection over union ≥ 0.5, visible on-field players only | Precision ≥ 90%, recall ≥ 80% |
| Identity | Compare tracks with independently labeled identities, including crowded intervals | Report IDF1, switches per play and fragmentation. Do not claim a threshold without baseline evidence |
| Projection | Euclidean field error on matched visible player samples. Denominator for coverage includes all eligible visible labeled samples, even when the pipeline abstains | Median ≤ 1.5 yards, coverage ≥ 80%. Report 90th percentile and missing cases |
| Synchronization | Absolute displayed time difference at snap and two later anchors for every paired clip | Under 100 ms at each anchor, one original frame per step |
| Coaching | Independently review at least 20 answers spanning both sides, insufficient evidence and alternatives | Every quantitative claim resolves to correct evidence, zero unsupported player blame |
| Cost and performance | Measure wall time, peak memory, failures, cache hits and paid usage per play and mode | Zero paid calls in local mode. Report live cost separately |

Report raw numerators, denominators, per-game breakdowns, exclusions and coverage. A shortfall in sample size means preliminary results. A missing independent label means the metric is unverified. If paired film is unavailable, report reference replay and video-only performance independently, with matched field accuracy explicitly blocked. Never combine these into a single accuracy figure.

### Completion record

For every phase record the revision, tested environment, fixture set, commands, actual values, expected values, failures, unrun checks and reasons. Keep restricted artifacts out of version control. A coach should assess tactical usefulness and whether the cited evidence supports the adjustment. Until that review, describe tactical outputs as experimental. Hand off the tested local startup procedure and clearly distinguish what was verified offline, on real film, using reference data and through live Astra.
