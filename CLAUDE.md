# CLAUDE.md

## Project

Indoor Steps: a single-file web app (`index.html`) for logging indoor walking. Everything lives in that one file: markup, a `<style>` block and a `<script>` block.

- **No build step, no dependencies, no frameworks.** Don't add `package.json`, bundlers, CDNs or extra JS/CSS files. Keep it as one self-contained `index.html`.
- To run it, open `index.html` in a browser.

## Code notes

- State is the object `S` (`rate2`, `goal`, `logs`, `locked`), saved to `localStorage` under the key `indoor-steps-v1`.
- If you change the shape of `S`, keep old saved data loading correctly. The loader merges the saved data over the defaults and only checks that `logs` is an array. Users' only copy of their data is in localStorage, plus the Backup and restore export.
- `render()` redraws the UI from `S`. Call `save()` and then `render()` after you change `S`.
- Days are grouped by local date with `dayKey()` (YYYY-MM-DD).
- The code is compact, so match the existing terse style.

## GitHub

- Repos always go under the personal account **ManolisPapd**, never under an organization. That covers new repos, forks and transfers.
- Remote: `https://github.com/ManolisPapd/indoor-steps.git`

## Workflow

- Every change goes through a pull request. Never commit directly to `main`.
- Claude opens the PRs itself. `gh` isn't installed here, so it uses Claude in Chrome on github.com, where the user is signed in.
- Before making a change, check whether the current PR has been merged or closed. Look at the PR page; `git fetch` plus the branch state alone won't show a squash merge.
  - **Still open:** commit and push the change to that PR's branch.
  - **Merged or closed:** update `main` (`git checkout main && git pull`), then start a new branch and open a new PR.
