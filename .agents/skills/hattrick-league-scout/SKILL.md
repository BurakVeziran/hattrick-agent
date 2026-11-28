---
name: hattrick-league-scout
description: Inspect every current Hattrick league rival and maintain dated roster, form, transfer and tactical profiles. Use for a full league baseline or league-wide change review; no game changes.
---

# Hattrick League Scout

## Start and authority

Read [shared run rules](../hattrick-shared/references/run-contract.md), [configuration](../hattrick-shared/references/configuration.md) and the resolved strategy, state, recent journal and relevant private records. Resolve `manager.yaml` from the user's selected workspace, never from the installation directory. All skills use the same profile, credentials and ledgers. If absent, use the shared setup procedure without overwriting existing files; start with observation only.

A bare invocation selects only this skill's declared scope; its read-only modes stay read-only even with mutation flags enabled. Explicit inspection stays read-only even if flags are true. Decide and complete justified enabled actions without asking for routine approval; missing/false flags do not grant authority. Do not change permissions, protections or user caps. Read other areas for needed evidence, but do not automatically launch other workflows. Reconcile pending actions and shared commitments first; avoid concurrent live mutations. Authenticate only when account access is needed; a general explanation needs no login.

## Shared game knowledge

Use [match studies](../hattrick-shared/references/game/match-studies.md) for chance/rating interpretation and [specialty matchups](../hattrick-shared/references/game/specialty-studies.md) for eligible opponent roles. Read [match data](../hattrick-shared/references/game/match-data.md) or [specialty data](../hattrick-shared/references/game/specialty-data.md) only for the comparison at hand. Historical cohort effects do not prove an opponent's next lineup or individual player value. Load only relevant sections and retain their historical, disputed or estimated status.

## Login and session recovery — do this yourself

Read [browser operations and the login recipe](../hattrick-shared/references/browser-operations.md#authentication) before accessing the account. Use the configured browser and reuse its signed-in Hattrick tab. If logged out and `auth.auto_login: true`, resolve `auth.env_file` against the directory containing the active `manager.yaml`, read the configured `username_key` and `password_key` as local data inside the CUA JavaScript runtime, and enter their variable values into the genuine HTTPS `hattrick.org` login form using documented UI methods. The shared recipe explains `node:fs/promises` and native `App.paste()` without exposing credentials. Do not ask the user to log in merely because the session expired, credentials are in a local file, or no dedicated secret-injection API exists. Never print secrets, put literal secrets into tool-call source, shell-source the file, or use HTTP login/scraping. Submit once, verify the configured team ID, reopen the interrupted page and check whether the previous action already succeeded. Escalate only a concrete access failure, missing/invalid credentials, CAPTCHA/MFA or another real blocker. A false auto-login setting stays false.

## Whole-league observation workflow

Read [opponent scouting](../hattrick-shared/references/opponent-scouting.md), [site navigation](../hattrick-shared/references/site-navigation.md) and the relevant [tactical knowledge](../hattrick-shared/references/game/core-tactics.md). This skill is always read-only in the game, regardless of mutation flags; private analytical records may be updated.

1. Read `opponents/index.md`, then verify the live season, series, table, club IDs and fixture list. Enumerate every actual rival. Detect teams replacing clubs within a slot: inherited standings are not inherited roster or tactics. Keep old clubs as inactive history.
2. An explicit full-league request or this skill's bare invocation selects all current rivals for observation, even if the profile's default `scouting.scope` is `next_opponent`. Do not rewrite that default. A specifically requested subset remains a subset and must not be reported as full coverage.
3. For each rival, inspect the visible roster, player IDs, form/stamina, health/suspensions and relevant public transfer history. Separate completed arrivals/departures from current listings. Record hidden skills and inaccessible pages as unknown, not zero. Compare with the previous dated snapshot and explain meaningful changes.
4. Analyse the five most recent available competitive matches initially, plus relevant head-to-heads. Extend the sample when important transfers, contradictory patterns or sparse evidence warrant it. Separate league/cup from friendly rotation; record dates, venue, opposition, formations, substitutions, reported tactic/level and sector ratings. Do not infer exact skills or secret future orders.
5. Maintain a current assessment of strong/weak sectors, likely tactical alternatives, key personnel, depth, recent direction and confidence. Link major conclusions to actual match/roster evidence and identify estimates from Foxtrick separately.
6. Complete every current rival before claiming a full refresh. If access/time prevents completion, record each team's baseline/check date, stale areas, reason and next task. Prioritise an imminent match without silently dropping other rivals. Keep a league report identifying material changes and implications for our upcoming matches.

### Records and boundary

Update `opponents/index.md`, `opponents/<team-id>.md`, dated roster evidence and an optional league report. Put actionable match implications into the relevant match record as proposals, clearly distinguished from saved orders. Do not save lineups, change training, book matches, bid or contact another manager. A league review can finish with unchanged tactics; it does not need a game mutation to be useful.

## Verify and finish

Before each save, re-read current permissions and volatile live facts. Record intent, save once, reopen the same entity and compare persisted values; reconcile an uncertain result before retrying. Follow [records and notifications](../hattrick-shared/references/records-and-notifications.md): update the same private records, retain dated evidence, distinguish observed/completed from estimated/planned, and report verified changes, material gaps and next checks in the configured language/timezone. Record needs outside this skill's scope for the appropriate workflow. Apply [time-bound follow-up automation](../hattrick-shared/references/follow-up-automation.md) only to a real dated observation; the league-scout workflow remains read-only. Do not message other managers or buy real-money features as part of this invocation. Structural validation is not proof of live login, saving or unattended execution.
