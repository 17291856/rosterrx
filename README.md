# RosterRx

Fair, rule-compliant nurse rosters in seconds, with one-click repair when someone calls in sick.
Runs entirely in the browser: one HTML file, no server, no dependencies, no patient or staff data leaves the page.

Built for **GenHacks 2026** (Healthcare & Environmental track).

## The problem

Nurse rosters are often still built by hand. A tired planner filling slots first-come-first-served tends to produce
night-to-day turnarounds, six-day streaks, ignored day-off requests and uneven workloads. Those roster problems are linked
to fatigue and burnout, and when someone calls in sick the whole week has to be reshuffled by hand.

## What it does

- Builds a roster for 6–24 nurses over 7–28 days with configurable Day / Evening / Night staffing.
- Hard rules (broken rules are penalised ×100 and highlighted in red):
  - every shift is covered by the required headcount
  - no Night→Day, Night→Evening or Evening→Day turnaround (rest period)
  - at most 5 consecutive working days
  - nobody is scheduled while marked as called in sick
- Soft goals: grant day-off requests, split total shifts / nights / weekend shifts evenly, avoid over-staffing, keep the same shift type on consecutive days.
- Shows quality metrics live and compares against a naive first-come roster.
- **Call-out repair:** click a worked shift to mark that nurse sick. The roster is re-optimised starting from the published one, with a penalty for every changed cell, so only a handful of shifts move (changed cells get a white frame).
- Export the roster as CSV.

## How it works

The roster is a nurses × days grid of {Off, D, E, N}. RosterRx uses **simulated annealing**:

1. Start from a naive roster.
2. Repeatedly propose a move: change one cell, or swap two nurses' shifts on the same day.
3. Always accept an improvement. Accept a worse roster with probability `exp(-Δ/T)`, where the temperature `T` cools geometrically from 40 to 0.05. Early on this lets the search escape dead ends; late it settles into a good roster.
4. Energy = 100 × rule violations + unfairness (variance of shifts, nights and weekends) + ignored requests + over-staffing.

For call-out repair the search is warm-started from the published roster at low temperature, and if it gets stuck it reheats automatically.
Everything is plain JavaScript (see `index.html`); the annealer is a small resumable object so the UI can animate it.

## Results on the bundled demo case (12 nurses, 14 days, seed 7)

The search is randomised, so exact numbers vary slightly between runs; these are from the recorded demo run.

| | Naive first-come fill | RosterRx |
|---|---|---|
| Rule violations | 23 | 0 |
| Day-off requests granted | 21% | 100% (19/19) |
| Shifts per nurse | 7–12 | 9–10 typical (10–10 in the demo run) |
| Nights per nurse | 0–5 | 2–3 |

Optimisation takes about 1–3 seconds in the browser. In a stress test (3 wards, 12 random call-outs) every repair ended with 0 rule violations and changed 3.5 cells on average (max 6).
Largest tested ward (24 nurses × 28 days) solved with 0 violations in about 3 seconds. If the ward is simply understaffed (for example 6 nurses covering 5 slots a day for two weeks) no roster can satisfy the rules, and the app says so.

## Run it

Open `index.html` in any modern browser. Nothing to install.

`index.html?step=250` slows the animation down (used for the demo video).

## Honest limitations

- Synthetic data only; the day-off requests are randomly generated. This is a prototype, not a certified clinical scheduling product.
- Rules are a simplified set (rest, streak, coverage, fairness). Real wards also have skill mix, contracts, leave balances and union rules.
- The annealer finds a very good roster, not a provably optimal one.

## AI disclosure

This project was designed and written with the help of an AI coding assistant (Claude by Anthropic), and tested with headless Chrome. No third-party libraries or assets are used.

## License

MIT
