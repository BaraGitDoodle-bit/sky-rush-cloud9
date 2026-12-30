# AI_SHOWCASE — Sky Rush

## How AI actually helped build Sky Rush

Sky Rush is a 45-second booth reflex game built for Category 3 of the
Cloud9 x JetBrains "Sky's The Limit" Hackathon. It was built by one
developer directing two AI agents in parallel, with a genuine JetBrains
Junie CLI session (BYOK) as part of the workflow. Junie Lite was not used.

### The workflow that worked
1. **Spec before code.** The booth constraints came first: 45-second rounds,
   rules understandable in 3 seconds, no install, no accounts, works on any
   screen. Every feature had to survive that filter.
2. **Agents built, a human verified.** AI agents produced the single-file
   game, demo video, and submission text. Nothing shipped on an agent's
   word alone — the game was syntax-checked, the demo was played live, and
   the repo and video links were opened and confirmed before submitting.
3. **The catch that mattered.** The first demo video opened with
   `TIME NaN / COMBO xNaN` on the HUD and had long frozen segments. It was
   rejected, re-recorded, and only the clean capture (SCORE 0, TIME 45,
   COMBO x1) was published. AI speed is worthless if the evidence is broken.
4. **Honest tool claims.** An empty `.junie/` folder is not evidence of
   JetBrains use, so no JetBrains claim was made until a real Junie CLI
   session had run. The submission says exactly which route was used.

### What AI did not do
- It did not invent users, revenue, or results. Confirmed earnings behind
  this workflow were $0 when Sky Rush was submitted, and the submission
  does not pretend otherwise.
- It did not replace verification: eligibility, region restrictions, and
  an enabled Submit button were checked from the actual account before
  anything was filed.

### Links
- Live demo: https://sky-rush-cloud9.tohamubarak110.workers.dev/
- Repo: https://github.com/BaraGitDoodle-bit/sky-rush-cloud9
- Demo video: https://youtu.be/BeExq2XxsCY
