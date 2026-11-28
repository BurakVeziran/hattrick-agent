# Specialty numerical tables

Numeric observations and model samples reviewed on 2026-11-04. Read [evidence and interpretation](research-evidence.md) before using these tables. These are historical study samples or model values, not live club settings or price quotes.

Chart tables preserve all plotted categories. Line-series values are recovered from each rendered SVG marker against its labelled axis, rounded numerical readings; overlapping tooltip targets are not used to attribute one series to another. They are plot-level readings, not raw match-level datasets. Dashes mean the plotted series supplied no point. Bar values use the displayed data-point labels.

Contents: Specialty measurements.

## Specialty measurements

### Table 1: How many events you get (X vs Y)

| SCENARIO | SHARE OF EVENTS |
|---|---|
| 2 vs 1 | 92% |
| 3 vs 1 | 98% |
| 3 vs 2 | 79–81% |
| 4 vs 3 | 73% |
| 5 vs 4 | ~67–69% |
| 3 quick vs 3 unpredictable (different battles) | 50% |
| 6 quick vs 2 quick + 2 unpred. + 2 head | 59% |
| 7 quick vs 3 quick | 95% |

### Table 2: Which skills decide the goal

| EVENT | CREATION: ATTACKER AGAINST DEFENDER | FINISHING |
|---|---|---|
| Quick – Rush | SC vs DF (always stopped by an opposing quick player on his side) | SC vs GK |
| Quick – Pass | PS vs average DF, same side | Receiver's SC vs GK |
| Technical – Head | SC + XP vs DF + XP | SC vs GK |
| Technical defender | PS vs (inner midfielders' DF) / 3 → counter-attack | – |
| Unpred. – Long pass | PS vs (inner midfielders' DF) / 3 | Receiver's SC vs GK |
| Unpred. – Scores | – | SC vs GK |
| Unpred. – Special action | PS + XP vs DF + XP, same side | Receiver's SC vs GK |
| Unpred. – Mistake ⚠ | Unpredictable player's DF + XP vs opponent's SC + XP | Your GK vs opponent's SC |
| Unpred. – Own goal ⚠ | Your forward's PS vs your keeper's GK | – |
| PNF | PM vs sum of central defenders' DF | SC vs GK |
| PDIM | DF + ST vs ball carrier's SC + ST | – |
| Wing – Anyone / Head | WI vs average DF, same side | Receiver's SC vs GK |
| Corner – Anyone | ISP Att + taker's SP vs ISP Def | Receiver's SC vs GK |
| Corner – Head | ISP Att + taker's SP vs ISP Def; no. of headers vs headers | No. of headers counts, not SC |
| Experienced forward | XP vs opponents' average XP | SC vs GK |
| Inexperienced / tired defender ⚠ | XP (or ST) + DF vs opponents' average XP (or ST) + SC | Your GK vs opponent's SC |

### Table 3: HT's numerical examples, in short

| SITUATION | STATED EXAMPLE | PROBABILITY |
|---|---|---|
| PNF: triggers | 1 / 2 / 3 PNF, after a missed chance | 10% / 16% / 20% |
| PNF: beats the defence | PM 10 vs central defenders' DF 30 | ~38% |
| PNF: beats the defence | PM 15 vs 30 (or 7 vs 14) | ~63% |
| PNF: scores | SC 12 vs GK 15 · SC 14 vs GK 16 | ~75% · ~80% |
| PNF: total | PM 7, SC 14 vs 1 central defender DF 14, GK 16 | ~5% |
| PNF: one more defender | Same case, 2 central defenders DF 14 | ~1.9% |
| PDIM: triggers | 1 / 2 / 3 PDIM | 10% / 16% / 20% |
| PDIM: blocks | DF 13 vs SC 17, similar ST | ~41% |
| Technical defender | Extra counter-attack, 1 / 5 technical defenders | ~1.7% / ~3% |
| Failed unpredictable | Failed "Scores" or "Special action" → opp. counter-attack | 4% |
| Unpredictable own goal | PS vs GK: 8–15 · 10–10 · 10–20 · 15–15 · 17–10 | 20% · 27% · 13% · 14% · 16% |
| Own goal: real odds | Decent player, counting how rare the event is | < 0.5% |
| Experienced forward | XP 10 vs average 8, SC 13 vs GK 15 (XP 15) | 33% (38%) |
| Weather | Quick, technical, powerful (keepers too); one more quick player in the rain | −5% skills · ~−1.5% wins |
| Too many identical players | 2 / 3 powerful players with the same event (PNF, PDIM) | −4% / −7.5% skills |

### Table 4: The events: base frequency, who triggers them, conversion

| EVENT | BASE FREQ. | TRIGGERED BY | TYPICAL CONV. |
|---|---|---|---|
| Quick – Rush | 8.7% | Offensive block | 34–37% |
| Quick – Pass | 8.2% | Offensive block | 39–41% |
| Corner – Head | 5.0%* | All except GK and SP taker | 59–62% |
| Wing – Head | 5.1% | Offensive block (needs WG) | ~59% (true) |
| Unpredictable – Long pass | 7.0% | Defensive block + GK | 43–44% |
| Unpredictable – Special action | 3.0% | All except GK | ~38% |
| Unpredictable – Scores | 4.1% | Offensive block | 55–60% |
| Unpredictable – Mistake ⚠ | 2.4% | Defensive block + IM | negative |
| Unpredictable – Own goal ⚠ | 4.3% | FW + WG | negative |
| Technical – Head | 9.5%** | Offensive block | 27–28% |
| Corner – Anyone | 10.0% | Possession (linear) | 47–50% |
| Wing – Anyone | 8.0% | No. of WG (X vs Y) | 31–34% |

### Table 5: Who can stop a quick event

| OPPOSING QUICK | STOPPED 100% | STOPPED 25% |
|---|---|---|
| L WG/FW | R WB | R CD |
| L IM | R CD | C CD · R WB |
| C FW/IM | C CD | L CD · R CD |
| R IM | L CD | C CD · L WB |
| R WG/FW | L WB | L CD |

### Table 6: Role-specific event comparison

| PNF: POWERFUL FORWARD | 0 OPP. CD | 1 CD | 2 CD | 3 CD |
|---|---|---|---|---|
| % of your missed chances | 9.5% | 6.4% | 3.1% | 1.6% |
| Expected goals per match | 0.18 | 0.16 | 0.11 | 0.08 |

### Historical aggregate net goals by event family

| Category / series | Displayed value |
|---|---|
| Corner+Wing · Net xG | 1 |
| Quick · Net xG | 0.64 |
| Unpredictable · Net xG | 0.47 |
| Powerful · Net xG | 0.31 |
| Head · Net xG | 0.21 |
| Technical · Net xG | 0.15 |

### Net-goal differences by specialty and sector

| Category / series | Displayed value |
|---|---|
| Q attack · All | 0.17 |
| Q attack · 400+ | 0.12 |
| H attack · All | 0.14 |
| H attack · 400+ | 0.11 |
| U defence · All | 0.09 |
| U defence · 400+ | 0.1 |
| H defence · All | 0.1 |
| H defence · 400+ | 0.07 |
| U att. (wingers/forwards) · All | 0.08 |
| U att. (wingers/forwards) · 400+ | 0.04 |
| U midfield · All | 0.05 |
| U midfield · 400+ | 0.04 |
| Q defence · All | 0.04 |
| Q defence · 400+ | 0.05 |
| T attack · All | 0.03 |
| T attack · 400+ | -0.03 |

### Specialty composition cohorts

| Category / series | Displayed value |
|---|---|
| Q (mono) | 0.39 |
| H (mono) | 0.37 |
| U (mono) | 0.29 |
| T (mono) | 0.27 |
| 2 specialties | 0.29 |
| 3 specialties | 0.28 |
| 4 specialties | 0.26 |

### Special-event conversion by opposing keeper stars

Result columns are percentages.

| Opposing keeper stars | Non-LS cohort | LS cohort |
|---|---|---|
| 0.5 | 75 | — |
| 1 | 70 | — |
| 2 | 67 | — |
| 3 | 63 | 64 |
| 4 | 58 | 61 |
| 5 | 52 | 57 |
| 6 | 47 | 53 |
| 7 | 43 | 52 |
| 8 | 40 | 52 |
| 9 | 38 | 49 |
| 10 | 36 | 47 |
| 11 | 33 | 43 |
| 12 | 29 | 38 |
