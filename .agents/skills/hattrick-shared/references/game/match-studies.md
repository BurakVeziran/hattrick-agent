# Chance, set-piece and tactic studies

Reviewed 2026-11-04. Read [coverage and corrections](research-evidence.md) before relying on numerical estimates. A fitted probability, conditional conversion and observed frequency are different quantities.

Contents: units; chance allocation and timing; conversion bias; indirect set pieces; tactical comparisons; calculator use.

## Units and probabilities

| Input | Meaning and handling |
|---|---|
| Player skill | Standard model scale: non-existent 0, disastrous 1, …, solid 7, excellent 8, …, divine 20. Keep hidden subskill uncertainty; coach levels 1–5 are a separate scale. |
| Displayed sector rating | One level contains four quarter-level labels: very low .00, low .25, high .50, very high .75. Match your tool's conversion convention before arithmetic. |
| Attack/defence conversion model | The imported formula uses real ratings: subtract 0.75 from the displayed sector representation **once**. Do not subtract again from already-converted tool output. |
| Hat point | One quarter-level in the ISP comparison: `difference = 4 × (ISP_att − opponent_ISP_def)`. It is not a full level. The offset cancels in a difference. |
| Midfield share vs chance share | `mA/(mA+mB)` is the midfield proportion. The community open-chance fit is `p = mA³/(mA³+mB³)`. A 60:40 proportion gives p ≈ 77.1%, not 60%. Keep inputs on the same scale. |
| HatStats | A weighted team composite is not a sector input. The ratio model also accepts consistently scaled **midfield components** because a common factor cancels in the ratio. |
| Stars | Player match output, not a direct skill or sector rating. Keeper-star conversion tables are population estimates. |

## Slots and observed timing

The chance-allocation study describes 5 exclusive A slots, 5 exclusive B slots and 5 shared slots. An unsuccessful exclusive slot disappears rather than transferring to the opponent. Maximum realised ordinary chances per team is ten; corners and other special events are separate. Free kicks and penalties belong to ordinary chances.

The historical total-chance distribution is approximately:

| Realised ordinary chances, both teams | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Share of matches |.07% |.7% | 3% | 10% | 21% | 30% | 21% | 10% | 3% |.6% |.06% |

Values are rounded, not an exact probability mass function. Roughly 72% have 9–11 realised chances. Extra-time reconstruction is 1 exclusive A + 2 shared + 1 exclusive B slots, allowing 2–4 realised ordinary chances in the cited sample; this is not a fresh engine guarantee.

The S74–81 timing studies report ordinary chances split about equally between halves, a broad 30–39 minute peak and minute 89 as the single most frequent normal-event minute (about 2.6%). Stoppage-time events reach minute 93. Special events are about 56% first-half; extra-time events about 59% in the first 15 minutes, peaking around 97–100. These are distributions, not reasons to promise a goal before/after a scheduled substitution. Older CHPP-only timing plots are explicitly superseded in the reviewed research.

The possession comparison reports actual vs cubic-fit open-chance shares:

| Midfield/possession band | Actual open chances | Cubic fit |
|---|---:|---:|
| 51–54% | 58.8% | 58.7% |
| 55–59% | 70.4% | 70.4% |
| 60–64% | 81.5% | 81.4% |
| 65–69% | 89.6% | 89.4% |
| 70–74% | 94.5% | 94.4% |
| 75–79% | 97.4% | 97.4% |

This supports a useful fitted estimate, not a guaranteed engine formula.

## Conversion and report-selection bias

The existing open-play estimate is `0.92 × a^3.5 / (a^3.5 + d^3.5)` with the rating convention above. Compare right attack with **opponent left defence**, and vice versa. Use it for ordinary sector attacks, not every event type.

The xG comparison describes a historical test with fixed DFK 50%, non-tactical LS 60% and penalty 80%. Those were **test assumptions**. Actual goals were about 3–4% above its sector expectations but below its IFK/DFK/PK/non-tactical-LS expectations by approximately 15/28/35/53%. Do not reuse the fixed assumptions as match-specific conversion rates.

Ordinary match reports omit many failed chances, especially poor indirect set pieces. A goals/reported-chances percentage is consequently biased upward. The studies contrast CHPP-only conversion (overall 54%, IFK 67.5%, PK 85.6%) with fuller Live-event studies since 2022. Preserve dataset type, denominator, filters and sample period in every comparison. A counted event is not necessarily a counted attempt in another dataset.

## Indirect and direct set pieces

Use indirect-set-piece research for the difference-model hypothesis. Its smoothed IFK curve uses **difference**, not ratio:

| ISP comparison | Hat-point difference | Approximate IFK conversion |
|---|---:|---:|
| 5.00 vs 7.75 | −11 | 12% |
| 5.50 vs 7.00, or 11.50 vs 13.00 | −6 | Roughly 19–21%; summary example and plotted curve differ |
| Equal | 0 | 45% |
| 8.00 vs 7.75 | +1 | 53% |
| 10.50 vs 7.25 | +13 | 83% |
| About +20 or higher | ≥+20 | Around 92–93% plateau; model readings, not an exact cap |

These are rounded empirical-curve values. Do not create an exact formula or extrapolate beyond its observed range.

The marginal table grouped only by attacking ISP is **marginal over the opponents faced**, not a replacement for this match's opposing ISP. Examples: ISP 7/10/13 show IFK conversion about 15/37/76%, DFK 13/18/23% and PK 45/55/63%. Do not interpret the DFK/PK columns as the IFK curve or conclude that ISP alone causes those differences.

Its chance-type study places DFK+PK together at about 8.4% of ordinary chances, IFK around 4.1%, and non-tactical LS around 0.6%. Avoid combining these rounded figures with the more precise existing chance-type table as if they were different event categories. For CA-labelled direct set pieces the sample shows 29% conversion, compared with ordinary DFK 15% and PK 52%. The suggestion that a CA-labelled DFK bundles a DFK/PK mixture is an **inference**, not proof of internal implementation.

Set-piece baseline, rechecked 2026-11-04:

- Regular penalties: taker's SP/XP versus keeper's GK/SP/XP and Quick specialty.
- Shoot-outs: taker's SP/SC/XP and Technical specialty; keeper's GK and Quick specialty. Both can have the stated 10% momentum bonus. Historical linear-score and nonlinear-XP formulas omit parts of the current description and remain estimates.
- Departing nominated taker: use the **first player in the penalty-kick order**, with the game's fallback if no order exists. Verify an eligible successor when preparing substitutions.

## Comparing tactics

Read [tactics detail](tactics-detail.md) for skill inputs. Use the baseline mechanics below, rechecked 2026-11-04, before applying a fitted model:

| Tactic | Baseline mechanic | Estimates to use cautiously |
|---|---|---|
| CA | Must lose midfield **before** the 7% penalty at the relevant failed attack. Non-tactical counters are a separate mechanism without that requirement. More CA attempts reduce later attempt likelihood. | Trigger rates by tactic level, approximate 43–45% high-level plateau; no deterministic counter quota. |
| AIM | Redirects some wing chances into the centre; weakens **own wing defences**. | Observed total central share roughly 59–67% in the study bands. This is not the fraction redirected. |
| AOW | Redirects some central chances to wings; weakens **own central defence**. | Observed total wing share roughly 73–82%; distinguish from redirection probability. |
| LS | Redirects ordinary sector attacks, costs attack/midfield; shooter SC/SP versus keeper GK/SP. IMs/wingers are twice as likely to shoot. | Historical `0.474 × (1−exp(−0.0762×level))` predicts 37% at level 20; newer cited Live data give about 24%, plateau 25–28%. Do not use the old curve as settled. |
| Pressing | Uses defending **and stamina**; Powerful defending counts double. Removes potential chances from either side and drains stamina. | About 11% event removal is a sample mean, not a guaranteed reduction. Average pressing strength: 97.5% of starting level in H1, 88.6% H2, 70.5% extra time. |
| PC | Raises event exposure/ceiling for both sides, biases allocation toward the user, weakens own defence. | Opponent specialties and eligible roles decide whether extra events help; see specialty studies. |

CA generation and scoring must be separated: the evaluated model’s calculator shows about 36% trigger probability at level 18 and about 1.4 counters after four opponent misses. This does not mean 36% of CA shots score. Its zero-miss input gives zero expected counters. An older `10.8×level/summed ratings` relationship is disputed; do not present it as a reliable scoring forecast.

Non-tactical counters average about 0.14 per team-match in the cited sample vs 1.52 with CA; two or more non-tactical counters occur around 1%. Defender count, rating filters and opponent misses confound a direct causal comparison. Non-tactical LS span approximately 0.1–1.4% of ordinary opportunities across attacking-ISP bands, not a second selectable tactic.

## CA, PNF and event order

The event-order comparison infers that opposing CA is checked before a PNF follow-up. PNF rates without/with opposing CA were 6.3/5.2%, 3.2/2.5%, 1.9/1.2% across one/two/three opposing central defenders. Keep the direction of the teams clear: the counter belongs to the defending opponent; the PNF tries to rescue the original attacking team's missed chance.

Pressing comparisons report diving yellows and injuries around 8% lower, with nasty-play yellows and reds roughly unchanged. This supports an ordering hypothesis; it does not establish that a fixed fraction of personal injury risk is removed.

## Calculation models

Model checks covered possession, IFK, CA generation, marking, captain/team XP, LS/AIM/AOW levels and special-event conversion. They are estimates, not a full lineup simulator. Match ratings, effective skills, clean skills, star estimates and averages must be labelled separately. Agreement between a calculation panel and its own formula is not independent verification. See [calculator checks](research-evidence.md#calculator-checks).

## Pressing and special events: disputed evidence

An older interpretation says pressing does not reduce specialty events. A later S90–94 comparison reports Quick-event reductions of roughly 16.6% at 1:0 and 16.0% at 2:0, and around 14% for Unpredictable events. Its sample uses 200+ HatStats matches, the Quick player present for 90 minutes, and excludes matches where both teams press.

| Pressing level | ≤6 | 7 | 8 | 9 | 10 | 11+ |
|---|---:|---:|---:|---:|---:|---:|
| Quick events, 1:0 | −9% | −14% | −16% | −18% | −20% | −24% |
| Quick events, 2:0 | −10% | −8% | −15% | −19% | −21% | −24% |

This conflicts with the older blanket claim. Preserve it as observational evidence with possible composition/selection effects; do not assert either zero effect or an exact universal cancellation coefficient. A small LS-opponent comparison also suggests about 13% more attacks stopped, but does not establish a guaranteed advantage.

Full figure points and all tactical tables are in [match data](match-data.md); [research evidence](research-evidence.md) tracks coverage and other conflicts.
