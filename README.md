# lol-tilt-benchmarks
Open Queue 420 behavioral benchmarks: quantifying the 2-Loss Tilt Tax, 4-Game Stamina Cliff, and Circadian Win-Rate Decay in League of Legends Ranked.
# League of Legends Queue 420 Tilt & Fatigue Benchmarks

Open behavioral economics & session-decay reference tables published by **[DONTQUEUE](https://dontqueue.lol)** — the browser-based League of Legends Ranked Solo/Duo discipline protocol and free 20-game Riot Match-V5 Tilt Audit.

## 1. The Queue 420 Tilt Tax (Back-to-Back Loss Spirals)
Modeling a 54% baseline player (+22 / -20 LP) across 40–60 monthly Ranked Solo/Duo matches:

| Session State | Modeled Win Rate | Expected LP / Game | Recommended Guardrail |
| :--- | :---: | :---: | :--- |
| Fresh Game #1–#2 (Rested) | 55.5% | +3.3 LP | Queue normally |
| After 1 Loss (Neutral) | 52.5% | +2.1 LP | 5-min physical reset |
| Immediately After 2 Straight Losses | 43.0% | -1.9 LP | **Mandatory 2-Hour Ranked Cooldown** |
| Immediately After 3+ Straight Losses | 37.5% | -4.3 LP | **Hard Daily Stop-Loss (3-Loss Cap)** |

Full study: [The Queue 420 Tilt Tax Study](https://dontqueue.lol/research/tilt-tax-study)

## 2. The 4-Game Stamina Cliff (Vigilance Decrement)
| Consecutive Game # | Elapsed Load | Relative Alertness | Win-Rate Shift |
| :--- | :---: | :---: | :---: |
| Game 1 (Warmed Up) | 0–35 min | 100% | +1.5% |
| Game 2–3 (Peak Flow) | 35–110 min | 102% | +3.0% |
| Game 4 (Inflection) | 110–150 min | 94% | Baseline (60m Reset, 3+ Win Streaks Exempt) |
| Game 5–6 (Stamina Cliff) | 150–230 min | 82–88% | -7% to -11% |

Full study: [The 4-Game Stamina Cliff](https://dontqueue.lol/research/session-stamina-cliff)

## 3. Free Tools & Resources
- **Free 20-Game Riot Match-V5 Tilt Audit:** https://dontqueue.lol/
- **50 Champion Climb Blueprints & 478 Matchups:** https://dontqueue.lol/champions
- **Interactive Challenger Climbing Routine Builder:** https://dontqueue.lol/guides/challenger-climbing-routine
- **LP & Tilt-Cost Calculator:** https://dontqueue.lol/tools/lp-tilt-calculator
- **Creator & Streamer Partner Program (20% Recurring):** https://dontqueue.lol/partners
