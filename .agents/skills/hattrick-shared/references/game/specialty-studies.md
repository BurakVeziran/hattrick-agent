# Specialty studies and opponent matchups

Read for recruitment scenarios, opponent scouting or tactical experiments involving specialties. Reviewed 2026-11-04. See [coverage and corrections](research-evidence.md) for uncertainty and model limits. These studies inform comparisons; they do not set a buying, selling or training policy.

Contents: event eligibility; X/Y allocation; conversion and keeper effects; PNF/PDIM; PC; calculator limitations.

## Separate four questions

1. Can this event type occur with these positions and specialties? A specialist on the bench is not an eligible on-field trigger.
2. How often is the event type generated? Null events, competing event types and repeat-event discounts matter.
3. Which team/player receives it? Different event families use different allocation mechanisms.
4. Does the event survive defensive checks and become a goal? Creation, a reported shot and a scored goal have different denominators.

Distinguish possession-related team events, individual events and additional events such as PNF/PDIM. Specialty, position and skill combinations matter. The precise curves below remain estimates.

## X versus Y applies to eligible players

For the event families modelled this way, count **eligible** specialists for each side, not the complete roster. The model uses `X^3.5/(X^3.5+Y^3.5)` to allocate that event family. Treat 0:0 as ineligible, not a division-by-zero or 50:50 event. Examples:

| Eligible counts | Majority's modelled event share |
|---|---:|
| 2 vs 1 | About 92% |
| 3 vs 1 | About 98% |
| 3 vs 2 | About 81% |
| 4 vs 3 | About 73% |
| 5 vs 4 | About 69% |

The reviewed model's frequency reconstruction is `base frequency × max(X,Y) × repeat discount`. Displayed discount factors for counts 2/3/4/5/6 are .967/.942/.925/.906/.888. Example: Quick Pass 3 vs 2 gives about `.082×3× .942 = .232` events per match before allocation, around .187 vs .045 for the two sides. These are expected event counts, not goal probabilities.

Concentrating specialists can win one contest while losing other event families. Mixing can expose more types but lose each individual contest. Do not turn either observation into a universal squad rule. Compare the opponent's eligible counts, affordable skill quality, weather and marking before paying a specialty premium.

## Event-family reference

Approximate base frequencies are the reviewed model's one-specialist-versus-zero model, with the stated exceptions. Typical conversions describe teams without LS against roughly 6.5–7.5-star keepers; they are not predictions for a specific player.

| Event | Base frequency | Trigger pool / important condition | Typical conversion |
|---|---:|---|---:|
| Quick rush | 8.7% | IM/W/FW; opposing Quick defenders can stop it | 34–37% |
| Quick pass | 8.2% | IM/W/FW; eligible receiver needs scoring | 39–41% |
| Wing to Head | 5.1% | Eligible attacking headers; a winger must create the cross | About 59% |
| Unpredictable long pass | 7.0% | GK/CD/WB, with passing | 43–44% |
| Unpredictable special action | 3.0% | Outfield players | About 38% |
| Unpredictable scores | 4.1% | IM/W/FW | 55–60% |
| Unpredictable mistake | 2.4% | CD/WB/IM; defending and XP matter | Negative event; not a 2.4% goal rate |
| Unpredictable own goal | 4.3% | W/FW; passing matters | Negative event; not a 4.3% own-goal rate |
| Technical vs Head | 9.5% | IM/W/FW; opposing eligible Head player required | 27–28% |
| Corner to Anyone | 10.0% baseline | Team possession event, linear allocation | 47–50% |
| Corner to Head | 5.0% baseline at 50% possession | Possession/headers model, **not** ordinary X/Y model | 59–62% in the stated sample |
| Wing to Anyone | 8.0% baseline | Winger-count contest, receiver required | 31–34% |

Use [match-engine detail](match-engine-deep.md#important-skills-per-special-event) for skill matchups and its Quick-defender position map; the sides are mirrored.

For Technical vs Head, the eligibility baseline includes an opposing **keeper**, defender or IM as a possible Head target. The reviewed model's shorthand “outside attack” must not make the keeper disappear from this eligibility check. A Head keeper does not count as an attacking outfield header for corner finishing.

## Conversion, corners and keeper strength

- Quick defenders stop a relevant Quick attacker before the finishing check. The roughly 17% stopped in a sample is not a fixed block probability against every formation; exact slots matter.
- Corner to Anyone follows linear possession, not the cubic open-chance allocation: 60% possession means roughly 60% of this team-event family. The reviewed model's empirical model uses an ISP-difference curve multiplied by a keeper-star factor.
- Corner-to-Anyone curve examples: differences −12/0/+12/+24 Hat points give approximately 45/56/62/68% before keeper adjustment. Keeper-star factors shown are 5 stars ×1.20, 8 ×1.00, 10 × .92, 13 × .83. These are fitted benchmarks, not literal skill-to-stars conversions.
- Corner to Head depends on the designated taker, attacking ISP, opposing defensive ISP and eligible headers on both sides. The taker is excluded from attacking header counts. Ordinary X/Y exponents must not replace this model.
- The Wing-to-Anyone study reports about 91% allocation with two wingers versus one. The receiver's scoring and winger's creation quality still matter; more events do not guarantee more goals.
- A high-scoring LS-type squad converts some shooting/corner events better, but can convert passing/wing events worse. Do not apply a uniform “LS bonus” to every SE.

## Observed specialty value is conditional

Historical comparisons report these net-goal changes when increasing a sector from zero to three specialists (two for U midfield and Q defence):

| Specialty/sector | All sampled matches | 400+ HatStats subset |
|---|---:|---:|
| Quick attack | +.17 | +.12 |
| Head attack | +.14 | +.11 |
| Unpredictable defence | +.09 | +.10 |
| Head defence | +.10 | +.07 |
| Unpredictable W/FW | +.08 | +.04 |
| Unpredictable IM | +.05 | +.04 |
| Quick defence | +.04 | +.05 |
| Technical attack | +.03 | −.03 |

This is a cohort comparison, not causal per-player value or an auction-price formula. Opponent composition, keeper quality and role/skill selection can explain differences. NT/U21 examples have different opposition and selection; do not transfer their rates to a senior league.

Technical defensive forwards also contribute to wing attack; Powerful players support marking and pressing; Resilient concerns availability and aging; Support concerns nearby contributions. A low direct-goal estimate cannot justify discarding those benefits.

## PNF and PDIM: additional events

PNF means a **Powerful forward on normal order**; PDIM a **Powerful defensive inner midfielder**. They are not ordinary specialty X/Y contests and do not use the PC multiplier.

| Opposing central defenders | PNF events / own missed chances in cited sample | PNF expected goals / match |
|---|---:|---:|
| 0 | 9.5% |.18 |
| 1 | 6.4% |.16 |
| 2 | 3.1% |.11 |
| 3 | 1.6% |.08 |

The reviewed model's declared HT examples use 10/16/20% trigger figures for one/two/three PNFs, **before** subsequent checks. Its event-level sample percentages above and roughly 80% reported-shot conversion use other denominators. Do not multiply them indiscriminately or equate 80% to goals per initial missed chance.

Use effective playmaking against central defending for the creation step, then scoring against goalkeeping. Opposing CA can consume the opportunity first. The reviewed model's summary includes missed direct/indirect set pieces but excludes CA/LS follow-ups; the baseline covers normal missed chances without fixing every numerical branch. Treat additional branch details as community claims. Man marking and extra central defenders can materially reduce the PNF contribution. Do not infer from a high-conversion sample that playmaking is universally unnecessary.

PDIM observations: about 6.5/9.7/13.1% of opponent normal chances stopped with one/two/three eligible players, varying with defending and stamina. These are not official fixed cancellation rates. Two/three identical PNF/PDIM/TDF role combinations also carry the per-player 4/7.5% overcrowding penalty, in addition to central-compartment crowding.

Read [CA-before-PNF](match-studies.md#ca-pnf-and-event-order) before combining them in a scenario.

## Play creatively and repeat events

The model reconstructs approximate X/Y-family frequency multipliers of ×1.75/×2.0/×2.23 at PC levels 9/15/21, affecting both teams. These are sample-dependent, not guaranteed event counts. Corners have their own curve; the base maximum event ceiling is described as six, plus one per PC team. Increased maximum events for both sides, own allocation advantage and own defensive cost are baseline mechanics; the exact multipliers remain estimates.

For one PC team the community reconstruction models allocation as `(X+1)/(X+Y+1)` when X=Y, exponent 4 when its X>Y and exponent 2.5 when X<Y. At 1:1 that gives about 67% to the PC side; at 3:3 about 57%. When both play PC the simple one-sided rule is insufficient. Pressing's ordinary-chance removal must not be applied to all specialty events. Repeat-event suppression and competition between event types remain relevant.

## Further event and cohort details

These measurements have different populations and denominators. They are comparison benchmarks, not additive bonuses for a player or universal recruitment thresholds.

| Observation | Historical estimate and interpretation |
|---|---|
| Repeat suppression | One event family was described as having about a 4% chance of occurring twice and less than 0.1% three times; negative events decline faster. This is separate from the specialist-count discount and does not apply to PNF. |
| Post-2020 net event contributions | Corner–Head about .20→.23 goals, Wing–Head .10→.15; Unpredictable own-goal cost −.25→−.11 and mistake cost −.07→−.05. Aggregate event contributions, not one player's forecast. |
| Specialty concentration | Among teams with 4–7 attacking specialists, at least four Quick or Head players of the same type were associated with about +.10 goals per match versus mixed cohorts. Skill, opponent and selection effects prevent a mandatory squad rule. |
| Specialist count | Approximately +.06 events and +.03 goals per additional specialist in the reviewed cohorts, with special-event goals around .13 at zero specialists and .40 at ten or more. The associated 56% win comparison assumes about 2.25 ordinary goals; it is not a calibrated win forecast. |
| Event timing | Relative SE frequency falls from about 117% of ordinary-event frequency at kickoff to 80% at the end. This relative comparison is not the fraction of matches with an event. |
| LS-type conversion | Around +28 percentage points for corners and +26 for Rush in one cohort, while passing/wing events fell. An LS-level comparison rose from 29% at level 2 to 60% at 25; skill composition confounds causal interpretation. |
| Quick weather cohort | Rain was associated with about −4% midfield/attack and −.16 xG per match in one composition. Use the baseline ±5% specialty skill modifiers for the actual player; do not add both as separate penalties. |
| Unpredictable negative events | Reported conversion about 43% below 200 HatStats versus 14% above 400. This differs from the frequency of generating a negative event. |
| Technical defensive counters | Roughly 2% per match in the reviewed sample, diminishing after a first event, with about +.6% counters in CA teams. Denominators and small effects make this unsuitable as an exact player premium. |
| PNF by opposing tactic | About .08 events against pressing,.06 against CA,.18 against LS and .14 against other tactics in one comparison. Missed-chance supply and defender counts matter; these are not a direct tactic multiplier. |
| PNF marking | Reported-shot conversion about 80% unmarked versus 40% marked; a yellow card reduced later cards by about two-thirds without reducing the PNF mechanism in the described framework. |
| U21 event cohorts | PNF .125, Head .035 and Quick .026 goals per 90 minutes in the cited comparison. This selected international environment cannot establish senior-club value or a universal best specialty. |
| Experienced forward | Event frequency rises to about 1.3–1.4% per forward around XP 10+, with roughly 37% conversion in that sample. XP affects creation; finishing still compares scoring with the keeper. |
| Inexperienced/tired defender | Inexperience conversion roughly 10–17%; events are uncommon. Tired-defender mistakes concern central defenders in the second half. |

Quick keepers do not stop the ordinary Rush through the Quick-defender block map. The framework separately describes reduced opponent counterattacks and improved penalty saving. Quick outfield defenders can also offset an opposing Quick contribution to counterattack strength. Header keepers can defend corners and be a Technical–Head target, while not supplying an attacking outfield header.

Corner–Head comparisons include about 64% conversion at 1 attacking versus 0 defending headers, 38% at 3:3 and 36% at 5:5. Linear possession governs team allocation separately from the header/conversion comparison. A lone attacking header who is also the crossing winger cannot receive his own cross; the model halves that lone-winger opportunity. From two eligible headers, that particular receiver shortage ceases. Do not count the designated corner taker as an attacking header.

For Wing–Anyone, one separate skill-difference cohort reported about 45% conversion overall and 81% with a six-star winger advantage. These are different conditions from the 31–34% benchmark table. Receiver availability, creation and finishing checks remain necessary; stars are not exact clean skills.

Support is described as a conditional total 20% contribution distributed among nearby teammates, excluding SP, with a 15% chance of losing 10% organisation after a failed event. Main skill and XP relative to the opponent influence success. Its rare career-event counts do not measure a fixed annual benefit. Resilient concerns availability and aging; neither a small direct-goal sample nor rarity establishes zero value.

### PC, corners and a case comparison

Corners have a separate frequency curve: about ×1.58 at PC 7 and approximately ×1.95 from PC 15. Their possession-based split does not adopt the specialty X/Y allocation exponent. PC level is modelled from outfield passing with weight 4 and XP with weight 1; Unpredictable counts double and the keeper is excluded. Distinguish the increased ceiling, increased generation and allocation advantage. PC does not provide the same multiplier to PNF, non-tactical counters or non-tactical long shots.

An illustrative 39-match case had 45% possession, ordinary goals 62–70, SE goals 22–9, set pieces 4–2 and Powerful events 4–5, finishing 17 wins, 8 draws and 14 losses. It illustrates one way event gains coexist with an open-play deficit. It cannot isolate PC causality, predict another squad's results or authorise adopting that roster.

## What the calculators do not prove

The X/Y model estimates event generation/allocation and explicitly omits Quick-defender blocks and the distinct corner-to-Head mechanism. The PNF calculator's `PM^2.5` versus `(0.4×sum DEF)^2.5` and `SC^3.2` versus `GK^3.2` curves are **secondary reconstructions of numerical examples**, not verified engine formulas. Preserve that label if reproducing a result.

The SE conversion model can switch between twelve event types. It combines historical keeper-star tables, extrapolation above 9.5 stars, LS cohort ratios, header matrices and reconstructed PNF/own-goal curves. Its PNF default displays approximately 67% after triggering, from 77.9% beating defenders and 86% beating the keeper; the reported-shot denominator alone would show 86%. Neither is the overall per-match goal probability.

A specialty recommendation should state the event family, eligible counts on both sides, creation/finishing skills, source period, expected rating cost and uncertainty. Keep recruitment, training and actual order changes within the owning workflow's authority.

Full tables and figure points are in [specialty data](specialty-data.md). For conflicting pressing/SE findings, read [the dated comparison](match-studies.md#pressing-and-special-events-disputed-evidence); the older zero-effect claim is not settled guidance.
