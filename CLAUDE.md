# CLAUDE.md

## Project

Step Tracker (formerly Indoor Steps): a single-file web app (`index.html`) for logging walks. Everything lives in that one file: markup, a `<style>` block and a `<script>` block.

- **No build step, no dependencies, no frameworks.** Don't add `package.json`, bundlers, CDNs or extra JS/CSS files. Keep it as one self-contained `index.html`.
- **One allowed exception: GoatCounter** (`gc.zgo.at/count.js`, the last tag before `</body>`), for anonymous visit and country counts. No cookies, no IPs stored. Never send walk data, `S` or anything from `localStorage` to it or anywhere else, and never add other trackers. If you change what is counted, update the Privacy line at the bottom of the page and the privacy banner (`#gcBar`) to match. The banner shows from the first visit, over the setup card, until answered (`st-gc` in localStorage); the preview bar waits until then. "Don't count me" sets `skipgc='t'`, GoatCounter's own opt-out; keep both outside `S`. "Delete all" clears both, so the banner asks again, and Undo restores them.
- To run it, use the local live-reload server (see Preview below), not `file://`.

## Preview (always)

- Whenever you work on the UI, first make sure a local live-reload server is running, then open the app at its `http://localhost` address in the browser (Claude in Chrome, which is connected to Brave).
- Start it in the background from the project root: `npx --yes live-server --port=8080 --no-browser`. If port 8080 is busy, reuse the server already running there instead of starting a second one.
- Don't add `live-server` to the project (no `package.json`); `npx` runs it on the fly.
- After each change, check the result in the browser yourself (screenshot, click through the flow, read console errors) before saying it's done.
- Leave the server running at the end of the session and tell the user the URL.

## Code notes

- State is the object `S` (`rate2` = steps counted in `rmin` minutes, `rmin`, `goal`, `logs`, `locked`, `setup` = got past the first-run card, `paced` = pace set, so Log time works), saved to `localStorage` under the key `indoor-steps-v1`.
- If you change the shape of `S`, keep old saved data loading correctly. The loader merges the saved data over the defaults and only checks that `logs` is an array. Users' only copy of their data is in localStorage, plus the Backup and restore export.
- `render()` redraws the UI from `S`. Call `save()` and then `render()` after you change `S`.
- Days are grouped by local date with `dayKey()` (YYYY-MM-DD).
- **Languages:** English, Greek, Spanish, German, French, in the dictionary `T`. English static text stays in the HTML, marked `data-i` (innerHTML), `data-il` (aria-label) or `data-ip` (placeholder), and is read from it at start; JS-built text goes through `tr(key, ...args)`. Any new or changed user-facing text needs all five languages. Numbers and dates use `LOC` (`fmt`, `toLocale…`), never a hard-coded locale.
- The language choice is `st-lang` in localStorage, outside `S`; Delete all and restore leave it alone. Without a choice, the browser's language (`navigator.languages`, read locally only) picks one, falling back to English. Pickers: chips on the setup card and a select in the header.
- The code is compact, so match the existing terse style.

## GitHub

- Repos always go under the personal account **ManolisPapd**, never under an organization. That covers new repos, forks and transfers.
- Remote: `https://github.com/ManolisPapd/step-tracker.git`

## Workflow

- Every change goes through a pull request. Never commit directly to `main`.
- Claude opens the PRs itself from the terminal, without a browser. The user reviews them on github.com. `gh` isn't installed, so use the helper `~/.claude/scripts/ghpr.js`, which calls the GitHub API with the token from Git Credential Manager:
  - `node ~/.claude/scripts/ghpr.js create main "<title>" <bodyFile>` opens a PR from the current branch.
  - `node ~/.claude/scripts/ghpr.js state [branch]` reports whether that branch's PR is open, closed or merged (squash merges included).
- Before making a change, check whether the current PR has been merged or closed with `ghpr.js state`:
  - **Still open:** commit and push the change to that PR's branch.
  - **Merged or closed:** update `main` (`git checkout main && git pull`), then start a new branch and open a new PR.
