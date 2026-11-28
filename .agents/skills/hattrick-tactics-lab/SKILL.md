---
name: hattrick-tactics-lab
description: Compare Hattrick formations and individual-order alternatives using the real squad, observed opponents and a verified non-persistent simulator. Use for tactical experiments and scenario analysis; never save actual orders.
---

# Hattrick Tactics Lab

## Start and scope

Read [shared run rules](../hattrick-shared/references/run-contract.md), [configuration](../hattrick-shared/references/configuration.md), the resolved private strategy/state/recent journal and relevant records. Resolve `manager.yaml` from the user's chosen workspace, not the installed skill. All skills share the same profile, credentials, budgets and history. Preserve existing records; seed missing generic templates only as needed. A general explanation can use sources without accessing an account.

This workflow is read-only in the game, including a bare invocation and profiles with every mutation flag true. It may write its private observations, proposals and reports, but must not save actual match orders, change training/staff, book fixtures, buy/list/dismiss players, or change authority/budget ledgers. Reading other areas supplies evidence, not new action scope. Do not automatically run other workflows. Reconcile pending obligations by observation under the shared run rules; only the transfer workflow may submit or raise bids. Log uncertainty before retrying an interrupted observation.

## Shared game knowledge

Read the applicable [match studies](../hattrick-shared/references/game/match-studies.md) and [specialty studies](../hattrick-shared/references/game/specialty-studies.md), then load [match data](../hattrick-shared/references/game/match-data.md) or [specialty data](../hattrick-shared/references/game/specialty-data.md) for the selected calculation. Preserve the rating-unit contract, eligibility, denominators and uncertainty. A study calculator is not a complete lineup simulator or evidence of saved orders. Load only relevant sections and retain their historical, disputed or estimated status.

## Login and session recovery — do this yourself

Read [browser operations and the login recipe](../hattrick-shared/references/browser-operations.md#authentication) before accessing the account. Use the configured browser and reuse its signed-in Hattrick tab. If logged out and `auth.auto_login: true`, resolve `auth.env_file` against the directory containing the active `manager.yaml`, read the configured `username_key` and `password_key` as local data inside the CUA JavaScript runtime, and enter their variable values into the genuine HTTPS `hattrick.org` login form using documented UI methods. The shared recipe explains `node:fs/promises` and native `App.paste()` without exposing credentials. Do not ask the user to log in merely because the session expired, credentials are in a local file, or no dedicated secret-injection API exists. Never print secrets, put literal secrets into tool-call source, shell-source the file, or use HTTP login/scraping. Submit once, verify the configured team ID, reopen the interrupted page and check whether the previous action already succeeded. Escalate only a concrete access failure, missing/invalid credentials, CAPTCHA/MFA or another real blocker. A false auto-login setting stays false.

## Tactical experiment workflow

Read [tactics-lab operations](../hattrick-shared/references/tactics-lab-operations.md), [match operations](../hattrick-shared/references/match-operations.md), relevant [tactical knowledge](../hattrick-shared/references/game/core-tactics.md) and the private development/opponent records.

1. Define the requested question and fixture/opponent. A bare invocation selects the nearest senior competitive fixture and a small useful comparison set. Capture current actual saved orders and source times as a baseline without changing that fixture. Confirm current eligible squad, formation experience, health/stamina and training commitments.
2. Identify plausible alternatives tied to a specific question: an individual-order change, an extra attacker/defender, a different central/wing allocation or a justified tactic. Keep other variables constant where possible, then explain interactions. Do not produce every possible formation or optimise away the user's trainee minutes.
3. Use the native lineup simulator only after confirming its heading/context and separation from a real fixture. Match ID zero alone is insufficient. Only non-persistent simulator controls may be adjusted; never submit actual fixture, default, named-lineup or training settings. If separation is uncertain or the free simulator is unavailable, perform an explicitly qualitative comparison without opening a live fixture draft.
4. Record source opponent match/date/venue, selected filters, players, orders, scenario differences and comparable sector estimates. Label Foxtrick/native estimates and unknown inputs. Do not invent a win-probability model or treat sector percentages as a win probability. Past opponent ratings are not known future orders.
5. Compare development minutes, positional cover, stamina/bench effects, instruction limits and formation experience alongside ratings. Treat PIC/MOTS or other lasting consequences as scenarios only, with strategic costs explained from verified mechanics; do not activate them.
6. Write `matches/<id>.md` under a separate dated proposed-scenarios section, or a tactics-lab report when no fixture is selected. Preserve saved orders and baseline. Record which alternative fits which assumptions and what must be rechecked before daily management can use it. After any simulator interaction verify the real fixture's persisted orders stayed unchanged when live comparison is available; if that cannot be checked, state the verification gap.

### Scope boundary

Temporary changes in a verified non-persistent simulator are experiments, not authorised fixture mutations. All actual saved orders remain untouched regardless of YAML flags. Do not buy a player to make a simulation work, consume paid tools, or overwrite a user draft. Daily management owns any later live application within its own permissions and current evidence.

## Record and finish

Use the configured record language/timezone, stable IDs, source dates and explicit gaps. Preserve earlier plans and dated evidence. Follow [records and notifications](../hattrick-shared/references/records-and-notifications.md): record the selected scope, evidence, results and next check without treating proposals as saved game actions. Pass justified needs to the appropriate management workflow in shared records. Use [time-bound follow-up automation](../hattrick-shared/references/follow-up-automation.md) only for a real dated simulator/evidence recheck; any later live change belongs to an authorised operational workflow. Do not change the user's profile, strategy, protections or caps, post/comment/like, message managers or purchase real-money products. Do not claim successful live login or browser execution from structural validation.
