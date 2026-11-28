---
name: hattrick-transfers
description: Manage Hattrick recruitment, player sales and evidence-backed squad removals within shared budgets. Use for transfer needs, valuations, auction outcomes and report-only player-development profitability analysis.
---

# Hattrick Transfers

## Select management or report mode

A request for profitability, realised transfer return, development cost or a financial player-cycle report is **report-only**, even when all mutation flags are true. Read [profitability reporting](../hattrick-shared/references/profitability-reporting.md), reconcile relevant evidence and write the private report without bidding, listing, dismissing or changing ledgers. A bare invocation or an explicit transfer-management request follows the operational workflow below. A report request must not fall through to that workflow.

If the user explicitly requests both a report and transfer management, keep the report phase read-only, then perform only the separately requested operational phase within actual permissions and funded limits. A report alone never supplies that second request.

## Start and authority

Read [shared run rules](../hattrick-shared/references/run-contract.md), [configuration](../hattrick-shared/references/configuration.md) and the resolved strategy, state, recent journal and relevant private records. Resolve `manager.yaml` from the user's selected workspace, never from the installation directory. All skills use the same profile, credentials and ledgers. If absent, use the shared setup procedure without overwriting existing files; start with observation only.

A bare invocation selects only this skill's declared scope; its read-only modes stay read-only even with mutation flags enabled. Explicit inspection stays read-only even if flags are true. Decide and complete justified enabled actions without asking for routine approval; missing/false flags do not grant authority. Do not change permissions, protections or user caps. Read other areas for needed evidence, but do not automatically launch other workflows. Reconcile pending actions and shared commitments first; avoid concurrent live mutations. Authenticate only when account access is needed; a general explanation needs no login.

## Shared game knowledge

Use [development studies](../hattrick-shared/references/game/development-studies.md) for age, stamina and training fit, [specialty matchups](../hattrick-shared/references/game/specialty-studies.md) for role value and [development data](../hattrick-shared/references/game/player-development-data.md) for applicable quantitative assumptions. Historical wage and specialty tables cannot replace live wage, completed sales, the shared budget or protected-player constraints. Load only relevant sections and retain their historical, disputed or estimated status.

## Login and session recovery — do this yourself

Read [browser operations and the login recipe](../hattrick-shared/references/browser-operations.md#authentication) before accessing the account. Use the configured browser and reuse its signed-in Hattrick tab. If logged out and `auth.auto_login: true`, resolve `auth.env_file` against the directory containing the active `manager.yaml`, read the configured `username_key` and `password_key` as local data inside the CUA JavaScript runtime, and enter their variable values into the genuine HTTPS `hattrick.org` login form using documented UI methods. The shared recipe explains `node:fs/promises` and native `App.paste()` without exposing credentials. Do not ask the user to log in merely because the session expired, credentials are in a local file, or no dedicated secret-injection API exists. Never print secrets, put literal secrets into tool-call source, shell-source the file, or use HTTP login/scraping. Submit once, verify the configured team ID, reopen the interrupted page and check whether the previous action already succeeded. Escalate only a concrete access failure, missing/invalid credentials, CAPTCHA/MFA or another real blocker. A false auto-login setting stays false.

## Transfer workflow

Read [transfer operations](../hattrick-shared/references/transfer-operations.md), [squad management](../hattrick-shared/references/squad-management.md), [budget delegation](../hattrick-shared/references/autonomous-management.md#budget-delegation) and relevant [economy knowledge](../hattrick-shared/references/game/core-economy.md). Read match operations before repairing affected orders. A request to manage transfers is not a requirement to buy somebody.

Read relevant private research claims and `market-watch.md` when present. A watchlist or season-plan recommendation is evidence/proposal, not a funded purchase; refresh live terms before action.

1. Reconcile `transfers.md`, `auctions.md`, `budget.md`, current roster, spendable cash and every active plan/commitment. Distinguish our own bids/listings from former-player or mother-club income. Completed plans stay spent and completed; a new invocation does not create new vacancy counts or fresh money.
2. Assess actual squad gaps, competition goals, current/next training cohorts, injuries, cover and recurring wages. Read `development.md` and affected saved fixtures. Define the required role/count and an evidence-based valuation ceiling before searching. Several alternatives for one vacancy do not authorise buying all of them.
3. With `buy_players`, create or use the funded finite plan permitted by the configuration. Inspect serious candidates individually, actual age/skills/specialty/health, payable wages and resale horizon. Compare completed sales rather than asking prices or the player's historic purchase. Include full automatic-bid exposure, fees and immediate first wages; protect the cash floor and existing commitments across all skills.
4. Bid only when a live candidate fits the need and all caps. Follow every submitted bid through actual closure, including outbids and extensions, using multiple browser tabs when useful. Before ending the run, configure and verify bounded follow-up checks under [time-bound follow-up automation](../hattrick-shared/references/follow-up-automation.md), unless closure and reconciliation were completed in this run. Never raise above the recorded ceiling or end merely because we lead. Verify final buyer, price, roster arrival and actual charges before claiming a purchase. On a real interruption, record exact pending exposure; an open tab is not background monitoring.
5. With `sell_players`, compare net current sale value against continued training, wages and secured replacement. Current trainees are sellable only under the user's strategy/protections and continuity plan. Record a price floor, player-specific retention, fees and reserve diversion before listing. Verify listing/deadline, then reconcile its eventual result and actual receipts; expected proceeds cannot fund today's bids.
6. With `dismiss_players`, remove only unnecessary players with evidence of no meaningful net sale or future-coach value. Check the live coach ID, all protections, experience/leadership/tenure, cover and affected orders. Unknown value is not zero. Respect cumulative run count/fees and re-evaluate after each removal.
7. After an arrival/departure, update roster, development allocation, wages and commitments. With `set_lineups`, repair only affected saved fixtures/bench/instructions and preserve their tactics. Do not knowingly sell/dismiss a selected player if required order repairs lack permission. A won bid without lineup permission remains a real acquisition, with any necessary order change clearly pending. Training-setting changes belong to the training workflow.

### Finish condition and boundary

Finish with reconciled outcomes for bids submitted in this run, current sale/listing states, remaining needs, actual cash/wage effects and unchanged finite plan exposure. A later auction on our listed player may remain explicitly pending; do not pretend it has sold. Do not replace the coach, hire staff, expand the stadium, manage youth or begin an unrelated weekly match-preparation cycle. Record those needs in shared state.

## Verify and finish

Before each save, re-read current permissions and volatile live facts. Record intent, save once, reopen the same entity and compare persisted values; reconcile an uncertain result before retrying. Follow [records and notifications](../hattrick-shared/references/records-and-notifications.md): update the same private records, retain dated evidence, distinguish observed/completed from estimated/planned, and report verified changes, material gaps and next checks in the configured language/timezone. Record needs outside this skill's scope for the appropriate workflow. Apply [time-bound follow-up automation](../hattrick-shared/references/follow-up-automation.md) to real auction/listing obligations. Do not message other managers or buy real-money features as part of this invocation. Structural validation is not proof of live login, saving or unattended execution.
