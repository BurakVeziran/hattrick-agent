# Player development, stamina and youth studies

Use for planning comparisons alongside [core training](core-training.md), [player modifiers](xp-form-loyalty.md), [core youth](core-youth.md) and [coach/staff operations](../coach-staff-operations.md). Reviewed 2026-11-04; [coverage and limits](research-evidence.md) records coverage, age of studies and corrections. No table here authorises a setting change.

## Senior minutes and stamina

Training baseline, rechecked 2026-11-04:

- A maximum of 90 best eligible minutes per player per week. League, cup and ordinary friendlies count equally; matches for a previous club do not supply training at the new club. Individual match orders do not change position-based training eligibility.
- Stamina: at least 90 played minutes receives the full team effect; fewer minutes receive 75% plus a minute-based share; healthy non-players receive half; injured players receive none. Bruised players can receive the non-player effect. This is distinct from ordinary skill-training eligibility.
- Higher intensity supports training and form but increases injury exposure. Reducing it can temporarily raise spirit; the timing requirement is at least one daily update before training. Raising intensity again lowers spirit. This is a strategic trade-off, not a routine trick to execute.
- Only winger-in-playmaking and wing-back-in-crossing are explicit half-training cases in this baseline. General brackets do not establish universal 50%/16% coefficients.

For planning, `intensity × (1 − stamina_share)` describes the portion left for skill training, not a complete speed formula or a promised skill-pop date. The historical stamina model uses five-minute steps and was updated in 2020:

| Stamina | First-half mean | Second-half mean | Match mean | At 90 minutes |
|---|---:|---:|---:|---:|
| Poor (3) | 90.8% | 63.8% | 77.3% | 40% |
| Weak (4) | 93.8% | 73.8% | 83.8% | 50% |
| Inadequate (5) | 96.1% | 83.3% | 89.7% | 60% |
| Passable (6) | 97.9% | 90.8% | 94.4% | 70% |
| Solid (7) | 99.2% | 96.1% | 97.6% | 80% |
| Excellent (8) | 99.9% | 99.2% | 99.5% | 90% |

These rounded historical values differ slightly from the existing alternative historical end-minute table (for example 59% vs 60%). They are not two exact laws to combine. Half-time recovery varies; the reviewed model's “+10 points” caption is only a shortcut (its own inadequate row goes 80% at 45 to 100% at 50). Pressing and extra time need separate estimates.

The reviewed model's age × stamina-share matrix is a **steady-maintenance estimate**, not next week's outcome. At 10% it shows roughly level 8− around ages 23–24 but about 5 at age 32; at 20%, roughly level 8 at age 24 and 6+ at age 32; at 30%, roughly 8–9 near 23–24 and 7 at age 32. Hidden sublevels, minutes and past training change the trajectory. Its `average age − 10` heuristic is not a manager setting rule; optimise for actual trainees, older competitive players and minutes.

### Comparing several ages at one stamina share

Use the [complete age/share matrix](player-development-data.md) separately for each player. For a target of at least displayed level 8, find the smallest tested share meeting that target for each age, then take the **maximum** of those requirements. The average-age shortcut does not satisfy every individual constraint. In this model, ages 26/30/33 at 15% give about 7+/6+/6−; their respective target-8 requirements are 19/32/43%, so all three need 43%. The rounded mean age of 30 would suggest only 20% under the shortcut. These are long-run maintenance comparisons within the 10–50%, age-17–36 grid, not instructions to set 43% or promises of immediate gains. If a target is absent from the grid, report that limitation rather than extrapolating a guaranteed setting.

At 100% intensity, 20% stamina allocates 20% to stamina and 80% to the selected skill; at 90% intensity, the corresponding shares of full intensity are 18% and 72%. Coach level is not a multiplier on the stamina share. Compare the lost skill-training opportunity, actual minutes and the approved development plan before adopting any compromise.

## Player and staff interpretation

Use the existing relative position-contribution table for lineup comparisons. Its percentages compare positions **within each contribution column**. They are not percentages of final team ratings. General crowding does not reduce training credit: three IMs remain trainable despite a per-player rating penalty. Keep captain/organisation estimates in [tactics detail](tactics-detail.md).

The player's XP contribution is a sector-rating adjustment in this model, not an extra universal skill point. Existing [XP/form/loyalty notes](xp-form-loyalty.md) preserve its formula and limits. TSI changes with form and is not a position-specific strength or market-value measure. Do not select a starter solely by TSI or stars.

The coaching reference includes imported efficiency and currency tables. Keep their costs and 105.3% training-speed comparison out of live budgeting: official coach levels, UI speed footnotes, 16-week conversion eligibility, leadership, playing-status choice and current quotes govern. Assistant/form-coach/psychologist effects are tendencies, not guaranteed next-update results for an individual.

The wage reference helps frame wage components and sponsorship comparisons. Its wage table is labelled season 50 and its simplified equation omits important context. Use live wages and official currency pegs for a budget. Its discussion of promotion/relegation sponsorship effects suggests comparing like-for-like division/season conditions, not treating last week's income as a permanent baseline. Weather frequencies around 15.9/34.4/34.3/15.3% are historical aggregate observations; use the actual fixture forecast for preparation.

## Youth training: speed versus information

The 2020 youth model contains combination and Individual-training estimates, with later game reforms added. They are planning estimates, not a newly measured cohort. The two youth systems are mutually exclusive; the detailed coefficients below remain estimates.

For an eligible position, normal secondary training is modelled as two-thirds of primary. Doubling the same skill applies a 20% reduction to their sum: `(1 + 2/3) × .8 = 1.333`. It can be deliberate when the cap is known and speed matters; it sacrifices separate secondary discovery. Do not present “never double” as an instruction.

The reviewed model's **training-type strength** and **secondary allocation** are separate multipliers. Its 87.5% for extended passing, 66.4% for wing-attacks, 47.8% for defensive positions and 45.7% for shooting are not all final secondary gains. With the normal secondary factor, the displayed combinations give approximately 58% passing, 44% winger, 32% defending, or 30% scoring plus 14% SP respectively. Keep the chosen training type and player's position with every number. Do not multiply same-skill 133% by two-thirds again.

### Selected outputs from all 24 inspected combinations

The numbers below are the reviewed model's rounded skill gains relative to one full primary session. Groups describe example eligible positions, not mandatory lineups. Unlike the UI's aggregate bars, separate skills are kept separate: 100 defending + 67 passing is **not** 167% defending.

| Primary + secondary | Priority eligible group and displayed training |
|---|---|
| Defending + Defending | Defenders: about 133% DEF |
| Defending + Defensive positions | Defenders: about 132% DEF |
| Defending + Individual | CD expected: about 117 DEF + 17 PS + 10 PM + 7 SP |
| Defending + Extended passing | Defenders: 100 DEF + 58 PS |
| Defending + Winger | WB: 100 DEF + 33 WG |
| Defending + Scoring | Defenders: 100 DEF + 11 SC; FW: 17 DEF + 67 SC |
| Playmaking + Playmaking | IM: 133 PM; W: 67 PM |
| Playmaking + Individual | IM expected: 115 PM + 15 PS + 13 DEF + 7 SP |
| Playmaking + Passing | IM: 100 PM + 67 PS; W: 50 PM + 67 PS |
| Playmaking + Defensive positions | IM: 100 PM + 32 DEF |
| Playmaking + Shooting | IM: 100 PM + 30 SC + 14 SP |
| Winger + Winger | W: 133 WG; WB: 67 WG |
| Winger + Wing attacks | W: 144 WG; WB: 58 WG; FW: 57 WG |
| Winger + Individual | W expected: 110 WG + 14 PS + 8 PM + 7 SP + 7 DEF |
| Winger + Passing | W: 100 WG + 67 PS |
| Winger + Shooting | W: 100 WG + 30 SC + 14 SP |
| Winger + Defensive positions | W: 100 WG + 32 DEF |
| Scoring + Scoring | FW: 133 SC |
| Scoring + Shooting | FW: 130 SC + 14 SP |
| Scoring + Individual | FW expected: 110 SC + 17 PS + 7 WG + 7 SP |
| Scoring + Passing | FW: 100 SC + 67 PS |
| Scoring + Wing attacks | FW: 100 SC + 44 WG |
| Passing + Extended passing | IM/W: 158 PS; FW: 110 PS |
| Individual + Passing | IM expected: 90 PS + 22 PM + 19 DEF + 10 SP |

The Individual rows are **expectations over random outcomes**, not simultaneous certain gains in all those skills. Other skill/position allocations and osmosis are lower-priority details in the original selector. The reference lineup sometimes omits a keeper or other low-effect group from its displayed bars; do not infer that it prescribes fewer than eleven players. Youth friendlies have their own 80% effectiveness since the 2023 change; do not apply that factor twice or confuse it with the .8 duplicate-training penalty.

### Individual training probability matrix

Skill chosen according to the position with the most played minutes. Columns sum to 100% in this model. A maxed skill can still be selected, making it a poor option for narrowly targeted development.

| Skill chosen | GK | CD | WB | W | IM | FW |
|---|---:|---:|---:|---:|---:|---:|
| GK | 40% | 0 | 0 | 0 | 0 | 0 |
| DEF | 42% | 37% | 32% | 15% | 28% | 0 |
| PM | 0 | 27% | 18% | 20% | 39% | 0 |
| PS | 0 | 26% | 17% | 21% | 23% | 26% |
| WG | 0 | 0 | 23% | 34% | 0 | 26% |
| SC | 0 | 0 | 0 | 0 | 0 | 38% |
| SP | 18% | 10% | 10% | 10% | 10% | 10% |

Conditional on choosing a skill, the reviewed model's primary-equivalent Individual amounts are approximately PS 100%, DEF on GK 82%, other DEF 68.5%, PM 56.5%, WG 42.5%, SC 40%; SP is explicitly an assumption. Apply the primary/secondary factor to the conditional amount, then the selection probability when calculating an expectation. Do not multiply the selected-skill amount directly by every column as if all skills trained in one match.

For a CD with Defending + Individual, the reviewed model's example has a 37% chance of about 146% DEF; otherwise the primary DEF remains with a possible PM/PS/SP outcome. The chart's approximately 117% expected DEF is consistent with `100 +.37 × .685 × 2/3 × 100`, not a guarantee of 146%.

### Applying this to a prospect

First identify the prospect, known current/cap information, eligible positions, promotion window and actual next fixture. Choose between targeted training, Individual uncertainty and discovery. Keep the existing reveal-minutes/lineup rules; a random-skill probability matrix is not a reveal guarantee. Compare youth systems using workload, development control, costs and the actual pipeline; the reviewed model's historical average TSI figures do not establish future promotion value.

## Expanded numerical and scouting references

Additional age/speed comparisons estimate youth slowdown at about .275% per week of age and a 17-year-old primary session at 40–45% of a senior session under a level-4 coach, two level-5 assistants and 10% stamina. Scoring-and-set-pieces training has a separate reported +22% SP effect for the youth taker and keeper. Keep these historical scenario coefficients distinct from the senior +25% SP bonus and the friendly 80% factor.

A player credited with no complete minute receives no match-based training, form or XP from that appearance; a new signing's previous-club minutes do not carry into the new club's training. The historical non-player stamina assumption is 50%, subject to health eligibility. Hidden sublevels, the weekly update and actual minute evidence still decide what occurred.

[Player/development data](player-development-data.md) retains the complete age/share matrix, minute curves, historical staff/wage figures, the alternative youth matrix and all 24 allocation choices including other player groups. [Youth scouting studies](youth-scouting-studies.md) adds scouting/reveal interpretation and distinguishes the competing probability/speed models. Extended-passing coefficients differ between versions (87.5% versus 88.7%); preserve the discrepancy.
