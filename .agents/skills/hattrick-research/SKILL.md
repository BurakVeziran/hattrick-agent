---
name: hattrick-research
description: Research Hattrick questions using official rules, community guides, forums and HT Press, and maintain dated, source-backed private findings. Use for learning mechanics, comparing community advice and updating the research backlog; no game changes.
---

# Hattrick Research

## Start and scope

Read [shared run rules](../hattrick-shared/references/run-contract.md), [configuration](../hattrick-shared/references/configuration.md), the resolved private strategy/state/recent journal and relevant records. Resolve `manager.yaml` from the user's chosen workspace, not the installed skill. All skills share the same profile, credentials, budgets and history. Preserve existing records; seed missing generic templates only as needed. A general explanation can use sources without accessing an account.

This workflow is read-only in the game, including a bare invocation and profiles with every mutation flag true. It may write its private observations, proposals and reports, but must not save actual match orders, change training/staff, book fixtures, buy/list/dismiss players, or change authority/budget ledgers. Reading other areas supplies evidence, not new action scope. Do not automatically run other workflows. Reconcile pending obligations by observation under the shared run rules; only the transfer workflow may submit or raise bids. Log uncertainty before retrying an interrupted observation.

## Shared game knowledge

Use the [knowledge index](../hattrick-shared/references/game/knowledge.md), [coverage and corrections](../hattrick-shared/references/game/research-evidence.md), [match studies](../hattrick-shared/references/game/match-studies.md), [specialty studies](../hattrick-shared/references/game/specialty-studies.md), [development studies](../hattrick-shared/references/game/development-studies.md) and [youth scouting studies](../hattrick-shared/references/game/youth-scouting-studies.md) as a question-specific baseline. Follow their numerical appendices only as needed. A repeated estimate is not independent evidence; preserve disputed and historical labels when updating findings. Load only relevant sections and retain their historical, disputed or estimated status.

## Login and session recovery — do this yourself

Read [browser operations and the login recipe](../hattrick-shared/references/browser-operations.md#authentication) before accessing the account. Use the configured browser and reuse its signed-in Hattrick tab. If logged out and `auth.auto_login: true`, resolve `auth.env_file` against the directory containing the active `manager.yaml`, read the configured `username_key` and `password_key` as local data inside the CUA JavaScript runtime, and enter their variable values into the genuine HTTPS `hattrick.org` login form using documented UI methods. The shared recipe explains `node:fs/promises` and native `App.paste()` without exposing credentials. Do not ask the user to log in merely because the session expired, credentials are in a local file, or no dedicated secret-injection API exists. Never print secrets, put literal secrets into tool-call source, shell-source the file, or use HTTP login/scraping. Submit once, verify the configured team ID, reopen the interrupted page and check whether the previous action already succeeded. Escalate only a concrete access failure, missing/invalid credentials, CAPTCHA/MFA or another real blocker. A false auto-login setting stays false.

## Research workflow

Read [research and source handling](../hattrick-shared/references/research-operations.md) and the relevant section of [game knowledge](../hattrick-shared/references/game/knowledge.md). Use official rules for mechanics and forum/press material for claims to investigate. An article on the official site is not automatically an official rule.

1. Read `research/index.md` and relevant previous source/claim records. For a specific question, research that question. For a bare invocation, select up to three useful open questions from the private strategy, current decisions and backlog; record their scope and stopping point before browsing. If there is no backlog, derive questions from actual club needs rather than touring every forum.
2. Use the genuine site's visible Forum and [Hattrick Press](https://www.hattrick.org/Community/Press/) links/search/pagination. The supplied [regional press URL](https://www89.hattrick.org/Community/Press/) is a navigation seed, not a guaranteed server binding. Reuse the current genuine host after redirects. Search public sources when sufficient; authenticate only when necessary and enabled. Do not subscribe, post, like, contact authors, bypass access restrictions or buy access.
3. Track canonical article/thread/post IDs, author/role where relevant, original publication/edit dates, language, last checked and any correction/discussion links. Prefer relevant material and inspect enough context to avoid mistaking a quote, hypothetical example or national-team-specific rule for general senior-club mechanics. Read linked corrections when a claim is disputed.
4. Follow original evidence rather than counting copies as independent confirmation. Resolve consequential mechanics against current official help or explicit developer statements in context. Store a finding as verified information, supported inference, unverified experience or disputed/stale, with sources and applicability. Do not turn a moderator's opinion, popularity, precise-looking formula or successful club story into a universal rule.
5. Keep concise paraphrases, not full article/forum dumps. Mark previously read sources and review only relevant new posts/edits or unresolved claims. A remembered title is not proof the current article is unchanged. Stop after the scoped questions are answered or the stated access/time boundary is reached; report unanswered parts rather than endless browsing.
6. Write private claim/source records and update `research/index.md` with affected workflows, confidence, expiry/recheck trigger and next question. Preserve retracted claims and reasons instead of silently rewriting history. Findings cannot enable a false permission or override strategy. A normal research run does not modify installed/public skill files.

### Explicit shared-knowledge documentation updates

When the user expressly requests a skill/knowledge update from a named public source, review the requested page scope and update generic references in `hattrick-shared` with concise paraphrases, dated coverage, units, model limitations and unresolved conflicts. The [coverage and corrections](../hattrick-shared/references/game/research-evidence.md) illustrates this mode; ordinary research loads only evidence relevant to its question. Keep long studies in linked topic references, repair conflicting nearby guidance, and preserve current official/manual/UI precedence. Respect explicit attribution-display preferences in the requested knowledge files without inventing authorship or upgrading uncertain claims. Do not publish private research or club information, change account settings, or claim linked evidence was independently read when it was not.

### Deliverable

Give the answer, the strongest supporting source links, conflicting evidence, applicability to the club and the next verification needed. Transfer a useful finding to the relevant workflow as evidence, not a command to act. The research workflow itself never buys a player, changes training or saves tactics.

## Record and finish

Use the configured record language/timezone, stable IDs, source dates and explicit gaps. Preserve earlier plans and dated evidence. Follow [records and notifications](../hattrick-shared/references/records-and-notifications.md): record the selected scope, evidence, results and next check without treating proposals as saved game actions. Pass justified needs to the appropriate management workflow in shared records. Use [time-bound follow-up automation](../hattrick-shared/references/follow-up-automation.md) for a real dated research recheck, while keeping the research workflow read-only. Do not change the user's profile, strategy, protections or caps, post/comment/like, message managers or purchase real-money products. Do not claim successful live login or browser execution from structural validation.
