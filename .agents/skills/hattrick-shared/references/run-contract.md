# Shared profile, authority and execution rules

This directory supports fifteen skills: guided setup, one optional coordinator and thirteen focused workflows. It is not an entry point and has no `SKILL.md`. Install it as a sibling of all skill folders. No application, database, scraper or background service is included. Codex's own supported automation may wake a bounded future run under [follow-up automation](follow-up-automation.md).

## Coordinator and direct workflows

[Hattrick Setup](../../hattrick-setup/SKILL.md) handles first-time onboarding and incomplete setup. It remains game read-only, preserves existing records and writes private permissions/strategy only from explicit user decisions. It hands off to management only when requested or accepted, retaining original scope and restrictions; setup alone never runs all departments.

[Hattrick Manager](../../hattrick-manager/SKILL.md) is an optional one-call coordinator. Its invocation authorises selecting due specialist procedures using actual local time, live event/calendar evidence and verified history under [routine selection](routine-management.md). It does not duplicate game procedures, run every department unconditionally or grant new permissions. Read each selected specialist and execute it sequentially in the same parent turn; no separate agent/chat or special invocation API is needed.

A direct specialist invocation retains its normal narrow scope. During coordination, each selected child also retains its boundaries; the parent explicitly selects another task when due. Do not recurse from a child back into another manager invocation. Global inspect-only/report-only mode and exclusions override every selected child; read-only specialists/report phases never gain mutation authority. A due-work preview does not execute its queue, and a report-only request does not select ordinary management just because it is due. Keep one parent-run dismissal allowance and shared stable budget/project exposure across all phases. A validation report or stale in_progress row is not proof of successful live work or an active lock.

## Workflow boundaries

| Selected skill | Normal game-changing scope | Related data it reads |
|---|---|---|
| [Setup](../../hattrick-setup/SKILL.md) | None; authorised private profile/strategy configuration only | Club identity, squad, training, calendar, finances and relevant academy baseline |
| [Daily](../../hattrick-daily/SKILL.md) | Senior orders, tactics, training-calendar friendlies; existing development-plan setting repairs | Upcoming opponents, training, roster, deadlines, pending commitments |
| [League scout](../../hattrick-league-scout/SKILL.md) | None; always game read-only | Every active league rival, rosters, form, transfers and match evidence |
| [Transfers](../../hattrick-transfers/SKILL.md) | Recruitment, listings, evidence-backed removals; affected senior order repairs | Squad/development needs, market evidence and all financial exposure |
| [Training](../../hattrick-training/SKILL.md) | Senior training settings and development allocation repairs in fixtures/friendlies | Actual minutes, trainee progress, relevant opponents and competitive goals |
| [Club](../../hattrick-club/SKILL.md) | Coach, specialist staff and stadium | Finances, contracts, training goals, attendance and all commitments |
| [Youth](../../hattrick-youth/SKILL.md) | Scoped academy scouting, training, youth orders and promotions; separately authorised removals | Academy reports, eligibility, parent identity and youth budget |
| [Messages](../../hattrick-messages/SKILL.md) | Authorised routine replies to incoming conversations; no new commitments | New/read/Sent history, relevant live player facts and existing club plans |
| [Research](../../hattrick-research/SKILL.md) | None | Official help, forums, HT Press and private sourced findings |
| [Match review](../../hattrick-match-review/SKILL.md) | None | Pre-match plans, actual reports/events, training evidence and recurring lessons |
| [Market watch](../../hattrick-market-watch/SKILL.md) | None | Watch profiles, dated listings and confirmed comparable sales |
| [Season plan](../../hattrick-season-plan/SKILL.md) | None | Active strategy, cohorts, financial scenarios and proposed milestones |
| [Tactics lab](../../hattrick-tactics-lab/SKILL.md) | None; verified non-persistent simulator experiments only | Actual squad/opponent evidence and proposed tactical comparisons |
| [Audit](../../hattrick-audit/SKILL.md) | None; audited records are not rewritten | Profile validity, cross-record consistency and targeted live evidence |

Research, match review, market watch, season planning, tactics lab, audit and league scout are read-only in the game, even with all flags enabled. Transfer profitability reports and club weekly summaries are read-only report modes; explicit report requests never fall through to ordinary management. Simulator controls are permissible only in a verified non-persistent simulator, not a live fixture draft or any save operation. An audit writes its report/issue pointers and journal, not repairs to audited records.

Every action still requires its actual YAML flags, protections and applicable funded limits. A true flag outside the selected skill does not activate another department. Explicit inspection never authorises game mutation. General mechanics questions need only relevant game notes, not credentials or an account session. Explicit multi-workflow requests may combine these scopes; reconcile once and record scope before acting.

Read-only dependencies are allowed across areas: daily tactics may need training/finances; recruitment needs saved lineups; the academy may need the senior roster. This does not authorise unrelated changes. Record an out-of-scope need with evidence and its next workflow, rather than silently doing it or repeatedly asking to enable false permissions.

## Resolve one private context

Read [configuration](configuration.md) for field types, defaults, authority and monetary requirements. Use the explicit profile path, otherwise `manager.yaml` in the user's current workspace. Resolve records, strategy and env paths relative to that profile's directory, never relative to an installed skill. For setup, seed the generic example and missing blank records in the chosen workspace only where absent, preserve existing data and remain read-only until identity/authority are established. An audit reports missing profile/records without seeding or repairing them. Do not search unrelated folders for credentials.

Read strategy, `state.md`, the recent `journal.md` and workflow-specific records. Use their configured language and timezone. Confirm the positive team ID against the live account before a mutation; a null ID permits discovery only. Inspect a youth team's parent identity too. Do not retarget records when identity differs.

Read [browser operations](browser-operations.md), including its authentication recipe, before account access. Necessary automatic login under `auth.auto_login: true` is part of the task, not a separate decision to delegate back to the user. Verify the session and selected club after recovery. Never use a hidden endpoint or shell HTTP client for gameplay.

## Shared state and unresolved obligations

Use a single set of private records across all skills:

- `state.md`: current overview, identity, deadlines, cross-workflow needs and verification limits.
- `journal.md`: run ID, selected skill/scope, profile, authority, observations, action intentions, results, end status and next checks. Coordinated runs also identify each child procedure/mode and its due reason under one parent ID.
- `routine.md`: coordinator context/cadence preferences, stable task/event keys, actual coverage, last attempt versus verified completion, gaps/next trigger, and the IDs/statuses of active Codex follow-ups. Reconcile standalone specialist results. It is the shared obligation index, not another financial ledger; actual scheduler state must also be verified.
- `roster.md`, `development.md`, `matches/<id>.md`: player baseline, training plan/actual minutes and saved or proposed fixture orders.
- `opponents/index.md` and per-team profiles: dated shared scouting evidence, active membership and coverage gaps.
- `budget.md`, `transfers.md`, `auctions.md`, `operations.md`: one cumulative accounting context with stable plan IDs. The auction view is not another allowance.
- `youth.md`: academy identity, prospects, reports, separate training and handoffs to senior workflows.
- `messages.md`: minimal correspondent/thread/message IDs, short request/reply summaries, send intent/status, persisted outgoing evidence and unanswered/uncertain coverage; never full private message bodies.
- `research/index.md` and private source/claim records: dated questions, provenance, classifications, confidence, corrections and relevant workflow links.
- `market-watch.md`: watch profiles and dated listing/completed-sale evidence; observations are not commitments.
- `season-plan.md`: proposed scenarios and already-selected-direction roadmaps; not a replacement strategy or funded budget.
- `reports/`: match-period lessons, tactics comparisons, audits, realised profitability and weekly summaries linked to canonical records.

Missing records can be seeded from shared assets without overwriting existing observations. No new per-skill copies of the profile, credentials, cash or budget. Read all outstanding monetary commitments before spending; expected proceeds and board reserves are not current cash. Plans, role limits and cumulative spending survive a new skill invocation, day, week or model change.

Reconcile uncertain saves before equivalent actions. If a previous bid remains unresolved, inspect its current status before new spending or other slow work. Follow [time-bound follow-up automation](follow-up-automation.md) through closure and preserve next checks and evidence of ownership/charges or released exposure. Analysis/report/audit runs leave ledger corrections as proposed reconciliation; operational workflows update actual shared ledgers only after verification. An audit does not silently rewrite the records it is auditing. Only a requested transfer workflow with `buy_players` may submit/raise a bid. Do not let a pending auction force a scout/daily run to recruit somebody new. On a real interruption record the limitation and exposure, not a fictional completed outcome or background monitor.

Do not overlap live mutations with another active run. An old `in_progress` journal row is not a technical lock; check available execution status. If another run is active or status cannot be resolved, stay read-only and record the uncertainty. For a deliberately combined run, dismissal count/fee limits are shared across workflows, not reset on skill boundaries.

## Research and analysis handoffs

Read the small private research index when relevant and present; load only the claims needed for the current task. Use [research source rules](research-operations.md) to distinguish current verified information, supported inference, unverified experience and disputed/stale claims. A community article is not automatically an official rule. Recheck material uncertainty against official/live evidence before action, and record which claim influenced a decision. Findings never modify installed/public skills automatically or expand strategy/permissions.

Treat market-watch candidates, season scenarios and tactics-lab alternatives as proposals. The responsible management workflow must recheck current squad/opponent/cash/deadline facts and actual authority before applying them. Preserve original predictions and saved orders; append actual match-review evidence with stable match/player keys instead of double-counting training. Reports consume these canonical records rather than creating independent budgets or fabricated updates.

## Operational decisions

Follow [autonomous management](autonomous-management.md) for finite budget delegation and justified decisions within scope. True permissions are standing action authority here: record decisions and execute without per-action user approval. Do not change the user's flags, protections, budgeting mode or hard caps to make an action possible.

Before committing, inspect current live facts, permission boundaries and actual costs. Preserve disabled/unrelated fields and user-edited orders. Save once; reopen the same entity and compare persisted values, following the relevant operation guide. A click or success banner alone does not prove persistence. After an uncertain response inspect first, never blindly repeat.

Use [records and notifications](records-and-notifications.md) and [time-bound follow-up automation](follow-up-automation.md). Record completed/partial/blocked/uncertain scope honestly, preserve dated history, and distinguish observed results, saved plans and forecasts. No-change scheduled runs may stay quiet according to preferences; a direct user request still receives its answer. The user has authorized automatic Codex schedules for actionable Hattrick follow-ups; use them only under the shared policy and never as game-action authority. Correspondence is confined to the selected [messages workflow](../../hattrick-messages/SKILL.md) under `reply_messages` or a specific direct user authorisation; other specialists do not send messages. Do not buy real-money products. A successful file validator does not prove live login, browser saving, message delivery, auction completion or scheduled execution.
