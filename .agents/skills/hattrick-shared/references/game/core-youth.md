# Youth academy and scouting

> Reference notes. Historical figures and strategic prescriptions are not fully revalidated. Follow the skill entrypoint's verification requirements and the club strategy; recheck consequential numbers before acting. A dated check applies only to the stated section.

Core section of the hattrick skill, loaded on demand. Deeper tables live in the other `references/` files it points to.

## Two youth systems (only one active at a time)
- **Scout Network**: the simpler, default system. 1-3 scouts each propose **one finished 17yo player per week**, you can sign at most one per week. Quick payoff, no training control. Weekly cost: 2,000 € for the first scout, 1,000 € for each additional scout.
- **Youth Squad / Youth Academy**: the involved system. You found a youth team (one-time 1,000 € fee), play matches in a youth league, train two skills/week (primary + secondary), reveal skills through matches and coach feedback, and promote players at 17+ to the senior squad (400 € promotion fee). Players are 15-16 years old at recruitment, max 18 in the squad. Players age 19+ can't play youth matches anymore. You can switch back to the Scout Network any time by closing the youth squad, you lose all current youth players, then must wait 6 weeks. "Restart youth team" option available every 48 weeks.
- **You cannot run both at the same time.** Costs spent on the academy also count as scout-network investment, so swapping back is cheaper than starting from zero.

## Youth Academy Mechanics
- Scouts search for prospects — quality of scout affects quality of finds.
- Players arrive with hidden skills and a **potential cap** per skill.
- You can't always see their skill level — use performance + coach reports to estimate.
- Training uses **primary + secondary training** each week:
  - Primary training: normal YA boost (~slightly less than senior)
  - Secondary training: 2/3 of primary boost
  - **Same skill twice**: the 20% duplicate penalty leaves about 1.33× primary and sacrifices separate discovery. Use deliberately for a known high-priority skill; different subjects are usually better when revelation is the goal.
- **Individual training**: Random boost to a random relevant skill — no manager control. The position the player spent the most time in determines the pool of possible skills.
- Whenever you call a player, **1/3 chance of getting a 15-year-old, 2/3 chance of a 16-year-old.**
- **Youth injury updates**: ~03:00 HT time daily.
- Youth friendly training effectiveness: **80% of a league game** (raised from 50% in Nov 2023).
- Since Nov 2023: 7-day gap between leagues to prevent league-hopping.
- Since Nov 2024: prospects shown side-by-side (no longer one-at-a-time), promotions no longer capped at 1/week.

## Discovery and Development Workflow (Community Guidance)

Use each match to answer a specific question instead of changing both training subjects without an information plan.

1. Choose the priority prospect from age, promotion date, known current skills, known caps, specialty clues and senior-role fit.
2. To seek a **current level**, make the target skill primary training and give the player at least 44 minutes in an eligible position.
3. To seek a **maximum potential**, make the target skill secondary training and give the player at least 44 minutes in an eligible position.
4. Where possible, surround the target with players whose relevant current level or cap is already known. This is a community isolation technique that can improve the usefulness of the coach report; it does not guarantee which eligible player the coach will select.
5. Read the whole report: the primary reveal, secondary cap reveal, cap-reached message, unrelated high-potential clue and specialty wording can each change the next match's question.
6. Record the result before changing the next lineup. Stars and position history are supporting clues, not replacements for revealed skills and caps.

Avoid identical primary and secondary training when discovery is the goal because it removes the separate secondary reveal and loses part of the combined effect. Doubling a skill can still be a deliberate speed choice for a high-priority prospect when the current/cap information is already sufficient; record that trade-off rather than treating it as universally wrong.

### Academy operating pattern

- Focus training on the best promotable prospects rather than trying to improve every player equally. A player's useful package includes role-compatible secondaries and specialty, not only the highest visible primary.
- Keep enough known, lower-priority players to build legal lineups and to reduce ambiguity in discovery matches. Do not deliberately underfill: finishing with fewer than eight players eliminates reveals.
- Maintain a default lineup only as a safety net. Recheck the current primary/secondary training, eligible positions and priority prospect before every match.
- Schedule the league and available friendly around the development plan. Youth friendlies currently provide 80% of league-match training, and the seven-day inter-league gap prevents the old league-hopping optimization from being treated as a guaranteed extra session.
- Creative play can expose specialty clues, but it also changes event exposure for both sides. Use it as a discovery choice only when the information value outweighs the match-plan cost.

### Scout decisions

- A broad search preserves access to the scout's best overall profile; a position-specific search can better fill a portfolio gap but may trade away overall quality. This is community experience, not a published probability guarantee.
- Compare all currently offered prospects before accepting one. Since November 2024 they are shown side by side; older advice based on irreversible one-at-a-time ordering is obsolete.
- A 15-year-old often has more academy development time than a 16-year-old, but age alone should not beat a clearly stronger current/potential package and promotion plan.
- A scout not mentioning a specialty is not proof that the player has none. Preserve the uncertainty until a report or event reveals it.
- Choose Youth Academy versus Scout Network intentionally from the manager's available time, need for development control, recurring cost and expected promotion pipeline; neither system is universally correct.

## Valid Primary/Secondary Training Combinations
For the detailed comparison of all 24 combinations exposed by community research, the Individual-training probability matrix and the distinction between conditional gains and expected gains, read [development studies](development-studies.md#youth-training-speed-versus-information). These are dated community estimates; individual outcomes and current cap/reveal evidence still govern. The [full numerical appendix](player-development-data.md#youth-research) also preserves the alternative 2018 probability matrix and every allocation group; [scouting studies](youth-scouting-studies.md) explain their interpretation and disputed recommendations.

The most efficient pairings for skill training (no penalty, full secondary effect):

| Primary \ Secondary | Defending | Playmaking | Winger | Short Passes | Scoring |
|---|---|---|---|---|---|
| **Defending** | CD/WB | | | | |
| **Playmaking** | | IM | W | IM | |
| **Winger** | WB | | | W | |
| **Short Passes** | | IM | W | | FW |
| **Scoring** | | | | FW | FW |

Combined with secondary skill trainings (Defensive positions, Wing attacks, Through Passes, Shooting, **Individual**, Set Pieces) at compatible positions. Most efficient for skill **revelations** by youth coach: pick a different secondary from primary so you don't cancel possible skill discoveries.

Goalkeeping: **Goalkeeping + Individual** is the most efficient combo.

## Pull Timing — The Critical Decision
- Optimal pull age: **17 years 0 days** (17.00)
- The younger the player at pull, the more senior training time available
- After 17.0, value and training efficiency in seniors is maximized
- Player should have hit relevant skill caps in YA before pulling — wasted training otherwise

## YA Development Philosophies
| School | Approach | Outcome |
|--------|----------|---------|
| **Xarnism** | One elite player, train primary to cap at 17.0 | One great player, uncertain supporting cast |
| **Berthlism** | Focus on highest-potential player, maximize primary | Similar to Xarnism but more flexible |
| **Zugism** | Group of multi-skilled players, train many skills broadly | Well-rounded squad, slower individual peaks |

**General best practice**: Pull at 17.0 with primary skill at cap (ideally Excellent+) and one capped secondary. Then continue training primary in seniors.

## Scout Network (alternative system)
November 2023 youth changes:
- Average TSI of pulled academy player if you ignore the YA: ~155
- Average TSI if you fully optimize the YA: ~710
- Average TSI from Scout Network: ~490

Scout Network is the middle-ground for managers who don't want full academy commitment.

## Tools & Sites
- **Hattrick Youthclub**:
- **Scoutrick** (formerly Rate My Academy):
- TSI (Total Skill Index) = rough measure of total skill value, affected by form changes. See `references/xp-form-loyalty.md` for the exact formula.
