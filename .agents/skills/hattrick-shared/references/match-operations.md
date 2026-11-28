# Match orders and analysis

Read [configuration](configuration.md) and [browser operations](browser-operations.md) first. This guide describes UI and official help observed in October 2026, not proof that saving works in the current account. English editor labels were checked in November 2026. Recheck the live fixture, deadline and interface.

## Read without submitting

1. Open the senior Matches page and the intended fixture's order link. Verify team ID, match ID, competition, kickoff, venue and order deadline. The office can also link directly to an upcoming senior or youth match; distinguish them.
2. The full editor has `Load`, `Lineup`, `Team orders`, `Penalty Takers`, `Review` and `Send Orders`. Wait for the editor's content; the page title may appear before its controls.
3. Lineup shows positions, individual orders, formation experience, bench, named tactic and attitude. Inspect all starters and reserves for current availability. Do not drag players or select different orders during inspection.
4. The `Team orders` tab lists existing substitutions, behaviour changes and position swaps. Opening `New team order` creates an unsaved draft row, not merely a help dialog. Prefer the official substitution manual for an inspection. If explicitly exploring that editor, leave all player/condition values untouched, never submit, discard the draft by reopening the fixture, and verify the original instruction count. Do not discard a pre-existing user draft without agreement.
5. The `Penalty Takers` tab has a separate ordered list, including empty positions. Check player availability and possible substitutions; do not confuse it with the ordinary set-piece taker.
6. Review contains captain and set-piece taker selectors, instruction count/limit, penalty-taker count, and man-marking target/marker. Coach's choice is a distinct selection; record both that selection and its displayed current candidate.

## Conditional instructions

The observed editor offers substitution, behaviour change and position swap. Substitutions expose outgoing/incoming player, minute, inherited or explicit behaviour, and score conditions. Advanced conditions add starting/new position and injury or red-card triggers for either side. Read the live control labels instead of guessing what an unlabeled slider value means.

Official help at `/Help/Rules/Substitutions.aspx` states: the base allowance is five instructions; a Tactical Assistant can add up to five. This is different from the three-substitution limit. Conditions remain eligible after their specified minute, and instructions sharing conditions execute in entered order. Check the current rules and account allowance before planning. After a match, inspect executed and unexecuted instructions with their reasons; planned substitutions do not establish completed training minutes.

### Instruction design checklist

Use conditional orders to implement a pre-decided response, not to guess why the score changed.

- Reserve actual substitution capacity for injury coverage in important matches. The instruction allowance and the maximum number of completed substitutions are different limits, and injury replacements consume the latter.
- Order instructions with the same minute/score condition deliberately because they execute in creation order. Check that an earlier position swap or substitution does not make a later player reference impossible.
- A condition becomes eligible at or after its minute; it is not restricted to that exact minute. Model what happens if several conditions become true together.
- Use late substitutes for a documented purpose: protect a tired critical contributor, repair the week's training minutes, add a score-state attacking/defensive package, or preserve penalty/set-piece roles.
- Check the fallback if the intended incoming player is already on the pitch, injured, sent off or used by another instruction. After submission, the live review is the source of truth.

### Match-plan sanity check

Before saving, compare the draft against a Normal-tactic baseline:

1. Verify the opponent sample, venue and likely lineup rather than copying a plan built for their last match.
2. Identify the expected possession split and the attack-versus-defence sectors that can actually convert chances.
3. Confirm that a named tactic improves those relationships enough to pay its guaranteed penalty. Counter Attacks while likely winning midfield, a one-wing Attack on Wings plan, and Pressing when this team needs its own chances are common community anti-patterns.
4. Check formation experience before introducing a new shape in a consequential match. Use friendlies to build experience when the calendar allows.
5. Recheck the set-piece taker, fallback after substitutions, penalty order, captain, man marking and all bench priorities as one connected plan.
6. Keep training needs visible but subordinate them to the private competition priority; a maximum-slot lineup is not automatically the correct league lineup.

These are community planning heuristics. Current official help, live ratings and the saved private strategy remain authoritative.

## Analysis tools

- Review compares the draft with a selected historical opponent match. Record which match/date and home/away context supplies the opponent's ratings. It is not a prediction of their next lineup. Do not describe displayed sector percentages as a win probability.
- `Analyze opponent` opens Tactics Room. Its observed view includes rating averages/ranges, match-type and venue filters, and dated rows with opponent, result, formation, tactic/level and style. Record the sample and filters before interpreting an average.
- Senior Matches → `Lineup simulator` opens a separate simulator (observed match ID zero). It offers blank, standard, saved and previous lineups. Verify the simulator heading and absence of a real fixture submission before experimenting. Its presence does not prove rating accuracy or persistence behaviour.
- Separate native estimates from Foxtrick HatStats, LoddarStats, position contributions and hidden-skill estimates. Neither replaces match reports.

## Permission and save boundaries

`set_lineups` covers formation/personnel, individual orders, substitutions, captain, set pieces, penalties and man-marking assignments. `set_tactics` covers named tactic and match attitude. If a newly encountered field has no defined permission, inspect it and leave it unchanged; do not widen authority by analogy.

`Send Orders` is the fixture submission boundary. Review also has separate buttons to save a default or named lineup; these change reusable settings and are not necessary to inspect or save one fixture. Do not overwrite defaults without an explicit strategy requirement. No save buttons may be used in Inspect mode.

For an authorised management run, record the complete proposed orders, compare them with existing user changes, submit once before the deadline, reopen the same fixture and verify the persisted fields. If the response is delayed, inspect before retrying. Keep the save and post-match outcome as separate records.

## Simplified editor and injury repair

The full editor links to a simpler version. Its collapsible sections include saved formations, match lineup, individual instructions, penalties and estimates. Expand the match lineup to read native player selectors; do not confuse the saved-formation section with the current fixture. Bench controls include first and second choices for each role, so checking only the seven primary reserves can miss a stale injury reference.

Snapshot all selected players and behaviours, tactic, attitude, style, captain, set pieces, man-marking, conditional instructions and penalty order before editing. Repair unavailable-player references across starters, both reserve priorities and other assignments; preserve unrelated fields. Moving a reserve into the starting lineup requires filling the resulting reserve vacancy without creating an invalid duplicate assignment. A bruised-but-playable player is different from an unavailable player: record the selection decision rather than automatically treating both as ineligible.

If the roster has no adequate healthy goalkeeper, record any emergency outfield replacement as temporary and explain the remaining goalkeeper gap. This does not authorise a purchase or changing the training strategy.

The simplified `Send Orders` submits the fixture, while `Make this the standard setup` also overwrites the default. Leave that checkbox unchecked for a fixture-only repair. After submission, look for the confirmation that the orders were saved and the panels have collapsed. Reload, expand the relevant panels and compare persisted selections with the intended draft; then the full editor can provide a readable field/bench view. A verified save belongs in that user's private state, not as a guarantee for all installations.
