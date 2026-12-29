# How JetBrains Junie CLI was used on Sky Rush

This session ran **JetBrains Junie CLI** directly in the project VM, using a **BYOK (bring-your-own-key) custom model** instead of a bundled JetBrains-hosted model. The model was registered in `.junie/models/megaseek.json` as an OpenAI-compatible provider (`Megaseek DeepSeek`, model `deepseek-v4.1-flash`, endpoint `https://api.megaseek.dev/v1/chat/completions`), with the API key injected from the `MEGASEEK_API_KEY` environment variable. That let Junie drive the repo with the team's own provider credentials and no JetBrains AI subscription.

## What Junie did in this session

- **Reviewed `index.html`** (the single-file Sky Rush game) and compared it with the deployed copy, spotting an opening-HUD bug: the live version declared gameplay counters without initial values (`let score, timeLeft, streak, hits, shots, ...`), so the first `hud()` call before a round started rendered `NaN` / empty values.
- **Hardened the HUD against non-finite values** with a small `num()` helper and explicit initial state (`score = 0`, `timeLeft = ROUND`, `streak = 0`, `hits = 0`, `shots = 0`), so Score, Time and Combo always read `0`, `45`, `x1` on load.
- **Guarded accuracy and persistence**: accuracy now handles zero shots, corrupted `skyRushBest` falls back to `0`, and malformed `skyRushBoard` JSON no longer breaks the board or end screen.
- **Verified without breaking gameplay**:
  - Parsed the inline script with Node to confirm syntax.
  - Launched the page in headless Chromium via Puppeteer with poisoned `localStorage` (`skyRushBest="oops"`, invalid board JSON): opening HUD showed `0 / 45 / x1`, no `NaN` anywhere in the document.
  - Played a round, triggered the end screen, and confirmed `Rank C — Warming up · Accuracy 40% (4/10)` with no `NaN` and no page errors.
  - Left spawn logic, combo multiplier, timer, leaderboard and controls untouched.

## Why this workflow helped

Junie CLI inspected the existing game end-to-end in one session, traced the bug from rendered output back to the uninitialized `let` declaration, applied a minimal patch, and ran a browser-level smoke test — all inside the terminal with a custom BYOK model, keeping the project zero-dependency and self-contained.
