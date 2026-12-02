# Épée Read Room design document

December 1, 2026 · Live version: the Claude doc "Épée Read Room design document"

## Goal and principles

Épée Read Room is a decision simulator for an elite épéeist: a complete, visual map of what each real opponent can do, what you answer with, and what it leads to. It is not a game.

- **Simulator, not a game.** No betting, scores against the computer or guessing rounds. Every view maps possibilities and their outcomes.
- **Épée only.** Whole-body target, no right of way, doubles inside the 40–50 ms window, the last touch must be single.
- **Start simple, then build up.** Level 1 is single actions against one opponent; whole bouts come later.
- **Real data over textbook.** Every result shows its source: your experience, the coach's reading of your notes (to confirm), or textbook.
- **Black and white, simple interface.** One column, no colour; state is shown by borders, fills and symbols.
- **Private by default.** Videos never leave the device. Opponent data is personal scouting.

## What exists today

Three working pages, all single self-contained HTML files. Five real opponents are built in: NL, NO, KA, ER and NR.

| Page | What it does | Status |
| --- | --- | --- |
| Simulator, Level 0 · Ground | Every saved tree for every fencer in one view, with totals | Built |
| Simulator, Level 1 · Single actions | Fencer cards, response grid (her actions × your 13 answers), coverage ranking, editable decision tree with coach checks | Built |
| Simulator, Level 2 · Real bout | Bout report per tagged video: score touch by touch, feedback from built-in rules, her actions, your answers, distance and timing | Built |
| ER in 3D | Scripted 3D replay of three answers to her big-step pressure | Sample |
| Exchange in 3D (`3d/scenario.html`) | Scripted replay of any of her actions against up to three of your answers, opened from bout feedback or a grid cell; uses the bout's measured distance and steps | Built |
| Video Lab | Video on device → both fencers tracked → video and 3D replay side by side → tag exchanges, footwork suggestions, measurements | Phase 2 built (not yet checked on a real clip) |
| Next stage: bout trainer | Older whole-bout trainer with score, clock and priority minute | Parked |
| Piste Épée | Original real-time arcade bout | Parked |

Claude writes the coach explanations when a page is opened as a Claude artifact; elsewhere built-in text is used.

## Architecture

Static HTML pages with no build step and no server. Everything runs in the browser; libraries load from jsDelivr (pinned versions), and the pose engine ships next to the Video Lab page.

| Module | Responsibility | Data it owns | Lives in |
| --- | --- | --- | --- |
| Opponent model | Fencers, their actions (branches), how often, tells, fakes | `BUILTIN` fencers + custom fencers | `index.html` |
| Results engine | Your 13 answers × opponent action types; per-fencer overrides from your experience; verdicts and coverage | `TYPES`, `ANS`, `over` | `index.html` |
| Tree and grid UI | Levels menu, cards, response grid, coverage, editable tree, Level 0 overview | Plans per fencer | `index.html` |
| Coach | Explanations, tree reviews and chat through Claude (`sample` capability), with built-in fallbacks | None | `index.html` |
| 3D renderer | three.js scene, piste, fencer figures from capsules, cameras, labels | None | `3d/`, `videolab/` |
| Pose tracking | MediaPipe Pose Landmarker, one tracker and crop window per fencer | Raw frames | `videolab/` |
| Reconstruction | Gap filling, smoothing, piste alignment, scale, ground, weapon arm, blade estimate | Derived 3D joints | `videolab/` |
| Storage | Browser `localStorage` (plans, custom fencers) and IndexedDB (video analyses) | Per device | All pages |

The video pipeline runs in this order:

1. Choose a video file (read locally with an object URL).
2. Pick a section and names; mark which fencer is you.
3. Track both fencers frame by frame.
4. Clean, align and scale the tracks into 3D.
5. Replay video and 3D in sync.
6. Tag exchanges (phase 2) and run what-ifs (phase 3).
7. Feed results back into the response grid and trees.

## Data model

A fencer is a set of branches; each branch is one action she makes, mapped to a type with textbook results that her own overrides can replace.

```js
// Fencer
{ id: 'nr', name: 'NR', hand: 'Right', build: 'Medium height, very strong arms and legs',
  honesty: 0.8,            // how often her tells are genuine
  mixGuess: true, fakesUnknown: true,
  notes, works, hurts,     // your scouting, as text
  branches: [ { key: 'atk', side: 'Attacks' | 'Defends' | 'Sometimes', type: 'beatAtk',
                label: 'Take six, lunge', sub, p: 0.65, cue: 'Starts from a bit far with huge steps' } ],
  over: { atk: { parry4: R('you', 'why…'), coupe: R('you', 'why…', /*to confirm*/ true) } } }

// Result: r is 'you' | 'them' | 'double' | 'none'
R(r, why, toConfirm)

// Plan per fencer and branch (saved in localStorage 'erl-plans')
{ like, resp: 'parry4', why: 'your reasoning', checked, coach }

// Video analysis (IndexedDB 'epee-video-lab', key = fileName|size)
{ v: 1, start, end, W, H, times: Float64Array,
  slots: [ { present: Uint8Array, img: Float32Array(n*99), wl: Float32Array(n*99) } x2 ],
  nameL, nameR, youSide,
  fencerId,                // opponent card this video is linked to (phase 2)
  tags: [ { id, t0, t1, branchKey, answer, result, date,
            foot: [ { id, sid, who: 'you' | 'opp', kind: 'advance' | 'retreat' | 'lunge' | 'fleche', t0, t1, ok } ],
            dismissed: [sid] } ] }   // ok false = suggestion not yet confirmed

// Tags (IndexedDB 'epee-video-lab' v2, store 'tags', same key) — tagging works without an analysis
{ v: 1, key, file, title, date, fencerId, tags: [ { …as above, herOther, note, meas: { dist, stepLen, tempo, rt, launch, guessed } } ] }
// branchKey '_other' = an action not on her card (described in herOther); it counts in the bout report, not in her grid

// Shared between pages (localStorage)
'erl-roster'      { v: 1, fencers: [ { id, name, custom, branches: [ { key, side, label, type } ] } ] }  // written by index.html
'erl-video-names' { 'RIVAL': 'nr' }                                                                  // video name → fencer card
'erl-bouts'       { [key]: { key, file, title, date, fencerId, oppName, youName, updated, tags: [ { id, t0, t1, branchKey, herOther, answer, result, note, meas } ] } }  // Level 2
'erl-evidence'    [ { id, fencerId, branchKey, answer, result, clip: { file, key, t0, t1 }, date, source: 'video-tag' } ]
```

**Scenario link** (`3d/scenario.html#<JSON>`): `{ v: 1, opp, branch: { label, sub, type, side }, from, meas: { dist, stepLen, tempo, steps, n }, options: [ { a, label, r, src, why, role, evidence } ] }`. The simulator computes each result and its source from her card; the page only animates it. A planner lays out who moves when from her action type and your answer, the result decides which touches land, and a reach check lengthens a lunge (up to a real lunge), aims at the arm, or starts the pair closer (and says so) until each landing touch reaches its target, while front feet stay apart.

Evidence counts appear in the grid cells ("3/4"), the cell detail, the coverage list and the tree ("worked 3 of 4"). They never change the result shown in a cell: that still comes from experience, to confirm, or textbook.

- **Answers (13):** straight attack, feint-disengage, beat attack, straight flèche, flèche in six opposition, attack into preparation, counter-attack, parry 4 riposte, parry 6 riposte, retreat, second intention, attack under the hand, coupé.
- **Action types (10):** simple attack, beat attack, compound attack, attack with a preparation step, flick, counter-attack, parry-riposte, parry or counter-attack, retreat, point in line.
- **Result source** is shown everywhere: experience, to confirm, or textbook. Coverage weighs each result by how often she does each action.

## Video pipeline

Phase 1 found both fencers in 100% of frames on a 6-second section of YOU_vs_RIVAL (1080p, 30 fps, handheld, angled), after two fixes described below.

| Step | How it works | Why |
| --- | --- | --- |
| Tracking engine | MediaPipe Pose Landmarker (tasks-vision 0.10.14, full model), VIDEO mode, GPU with CPU fallback | 33 body points per person, 2D and metric 3D |
| One crop per fencer | Each fencer has its own tracker and a crop window that follows them (2.3× body height wide); starts on the left and right halves | On the whole frame the model only found the nearer fencer |
| Identity | Keeps each fencer's last position and body size; rejects people under 70% of that size or too far away | The tracker briefly jumped to a passer-by |
| Frame pacing | Plays the video slowly with requestVideoFrameCallback, speed adapted to detection time | Avoids slow seeking; falls back to seeking if unsupported |
| Cleaning | Fills gaps up to 12 frames; Gaussian smoothing (σ 1.2 frames) | Removes jitter and short dropouts |
| Piste alignment | Each fencer rotated so the ankle-to-ankle line runs along the piste; facing set from nose vs ears | The camera sees each fencer at a different angle |
| Scale and gap | Pixels per metre from leg length; gap between hips corrected for camera angle | No fixed calibration is possible with a panning camera |
| Ground and blade | Lowest foot point set to the floor; blade estimated from forearm and hand direction, 0.92 m | No pose model tracks the blade |

**Measured vs estimated.** Body motion and timing are measured. The distance between fencers is approximate, positions on the piste are relative to each other, and the blade is estimated.

**Engine files.** The pose model (9.4 MB) comes from the npm package `pose-landmarker-react-native`, cross-checked byte for byte against a second package. It ships as `mp/pose_model.wasm` because artifacts only serve standard file types, and the page reads it as raw bytes. See `videolab/mp/NOTICE.md`.

## Roadmap

Phase 2 is built: tagging turns tracked video into evidence for the response grid. It still needs checking on a tagged section of YOU_vs_RIVAL.

| Phase | Delivers | Done when |
| --- | --- | --- |
| 2 · Tagging | Timeline under the video: mark each exchange's start, her action, your answer and the result. Footwork suggestions (advance, retreat, lunge, flèche) from hip and foot motion. Measurements per exchange: her step length and tempo, distance at launch, reaction time. Tagged results flow into the simulator grid as counts ("parry 4 vs NR: worked 3 of 4") linked to the clip. | A tagged section of YOU_vs_RIVAL updates Rival's grid and tree; footwork suggestions match your tags in most exchanges |
| 3 · What-if | Pick a moment in a real exchange, swap your action, replay her real motion against the alternative. Result from timing (whose point arrives first at her real speeds) and her results table. Side-by-side compare. | You can rerun any tagged exchange with a different answer and see why it changes |
| 4 · Patterns | Per-fencer averages across bouts: distances, tempo, step lengths, the frames before each action (tells). Level 2 · Real bout unlocked from whole tagged bouts. | Each fencer's card shows measured numbers from at least two bouts |
| Later | Blade detector trained on labelled fencing footage; piste end-line detection for absolute position | Blade tip within a few centimetres on test frames |

**Integration.** Video Lab becomes a Levels-menu entry in the simulator, and both share one fencer list. Until then they stay separate pages.

## Constraints and risks

| Item | Effect | Mitigation |
| --- | --- | --- |
| Artifact sandbox | Pages can't download files from other sites at runtime; scripts only from approved CDNs; standard file types only | Ship engine and model next to the page; pin library versions |
| WebAssembly in the claude.ai viewer | Not yet confirmed that the viewer lets the pose engine run | The page shows a clear error; if blocked, host the Video Lab on GitHub Pages |
| Blade not tracked | Parries, beats and takes can't be read from video | Estimate from the hand; you tag blade actions; detector later |
| Occlusion and crossing | A fencer can be lost when bodies overlap | Short gaps filled; size and position gating; Swap button |
| Camera | Handheld, angled footage limits distance accuracy | Recording guide: side-on, tripod, centre line, 60 fps |
| Device speed | Analysis on a phone is slow; slow devices skip frames | Analyse 10–30 s sections on a laptop; Faster option |
| Privacy | Videos and scouting describe real people | Videos stay on device; never commit videos; consider initials or a private repo |
| Accuracy of auto labels | Research footwork recognition reaches about 85% in lab conditions, far less for full moves in competition | Suggestions only; you confirm every tag. Camera pan is estimated from whichever fencer has still feet; when both step at once it is interpolated |

## Repository layout and conventions

Repository: [elaineh16/fencing-simulator](https://github.com/elaineh16/fencing-simulator), branch `main`.

```text
index.html                     Simulator: Levels 0–2, fencers, grid, tree
3d/sample-er.html                3D sample: ER's big-step pressure
3d/scenario.html               Scripted 3D replay of any action and answers
videolab/index.html            Video Lab, phases 1 and 2
videolab/mp/                   Pose engine (tasks-vision 0.10.14) and model
next-stage/bout-trainer.html   Parked whole-bout trainer
arcade.html                    Parked real-time bout
docs/design.md                 This design document
docs/claude-build-prompt.md    Prompt for building the next phases
CLAUDE.md                      Working rules for Claude in this repo
```

- One self-contained HTML file per page; no build step, no framework.
- Libraries from jsDelivr with exact versions (three@0.170.0).
- Black and white only: colour tokens `--paper`, `--ink`, `--mid`, `--hair`, `--soft`; fonts Barlow Condensed, IBM Plex Sans, IBM Plex Mono.
- Épée vocabulary in all text; plain, short sentences.
- Every result keeps its source label. Never present a guess as your experience.
- Never commit videos or analysis exports.

## Prompt for Claude to build the next phases

See [claude-build-prompt.md](claude-build-prompt.md).
