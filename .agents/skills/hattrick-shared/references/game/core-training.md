# Training and player development

> Reference notes. Historical figures and strategic prescriptions are not fully revalidated. Follow the skill entrypoint's verification requirements and the club strategy; recheck consequential numbers before acting. A dated check applies only to the stated section.

Core section of the hattrick skill, loaded on demand. Deeper tables live in the other `references/` files it points to.

## Core Mechanics
- Training updates Thursday or Friday depending on country. Read the team country schedule and displayed time zone; do not assume Thursday night.
- Only players who **played the correct position for 90 minutes** receive full training.
- Players fielded for <90 min receive proportional (minute-based) training. If a player has played multiple positions in a week, the engine picks the combination giving the best training (still capped at 90 min).
- A second eligible fixture can train a different group of players. It does not increase the weekly cap for the same player. Check for an existing cup/friendly before arranging another match.
- A player red-carded as soon as he enters the field gets **no training, no form, no XP** (he didn't complete a single full minute).
- Max 100% training intensity; stamina share cuts into skill training. Formula: `Skill Training = Intensity − (Intensity × Stamina%)`.
- New player purchases: matches played for previous teams **do not count** for training. Stamina is treated as if 0 minutes played that week (= 50% stamina training). Form does take previous matches into account.

Minutes, stamina eligibility and bracket interpretation were rechecked on 2026-11-04. Healthy non-players receive half stamina effect; injured players receive none. See [development studies](development-studies.md) for historical stamina age/share estimates and the distinction between current performance, maintenance level and next week's gain.

## Training Types

Training bracket convention: no brackets = full training effect, (single brackets) = small effect, ((double brackets)) = very small "osmosis" effect. The explicit half-training cases are **wingers receive half training in Playmaking, and wing backs receive half training in Crossing**. All other positions follow the bracket scale above.

The current interface may group choices as **concentrated skill training**, **extensive skill training**, and **combined skill training**. These are presentation categories, not new eligibility rules: extensive choices spread slower training over more positions, while combined choices train two skills more slowly than training either one alone. Use the position table and the live help text for the exact credited positions and relative effect.

| Training | Skill developed | Who gets it | Match formation tips |
|----------|-----------------|-------------|----------------------|
| Goalkeeping | Goalkeeping | Goalkeepers | Any |
| Defending | Defending | Defenders, ((all on field)) | 5-3-2, 5-4-1, 5-5-0 |
| Defensive positions | Defending | (GK, defenders, IMs, wingers), ((all on field)) | Any |
| Playmaking | Playmaking | IMs, wingers at 50%, ((all on field)) | 3-5-2, 4-5-1 |
| Crossing (Winger) | Winger | Wingers, wing backs at 50%, ((all on field)) | Any with 2 wingers |
| Wing attacks | Winger | Forwards and wingers, ((all on field)) | Any with 2 wingers |
| Scoring | Scoring | Forwards, ((all on field)) | 3-4-3, 4-3-3, 2-5-3 |
| Shooting | (Scoring) + ((Set pieces)) | (All on field) | Any |
| Short passes | Passing | IMs, wingers, forwards, ((all on field)) | Any |
| Through passes | Passing | Defenders, IMs, wingers, ((all on field)) | Any |
| Set Pieces | Set Pieces | All on field, +25% to nominated SP-taker and GK | Any (slow training) |
| Individual (youth only) | Position-relevant skill | (All on field) | Youth only |

A player gets full training only with 90 minutes played in a relevant position across the week (league + friendly combined). Less than 90 minutes = proportional training.

**Agglomeration penalties** (since the newer match engine). All skills of the players in that compartment are reduced:
- 2 Central Defenders: **−3.6%** each, 3 CDs: **−10%** each
- 2 Inner Midfielders: **−6.5%** each, 3 IMs: **−17.5%** each
- 2 Forwards: **−5.5%** each, 3 FWs: **−13.5%** each

These are different from the older "4th gets no training" myth — 3 trainees on a central position is fine, but you pay a rating penalty.

## Imported trainee example (not this club’s mandatory purchasing rule)
- Age ≤ 17y 35d (younger = more training time = more value)
- Main skill: inadequate to passable (room to grow)
- Has a **specialty** (Technical, Quick, Head, Powerful, Unpredictable, Support, Resilient/Regainer)
- Low secondary skills (low TSI = lower purchase price, more upside)
- Target: buy cheap at ~17.0, train to supernatural+, sell or keep

## Coach & Staff Impact
Use the live coach-level and specialist summary before choosing an upgrade. Current coaching levels are 1–5, distinct from player skill numbering. The observed conversion table labels their training speeds 65%, 76%, 84%, 92% and 100%; external-hire quotes can include a footnote that the actual effect exceeds the displayed value. These labels are not a guaranteed skill-pop schedule. The imported fixed 5.3% upgrade comparison and old efficiency table have been removed because they conflict with the current presentation.

Compare head-coach improvement and assistant levels against their cost and injury exposure; do not prescribe one assistant level for every club. A doctor can protect training continuity. A Tactical Assistant adds instruction slots and style flexibility, not extra actual substitutions beyond the match limit. See [coach and staff operations](../coach-staff-operations.md) for current sources and conversion checks.

**Coach effect on player form** (per older illustrative, Jan 2024):
- Level 5 → +0.6 form contribution
- Level 4 → +0.48
- Level 3 → +0.35
- Level 2 → +0.21
- Level 1 → 0

→ See `references/economy-detail.md` for external coach hire prices and player-to-coach conversion costs.

## Training Speed Factors
1. Age (younger = faster, but less impact than skill level since reform)
2. Current skill level (higher skill = slower training)
3. Coach quality
4. Training intensity %
5. Stamina % (higher stamina share = slower skill training)
6. Number of assistant coaches
7. Coach level does **not** affect stamina share efficiency — only age, stamina share % and minutes played determine stamina training (per HT-Bodin).

## Skill Level Scale (numerical)
Standard player/model scale: 0=Non-existent, 1=Disastrous, 2=Wretched, 3=Poor, 4=Weak, 5=Inadequate, 6=Passable, 7=Solid, 8=Excellent, 9=Formidable, 10=Outstanding, 11=Brilliant, 12=Magnificent, 13=World Class, 14=Supernatural, 15=Titanic, 16=Extra-Terrestrial, 17=Mythical, 18=Magical, 19=Utopian, 20=Divine (+1, +2... beyond).

This replaces the imported off-by-one ordinal list. The denomination baseline, rechecked 2026-11-04, distinguishes player labels/numbers from coaching levels: coach level 3 is passable (player 6), level 4 solid (7), level 5 excellent (8). Convert a source's units explicitly; do not silently shift other historical tables.

## Skill Drops (aging)
- Since December 2016: **no skill drops due to high skills** (above titanic). All skill drops are now age-based only. The high-skill effect was converted into slower training speed at high levels.
- Higher skills still drop earlier and faster with age.
- Training secondary skills at lower levels = more drop-resistant as player ages
- Multi-skilled players age more gracefully than mono-skilled ones
- Healing of a player **stops at the 41st birthday**.

## Multi-Skill Strategy
- Multi-skilled players have **lower wages** relative to their on-field contribution
- Key combos: Überwinger (Winger + Scoring + Passing), Playmaker with Passing, Defender with Passing for CA
- Since 2010: training speed halved at high levels → don't overshoot primary, add secondaries

## Tools
- **Hattrick Organizer (HO)**: CHPP planning tool.
- **Foxtrick** (browser extension): essential.
- **Hattrick Radar** (skills with all modifiers):

→ See `references/training-detail.md` for training speed tables and skill pop estimates
→ See `references/xp-form-loyalty.md` for full XP, Form, Loyalty contribution tables and formulas
→ See `references/match-engine-deep.md` for stamina decay tables and the stamina factor formula
