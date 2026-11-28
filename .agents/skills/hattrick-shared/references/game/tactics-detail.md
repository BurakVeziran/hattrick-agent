# Tactics & Match Engine Detail Reference

> Reference notes. Historical figures and strategic prescriptions are not fully revalidated. Follow the skill entrypoint's verification requirements and the club strategy; recheck consequential numbers before acting. A dated check applies only to the stated section.

Historical formulas and Live-data tables; keep measurement period and denominator with each estimate.

The [research match-study review](match-studies.md) and [specialty review](specialty-studies.md), dated 2026-11-04, add model/denominator distinctions and qualify historical fits. Their [coverage record](research-evidence.md) identifies rechecked baseline corrections.

---

## Match Ratings Structure
Every match produces ratings in 7 sectors:
- **Midfield**: Drives possession and chance distribution for the entire match
- **Right Attack / Central Attack / Left Attack**: Chance quality when attacking in each zone
- **Right Defence / Central Defence / Left Defence**: Ability to stop attacks in each zone

Midfield rating is the single most impactful number — it determines what % of chances are created for each side.

### Real-data formulas
- Possession: `BP% = Midfield_A / (Midfield_A + Midfield_B)`
- Probability of getting an open chance: `a³ / (a³ + b³)` (the older older illustrative `a²/2b²` is less accurate at scale; verified from Live data by observational).
- Real attack-vs-defence chance conversion: `0.92 × a^3.5 / (a^3.5 + d^3.5)`. Use ratings reduced by **−0.75 vs the displayed match-report values** (so a displayed 12 vs 13.5 → use 11.25 vs 12.75).

---

## Skill Contributions by Position

For full position/order contribution percentages, see `references/position-contributions.md`.

Quick mental model:
- **Midfield (Playmaking)**: IM is primary; Wingers contribute heavily; FWs and CDs add small amounts.
- **Wing Attack**: Wingers (Winger skill) primary; FWs (Scoring secondary, Winger secondary); WBs offensive contribute.
- **Central Attack**: FWs primary (Scoring); IMs (Scoring + Passing) significant.
- **Central Defence**: CDs primary; IMs (Defending) and GK (Goalkeeping) secondary.
- **Side Defence**: WBs primary; CDs (especially RCD/LCD/CDTW) and Wingers (defensive order) contribute.

---

## Tactic Mechanics Detail

### Counter Attack (CA)

**CA Tactic Level formula**:
```
CA Level = 0.017272 × Σ[Form × (2×Passing + Defending)] + 1.042313
```

Sum is across your defenders. **Passing counts double Defending** for CA level — defenders with Passing skill make CA strong.

**Old conversion formula** (now disputed): `Conversion = 10.8 × ca / ra`, where `ra` = sum of both teams' ratings without ×3 midfield. This is in the earlier model but has been shown to be **wrong** by observational's Live data analysis:

> The conv% hardly varies based on the average rating in the match. The CA Formula assumes too much power for the "ra" factor. It's fairly close at lower ra levels but progressively wrong as ra goes up.

| CA Tactic Level | Match Avg Rating 10 | 11 | 12 | 13 | 14 |
|---:|---:|---:|---:|---:|---:|
| 16 | 33% | 33% | 32% | 31% | 30% |
| 17 | 34% | 35% | 34% | 33% | 32% |
| 18 | 36% | 36% | 35% | 35% | 34% |
| 19 | 35% | 37% | 37% | 36% | 36% |
| 20 | 39% | 39% | 38% | 37% | 36% |

(Live data; conv% varies far less with `ra` than the formula predicts.)

**CA Trigger Rate** (probability of converting an opponent's missed normal chance into a CA chance, by tactic level):

| Tactic Level | CA Trigger % |
|---:|---:|
| 6 | 3% |
| 8 | 7% |
| 10 | 13% |
| 12 | 19% |
| 14 | 25% |
| 16 | 32% |
| 18 | 35% |
| 20 | 38% |
| 22 | 41% |
| 24 | 43% |
| 26 | 43% |
| 28 | 43% |
| 30 | 47% |

Plateaus around 43–45% at high tactic levels (data from matches with both teams 400+ Hatstats).

**Probability of getting X CAs given Y normal missed chances by opponent** (CA tactic 17–18):

| Opponent missed chances | 0 CA | 1 CA | 2 CA | 3 CA |
|---:|---:|---:|---:|---:|
| 1 | 66% | 34% | — | — |
| 2 | 37% | 55% | 8% | — |
| 3 | 19% | 56% | 23% | 1.5% |
| 4 | 9% | 47% | 38% | 6% |
| 5 | 5% | 35% | 44% | 16% |
| 6 | 2% | 24% | 43% | 27% |

**CA conversion evolution within a match**: After a successful CA, the next CA's success rate drops; after a failed CA, the next CA's rate rises. The system "returns to the mean" — overall conversion stays stable around the target rate (~34% for ratings 15–20).

**Strategic notes**:
- Midfield penalty: ~7% for choosing CA (effective coefficient 93%).
- Eligibility baseline (rechecked 2026-11-04): lose midfield **before** this penalty at the failed attack. Non-tactical counters are separate and do not require losing midfield.
- Best used: opponent has stronger midfield + you have strong defence + Passing on defenders.
- CA chances trigger on opponent's *missed normal* chances, so a strong defence that forces missed chances is fundamentally synergistic.
- Defensive order on defenders increases CA defence contribution.

### Pressing (PR)
- Powered by: Sum of all players' Defending skills.
- Effect: Reduces total attacks for both teams proportionally to tactic level.
- Best used: You have a goal lead and want to protect it; opponent has weak defenders.
- **Stamina cost**: severe — your team's effective ratings drop sharply over the match.

**PR rating decay during match** (vs starting rating):

| Minutes | %PR-rating |
|---|---|
| 0–5 | ~100% |
| 25 | ~99% |
| 35 | ~96% |
| 45 (HT) | ~92% |
| 60 | ~95% (recovers a bit) |
| 75 | ~87% |
| 90 | ~77% |
| Overtime avg | ~70% |

(From Live data; ~9k matches first half, 8k second.)

Pressing only makes sense if your defending skills are sufficient to power a useful tactic level *and* you can sustain stamina-costly play.

### Long Shots (LS)

**LS Tactic Level formula:**
```
LS Tactic Level = 1.66 × avg(Scoring of outfield players) + 0.55 × avg(SP of outfield players) − 7.6
```

Penalty for choosing LS: −5% Midfield, −2.7% Attack.

**Historical LS redirection curve — disputed by newer cited Live data** (share of ordinary attacks redirected, not probability that the shot scores):

| LS Level | Conversion |
|---:|---:|
| 1 | 3.48% |
| 2 | 6.70% |
| 3 | 9.69% |
| 5 | 15.02% |
| 7 | 19.59% |
| 10 | 25.28% |
| 12 | 28.40% |
| 15 | 32.29% |
| 17 | 34.42% |
| 20 | 37.07% |

Historical redirection formula: `0.474 × (1 − exp(−0.0762 × tactic_level))`. The research comparison cites newer Live data around 24% at level 20 and a 25–28% plateau, below this curve's 37%. The baseline description allows up to around 30%. Retain this table for historical comparison, not as a settled forecast.

**Goal probability formula** (LS goal probability vs opponent's defence):
```
Attack  = 0.0643 × Scoring^2.3808 × SP^2.7720
Defense = 1977.4524 × GK^0.9 + 31.4827 × SP^2.3262
LS Goal Probability = Attack / (Attack + Defense)
```

GK and Scoring are modified by all the usual modifiers (form, stamina, XP, loyalty, weather). **SP does not use form or stamina** in this calculation.

**LS Tactic Level → "Total" Scoring+SP shorthand:**

| LS Level | TOTAL = 3×avg(SC) + avg(SP) |
|---:|---:|
| 4 (weak) | 20.4–23.0 |
| 6 (passable) | 24.7–25.9 |
| 8 (excellent) | 27.9–29.4 |
| 10 (outstanding) | 31.2–33.1 |
| 12 (magnificent) | 34.3–36.2 |
| 14 (supernatural) | 37.9–40.0 |
| 16 (extraterrestrial) | 42.2–43.9 |
| 18 (magical) | 45.6–? |

**Pressing vs Long Shots (Oct 2021 review)**: Pressing teams now have a guaranteed minimum chance to press away an LS attempt. The LS team retains an overall advantage but the floor is no longer 0%.

### Attack on Wings / Attack in the Middle (AoW / AIM)

**AOW/AIM Tactic Level formula**:
```
Tactic Level = (Σ Passing of outfield players) / 5 − 2
```

**Sum of Passing → Tactic Level:**

| Σ Passing | Tactic Level |
|---:|---|
| 30 | Weak |
| 35 | Inadequate |
| 40 | Passable |
| 45 | Solid |
| 50 | Excellent |
| 55 | Formidable |
| 60 | Outstanding |
| 65 | Brilliant |
| 70 | Magnificent |
| 75 | World Class |
| 80 | Supernatural |
| 85 | Titanic |
| 90 | Extra-Terrestrial |
| 95 | Mythical |
| 100 | Magical |
| 105 | Utopian |
| 110 | Divine |

**Effect:**
- AiM redirects up to 40% of attacks centrally; weakens side defences.
- AoW redirects attacks to wings; weakens central defence.

**Oct 2021 review**: Both tactics now generate guaranteed attacks dedicated to the chosen tactic, addressing the previous complaint that attacks could randomly fall outside the redirected sector.

### Play Creatively (PC)
- Increases the chance and maximum number of special events in the match; positive and negative events can become more common for **both** teams.
- Passing and Experience drive the tactic level, and Unpredictable players contribute more strongly than other players. The tactic is not limited to Unpredictable events.
- It also weakens the using team's defence. Compare the complete specialty/position distribution with the opponent rather than merely counting specialties.

---

## Tactic Selection Checklist (Community Guidance)

Treat **Normal** as the baseline. A named tactic is justified only when its expected conversion or denial benefit is worth its guaranteed rating penalty and the roster can produce a useful tactic level. Tactic level by itself is not the decision; compare the relevant attack, defence and possession sectors first.

| Choice | Use only when | Common failure mode |
|---|---|---|
| Normal | No named tactic produces a clear net advantage | Choosing a tactic merely because the roster can display a high level |
| Attack in the Middle | Central attack is the best conversion route against the opponent's central defence and wing attacks are expendable | It redirects chances rather than creating them and weakens side defence |
| Attack on Wings | Both wing attacks, or a clearly exploitable wing plan, justify redirecting chances | Building around one strong wing while accepting the central-defence penalty without enough redirected value |
| Counter Attacks | The opponent is likely to win midfield, this team can force misses with strong defence, defenders supply enough passing, and the attacks can finish the resulting chances | Using CA while likely to win midfield, or producing counters that the attack cannot convert |
| Pressing | The opponent's expected chances are substantially more valuable than this team's and the lineup can fund both defending contribution and stamina cost | Destroying one's own needed chances or collapsing late through stamina loss |
| Long Shots | The entire outfield roster is deliberately built around Scoring and Set Pieces and the ordinary-attack penalty is acceptable | Adding LS to an ordinary roster because one or two players fit it |
| Play Creatively | The lineup has a meaningful specialty and position-fit advantage and can tolerate the defensive penalty and events for both sides | Counting only favorable events or assuming the tactic creates one-sided certainty |

### Formation roles and training fit

Formation is a container for sector contributions and training positions, not a prescription. These are community heuristics for building alternatives; verify the real lineup ratings, formation experience and opponent before using them.

| Formation | Typical use | Main cost or warning |
|---|---|---|
| 3-5-2 | Balanced default, strong midfield, natural playmaking base | Can leave one defensive or scoring training slot unused |
| 4-5-1 | Defence plus possession, often concentrating attack on one wing | Weak central attack and only one forward |
| 3-4-3 | Full scoring cohort with more midfield than other three-forward shapes | Gives up a midfield or defensive slot compared with control formations |
| 2-5-3 | Aggressive possession and attack; strong fit for playmaking, scoring or short passes | Very thin defence |
| 5-3-2 | Defence plus Counter Attacks with a credible central or wing attack | Needs passing defenders and enough real attack to finish counters |
| 5-2-3 | Five-defender CA shell while retaining three forwards | Virtually abandons midfield |
| 5-4-1 | Strong defence with some possession and usually one chosen attack channel | Limited attack diversity |
| 5-5-0 | Extreme control/defence, Long Shots experiment, or a special training shape | No ordinary forward line; niche rather than a general solution |
| 4-4-2 | Flexible and balanced role distribution | Often sacrifices a maximum training slot and midfield versus 3-5-2 |
| 4-3-3 | Three-forward training with more defence than 3-4-3 | Usually low midfield; a weaker CA shell than five-defender shapes |

Individual orders should express the intended sector trade. Common examples are winger towards middle for midfield, offensive winger for wing attack, offensive inner midfielder for central attack through Passing, defensive inner midfielder for defence, offensive central defender for midfield, and forward towards wing for a side attack. Always inspect the resulting seven sector ratings; the label alone does not prove the trade was favorable.

### Man-marking decision gate

Before assigning a marker, verify all of the following:

- The target is likely to start and remain in a role the marker can affect.
- The marker's Defending is credible against the target's strongest relevant skill.
- The target concentrates enough opponent value to justify the marker's lost normal contributions and tactic-level cost.
- The marker is cheaper to sacrifice than a hybrid player who supports several sectors; a mono-skill or Powerful marker can be more efficient, but is not automatically correct.
- The fallback remains acceptable if the target changes position, is substituted, or does not play.

These checks are planning heuristics, not a guarantee that marking will win the matchup.

---

## Specialty Events Table (high-level)

| Specialty | Positive Event | Negative Event |
|-----------|---------------|----------------|
| Technical | Can exploit an opposing Head player and enable role-specific events | Rain can reduce relevant performance; it can be a particularly vulnerable man-marking target |
| Quick | Can create a rush and Quick defensive players can stop a corresponding Quick event | Rain and sun can reduce relevant performance; an opposing Quick defender can stop the rush |
| Head | Improves corner/header and cross-finishing structure | Can be exploited by an opposing Technical player |
| Powerful | Role-specific normal-forward and defensive-inner-midfielder events; stronger marking and Pressing contribution | Sun can reduce performance and increase fatigue; some role events carry card risk |
| Unpredictable | Surprise positive event | Surprise negative event (own goal, mistake) |
| Support | Boosts adjacent teammates | Disorganization risk |
| Resilient (ex-Regainer) | Heals faster, suffers less severe injuries and delays age-related decline | No direct goal event |

**Weather interactions:**
- Technical players can gain Scoring and Playmaking in sun and lose them in rain.
- Powerful players can gain Scoring, Defending and Playmaking in rain; in sun they can lose Scoring and tire faster.
- Quick players can lose Scoring and Defending in rain and Defending in sun.
- Head has no weather modifier in the baseline. Its value comes from corners, crosses and Technical-versus-Head event matching.
- Weather effects require the corresponding event and can last for the remainder of the match. Check the live forecast and report instead of applying a permanent specialty multiplier.

---

## Team Spirit & Confidence Mechanics

### TS × Attitude × Midfield Multiplier

| TS Level | PIC | Normal | MOTS |
|----------|----:|-------:|-----:|
| Paradise on Earth | 122% | 142% | 162% |
| Walking on clouds | 116% | 135% | 154% |
| Delirious | 110% | 128% | 146% |
| Satisfied | 104% | 121% | 138% |
| Content | 98% | 114% | 130% |
| Calm | 92% | 107% | 122% |
| Composed | 87% | 100% | 113% |
| Irritated | 81% | 93% | 105% |
| Furious | 75% | 86% | 97% |
| Murderous | 63% | 72% | 81% |

(After season-start TS reset, all teams sit at "composed medium" = 4.50.)

### TS Trick (lowering training intensity)
- Lowering training intensity raises TS that week.
- Must lower **before the last update preceding the training update** (e.g. before Thursday morning if training updates Friday morning).
- Side effects: form drops on subsequent weeks, big TS hit when you return to 100%.

### Confidence (post-May 2024 system)
- Effects are slower and depend on more factors.
- Goals matter, but fan expectations, coach Leadership, and staff Sports Psychologist all play in.
- Confidence updates **daily during the daily update**, with the visible value drifting toward a hidden background confidence.
- (Pre-May 2024: confidence updated only after match, based purely on home/away goals. 1-0 was 4.5% better than 2-1; 2-1 was 1.8% better than 3-2.)

### Sept 2024 Confidence tweaks
- Starting TC at season start: raised from 4.5 to **5.0**.
- Cannot lose TC after a win (even if opponent scored several goals).

---

## Match Dynamics (Pullback)

- **Automatic pullback (when winning)**:
  - Per goal of lead beyond 2: **−9% attack, +7.5% defence**.
  - Stops scaling at 8-goal lead difference.
  - Effects reverse one increment per goal pulled back.
  - **Disabled** during MOTS, National Cup final, World Cup final, HT Masters final, last league round.

(Older illustrative values like −6.25% / +5% per goal are obsolete — these are the latest.)

---

## Disorganization & Performance

When a disorganization message appears, the team performs at the following multiplier of full ratings:

| Disorganization Level | Performance |
|-----------------------|------------:|
| Solid | 95–98% |
| Passable | 89–94% |
| Inadequate | 83–88% |
| Weak | 76–82% |
| Poor | 66–75% |
| Wretched | ≤65% |

Disorganization can occur **at any minute** during the match. Negative experience events also trigger disorganization-like performance loss.

**Captain experience formula:**
```
Total Player Experience = (Σ player_xp_11 + captain_xp) / 12 × (1 − (7 − captain_LS) / 20)
```

The default-chosen captain (the auto-pick) is not always optimal. Compare eligible captains with the formula above.
---

## Formation Experience Detail

- 1 game (90 min) of a fresh formation: Poor → Passable
- 2 games: → Excellent
- 3 games: → Formidable
- 4 games: → Outstanding

Each 10 minutes of play in a formation = 1 block of XP gained. Each game, **all formations lose 1 block** (1/3 of low levels Poor through Solid; 1/6 of Excellent/Formidable/Outstanding which are "double levels").

The starting formation also loses 1 block at game start before adding the gains. So a fresh game of Excellent-low formation that's never been played → end at Solid mid → not Excellent high.

**No XP is gained in extra time** (verified by older illustrative).

---

## Individual Player Orders

Available orders per player:
- **Normal** (default)
- **Offensive / Defensive** (shifts contribution balance)
- **Towards Middle / Towards Wing** (redirects attack/defence sector)
- **Extra Defensive** (very strong defensive contribution, minimal attack)
- **Extra Forward** (very strong attack contribution, minimal defence)

**Tactical Assistant (TA) unlocks additional order slots**:
- No TA: 5 custom orders per match (subs + position changes)
- TA Level 1: 6 orders
- TA Level 2: 7 orders
- TA Level 5: 10 orders

Max 3 substitutions regardless of TA level. TA also expands the available range between offensive/defensive style of play (see `references/economy-detail.md`).

---

## Penalty Shootout

The shoot-out baseline, rechecked 2026-11-04, uses **goalkeeping, Quick specialty and momentum** for the keeper. They name **set pieces, scoring, experience, Technical specialty and momentum** for the taker. This supersedes the imported “only goalkeeper skill” shortcut; do not mix regular-penalty inputs with shoot-out inputs.

**Older model taker formula** (now disputed):
```
Taker effectiveness = XP × 1.5 + SP × 0.7 + SCO × 0.3
                    +10% if Technical specialty
```

**Alternative formula**:
```
0.92 × ((((XP^4 / (XP^4 + 5^4)) × (SC^0.72 × (SP × (1 + 0.18×TECH))^0.28))^3.5)
       /
       (((XP^4 / (XP^4 + 5^4)) × (SC^0.72 × (SP × (1 + 0.18×TECH))^0.28))^3.5 + ((GK^0.68) / 0.90)^3.5))
```
(TECH = 1 if Technical, else 0.)

**Set-up rules:**
- Set order in advance via Penalty Takers form.
- If the nominated taker leaves, the **first player** in the Penalty Takers order takes over under the baseline succession rule; the substitute does not automatically inherit the job. Check eligibility and the game's fallback if no order was entered.
- Worst penalty taker should be listed last (shootouts rarely exceed 10 kicks).

**Momentum bonus:**
- A taker who **scored a penalty earlier in the same match** gets **+10%** on his next shot in the shootout. Includes penalties scored during regular/extra time, not only earlier shootout kicks.
- A keeper who **saved a penalty earlier in the same match** (regular play, extra time, or earlier shootout kick) gets **+10%** on the next save attempt.
- Momentum is broken the moment the streak is broken (taker missing, keeper failing to save), and has to be rebuilt.
- Practical implication: order your shootout takers so that whoever scored an in-play penalty earlier (typically your set-piece taker) goes first in the shootout to carry the +10% into the first kick. Same logic for predictably keeping your starting keeper on the field.

### Indirect Free Kick (IFK)
Use the [ISP-difference conversion study](match-studies.md#indirect-and-direct-set-pieces) after estimating these ratings. The difference is in quarter-level Hat points; an attacking-ISP-only marginal table cannot replace the opponent's ISP defence.

```
off IFK = 0.5 × m_Att + 0.3 × m_SP + 0.09 × SP_shooter
def IFK = 0.4 × m_Def + 0.3 × m_SP + 0.1 × SP_gk + 0.08 × GK_gk
```
Where `m_Att` / `m_Def` are outfield-player average attack/defence skills.

### Direct Free Kick (DFK)
- Baseline inputs: taker's SP and XP versus keeper's SP, GK and XP. The imported taker-only shorthand does not describe the keeper's check. For numerical estimates and historical model limitations, use [match studies](match-studies.md).

---
