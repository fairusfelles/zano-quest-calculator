# Zano Quest Pool Calculator

A free community tool for [Zano Quest](https://quest.zano.org) Season 1. It helps participants estimate their share of the 500 ZANO prize pool, plan XP across every onboarding task, and check alias name format before registering.

**Live tool:** https://fairusfelles.github.io/zano-quest-calculator/

## Features

### 1. Pool share calculator
Zano Quest pays out proportionally: your XP divided by total season XP, times the prize pool. Enter your XP, drag the total-XP estimate (50,000–2,000,000) or use the 100k / 250k / 500k / 1M presets, set the prize pool and ZANO price, and see your pool share, ZANO payout, and USD value. A comparison table shows your payout at every preset, and a copy button shares your estimate as text.

### 2. XP planner
A checklist of all 18 onboarding steps (X connect plus the 17 Learn-to-Earn tasks) with their XP values, including the 1,000 XP completion bonus when everything is ticked. Your planned total feeds straight into the calculator. A content XP estimator applies your follower-tier multiplier (Bronze ×1, Silver ×1.5, Gold ×2, Platinum ×3) to the content quality tiers (Basic 50, Good 150, Excellent 500, High-Impact 800–1,500) and shows XP per post and for 5/10/20 posts.

### 3. Alias name checker
Type a desired Zano alias and get instant per-rule feedback: 6–25 characters, lowercase letters/digits/dots/hyphens only, names under 6 characters flagged as premium (Core Team giveaways or the Alias Auction), plus the 0.01 ZANO registration cost. Format only — on-chain availability is checked in the wallet.

### 4. Season 1 facts card
The key numbers in one place: 500 ZANO pool, contributions close Dec 31, 2026 at 16:04 UTC, flat 0.01 ZANO network fee (100% burned), alias and Confidential Asset creation at 0.01 ZANO each, and the 4,100 XP full-onboarding total. Links to Zano Quest and the official docs.

## How to use

1. Open the [live tool](https://fairusfelles.github.io/zano-quest-calculator/) on any phone or desktop browser — no install, no sign-up.
2. In the XP planner, tick the tasks you plan to finish and add your expected content posts.
3. In the calculator, try the total-XP presets to see a realistic payout range.
4. Before registering an alias, run the name through the checker.

## Tech

Single static HTML file with inline CSS and JavaScript. No frameworks, no external assets, no tracking, no backend. Works offline once loaded. Mobile-first dark theme echoing quest.zano.org.

## Disclaimer

Built for the Zano Quest community. Not affiliated with the Zano team. Estimates only — actual payout depends on final total XP at season close.

## License

MIT — see [LICENSE](LICENSE).
