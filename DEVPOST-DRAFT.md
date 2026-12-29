# Draft submission — Cloud9 x JetBrains: Sky's The Limit (Category 3: Event Mini Game)

Deadline: 12 Jan 2027, 11:00 AM PT = 13 Jan 2027, 02:00 WIB
Official: https://cloud9.devpost.com/rules

## Project name
Sky Rush — 45-Second Booth Reflex Game

## Tagline
A zero-install reflex game for the Cloud9 booth: 45 seconds, tap targets,
chain combos, dodge the red ones, chase an S rank.

## What it does
Sky Rush is a single-file browser mini game designed for event-booth throughput.
A round lasts 45 seconds. Blue targets score +1, gold targets +5, red targets
cost −3 and reset the combo. Every five consecutive hits raises the score
multiplier, missed clicks break the chain, and target lifetime shrinks as the
round progresses, so the last ten seconds feel frantic. The end screen reports
score, accuracy, an S–D rank, and a persistent local best score that invites an
immediate rematch — exactly the loop a booth queue needs.

## How we built it
Vanilla HTML/CSS/JavaScript in one self-contained file: no dependencies, no
build step, no network calls, so it runs on any booth display, tablet, or phone
and survives flaky venue Wi-Fi. Pointer events unify mouse and touch input;
`localStorage` keeps the best score between players.

## Challenges
Tuning difficulty inside 45 seconds: spawn rate, target lifetime decay, and the
combo curve were balanced so a first-time player scores in the 20s–40s while a
sharp player can break 90 for the S rank. Avoiding accidental chain-breaks from
target expiry (only real misses and red targets reset the combo).

## What's next
Booth leaderboard mode (enter initials, top-10 of the day), a two-player
split-screen duel, and per-event reskins for Cloud9 match days.

## Built with
HTML, CSS, JavaScript

## TODO sebelum submit (jujur, jangan diklaim sebelum benar)
- [ ] Gunakan ≥1 tool JetBrains sungguhan (Junie / WebStorm) untuk iterasi
      berikutnya dan dokumentasikan buktinya (rules mewajibkan; prototype awal
      ini belum memakai JetBrains)
- [ ] Push ke repo publik + lisensi MIT
- [ ] Deploy demo publik (Cloudflare Pages / GitHub Pages)
- [ ] Video demo ≤3 menit di YouTube
- [ ] Register Devpost + Join hackathon (akun Bara)
