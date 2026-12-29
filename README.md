# Sky Rush — 45-Second Booth Reflex Game

A zero-install mini game built for an esports event booth: one 45-second round,
no tutorial needed, playable with mouse or touch on any screen.

**Live demo:** https://sky-rush-cloud9.tohamubarak110.workers.dev/

## How to play

Open `index.html` in any modern browser, or serve this folder with any static host:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

- Blue target: **+1** · Gold target: **+5** · Red target: **−3 and combo reset**
- Every 5 consecutive hits raises the combo multiplier (x2, x3, …)
- Missed clicks break the chain; target lifetime shrinks as the round heats up
- End screen shows score, accuracy, rank (S–D), persistent local best, and a
  local booth top-10 leaderboard with 3-letter initials
- Space/Enter starts or restarts; the round auto-pauses when the tab is hidden

## Why it fits a booth

- Round length 45 seconds → high throughput and an instant rematch loop
- One-button rules a passer-by understands in 3 seconds
- Big touch targets, high contrast, works on a phone, tablet, or booth display
- No accounts, no network calls, no assets to load — a single self-contained HTML file

## Tech

Vanilla HTML/CSS/JavaScript, no dependencies, no build step.
Best score and booth leaderboard persist via `localStorage`.

## Hackathon

Built for Category 3 (Event Mini Game) of the Cloud9 x JetBrains
"Sky's The Limit" Hackathon 2026. See `DEVPOST-DRAFT.md` for the submission text.

## License

MIT — see `LICENSE`.
