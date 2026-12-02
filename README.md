# Zano Quest Pool Calculator

A free community tool for **Zano Quest Season 1** (500 ZANO prize pool, contributions close Dec 31, 2026, 16:04 UTC). It helps participants see what their XP might actually be worth before the season ends — and fixes the mobile wallet-connect failure that blocks the on-chain quests.

**Live:** https://fairusfelles.github.io/zano-quest-calculator/

## Features (v2)

1. **Pool share calculator** — your XP ÷ total season XP × pool, with scenario presets and a live ZANO price auto-filled from the official Zano explorer API (`explorer.zano.org/api/price`). Downloadable 1200×630 PNG share card for X posts.
2. **Leaderboard & total-XP estimator** — the quest backend requires sign-in, so there is no public live feed. The tool ships a dated public snapshot (top 5 from the quest landing page) plus a paste helper: paste leaderboard rows and it parses XP values, sums the visible floor total, estimates your rank, and feeds ×1/×2/×4/×8 scenarios into the calculator.
3. **XP planner** — all 18 onboarding steps (X connect + 17 tasks) with XP values, the 1,000 XP completion bonus, and a content XP estimator by follower tier and quality tier.
4. **Pace planner** — live countdown to the Dec 31, 16:04 UTC close; enter a target ZANO payout and get required XP and XP-per-day from today at any total-XP scenario.
5. **Alias checker & suggester** — validates a name against the Zano alias rules (6–25 chars, lowercase a–z 0–9 dots hyphens, premium under 6), generates valid alternatives with one-tap copy, and checks **live on-chain availability** via binary search over the explorer's sorted alias registry (`get_aliases` + `get_info` alias count). Explorer API is CORS-open and documented at explorer.zano.org.
6. **Mobile Connect Rescue** — step-by-step fix for "Failed to connect the wallet" in the Zano Mobile app: use the in-app Browser (not Chrome), wait for sync, approve the Access Request and sign message, and register an alias first if connect fails instantly (Companion identity is alias-based; alias fee 0.01 ZANO).
7. **Live network stats** — block height and registered-alias count from the explorer API.
8. **EN/ID language toggle** — full English and Indonesian UI.

## How to use

Open the live link on any phone or desktop browser. No sign-up, no tracking, no wallet connection required. The only network calls are read-only requests to the public Zano explorer API (price, network info, alias registry).

## Tech

Single self-contained `index.html` (inline CSS/JS, no external assets), mobile-first. Hosted on GitHub Pages. Estimates only — actual payout depends on final total XP. Not affiliated with the Zano team.

## License

MIT
