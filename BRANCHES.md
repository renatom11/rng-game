# rng-game: branch guide
Written 2026-12-26 against `claude/randomized-list-sorter-game-j033iw` at `2923e06` (2026-09-02). 3 branches read. Branches move; check the sha.

This file lives on its own branch, `docs/branch-guide`. No other branch was changed to write it, and nothing in the repository was run.

## In short
This repo holds **Summit**, "a very grand way to sort a list". You enter names, each becomes a team climbing Everest, and the order in which they reach the top is a fair random order, for example for a fantasy draft. A race lasts from 1 minute to 24 hours and everybody follows it through one link. Start from `claude/randomized-list-sorter-game-j033iw`, the default branch and trunk. The two other branches are visual experiments whose work is all in the trunk, so nothing is waiting.

## The main branch

### What it does
- The server draws a random seed first. That seed fixes the final order, and every order is equally likely. The story of the climb is then made to fit the ending.
- While a race runs, the server sends only what has already happened plus a few seconds. Nobody can read the ending from the browser.
- When it is over the seed is shown, and "Verify fairness" lets any browser rebuild the race and compare it.
- The host gets a one-line signed **recovery code**. Pasted at `/restore`, it brings the same race back if the server is lost.
- Demo races and finished races have playback controls.
- Each team is four generated climbers with names, portraits, supplies and health. Storms, failed attempts and deaths are part of the story and never change the result.

### How it fits together

| Path | What it holds |
| --- | --- |
| `src/engine/` | The fair core: random numbers, the final order, standings over time, the last climb. It knows nothing about names or themes |
| `src/themes/everest/` | The mountain: route, squads, storms, events, commentary, terrain |
| `src/lib/slice.ts` | Decides what a running race may show |
| `src/lib/chunking.ts`, `clientGen.ts` | The creator's browser makes the whole story and uploads it in pieces |
| `src/lib/raceApi.ts`, `storage.ts`, `raceCode.ts` | The server side, the database, the recovery codes |
| `src/app/` | Pages: start, create, race (`/r/<slug>`), restore, and the API |
| `src/components/` | The race page: 3D mountain, flat map, standings, dispatches, chart, results |
| `public/terrain/massif.png` | The mountain itself, as heights packed into a picture |
| `docs/VISUAL-DIRECTION.md` | The design language and the reasons behind it |
| `tests/` | Fairness, determinism, leaks to the browser, storage, the Everest layer |

Generation happens in the creator's browser so that the server stays within Cloudflare's free plan (about 10 ms of processor time for a request).

### How to run and test it (not run for this guide)
Needs Node 22.13 or newer.

```sh
npm install
npm run dev         # http://localhost:3000
npm test
npm run typecheck
npm run setup:cf    # one command to put it on Cloudflare, see DEPLOY.md
```

Locally the data is in `./data/summit.db`. For a public site, set the secret `SUMMIT_CODE_SECRET`, which signs the recovery codes, and keep a copy. `DEPLOY.md` says how.

GitHub runs the type check, tests and build on every push. A second workflow deploys the trunk on every push once two Cloudflare secrets are set. Whether they are set was not checked.

### State
Looks finished and polished. The README records 101 tests. The last commits replaced a hand-made mountain with a real terrain model and fixed defects found in a live playthrough. Two earlier themes, Olympics and Mars, were removed on purpose in `a8fb444` and are still in the history.

## Skipped branches

| Branch | Why skipped | Where its work is now |
| --- | --- | --- |
| `claude/visual-depth` | **Merged.** 0 ahead, 6 behind, last commit 2026-09-01 | In the trunk through merge `afeee42`. This was the 3D mountain |
| `claude/visual-cinematic` | **Superseded.** 2 ahead, 24 behind, last commit 2026-09-01 | The same changes are in the trunk. See below |

**About `claude/visual-cinematic`.** Its two commits (`2dc4f2b`, `6c94416`) copy fixes from the 3D branch back to the flat version: gold buttons, clearer map labels, team tags such as YAK, arrival times in the finale, steady snowfall. Two files, `src/app/globals.css` and `src/components/RaceClient.tsx`, never existed in exactly that form in the trunk. Every line the branch added to those two files, and to the five other main files it touched, was looked up in the trunk and found there. The eighth file belongs to the Mars theme, which was removed. Nothing would be lost with this branch.

## Worth a look
- `docs/VISUAL-DIRECTION.md` still says to keep both visual branches "until you've chosen". The choice was made: the 3D version was merged and the flat map stays available in the page. Its geography section also describes the older, hand-made mountain.
- The two visual branches can be deleted whenever you like.
