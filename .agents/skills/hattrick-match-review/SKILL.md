---
name: hattrick-match-review
description: Compare completed Hattrick matches with saved pre-match plans, analyse executed orders and reconcile actual training evidence. Use for post-match lessons and recurring performance patterns; no game changes.
---

# Hattrick Match Review

## Start and scope

Read [shared run rules](../hattrick-shared/references/run-contract.md), [configuration](../hattrick-shared/references/configuration.md), the resolved private strategy/state/recent journal and relevant records. Resolve `manager.yaml` from the user's chosen workspace, not the installed skill. All skills share the same profile, credentials, budgets and history. Preserve existing records; seed missing generic templates only as needed. A general explanation can use sources without accessing an account.

This workflow is read-only in the game, including a bare invocation and profiles with every mutation flag true. It may write its private observations, proposals and reports, but must not save actual match orders, change training/staff, book fixtures, buy/list/dismiss players, or change authority/budget ledgers. Reading other areas supplies evidence, not new action scope. Do not automatically run other workflows. Reconcile pending obligations by observation under the shared run rules; only the transfer workflow may submit or raise bids. Log uncertainty before retrying an interrupted observation.

## Shared game knowledge

Use [match studies](../hattrick-shared/references/game/match-studies.md) for chance denominators, conversion, event timing and CA/PNF order; use [specialty studies](../hattrick-shared/references/game/specialty-studies.md) for event eligibility and conversion. Read [match data](../hattrick-shared/references/game/match-data.md) and [specialty data](../hattrick-shared/references/game/specialty-data.md) for the relevant benchmarks. Keep executed match evidence separate from model expectations and explain hidden/unreported-event bias. Load only relevant sections and retain their historical, disputed or estimated status.

## Login and session recovery — do this yourself

Read [browser operations and the login recipe](../hattrick-shared/references/browser-operations.md#authentication) before accessing the account. Use the configured browser and reuse its signed-in Hattrick tab. If logged out and `auth.auto_login: true`, resolve `auth.env_file` against the directory containing the active `manager.yaml`, read the configured `username_key` and `password_key` as local data inside the CUA JavaScript runtime, and enter their variable values into the genuine HTTPS `hattrick.org` login form using documented UI methods. The shared recipe explains `node:fs/promises` and native `App.paste()` without exposing credentials. Do not ask the user to log in merely because the session expired, credentials are in a local file, or no dedicated secret-injection API exists. Never print secrets, put literal secrets into tool-call source, shell-source the file, or use HTTP login/scraping. Submit once, verify the configured team ID, reopen the interrupted page and check whether the previous action already succeeded. Escalate only a concrete access failure, missing/invalid credentials, CAPTCHA/MFA or another real blocker. A false auto-login setting stays false.

## Post-match workflow

Read [match-review operations](../hattrick-shared/references/match-review-operations.md), [match operations](../hattrick-shared/references/match-operations.md) and relevant [training allocation](../hattrick-shared/references/squad-management.md). Read verified relevant private research when it materially informs interpretation.

1. Select the requested completed match or period. A bare invocation reviews completed senior competitive fixtures not yet deeply reviewed since the last run, with the latest eligible training fixture included for minute reconciliation. Read `matches/<id>.md` and its dated pre-match plan before the report. Live/unfinished fixtures remain pending.
2. Inspect the official report, actual lineup/positions, executed and unexecuted instructions, timestamps, reported tactic/attitude where visible, sectors, possession, chances, injuries/cards, venue and opposition. Separate official events from native previews and extension-derived estimates. Do not invent invisible individual orders, hidden skills or chances.
3. Compare predicted and observed behaviour while preserving the original forecast. Explain personnel/sector mismatches, late changes and whether a planned substitution actually occurred. Distinguish a decision supported by pre-match evidence from an unforeseen event or random outcome; one win/loss does not establish tactical quality.
4. Reconcile actual position/minute evidence under the correct senior training window and credited cap. Update observed minutes in `development.md` with match IDs, without double-counting a fixture already reconciled by daily/training. When exact credited minutes are unavailable, keep an evidence-based estimate labelled and the discrepancy open. A planned 90 minutes is not completed training; youth is separate.
5. Append a dated review section to the match record and any newly observed opponent evidence. Do not overwrite original saved orders/intentions. For a multi-match period, identify repeat patterns and counterexamples; limit conclusions to the available sample.
6. Produce a few supported lessons, with a reason, evidence, confidence and responsible next workflow. Record needed lineup/training/transfer changes as proposals only. Do not immediately change the next fixture because a result was disappointing.

### Boundary with daily management

Daily management reconciles basic results and prepares fixtures. This workflow provides deeper retrospective analysis and longitudinal lessons. Reading a review never makes its proposed next lineup a saved order.

## Record and finish

Use the configured record language/timezone, stable IDs, source dates and explicit gaps. Preserve earlier plans and dated evidence. Follow [records and notifications](../hattrick-shared/references/records-and-notifications.md): record the selected scope, evidence, results and next check without treating proposals as saved game actions. Pass justified needs to the appropriate management workflow in shared records. Apply [time-bound follow-up automation](../hattrick-shared/references/follow-up-automation.md) for a real match/report event while keeping this workflow read-only. Do not change the user's profile, strategy, protections or caps, post/comment/like, message managers or purchase real-money products. Do not claim successful live login or browser execution from structural validation.
