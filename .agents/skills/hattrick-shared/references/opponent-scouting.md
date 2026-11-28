# Whole-league scouting and match preparation

Use the user's browser and the browser-operations reference. This is a persistent observation workflow, not a scraping service. Read `records/opponents/index.md` first. Team and player IDs, not names, are the stable keys. Use the configured record language and timezone. A league-scout invocation requests every current rival; daily management requests the opponents of its covered fixtures. For otherwise unspecified scouting use the profile default: next_opponent for the imminent rival, whole_league for every active rival. An explicitly narrower request controls the run; do not rewrite the default.

## Initial league baseline

For a full-league review, read the actual league table, season/series identity, and fixtures. Enumerate every opponent; do not assume a league size or invent entries. Create `records/opponents/<team-id>.md` for each observed opponent and link it from the index. Record partial coverage explicitly and resume unfinished teams next run. A completed review requires every current opponent to have a baseline or an explicit access limitation.

Verify club replacements within a league slot. A new team ID may inherit table position without inheriting the old roster or tactics; archive the old identity and start a new profile. Cached league transfer-list panels are not completed-transfer history. Ownerless clubs may omit a transfer-history link: record that limitation rather than claiming zero transfers. Distinguish native observations from Foxtrick estimates when the extension adds fields.

For each team required by the configured scope, inspect:

- Team identity, league standing, points, goal difference, schedule, and last/next meeting with our club.
- Visible roster: player IDs/names, age, specialty, form, stamina, injuries, suspensions, and likely role, only where the interface actually discloses them. Mark hidden or unavailable values unknown. Keep an inferred role separate from an observed match position; do not infer exact skills from TSI or stars.
- Public transfer activity: arrivals, departures, player IDs, dates, and fees where shown. Distinguish completed transfers from listings. Reconcile a missing roster member against transfer history before labelling the absence a sale.
- Recent match reports, lineups, substitutions, player orders where visible, formation, explicitly reported tactic and tactic level, possession, and midfield/left-centre-right attack/defence ratings. Record venue, competition, opponent quality, weather and game events where relevant.
- Start with the five most recent available competitive matches and the latest head-to-head if available. This is an initial working window, not a claim to cover all history: extend it when evidence is sparse, inconsistent, or predates important squad changes. Separate league/cup/friendly evidence and never treat rotation in a friendly as certain evidence of the next league lineup.

Write a current summary with likely formations/tactics, patterns and exceptions, strong/weak sectors, key players, squad depth, and uncertainty. Explicitly distinguish the tactic named in a report from an inferred playing pattern. Preserve links to the reports supporting each major inference. Do not treat a past lineup as knowledge of future orders or infer undisclosed team spirit/confidence as fact.

## Repeat checks

During each scouting workflow, review every opponent covered by its selected scope for new matches, transfers and visible player-form/availability changes since its last successful check. Use the index to track coverage. If time or access is limited, handle the imminent opponent and lineup deadline first, then continue the remaining league review; mark skipped teams stale and list them as pending rather than reporting a full refresh.

Compare player IDs and dated observations. For form changes, record the earlier and current value and observation times; do not invent the exact change time between snapshots. Use a new match or roster/form change to trigger a deeper tactical reassessment. Changes that weaken the old conclusion should lower confidence, not disappear into the old summary.

Refresh the next opponent when preparing or materially revising match orders, including late transfers or availability changes visible before the deadline. Recheck our own player availability and planned training minutes at the same time. Never overwrite a new user-edited lineup blindly: reconcile live orders with the last saved plan first.

After an observed season/series change, preserve previous opponent files as history, mark departed opponents inactive, and build the new active league index. Do not keep scanning old opponents as current league members.

## Persistent record format

The league index records season/series, team ID/name, profile link, baseline status, last successful check, last match analysed, next meeting, freshness/access gaps, and next review reason. Until the real league is observed, keep it explicitly unpopulated.

Each team profile contains:

1. **Current assessment:** dated summary, tactical patterns, sector strengths/weaknesses, likely personnel, and confidence with reasons.
2. **Dated observations:** append a snapshot/change entry per successful review with run ID, configured-timezone timestamp with UTC offset, game/displayed timezone where relevant, pages visited, match IDs, observed fields, previous-to-current differences, and tactical consequences. Preserve the initial roster snapshot; append changes instead of repeating unchanged tables. For a no-change check, append a compact timestamp and the scope actually verified.
3. **Unknowns and follow-up:** inaccessible pages, hidden attributes, old evidence, unfinished checks, and the event/deadline that should trigger another review. An inaccessible page is not evidence that nothing changed.

Record match plans as `records/matches/<match-id>.md` once an actual fixture is identified. Keep dated revisions with the evidence available at that time, opponent-profile links, our lineup and trainee-minute constraints, proposed formation/player orders/tactic/substitutions, expected benefit and tradeoffs, and an alternative. Record saved orders separately from recommendations. When a match finishes, append actual lineup/ratings/events/result and lessons; do not attribute one result to a tactic without considering the match evidence and uncertainty.

Never overwrite historical evidence to make an old prediction look correct. Update current summaries while keeping the dated entries intact. Store observed facts separately from estimates, and retain enough source links and IDs to revisit decisions without copying entire site pages or private messages.
