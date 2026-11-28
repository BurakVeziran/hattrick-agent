---
name: hattrick-club
description: Review Hattrick finances and manage justified coach, specialist staff and stadium decisions within persistent plans and permission limits. Use for club operating costs, contracts, infrastructure and report-only weekly club summaries.
---

# Hattrick Club

## Select management or report mode

A request for a weekly summary or club status report is **report-only**, even when all mutation flags are true. Follow [weekly reporting](../hattrick-shared/references/weekly-reporting.md), summarise the dated canonical records and necessary read-only evidence, and make no game or budget changes. A bare invocation or an explicit club-management request follows the operational workflow below. A report request must not fall through to management.

If the user explicitly requests both a report and club management, keep the report phase read-only, then perform only the separately requested operational phase within actual permissions and funded limits. A report alone never supplies that second request.

## Start and authority

Read [shared run rules](../hattrick-shared/references/run-contract.md), [configuration](../hattrick-shared/references/configuration.md) and the resolved strategy, state, recent journal and relevant private records. Resolve `manager.yaml` from the user's selected workspace, never from the installation directory. All skills use the same profile, credentials and ledgers. If absent, use the shared setup procedure without overwriting existing files; start with observation only.

A bare invocation selects only this skill's declared scope; its read-only modes stay read-only even with mutation flags enabled. Explicit inspection stays read-only even if flags are true. Decide and complete justified enabled actions without asking for routine approval; missing/false flags do not grant authority. Do not change permissions, protections or user caps. Read other areas for needed evidence, but do not automatically launch other workflows. Reconcile pending actions and shared commitments first; avoid concurrent live mutations. Authenticate only when account access is needed; a general explanation needs no login.

## Shared game knowledge

Use [development studies](../hattrick-shared/references/game/development-studies.md#player-and-staff-interpretation) and the staff/wage sections of [development data](../hattrick-shared/references/game/player-development-data.md) when evaluating staffing or operating costs. Historical efficiency and cost tables are comparison context; live quotes, contract expiry and the shared financial registers govern spending. Load only relevant sections and retain their historical, disputed or estimated status.

## Login and session recovery — do this yourself

Read [browser operations and the login recipe](../hattrick-shared/references/browser-operations.md#authentication) before accessing the account. Use the configured browser and reuse its signed-in Hattrick tab. If logged out and `auth.auto_login: true`, resolve `auth.env_file` against the directory containing the active `manager.yaml`, read the configured `username_key` and `password_key` as local data inside the CUA JavaScript runtime, and enter their variable values into the genuine HTTPS `hattrick.org` login form using documented UI methods. The shared recipe explains `node:fs/promises` and native `App.paste()` without exposing credentials. Do not ask the user to log in merely because the session expired, credentials are in a local file, or no dedicated secret-injection API exists. Never print secrets, put literal secrets into tool-call source, shell-source the file, or use HTTP login/scraping. Submit once, verify the configured team ID, reopen the interrupted page and check whether the previous action already succeeded. Escalate only a concrete access failure, missing/invalid credentials, CAPTCHA/MFA or another real blocker. A false auto-login setting stays false.

## Club operations workflow

Read [coach and staff operations](../hattrick-shared/references/coach-staff-operations.md), [other operations](../hattrick-shared/references/other-operations.md), [budget delegation](../hattrick-shared/references/autonomous-management.md#budget-delegation), [economy knowledge](../hattrick-shared/references/game/core-economy.md) and the live relevant official help for uncertain charges or mechanics.

1. Reconcile cash, board reserves, income, unavoidable bills, wages, all active transfer/operation commitments and recent charges. Inspect staff contracts/renewals, the live head coach, stadium/construction and current development goals. Do not confuse game transfer capacity or expected sales with spendable cash.
2. Maintain a conservative forecast and the common `budget.md`/`operations.md` ledgers. With fixed budgeting, do not spend under missing caps. With delegated manager-managed budgeting, derive only finite missing operational limits, keeping explicit YAML caps and stable project IDs. Funds committed to transfers/youth remain unavailable here.
3. With `manage_staff`, assess specialists as a combined staff plan: development benefit, injury exposure, role capacity, expiry/auto-renewal, duration, pay and termination fees. Renew, hire or replace only when justified and funded; avoid stacking contracts or dismissing before a feasible replacement. Verify the resulting staff list and obligations.
4. With `change_coach`, compare the current coach with actual external/conversion routes, coaching level, style, leadership, experience, tenure, eligibility, upfront and recurring costs. A football skill is not coaching value. Verify the new coach role and any old coach's remaining player status. Do not automatically sell/dismiss the former coach or remove an explicit protection.
5. With `expand_stadium`, inspect attendance across a meaningful home-match sample, demand variability, current seat mix, maintenance, construction status/time and full live project cost. Build only for a justified funded project, not because cash exists. Verify charge and construction status; completion stays pending until observed. Do not submit overlapping construction after an uncertain response.
6. Record actual upfront/weekly impacts, benefit rationale, contract dates, next review and pending construction. Refresh roster/state if coach roles change, but leave unrelated match orders and training settings alone.

### Scope boundary

Only `manage_staff`, `change_coach` and `expand_stadium` mutations belong here. Financial observation and shared accounting do not authorise purchases, listings, dismissing ordinary players, academy changes or real-money products. Existing commitments may be reconciled for accurate cash exposure without creating new transfer activity. Record player-cost and training needs for their matching workflows.

## Verify and finish

Before each save, re-read current permissions and volatile live facts. Record intent, save once, reopen the same entity and compare persisted values; reconcile an uncertain result before retrying. Follow [records and notifications](../hattrick-shared/references/records-and-notifications.md): update the same private records, retain dated evidence, distinguish observed/completed from estimated/planned, and report verified changes, material gaps and next checks in the configured language/timezone. Record needs outside this skill's scope for the appropriate workflow. Apply [time-bound follow-up automation](../hattrick-shared/references/follow-up-automation.md) when a real finance, contract, or operations deadline needs a later check. Do not message other managers or buy real-money features as part of this invocation. Structural validation is not proof of live login, saving or unattended execution.
