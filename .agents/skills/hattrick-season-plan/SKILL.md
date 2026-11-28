---
name: hattrick-season-plan
description: Build and review multi-season Hattrick scenarios connecting competition goals, training cohorts, player turnover and sustainable finances. Use for season roadmaps and strategic alternatives; plans only, no game changes.
---

# Hattrick Season Plan

## Start and scope

Read [shared run rules](../hattrick-shared/references/run-contract.md), [configuration](../hattrick-shared/references/configuration.md), the resolved private strategy/state/recent journal and relevant records. Resolve `manager.yaml` from the user's chosen workspace, not the installed skill. All skills share the same profile, credentials, budgets and history. Preserve existing records; seed missing generic templates only as needed. A general explanation can use sources without accessing an account.

This workflow is read-only in the game, including a bare invocation and profiles with every mutation flag true. It may write its private observations, proposals and reports, but must not save actual match orders, change training/staff, book fixtures, buy/list/dismiss players, or change authority/budget ledgers. Reading other areas supplies evidence, not new action scope. Do not automatically run other workflows. Reconcile pending obligations by observation under the shared run rules; only the transfer workflow may submit or raise bids. Log uncertainty before retrying an interrupted observation.

## Shared game knowledge

Use [development studies](../hattrick-shared/references/game/development-studies.md), [youth scouting studies](../hattrick-shared/references/game/youth-scouting-studies.md) and [development data](../hattrick-shared/references/game/player-development-data.md) for cohort aging, stamina, promotion and skill-development scenarios. Use [match studies](../hattrick-shared/references/game/match-studies.md) for competitive scenarios. Apply [coverage and corrections](../hattrick-shared/references/game/research-evidence.md) to uncertainty; scenarios remain proposals until adopted in private strategy. Load only relevant sections and retain their historical, disputed or estimated status.

## Login and session recovery — do this yourself

Read [browser operations and the login recipe](../hattrick-shared/references/browser-operations.md#authentication) before accessing the account. Use the configured browser and reuse its signed-in Hattrick tab. If logged out and `auth.auto_login: true`, resolve `auth.env_file` against the directory containing the active `manager.yaml`, read the configured `username_key` and `password_key` as local data inside the CUA JavaScript runtime, and enter their variable values into the genuine HTTPS `hattrick.org` login form using documented UI methods. The shared recipe explains `node:fs/promises` and native `App.paste()` without exposing credentials. Do not ask the user to log in merely because the session expired, credentials are in a local file, or no dedicated secret-injection API exists. Never print secrets, put literal secrets into tool-call source, shell-source the file, or use HTTP login/scraping. Submit once, verify the configured team ID, reopen the interrupted page and check whether the previous action already succeeded. Escalate only a concrete access failure, missing/invalid credentials, CAPTCHA/MFA or another real blocker. A false auto-login setting stays false.

## Strategic planning workflow

Read [season planning](../hattrick-shared/references/season-planning.md), the private strategy, `season-plan.md`, development, youth, opponents and the shared financial registers. Use [game knowledge](../hattrick-shared/references/game/knowledge.md) for relevant calendar/economy/training questions and verify material uncertain mechanics.

1. Use the requested horizon; otherwise outline the current and next two seasons at an appropriate level of uncertainty. Read the actual season, remaining fixtures and training windows; do not hard-code another country's calendar or assume a promotion/relegation outcome.
2. Anchor the baseline in the user's current goal, competitive priorities, training direction, core/trainee ages and verified cash/commitments. Mark missing data and stale snapshots. Read newer material private research, but do not replace user goals with an article's preferred play style.
3. Compare a continuation baseline with meaningful alternatives such as gradual cohort turnover or an earlier sale/reinvestment. Define assumptions, dependencies, development/competition tradeoffs, replacement continuity and expected review milestones. A desired replacement or projected sale is not secured.
4. Forecast cash flow conservatively: actual wage/contract obligations, funded existing exposure and scenario-specific costs. Separate low/base/high assumptions, future sale estimates and board reserve. Show uncertainty and pressure points rather than precise unsupported future skills, sale prices or league positions.
5. Write `season-plan.md` as a dated proposal linked to current strategy, with milestones, trigger conditions, risks, required workflow/permission and next review. Distinguish an already user-selected strategic direction from unaccepted alternatives. Preserve previous versions and the reasons for change.
6. Hand proposed next actions to the appropriate workflows in shared state. A planning recommendation does not change training, list a player, create a funded plan, reserve cash, reset a budget or edit manager.yaml/strategy_file. Existing management workflows may use a proposal only when it fits actual strategy, scope and authority.

### Deliverable

Explain the route toward the user's goal, the decisions that matter next, measurable milestones and what would cause a review. Do not ask for approval of every routine observation; ask only when a genuine strategic choice is required for further dependent work. No strategy or permission change occurs merely because a scenario looks better.

## Record and finish

Use the configured record language/timezone, stable IDs, source dates and explicit gaps. Preserve earlier plans and dated evidence. Follow [records and notifications](../hattrick-shared/references/records-and-notifications.md): record the selected scope, evidence, results and next check without treating proposals as saved game actions. Pass justified needs to the appropriate management workflow in shared records. Use [time-bound follow-up automation](../hattrick-shared/references/follow-up-automation.md) only when a selected milestone has a real check date; keep scenarios proposed until the owning workflow rechecks its authority. Do not change the user's profile, strategy, protections or caps, post/comment/like, message managers or purchase real-money products. Do not claim successful live login or browser execution from structural validation.
