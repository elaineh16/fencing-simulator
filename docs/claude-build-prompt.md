You are working in the GitHub repository elaineh16/fencing-simulator: Épée Read Room, a decision simulator for an elite épéeist (NCAA Division I, former national team). Read docs/design.md and CLAUDE.md first; they are the source of truth.

## What the project is
A visual map of what each real opponent can do, what the fencer answers with, and what it leads to. It is a simulator, not a game: no betting, no scoring against the computer, no guessing rounds. Épée only (whole-body target, no right of way, doubles count except at the last touch).

## Current state
- index.html: the simulator. Levels menu (top right): Level 0 · Ground (all saved trees), Level 1 · Single actions (fencer cards, response grid of her actions × 13 answers, coverage ranking, editable decision tree with coach checks), Level 2 · Real bout (locked). Five real opponents: Nat, Nawal, Katya, Emersyn, Noush. Results come from TYPES (textbook) with per-fencer overrides in `over`, each labelled as experience, to confirm, or textbook.
- 3d/emersyn.html: scripted three.js replay of three answers to Emersyn's pressure.
- videolab/index.html: Video Lab phase 1. A video file stays on the device; MediaPipe Pose Landmarker (videolab/mp/, tasks-vision 0.10.14) tracks both fencers with one crop window and tracker per fencer; tracks are cleaned, aligned to the piste, scaled from leg length, and replayed beside the video in 3D. Analyses are saved in IndexedDB.

## Your task: build Phase 2 · Tagging in videolab/index.html
1. Add a tagging timeline under the video and 3D. The fencer can mark an exchange (start and end), then set her action, their own answer, and the result (you score, she scores, double, no touch). Use the same épée vocabulary and answer list as index.html (straight attack, feint-disengage, beat attack, straight flèche, flèche in six opposition, attack into preparation, counter-attack, parry 4 riposte, parry 6 riposte, retreat, second intention, attack under the hand, coupé).
2. Suggest footwork automatically from the 3D tracks: advance, retreat, lunge, flèche. Use hip and front-foot velocity, hip height drop and back-foot travel. Show suggestions as editable chips; never apply them silently.
3. Measure per exchange: distance between front feet at the moment of launch, her step length and tempo before it, and the time from her action starting to the fencer's response. Label all distances as approximate.
4. Save tags with the analysis in IndexedDB, keyed by video file name and size.
5. Feed tagged results into the simulator: write them to localStorage key 'erl-evidence' as { fencerId, branchKey, answer, result, clip: {file, t0, t1}, date }. In index.html, read 'erl-evidence' and show counts in the response grid cells and coverage list ("worked 3 of 4"). Let the fencer map a video name (for example "LU") to a fencer card, or create a new fencer from the Video Lab.
6. Add Video Lab to the Levels menu in index.html as a link to videolab/index.html.

## Rules
- Plain HTML, CSS and JavaScript in one file per page. No build step, no framework. Libraries only from cdn.jsdelivr.net with exact versions.
- Black and white only, using the existing tokens (--paper, --ink, --mid, --hair, --soft) and fonts (Barlow Condensed, IBM Plex Sans, IBM Plex Mono). State is shown with borders, fills and symbols, never colour.
- Every result keeps its source label. Never present a guess or an automatic suggestion as the fencer's experience.
- Videos never leave the device. Never commit video files or analysis exports.
- Keep the page working at phone width (about 400 px) with no horizontal page scroll.
- Plain, short interface text in English; épée terms where they apply.

## How to verify
- Serve the repo locally (for example `python3 -m http.server`) and open videolab/index.html in Chromium.
- Use a short test clip with two fencers. Check: both fencers found in most frames, tags save and reload, footwork suggestions appear at lunges, and index.html shows the evidence counts.
- Test at 1280 px and 390 px widths.

## When you finish
Commit on a new branch named phase-2-tagging with a clear message, push it, and open a pull request against main that summarises what changed, what you tested, and anything you could not verify.
