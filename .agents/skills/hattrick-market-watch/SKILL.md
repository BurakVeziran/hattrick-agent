---
name: hattrick-market-watch
description: Observe Hattrick transfer-market profiles and completed comparable sales over time, maintaining a private watchlist and price evidence. Use for market research and candidate monitoring; never submit bids or listings.
---

# Hattrick Market Watch

## Start and scope

Read [shared run rules](../hattrick-shared/references/run-contract.md), [configuration](../hattrick-shared/references/configuration.md), the resolved private strategy/state/recent journal and relevant records. Resolve `manager.yaml` from the user's chosen workspace, not the installed skill. All skills share the same profile, credentials, budgets and history. Preserve existing records; seed missing generic templates only as needed. A general explanation can use sources without accessing an account.

This workflow is read-only in the game, including a bare invocation and profiles with every mutation flag true. It may write its private observations, proposals and reports, but must not save actual match orders, change training/staff, book fixtures, buy/list/dismiss players, or change authority/budget ledgers. Reading other areas supplies evidence, not new action scope. Do not automatically run other workflows. Reconcile pending obligations by observation under the shared run rules; only the transfer workflow may submit or raise bids. Log uncertainty before retrying an interrupted observation.

## Shared game knowledge

Use [development studies](../hattrick-shared/references/game/development-studies.md), [specialty matchups](../hattrick-shared/references/game/specialty-studies.md) and applicable [development data](../hattrick-shared/references/game/player-development-data.md) to group comparable roles, age/stamina requirements and training fit. Cohort net-goal differences and historical wages are not current auction valuations; preserve dated completed-sale evidence. Load only relevant sections and retain their historical, disputed or estimated status.

## Login and session recovery — do this yourself

Read [browser operations and the login recipe](../hattrick-shared/references/browser-operations.md#authentication) before accessing the account. Use the configured browser and reuse its signed-in Hattrick tab. If logged out and `auth.auto_login: true`, resolve `auth.env_file` against the directory containing the active `manager.yaml`, read the configured `username_key` and `password_key` as local data inside the CUA JavaScript runtime, and enter their variable values into the genuine HTTPS `hattrick.org` login form using documented UI methods. The shared recipe explains `node:fs/promises` and native `App.paste()` without exposing credentials. Do not ask the user to log in merely because the session expired, credentials are in a local file, or no dedicated secret-injection API exists. Never print secrets, put literal secrets into tool-call source, shell-source the file, or use HTTP login/scraping. Submit once, verify the configured team ID, reopen the interrupted page and check whether the previous action already succeeded. Escalate only a concrete access failure, missing/invalid credentials, CAPTCHA/MFA or another real blocker. A false auto-login setting stays false.

## Market observation workflow

Read [market-watch operations](../hattrick-shared/references/market-watch-operations.md), the search/comparison portions of [transfer operations](../hattrick-shared/references/transfer-operations.md) and relevant private development/transfer plans. A current listing is an asking/current bid price, not a completed sale.

1. Read `market-watch.md` and existing candidate/auction records. Use explicitly requested profiles, otherwise the documented training/recruitment needs. If no watch profiles exist, derive a small relevant set with stated assumptions and record them; do not invent funded purchase plans or vacant squad roles.
2. Refresh each selected profile's search filters, visible candidates and completed-sale comparisons through the UI. Capture stable player IDs, observation/closing date, currency, skill/age/specialty differences, payable wages, health and sample selection. Keep currency and foreign-wage treatment explicit; do not silently combine dissimilar cohorts.
3. Deduplicate repeated appearances and distinguish live listing observations from final outcomes. Follow serious watched candidates to actual completed history when available, recording unknown/unsold/delayed states honestly. Watching a candidate creates no bid commitment; a pre-existing own bid retains its separate monitoring obligation.
4. Maintain dated samples and robust price ranges, medians/sample sizes where useful, with outliers and incomplete history visible. A changing sample alone does not prove a market trend. Do not treat the target player's starred historical purchase as a new comparable or infer hidden skills from prices/TSI.
5. Flag matches for documented club needs, with current deadline, observed cost/wage, uncertainty and the last check time. Any claimed bargain must be supported by comparable differences and total cost, not merely a cheap opening bid. It is still a candidate, not permission to buy.
6. Update `market-watch.md` and reference the same evidence from `transfers.md` when useful; keep observations out of spending/ownership totals. Stop after the requested/profile coverage is complete, recording stale or inaccessible areas. An open tab does not keep a watch running after the turn.

### Scope boundary

Do not submit/raise bids, list/remove players, set automatic ceilings or buy alerts/credits. Record real decision deadlines for the transfer workflow and use [time-bound follow-up automation](../hattrick-shared/references/follow-up-automation.md) to route a later check to the proper owner; market watch remains read-only and the transfer workflow must recheck availability, price, commitments, permissions and its own ceiling before acting.

## Record and finish

Use the configured record language/timezone, stable IDs, source dates and explicit gaps. Preserve earlier plans and dated evidence. Follow [records and notifications](../hattrick-shared/references/records-and-notifications.md): record the selected scope, evidence, results and next check without treating proposals as saved game actions. Pass justified needs to the appropriate management workflow in shared records. Do not change the user's profile, strategy, protections or caps, post/comment/like, message managers or purchase real-money products. Use [time-bound follow-up automation](../hattrick-shared/references/follow-up-automation.md) only to route a dated check to its owning workflow; it grants no bid authority. Do not claim successful live login or browser execution from structural validation.
