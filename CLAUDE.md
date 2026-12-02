# Working rules for Claude in this repository

Read `docs/design.md` before changing anything. It describes the goal, the modules, the data model and the roadmap.

## What this is
Épée Read Room: a decision simulator for an elite épéeist. It maps what each real opponent can do, the fencer's answer to each action, and what it leads to. It is a simulator, not a game: no betting, no scoring against the computer, no guessing rounds. Épée only.

## Rules
- One self-contained HTML file per page. No build step, no framework, no bundler.
- External scripts only from cdn.jsdelivr.net, pinned to exact versions (for example three@0.170.0). Files a page needs at runtime ship next to it.
- Black and white only. Use the tokens `--paper`, `--ink`, `--mid`, `--hair`, `--soft` and the fonts Barlow Condensed, IBM Plex Sans and IBM Plex Mono. Show state with borders, fills and symbols, never colour.
- Every result keeps its source label: from experience, to confirm, or textbook. Never present a guess or an automatic suggestion as the fencer's experience.
- Use correct épée vocabulary. Interface text is plain and short.
- Pages must work at phone width (about 400 px) with no horizontal page scroll.
- Videos never leave the device. Never commit video files or analysis exports (see `.gitignore`).
- Opponent scouting is personal data about real people. Do not add new real names without the owner's say-so.

## Testing
- Serve the folder locally (`python3 -m http.server`) and open the pages in Chromium.
- Check 1280 px and 390 px widths, and the browser console for errors.

## Git
- Work on a branch, then open a pull request against `main` describing what changed, what you tested and what you could not verify.
