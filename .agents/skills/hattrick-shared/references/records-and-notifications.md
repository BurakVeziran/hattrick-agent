# Records and notifications

Resolve records/ from records_dir. Write in the configured language and timestamp with the configured timezone and UTC offset; retain the game's displayed time when relevant. Store user data outside the installed/public skill. Never store passwords, cookies, tokens or full private message bodies/quotes. Correspondence records contain only the minimal operational metadata and short summaries described below.

## Records

- strategy_file: goals, training direction, trainee roles, competition priorities, protection rationale and constraints. Permission grants live in manager.yaml.
- state.md: dated current identity, fixtures/deadlines, training, health, finances, commitments, open questions and verified/unverified capabilities.
- routine.md: [coordinator task coverage](routine-management.md), context/cadence preferences, event/period keys, last attempts versus fully verified completion, partial/blocked coverage and next triggers, plus the active Codex follow-up IDs/statuses. No authority or budget reset is implied; a recorded timestamp alone is not an installed schedule.
- roster.md: dated own-player ID baseline and later changes.
- journal.md: run ID, selected skill and requested scope/mode, profile path, effective permissions, start/end, sources, intended mutations, verified/uncertain results, blockers and next checks. Do not log credential values.
- development.md: senior training direction, update window, trainee/cohort roles, actual versus planned minutes, observed progress, next review and transfer needs. Shared by daily/training/transfers; not a separate strategy or permission source.
- messages.md: new/read/Sent coverage and pagination gaps, correspondent/thread/incoming IDs, concise request/reply summaries, authority, send intent/status, outgoing verification and user decisions. Use the [blank correspondence template](../assets/records/messages.md). Reconcile `sending`, `sent_unverified` and `uncertain` against live Sent/thread history before resending; opening/read status never establishes a reply. Do not store full messages or unrelated private information.
- budget.md: cash/commitment baseline, effective cash floor, persistent finite plan IDs, cumulative exposure and recurring-cost forecast. One accounting view across all skills; reconcile against the game and transaction registers, never a new allowance per skill.
- youth.md: separate academy identity, prospect evidence, scout calls, reports, youth training/fixtures, promotion/removal decisions and senior handoffs. Academy minutes never enter senior training totals.
- transfers.md: candidate valuations, price floors, purchase plan IDs, cumulative spend, outstanding commitments, wages, listings, fees, receipts and removals.
- auctions.md, created when bidding is active: browser-tab mapping, last live check, current leader/price, our automatic maximum, valuation ceiling, timezone/deadline/extensions, next check and final reconciliation. Use the [empty auction template](../assets/records/auctions.md). It is an operating view of the same transfer ledger, not another budget.
- opponents/index.md and <team-id>.md: active series membership, scoped coverage, current assessment and dated roster/transfer/match evidence. Mark skipped areas stale.
- matches/<match-id>.md: proposals versus saved orders, reasons, permission limits, training plan, revisions and actual outcomes.
- operations.md, created when needed: staff/coach/stadium/youth plan IDs, scope, cumulative spending, recurring costs, pending results and completed actions.
- research/index.md: scoped question backlog, canonical source index and claim statuses; private source/claim files are created only for actual evidence, using research-operations.md. Preserve corrections and access scope; do not auto-publish findings.
- market-watch.md: watch profiles, dated listing observations, verified completed comparables and candidates. No bids, ownership, allowance or cash commitment is implied by a watched candidate.
- season-plan.md: dated baseline, proposed scenarios, already selected user direction, assumptions, milestones and reviews. Does not replace strategy_file or operational budgets.
- reports/: concise audits, profitability reports, tactical experiments and weekly summaries linked to canonical records. Keep realised/forecast/direct/allocated distinctions from [profitability reporting](profitability-reporting.md) and the interval/coverage from [weekly reporting](weekly-reporting.md). Do not duplicate every unchanged snapshot.

Create missing records from assets/records without overwriting existing files. All skills use these same files rather than creating per-skill copies. Preserve out-of-scope needs and unresolved obligations in shared state with their owning workflow and next check. Reconcile existing data before any new action. When routine.md exists, a completed standalone specialist run updates only its matching task/mode/event coverage from actual verification. Inspect-only work, partial scope or file validation must not mark an outstanding operational task complete. Coordinated runs use one parent ID and one consolidated notification, while retaining per-procedure evidence in the journal. Keep observations separate from predictions and recommendations. A future 90-minute lineup is not completed training. Unknown or inaccessible data is not zero or unchanged. Preserve historical evidence when updating summaries. Deep reviews append to original match plans; actual training observations are merged by source-system/match/player/position interval, never credited again because another skill reviewed them. Report-only modes and audits do not repair operational ledgers silently.

An in_progress journal entry is not a reliable technical lock. Check available execution status; if another run is active, avoid mutations. If activity cannot be resolved, remain read-only and report the uncertainty.

## Notifications

These flags control discretionary routine reporting; they do not override platform/tool approval requirements or hide a requested direct answer.

- on_action: report verified game changes and their effect.
- on_problem: report failed/uncertain actions, unavailable access, imminent actionable deadlines or missing input blocking enabled work.
- on_meaningful_change: report a newly observed material change even when no action was taken.
- on_no_change: send a brief normal-run status when nothing changed.

For an explicit interactive request, provide the requested answer even if routine notifications are disabled. For scheduled runs, remain quiet on unchanged non-actionable state when the scheduling surface supports it. Persist the journal regardless. Do not promise a separate push notification if the host has no such capability. The user has authorized time-bound Hattrick follow-ups; configure only those that meet [the shared policy](follow-up-automation.md), and do not create unrelated channels or periodic reports.

Track what was last notified in the journal: issue key, relevant state and timestamp. Avoid repeating the same disabled-feature suggestion or unresolved issue every run. Notify again on a material change, deadline escalation or a direct status request. A problem whose flag is false still remains visible in records; mandatory requests for user intervention are not silently suppressed.

Report concise outcomes: what changed, why, actual budget impact, missing trainee minutes and anything requiring the user. Do not report a suggested plan as saved, a bid as a purchase or a proposed transfer price as money received.
