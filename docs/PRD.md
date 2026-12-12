# grid-iq | Product requirements

**NFL coaching film room · Personal research MVP · December 12, 2026**

[Technical implementation plan and tests](./TECHNICAL_IMPLEMENTATION_PLAN.md)

## 1. Product decision

A football coach should be able to open one NFL snap, follow a player from the original camera angle and from above, and ask what changed. The answer should take the coach to the exact moment behind the observation. Switching between offense and defense should explain the same evidence from each unit’s perspective.

The central question for the MVP is whether a coach can reach a useful, defensible coaching point faster with grid-iq than by replaying the film alone. The harder technical question is how often ordinary footage supports a reliable reconstruction. Evaluate those questions separately.

**Decision order** — accuracy, visual clarity, low operating cost, technical sophistication, then coaching depth. When evidence is weak, preserve the film and show the limits of the analysis. Prefer a smaller set of trustworthy observations over a complete-looking report.

### Audience and value

The primary user is an NFL coach reviewing their own team. A coordinator needs to see how the unit responded to the opposing look. A position coach needs to pause a player’s movement and illustrate an alternative. A head coach needs to compare a play with other attempts in the same situation.

Film breakdown, tendencies and AI coaching are established product categories. [Hudl Assist](https://www.hudl.com/products/assist/football), [FieldCoachAI](https://fieldcoach.ai/) and [NXT1](https://nxt1sports.com/football) describe overlapping capabilities. Their marketing does not establish comparative accuracy. The product hypothesis worth testing is that one synchronized view of movement, evidence and corrections helps a coach make better use of film. Commercial demand for grid-iq remains untested.

## 2. The first coach session

**Super Bowl LV · Kansas City at the Tampa Bay 34 · Q3 11:38 · third-and-seven · play 2471**

1. Open the play from the library. The field shows 22 identified players at the snap, the line of scrimmage, the line to gain and the offense’s direction. With reference tracking alone the field fills the workspace. The official broadcast is a separate viewing link.
2. Select Travis Kelce. At the snap Lavonte David is his nearest tracked defender, approximately 3.47 yards away. Seek to +2.0 seconds. David is still nearest, approximately 0.71 yards away. A distance line and a chart update together.
3. Ask **“What changed on Kelce’s route?”** The answer cites both moments and the recorded incomplete pass. It distinguishes the shrinking distance from the unknown release timing, progression and coverage rules.
4. In **Offense**, review when the window narrowed. In **Defense**, highlight David’s closing path. Neither view assigns responsibility solely from proximity. Select a suggested adjustment to draw a dashed path alongside the observed path.
5. Open the situational comparison. Kansas City converted 1 of 8 third downs with at least seven yards to go. The 2020 regular-season comparison is 787 of 2,862, or 27.5%. Show the filters and sample sizes. One game is weak evidence of a persistent team tendency.
6. Open the Buffalo–Chicago preseason run as a separate video example. The coach sees what the automatic pipeline can recover from a real clip. The interface explains any missing calibration or unverified identities.

The first example tests reference reconstruction. The second tests video processing. A synchronized, authorized video of play 2471 has not been secured. Never present these examples as a matched pair. See the [reference checks](./TECHNICAL_IMPLEMENTATION_PLAN.md#reference-checks) for reproducible inputs.

## 3. Release boundaries

| Status | Meaning for a coach |
|---|---|
| Required | The workflow must work on its supported inputs, including explicit partial results when required evidence is missing. |
| Experimental | Deliver an inspectable candidate or an explanation of why the inference is unavailable. Label it separately and measure it against independent examples before claiming reliability. |
| Optional cloud mode | Implement and test the Astra connection. New paid calls require configuration and a budget. Local playback and review remain usable without it. |
| Stretch | Group existing plays into a drive and summarize them if the core single-play experience passes. |

The target is one local desktop user on a Mac. The unit of analysis is one NFL play, normally 5–30 seconds. The library may hold whole-game indexes for context. The engine should require no pre-labeling of teams, play calls, formations or assignments.

### Inputs and outcomes

| ID | Input | Required behavior |
|---|---|---|
| LIB-1 | Included examples | Make the licensed Bills–Bears touchdown clip playable after setup. List Super Bowls LV and LIII with 128 and 125 eligible play-log entries. Show availability of film and tracks independently. |
| LIB-2 | MP4 | Accept a single play by file picker or drop. Start local analysis automatically. Show progress, cancellation, failure reasons and retry. Reopening the same analysis reuses valid results. |
| LIB-3 | YouTube URL | Accept supported video links, save the reference, offer an allowed embed or the original link, and recognize known games. Clearly label playback-only links. Analyze an independently authorized file if available. |
| LIB-4 | Indexed play | Search or filter by game, team, unit, quarter, down, distance and run/pass. Show the play ID, situation, result and source. Export the filtered play log with attribution when permitted. |
| LIB-5 | Combined sources | Link film and coordinates only after play identity and timing align. If alignment fails, retain independent views and explain why synchronization is unavailable. |

A YouTube watch link does not grant frame access. Follow [YouTube’s developer policies](https://developers.google.com/youtube/terms/developer-policies). Never imply a broadcast is stored locally on the basis of a link.

## 4. Film room and controls

Use a dark, high-contrast desktop layout with broadcast-style markings, legible timecodes and motion charts inspired by racing telemetry. Keep player paths readable over the field. Use line styles, shapes and text alongside color. Prioritize the field and film over decorative summaries.

| ID | Coach action | Required result |
|---|---|---|
| FILM-1 | Scrub, play, pause, jump to snap, step one frame in either direction or select 0.25×, 0.5× or 1× | One timeline drives synchronized views, chart cursor and time-bound annotations. Show the game clock, video offset and time from snap as distinct values where known. |
| FILM-2 | Select a player from film, field, chart or list | Highlight linked identities, focus metrics and preserve selection when switching sides. After a tracking gap, indicate lost identity until a reliable match exists. |
| FILM-3 | Toggle overlays | Independently toggle V1 boxes, V2 names/numbers, V3 trails, V4 observed receiver paths, V5 coverage areas, V6 passing lanes and V7 running lanes. V5–V7 are experimental. Explain disabled controls. |
| FILM-4 | Inspect the field | V12 is an interactive 2D replay with yard markings, direction, scrimmage and gain lines where known. V14 provides slow motion and frame stepping. Show unsupported players as missing. |
| FILM-5 | Illustrate a correction | V16 supports arrows, circles, lines and routes, undo, clear and local persistence. Distinguish coach drawings and AI alternatives from observed movement. Preserve the original when toggling suggestions. |

A collapsible rail hosts coaching notes, player measurements and chat. On smaller windows stack the views while retaining the shared clock. Provide keyboard playback, visible focus, labeled controls and a readable player/measurement list alongside the canvas.

### Partial results

- **Film only** — Show the clip, available pixel-space boxes and trails. Use local IDs such as Player 7. Suppress yard distances and tactical geometry if field projection is unreliable.
- **Reference only** — Render the 2D play and measurements. Offer play-log evidence. Do not manufacture a camera view.
- **Play log only** — Provide situation, outcome and aggregate comparisons. Hide unsupported movement judgments.
- **Occlusion, camera cuts or uncertain teams** — Break trails, mark unknowns and retain the supported intervals. A run/pass label can be unknown. Do not require the coach to fix a failed detection.
- **Cloud unavailable** — Keep measurements, templates, saved notes and bounded local questions available. Clearly identify the active analysis mode.

## 5. Football intelligence

The following IDs preserve the selected capability set. A formation is a description of alignment. A defensive call or an individual assignment requires additional evidence.

| ID | Offense | Evidence and limits |
|---|---|---|
| O1 | Formation | Report the visible pre-snap alignment and receiver distribution. Named formation inference is experimental. |
| O2 | Run/pass | Prefer a linked play-log label. On new footage infer from post-snap movement, with an unknown state for ambiguous action. |
| O4 | Quarterback movement | Show drop depth, lateral movement and nearest defender over time when player role, direction and coordinates are available. |
| O6 | Receiver separation | Chart distance to the nearest opposing defender at each eligible time. Name the defender when verified and indicate changes. Incomplete visibility permits only “nearest visible defender.” |
| O12 | Play selection | Show run/pass counts and rates by situation. Include denominator, sample warning and selection filters. |
| O14 | Situational efficiency | Show third-down conversions and red-zone touchdown rate per qualifying possession. Require complete possession data for red-zone efficiency. |

| ID | Defense | Evidence and limits |
|---|---|---|
| D1 | Defensive front | Describe visible pre-snap alignment and depth relative to the line. Named front estimates are experimental. |
| D3 | Man/zone | Report candidate patterns, movement evidence and competing explanations such as match coverage. Allow mixed or unknown. |
| D4 | Blitz | Separate apparent rushers and late movement from inferred pressure intent. A rush count alone cannot establish the call. |
| D6 | Pressure | Present distance and closing rate alongside recorded hits, sacks or supporting footage. Distinguish proximity from pressure. |
| D7 | Spacing | Show gaps within a selected unit and how they change through the snap. Identify missing defenders that affect a measurement. |
| D14 | Tendencies | Aggregate comparable tagged plays. Distinguish verified defensive labels, inferred labels and offensive outcomes allowed. Report unclassified plays. |

## 6. Coaching, grades and chat

**COACH-1 · Two perspectives.** Team, unit and individual feedback should identify what worked, what warrants review, why an outcome may have occurred and what adjustment to consider. Use advanced coaching terminology. Do not force a mistake or a compliment onto every play.

**COACH-2 · Evidence.** Every material claim needs a clickable frame, tracked interval or reproducible query. Show who was involved, the measurement, units, provenance, assumptions, confidence with a reason and a plausible alternative for tactical inferences. Use high, medium or low evidence strength until probabilities are calibrated. Distinguish observed facts, hypotheses, unknowns and suggestions.

**COACH-3 · Grades.** Give numerical evaluations only against explicit criteria. Show the rubric, numerator, denominator, eligible opportunities, exclusions and cohort. For example, a third-down unit score can be its conversion or stop percentage. A player metric needs verified role, event timing and a defensible sample. Withhold unsupported scores. Model confidence never determines a performance grade.

**COACH-4 · Conversation.** Support questions about the current snap, selected player and filtered game. Answer “Who was closest at two seconds?” locally when possible. In Astra mode support open-ended questions such as “Which coverage fits this movement, and what else would explain it?” Let a coach jump to cited moments, highlight players and display proposed route or positioning changes. A suggested path illustrates a choice. It cannot predict a completion.

**COACH-5 · Context.** Compare like situations and use the correct season and population. Provide NFL-wide baselines only for metrics with corresponding league-wide data. Label restricted tracking cohorts. Never infer a tendency from one play.

## 7. Cost, privacy and evaluation

**OPS-1** — Target zero incremental spend on existing hardware in local mode. No key, hosted database, paid inference or cloud GPU is required for local review. Explicit external viewing and dataset setup are separate network actions.

**OPS-2** — Before enabling paid analysis, show what leaves the Mac, the estimated cost, the budget and its remaining balance. Send only eligible content. Keep credentials server-side. Support deleting an import, its derived results and cached chat locally.

**OPS-3** — Keep private research data separate from distributable fixtures. Follow source terms and attribution rules. Future commercial use needs its own rights review. No automatically uploaded research tracking or film.

### How to judge the MVP

| Question | Acceptance evidence |
|---|---|
| Can a coach reproduce the analysis? | The play 2471 walkthrough passes, the comparison counts agree, and every quantitative coaching claim links to evidence. |
| Does actual video produce reliable results? | Report snap accuracy, detection precision/recall, identity continuity, synchronization and field error on held-out clips. See the [evaluation protocol](./TECHNICAL_IMPLEMENTATION_PLAN.md#evaluation-protocol). |
| Is the experience useful? | Have a coach review comparable unfamiliar plays with ordinary playback and with grid-iq. Alternate order. Record time to a defensible coaching point, evidence navigation errors, useful corrections and rejected claims. Report the sample and unresolved disagreements. |
| Is the experience trustworthy? | A coach can tell which features came from video, which came from supplied tracking and what the model inferred. Unsupported blame is a failure. Label unreviewed tactical outputs experimental. |
| Is it affordable? | Demonstrate local review without external requests. Report paid usage per analyzed play separately. |

## 8. Out of scope

Exclude college and youth football, special-teams evaluation, live sideline use, continuous full-game segmentation, 3D rendering, simulated outcomes, mandatory playbooks, custom model training, automated practice plans, recruiting, multi-user accounts, billing and commercial hosting. Preserve field coordinates for possible 3D presentation. Do not claim that 2D data measures body pose or height.

The [technical plan](./TECHNICAL_IMPLEMENTATION_PLAN.md) defines the implementation sequence, verification steps and treatment of missing evidence. This document describes the intended product. It makes no claim that the engine has already passed those tests.
