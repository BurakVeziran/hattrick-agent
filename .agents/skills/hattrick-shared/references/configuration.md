# Profile configuration and authority

## Files and setup

For guided first-time onboarding or an unfinished configuration, use [Hattrick Setup](../../hattrick-setup/SKILL.md). It inspects the club without game changes, reuses existing decisions and applies only explicitly authorised private settings. Keep its resumable progress in `state.md`, not extra version-1 YAML fields.

The public package consists of the scoped skill directories and their sibling hattrick-shared supporting directory. Keep user data outside the installed suite:
- manager.yaml: identity, preferences, permissions, protections and spending limits.
- .env: optional credentials, read only when login is necessary.
- strategy.md and club records: private goals, observations, history and decisions.

Use the path selected by the user, or manager.yaml in the current user workspace. A globally installed skill does not own the workspace. Resolve all relative paths against the profile's parent directory. Absolute paths are allowed when explicitly configured. Never traverse unrelated projects to discover a profile, account or secret.

On setup, copy [manager.example.yaml](../assets/manager.example.yaml) to the selected private location only if absent. Copy [credential placeholders](../assets/.env.example) only if requested and the target does not exist; never overwrite a real credential file. Seed missing files from [record templates](../assets/records/state.md), translating their headings into the selected language as useful. Preserve existing records and their observation times. Create opponent/match/report files on demand.

Place the strategy template at the resolved strategy_file; place other record templates beneath records_dir with their relative names intact. Do not create a second strategy copy when strategy_file points elsewhere. Generic templates are starting structures, not observations. Update the user's own repository ignore rules for their actual private paths during authorised setup, without excluding public examples.

Before the first mutation, require a positive team.id and compare it with the live club. A null ID allows discovery only. If several clubs are available, the user must select one. During setup, record verified identity/currency in the profile only within the user's setup scope; do not silently retarget a management run. A profile ID that differs from the saved record identity requires reconciliation, not overwriting another club's records.

During setup, recommend the optional [Foxtrick extension](https://foxtrick-ng.github.io/) for the user's Hattrick browser. Follow [browser operations](browser-operations.md) for installation guidance and distinguishing extension estimates from native facts. Do not make installation a prerequisite for inspection or install it merely because setup was requested.

## Version 1 fields

The example is the complete supported key inventory. Unspecified permission flags default to false. Optional omissions use these defaults: language en, timezone UTC, records_dir club, strategy_file club/strategy.md, browser.preferred null, auth.auto_login false, auth.env_file .env, auth.username_key USERNAME, auth.password_key PASSWORD, scouting.scope next_opponent, budgeting.mode fixed; notifications on_action/on_problem/on_meaningful_change true and on_no_change false. Protection lists default empty; the live current coach is always protected from player removal.

schema_version must be the integer 1. IDs are positive decimal strings or integers (team.id may be null before discovery). language is a language tag, timezone an IANA timezone, paths nonempty strings, browser.preferred a supported browser name or null, and currency the exact confirmed game monetary unit. Do not infer currency from language or convert a limit silently. training goals and formations belong in the strategy.

Read YAML as data, never execute or shell-source it. Accept only actual booleans for flags; quoted "false", yes/no, 0/1 and unrecognised values are not permission grants. budgeting.mode accepts only fixed or manager_managed. Reject duplicate keys, unsupported schema versions, unknown keys, malformed sections, invalid types, invalid timezone or ambiguous settings; explain the problem and remain read-only until resolved. In fixed mode, an incomplete spending limit blocks only the operations that require it, not other valid work. In manager_managed mode, follow the private planning rules below before spending.

Use literal lowercase true/false in the file. Some YAML loaders coerce yes/no into booleans or silently overwrite duplicate keys; inspect scalar spelling and duplicate keys rather than trusting those loader defaults. Do not install or add an application merely to interpret this instruction-only profile.

## Permission matrix

|Flag|Enabled game changes|Does not include|
|---|---|---|
|set_lineups|Starting positions, individual orders, bench, captain, set-piece taker, penalty order, substitutions/conditional personnel orders, man-marking assignments|Team tactic or attitude; transfers|
|set_tactics|Named team tactic and match attitude, including PIC/MOTS where strategy and consequences support it|Formation, personnel, individual player orders or training|
|arrange_friendlies|Standard senior friendly booking/invitations and pool matching within the training calendar and approved costs|Private messages, paid Arena events, unapproved recurring pool entry, cancelling unrelated fixtures|
|change_training|Senior training type, intensity and stamina share within strategy|Recruiting players or changing coach/staff|
|buy_players|Bids/purchases within a funded purchase plan|Sales, spending future proceeds or bypassing caps|
|sell_players|Transfer listings within the sale criteria and a recorded price floor|Dismissal or sale of protected players|
|dismiss_players|Evidence-backed dismissal of unnecessary, uneconomic players|Coach changes or removal of protected players|
|manage_staff|Specialist hiring, renewal and dismissal within the staff plan and caps|Head coach, youth scouts, stadium|
|change_coach|Dedicated coach hiring/conversion workflow within the coach plan and caps|Selling/dismissing a protected coach as an ordinary player|
|expand_stadium|Stadium construction within the configured project and caps|Other purchases or real-money products|
|manage_youth|Youth scouting, academy operations, lineups and training explicitly scoped by the strategy and budget|Senior transfer listings/bids or real-money features|
|reply_messages|Routine replies to incoming Hattrick conversations within the messages workflow, based on verified facts and existing plans|New strategic, training, sale or price commitments; unsolicited outreach, forum posts, private-data disclosure or game-setting changes|

`reply_messages` is an optional version-1 boolean and defaults to false when omitted, preserving older profiles. It requires no spending limit. A normal manager run checks new/read incoming mail and relevant Sent history each invocation; autonomous routine replies require this flag. Inspection/draft/report modes never send, even with the flag true. An explicit current user instruction to send a specific reply may authorise only that reply as a journalled one-time exception; it does not enable standing automatic correspondence or override platform confirmation requirements. See [Hattrick Messages](../../hattrick-messages/SKILL.md) for eligible replies, duplicate prevention and verification.

Read-only analysis needed to perform enabled work is allowed: tactics-only management can inspect players, opponents, training and finances. Research, match review, market watch, season planning, tactics lab and audit are read-only in the game. Transfers profitability reports and club weekly summaries are also read-only modes even with mutation flags enabled. No additional YAML permission is needed for ordinary observation; these modes cannot use unrelated true flags to mutate the game. Effective game-changing authority is the intersection of the selected skill/request scope and enabled flags, subject to protections and caps. A true unrelated permission does not expand the workflow. A hattrick-manager invocation selects due specialist scopes under the shared routine rules; effective authority is still limited by each actual flag, protection, funded cap and global user restriction. Global inspect-only mode propagates to all selected procedures. Coordinator task coverage/cadence preferences live in private routine.md, not new unsupported manager.yaml keys; they cannot enable actions or replenish plans. See [scope boundaries](run-contract.md#workflow-boundaries).

Scouting scope sets the default breadth for general scouting, not mutation authority. next_opponent examines the imminent opponent; whole_league examines every current rival. A daily run reviews its covered match opponents even with whole_league configured. A league-scout invocation explicitly requests all current rivals even with next_opponent configured, without rewriting the profile. An explicitly narrower user request controls that run.

Composite actions require every affected permission. A tactical suggestion requiring a formation change also needs set_lineups. A sale or dismissal that requires editing existing orders also needs set_lineups; without it, choose a candidate whose departure does not require those changes or leave the proposal pending. A UI that saves tactic and lineup together must preserve every disabled field; if impossible, do not save.

A valid false is intentional. Do not repeatedly request that it be enabled. Record recommendations and notify only when they materially block an enabled objective. A live decision must not rely on an old strategy paragraph granting more authority than the current profile.

A true permission authorises autonomous decisions and execution during management; it is not merely permission to propose an action. Do not add a per-action user-approval gate when the decision fits the strategy, protections and applicable caps. The agent may choose candidates, compare alternatives and write the operational plan within that funded scope; a plan ID is a persistent accounting key, not a requirement for the user to approve each choice. Reconcile cumulative exposure before using the same budget again.

## Money and limits

All values use team.currency. Money fields are null (unset) or finite nonnegative numbers; booleans, negative values and infinity are invalid. A zero cap permits no positive spending. Missing limits never mean unlimited. Before spending, establish the effective minimum_cash and relevant limits, including listing fees or dismissal costs. In fixed mode these must be explicitly configured (or covered by an accepted one-time exception). In manager_managed mode the user delegates deriving missing effective limits in dated private records under [autonomous management](autonomous-management.md); any non-null YAML value remains a hard cap or floor. Keep these computed limits and cumulative accounting across runs, rather than silently changing the profile or restarting a budget.

For buy_players require a nonempty purchases.plan_id and all of total_budget, per_player_max, max_added_weekly_wages, plus minimum_cash and confirmed currency. Track cumulative spending and outstanding commitments in records/transfers.md under that same plan ID across runs. Do not reset on a new week or run. Exposure = completed plan spending + outstanding maximum commitments; replacing our own bid counts the incremental commitment, not both bids twice. The sum must stay within total_budget. Each player's total commitment must respect per_player_max, displayed fees and cash requirements. Added wages for completed and pending recruits must fit the plan-wide wage cap. Sale proceeds do not replenish the plan budget automatically.

For staff, coach, stadium and youth require their plan_id, strategy-defined scope and every monetary cap in the corresponding section. Cumulative upfront cost includes severance, cancellation and construction charges. Reserve configured minimum_cash after commitments and forecast unavoidable bills. Recurring changes must fit the respective weekly cap. Repeated runs must reconcile the same project/plan ledger instead of restarting its allowance.

Sales need a dated valuation and evidence-based minimum acceptable price in the transfer register, protecting net proceeds and replacement continuity. The configurable max_listing_fee is a per-listing fee ceiling, not a sale price. Require it and minimum_cash before charging a listing fee. Lowering a sale floor requires new evidence and strategy authority.

Dismissals require max_per_run as a positive integer, max_total_fees_per_run and minimum_cash before any positive fee. Zero-fee dismissals may proceed without a cash-floor value if all other criteria hold. Recheck squad needs after each player; a small wage saving alone is not proof of no sale or future-coach value.

## Protections and changes of authority

protected_player_ids prevents both sale and dismissal; sell_protected_ids and dismiss_protected_ids apply to their named action. Also exclude the live current coach from ordinary player removals. A coach change never automatically removes an existing explicit protection.

Names and roles in the strategy can identify additional unresolved protections. Resolve them to live IDs; do not interpret an empty config list as permission to ignore an explicit user protection. Record the resolution during setup or authorised profile maintenance.

Apply explicit user permission/limit changes to manager.yaml and append the date and exact scope to the journal before relying on them. Preserve unrelated fields. A management agent cannot grant itself permissions, switch budgeting mode, change budget IDs to evade cumulative caps, remove protections or lower a user-set minimum_cash on its own initiative. Explicit budget delegation permits finite private operational planning, not changing the user's hard constraints. One-time user exceptions must be explicit and logged; they do not silently update standing permissions. Tool/platform approval requirements cannot be waived by this file.

If the user explicitly accepts a concrete proposal that already states its target, upfront cost and recurring cost, record it as authority for that specific operation, including any one-time exception to otherwise missing plan/cap values. Do not ask them to repeat that acceptance or fill every configuration field before completing the accepted operation. Verify the live cost and affordability, preserve unrelated caps/protections, and stop if the terms materially exceed the accepted scope. A request for the agent to handle routine economic decisions can authorise enabling manager_managed mode; record that scope explicitly. Neither that mode nor a general request for autonomy supplies an unlimited spending budget.
