---
name: hattrick-audit
description: Audit a Hattrick profile, shared budgets, records and selected live state for inconsistent authority, forgotten obligations and unverified actions. Use for a management health check; report findings without fixing the game or ledgers.
---

# Hattrick Audit

## Start and scope

Read [shared run rules](../hattrick-shared/references/run-contract.md), [configuration](../hattrick-shared/references/configuration.md), the resolved private strategy/state/recent journal and relevant records. Resolve `manager.yaml` from the user's chosen workspace, not the installed skill. All skills share the same profile, credentials, budgets and history. Preserve audited records; do not seed or repair missing operational records during an audit. A general explanation can use sources without accessing an account.

This workflow is read-only in the game, including a bare invocation and profiles with every mutation flag true. It may write its private observations, proposals and reports, but must not save actual match orders, change training/staff, book fixtures, buy/list/dismiss players, or change authority/budget ledgers. Reading other areas supplies evidence, not new action scope. Do not automatically run other workflows. Reconcile pending obligations by observation under the shared run rules; only the transfer workflow may submit or raise bids. Log uncertainty before retrying an interrupted observation.

## Shared game knowledge

Use the [knowledge index](../hattrick-shared/references/game/knowledge.md) and [coverage and corrections](../hattrick-shared/references/game/research-evidence.md) to select relevant training, match, specialty or youth checks. Follow the linked topic tables only for claims being audited. Report conflicts between model assumptions, live evidence and private records; numerical guidance cannot expand authority or turn a report into a game change. Load only relevant sections and retain their historical, disputed or estimated status.

## Login and session recovery — do this yourself

Read [browser operations and the login recipe](../hattrick-shared/references/browser-operations.md#authentication) before accessing the account. Use the configured browser and reuse its signed-in Hattrick tab. If logged out and `auth.auto_login: true`, resolve `auth.env_file` against the directory containing the active `manager.yaml`, read the configured `username_key` and `password_key` as local data inside the CUA JavaScript runtime, and enter their variable values into the genuine HTTPS `hattrick.org` login form using documented UI methods. The shared recipe explains `node:fs/promises` and native `App.paste()` without exposing credentials. Do not ask the user to log in merely because the session expired, credentials are in a local file, or no dedicated secret-injection API exists. Never print secrets, put literal secrets into tool-call source, shell-source the file, or use HTTP login/scraping. Submit once, verify the configured team ID, reopen the interrupted page and check whether the previous action already succeeded. Escalate only a concrete access failure, missing/invalid credentials, CAPTCHA/MFA or another real blocker. A false auto-login setting stays false.

## Management audit workflow

Read [audit operations](../hattrick-shared/references/audit-operations.md), [configuration](../hattrick-shared/references/configuration.md) and [records and notifications](../hattrick-shared/references/records-and-notifications.md). Use only the active profile; never read credential values merely to audit their existence or login readiness.

1. Record the requested area or perform a full consistency review of the active profile/records. Check schema, boolean spelling, duplicates, paths, team/currency/timezone, permissions, protections and funded limits as data. If invalid, report the exact field without repairing it or granting authority; independent record checks may continue.
2. Compare current state, roster, development, match records, operations and all transfer/budget/auction plans. Look for duplicate player/transaction IDs, repeated commitments, spending reset by run/skill, missing fees/wages, future proceeds counted as cash, lost unresolved actions and unsupported completed-status claims. Unknown is a gap, not proof of overspending or failure.
3. Check selected fixture coverage against development/availability: departed or ineligible players still assigned, missing training allocations, stale opponent evidence, deadline/timezone mismatches and proposed orders mislabelled as saved. Inspect live pages only where necessary to confirm material findings; do not run all other workflows or change a draft.
4. Check current coach/protections and relevant contract/construction/youth handoffs where recorded. Separate expired evidence from an actual game defect. An old in_progress row is not proof of a concurrently active run; use available execution status and report uncertainty honestly.
5. Review source provenance and analytical handoffs: unsupported research promoted to fact, market asking prices treated as completed sales, forecasts written as cash, duplicated training minutes or match results used to rewrite original predictions. Read source evidence before assigning a finding.
6. Write a dated audit report with severity, stable issue key, evidence/time, impact, confirmed versus uncertain status, recommended owning workflow and next check. Record observations of pending auctions and preserve required monitoring; ledger corrections stay proposals for reconciliation by the appropriate workflow. Do not rewrite audited financial/history/strategy records to make them consistent.
7. Close with coverage, confirmed material findings, unverified areas and the smallest necessary follow-up. Keep the audit useful when everything agrees; do not fabricate issues or repeat unchanged findings as new problems.

### Scope boundary

Only the audit report and its own journal/issue pointers may be written. No game changes, permission edits, silent record cleanup, budget reallocation or automatic repairs. Record that an action appears necessary; a later requested management workflow must verify and execute it under its actual authority.

## Record and finish

Use the configured record language/timezone, stable IDs, source dates and explicit gaps. Preserve earlier plans and dated evidence. Follow [records and notifications](../hattrick-shared/references/records-and-notifications.md): record the selected scope, evidence, results and next check without treating proposals as saved game actions. Pass justified needs to the appropriate management workflow in shared records. Use [time-bound follow-up automation](../hattrick-shared/references/follow-up-automation.md) for a real dated evidence check, while preserving audit's read-only boundary and never repairing the records being audited. Do not change the user's profile, strategy, protections or caps, post/comment/like, message managers or purchase real-money products. Do not claim successful live login or browser execution from structural validation.
