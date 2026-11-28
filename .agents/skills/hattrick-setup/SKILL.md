---
name: hattrick-setup
description: Set up or resume a private Hattrick manager profile through a read-only club inspection and guided choices about goals, permissions and budgets. Use for first-time onboarding or unfinished setup; ordinary management of an established club belongs to hattrick-manager.
---

# Hattrick Setup

Help a new user reach a usable private profile without making them edit YAML or supply facts available in the game. Respond in their language. Explain choices in ordinary football terms, ask only unresolved decisions in small groups, and reuse answers already given. Keep the published skill and templates in English.

## Scope and existing setup

Read [configuration](../hattrick-shared/references/configuration.md), [shared run rules](../hattrick-shared/references/run-contract.md) and [record handling](../hattrick-shared/references/records-and-notifications.md). Setup may create private files, record verified observations and apply explicitly authorised profile/strategy decisions. It does not itself change game orders, training, contracts or transfers, send messages, or mark notifications read. Existing true flags do not turn setup into management. Do not install an application, scraper, database or browser extension.

Use the explicit profile path, otherwise `manager.yaml` in the selected workspace. If invoked from the installed skill directory with no separate user workspace, ask for the private workspace before writing. Resolve records, strategy and credentials relative to the profile. Inspect existing profile, strategy, state, recent journal and pending obligations before seeding anything. Preserve budgets, plan IDs, permissions, protections, observations and schedules. If another run is active or its status cannot be resolved, avoid concurrent writes and game mutations.

For a new profile, copy the shared [profile template](../hattrick-shared/assets/manager.example.yaml) only when absent; every game-changing flag starts false. Seed only needed missing records using shared templates, with the strategy at the configured `strategy_file`. Establish language/timezone from explicit user or client context where available; ask if unresolved, and never infer currency from language. Follow the configuration rules for private-path ignore entries. If a private target is already tracked, do not put secrets into it or silently remove it from Git; explain the concrete issue and resolve a private location. Never print credential contents.

Keep a small **Setup progress** section in private `state.md`: profile/team identity, completed stages with evidence dates, accepted decision references, unresolved choices, next step and handoff status. Keep authority decisions in the existing strategy/journal and actual values in `manager.yaml`; this progress section is not a second permission source. Add no onboarding keys to the version-1 YAML. Resume the first unresolved stage, refreshing volatile facts before using them. If a previous acceptance may already have been applied, compare the profile and journal before writing again.

## 1. Connect and identify — automatic login when configured

Read [browser operations and the authentication recipe](../hattrick-shared/references/browser-operations.md#authentication). Use the requested/configured browser or inspect available surfaces for a signed-in Hattrick session. Check actual tool availability before reporting a missing browser; do not invent an app permission menu or repeatedly suggest an unverified workaround.

If logged out and `auth.auto_login: true`, resolve the configured private env file and key names, read credentials only for necessary login as data without printing or shell-executing them, and enter their in-memory values through documented browser UI on genuine HTTPS Hattrick. Submit once, verify the session and selected club, then resume. Follow the shared recovery limits; report only a concrete failure, invalid/missing credentials or CAPTCHA/MFA blocker.

For a new profile or `auth.auto_login: false`, prefer user sign-in through the tool's documented manual takeover when needed. Never ask for a password in chat. Offer optional automatic login without blocking a working signed-in session: only create empty env placeholders if requested, explain private local credential entry, and enable `auth.auto_login` only with explicit authority. Do not read credentials just to check whether setup looks complete.

Verify the visible team ID, name, currency and account context. Ask the user to select a club if several are available and none was specified. An existing profile/record identity mismatch stops club-specific writes; do not overwrite another club's records or select a club silently. Record verified identity within setup scope. Recommend optional Foxtrick briefly as described in browser operations; native pages are sufficient to continue.

## 2. Inspect the club before asking for a plan

Use [site navigation](../hattrick-shared/references/site-navigation.md) for a bounded read-only baseline. Inspect the current squad and coach, health/availability, current training and its update window, upcoming fixtures and order deadlines, spendable cash versus reserves, recurring costs and outstanding commitments. If an academy exists, inspect its identity, current training and nearest fixture/report sufficiently to scope its needs. Record observation times, sources and missing coverage in the canonical records.

Do not run every specialist, browse the whole transfer market or tour the league during onboarding. Read relevant operating references only as needed. Surface urgent obligations before optional questions; do not repair an imminent lineup, place a bid or start a schedule under setup authority. Preserve an inherited uncertain action and its next verification step. Unknown information remains unknown. If access fails, continue independent preferences/file preparation, but leave live verification incomplete.

## 3. Establish goals and management scope

Present a short club assessment, then ask only decisions the evidence cannot provide. Start with the primary goal: promotion/results, developing players for income, or a balanced approach. Explain the tradeoffs using the observed squad and finances. If the user is unsure, recommend a starting direction as a proposal; do not treat silence as acceptance. Preserve an existing accepted strategy unless the user requests a change.

Offer meaningful choices, not a questionnaire containing every YAML field. Plain-language options map to the existing [permission matrix](../hattrick-shared/references/configuration.md#permission-matrix):

| User choice | Profile permissions to explain before enabling |
|---|---|
| Prepare and save senior match orders | `set_lineups` and `set_tactics`; explain personnel and team attitude separately if the user limits either |
| Arrange training friendlies | `arrange_friendlies` |
| Adjust senior training | `change_training` |
| Buy, sell or release players | `buy_players`, `sell_players`, `dismiss_players` are separate choices |
| Manage staff, replace the coach or expand the stadium | `manage_staff`, `change_coach`, `expand_stadium` are separate choices |
| Manage the youth academy | `manage_youth`, with explicit scouting/training/orders/promotion/removal scope in strategy |
| Reply to routine incoming messages | `reply_messages`; no new strategic, training, sale or price commitments |

Observation-only is a complete valid choice. A general desire to win, a request for setup, or enabling one option does not enable other flags. Unselected flags stay false in a new profile; preserve existing values unless explicitly changed. Resolve any user-protected players to verified IDs and retain current-coach protection. Explain only the cost limits needed by selected activities, in the confirmed game currency.

For spending, offer fixed user caps or explicitly delegated finite planning via `budgeting.mode: manager_managed`; do not select delegation automatically. Propose affordable cash protection and relevant upfront/weekly caps using live commitments, then obtain acceptance of missing authority. Follow the configuration contract for required limits, sale floors and persistent plan IDs. Do not invent a budget from unknown finances, count expected sale revenue as cash, or replenish an existing funded plan. A blocked spending choice need not prevent a usable observation or non-spending setup.

## 4. Present and save the concrete starting plan

Before requesting missing approval, finish the read-only work and present a concise review: chosen club, goal, proposed first-week priorities, exact enabled/disabled activity groups, protected players, currency/cash floor and applicable spending limits or delegation. Distinguish observed facts, proposals and unresolved items. Include whether the user wants the first management run now; setup-only requests do not imply it.

Reuse explicit decisions already accepted in this conversation or verified records. If all required choices and authority are already clear, summarise and apply them without another blanket confirmation. Otherwise ask only for acceptance or correction of the concrete missing choices; pending answers never enable permissions. Save accepted changes selectively to the private profile/strategy and journal, preserve unrelated fields, then re-read and validate against the configuration contract. Check that accepted flags, caps, currency and protections match the saved values and the canonical records remain consistent.

## 5. Finish or hand off

Report readiness precisely: files prepared; live identity/baseline verified or incomplete; observation-only or named management activities configured; spending prerequisites still missing; saved-game and scheduled-context capabilities untested unless actually verified. Mark setup complete only for the user's chosen scope. Record blockers and the exact resumption point without restarting completed decisions.

If the user requested or accepted management now and its prerequisites are satisfied, read [Hattrick Manager](../hattrick-manager/SKILL.md) and continue its procedure in the same conversation with the same profile, original restrictions and cumulative accounting. Return to an already-running coordinator rather than nesting another manager. Refresh live state before actions; do not ask again for routine operations already authorised. Setup observations do not count as completed operational coverage. If setup-only or inspection-only was requested, respect that scope and explain the next command instead.

End with a short readiness summary and a natural-language next request such as "Check my team" or `$hattrick-manager`, in the user's language. No recurring automation or new conversation is created merely to finish setup. Actual future obligations belong to their operational workflow and the shared follow-up policy, subject to current tool/platform authority. Successful file validation does not establish live login, saved game changes or unattended execution.
