# Frontline V2.2 — field test

**Private playable test:** [Open Frontline V2](https://frontline-v2-field-test-jh13.jessejack13.chatgpt.site)

Source: [index.html](index.html). This branch is separate from V1 (`main`).

## Changes
- 3×3 Command Center, four five-tile no-build access roads, and a three-tile HQ construction radius.
- Walls connect to structures and do not upgrade. Other construction rules remain unchanged.
- Six selectable team colors. Enemy colors rotate every ten stages, always excluding the player's color.
- Simulation checks: all stages 1–100 in Roam and Path have reachable enemy routes; no terrain or construction can occupy the access roads; the wave-one sample cleared at 14/20 hearts; HQ upgrade adds five current and max hearts.

## Optional GitHub Pages setup
The `docs/` directory contains the exact same standalone game as the root `index.html`, with no other games or files. If your GitHub plan supports **private site visibility**, choose Settings → Pages → Deploy from a branch → `frontline-v2` → `/docs`, and verify the site access is private before enabling it. Private repository visibility alone does not make Pages private. Do not enable a public Pages site if you want the game private. Keep both HTML copies in sync for future releases.

The separate private test link remains available even without GitHub Pages.

## Other games (unchanged)


## [🎮 Play Frontline](https://frontline-free-roam-jh13.jessejack13.chatgpt.site/)

[Previous Frontline build — before free tower placement](https://frontline-free-roam-jh13.jessejack13.chatgpt.site/previous/)

## [🚂 Play Little Valley Railway](https://little-valley-railway-j13.jessejack13.chatgpt.site/)

## [Play Frontline Sandbox](https://frontline-sandbox-jh13.jessejack13.chatgpt.site)

Use **Edit numbers** to test settings on this device. Choose **Restore defaults** and **Apply & restart** to undo experiments. Sandbox progress is separate.

[View the sandbox code](sandbox/index.html) · [Edit the sandbox copy](https://github.com/jessejack13/Frontline/edit/main/sandbox/index.html)

Search for `labSpec` for starting values, `drawBunker` for bunker graphics or `paintInfantry` for troops. Download the edited HTML and open it in a browser to test source changes. GitHub edits do not automatically publish to the hosted game.
