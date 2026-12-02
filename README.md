# Fencing Simulation

Épée Read Room: a decision simulator for épée. It maps what each real opponent can do, your answer to each action, and what it leads to. Every page is a single HTML file with no build step.

Design document: [docs/design.md](docs/design.md) · Build prompt for Claude: [docs/claude-build-prompt.md](docs/claude-build-prompt.md)

## Pages

| Page | What it is |
| --- | --- |
| [`index.html`](index.html) | The simulator. Levels menu: Level 0 · Ground (every saved tree), Level 1 · Single actions (fencer cards, response grid, coverage, editable decision tree), Level 2 · Real bout (locked) |
| [`3d/emersyn.html`](3d/emersyn.html) | 3D sample: three answers to Emersyn's big-step pressure, with scrubbing, slow motion and camera views |
| [`videolab/index.html`](videolab/index.html) | Video Lab, phase 1: choose a bout video (it stays on your device), track both fencers, replay video and 3D side by side |
| [`next-stage/bout-trainer.html`](next-stage/bout-trainer.html) | Parked whole-bout trainer for Level 2 |
| [`arcade.html`](arcade.html) | Parked real-time arcade bout |

## Running

Open the pages in a browser. The Video Lab loads its pose engine from `videolab/mp/`, so serve the folder rather than opening the file directly, for example `python3 -m http.server`, or use GitHub Pages.

The coach explanations use Claude when a page is opened as a Claude artifact; elsewhere built-in text is used.

## Privacy

Bout videos are never uploaded or committed. The pose engine and model are Google's MediaPipe files under the Apache License 2.0 (see `videolab/mp/NOTICE.md`).
