# Hattrick Agent

A Codex assistant for [Hattrick](https://www.hattrick.org/), the online football management game where you run a club, train players, compete in leagues and build your squad through transfers.

Hattrick Agent helps you prepare matches, protect training minutes, scout opponents, manage club finances and plan player development. It works through the visible Hattrick website and keeps your club's plans and records in a private local workspace. You choose whether it only advises you or also carries out supported actions within your permissions and spending limits.

This is an unofficial community project, unaffiliated with Hattrick. The repository contains Codex skills, shared instructions and templates.

[Get started](#get-started) · [Everyday use](#everyday-use) · [Automatic login](#optional-automatic-login) · [Skills](#available-skills) · [Permissions](#permissions-and-spending) · [Private files](#private-files-and-installation)

## Get started

You need a Hattrick account, Codex with access to your local workspace, and a supported browser that Codex can operate.

1. Download or clone this repository and open its folder in Codex.
2. Start the guided setup:

   ```text
   $hattrick-setup Help me set up my club. Inspect it first, then guide me through goals and management choices.
   ```

3. Use an existing signed-in Hattrick session, or sign in through the browser when needed. Never paste your password into chat. You can also choose [automatic login](#optional-automatic-login).
4. Review the proposed starting plan and choose which activities Codex may manage. Observation-only access is a valid starting point. Ask it to begin the first management run when you are ready.

Setup inspects the squad, training, upcoming matches and finances before asking about your goals. It creates the private profile and records for you, explains relevant permissions and budgets, and saves only choices you authorise. You do not need to edit YAML or copy information already visible in the game.

Setup itself makes no game changes. If interrupted, it resumes from saved progress without resetting existing decisions, permissions or budgets:

```text
$hattrick-setup Resume my unfinished setup.
```

## Everyday use

Run requests from the same private workspace, or provide the path to its `manager.yaml`. You can write in your preferred language.

### Let the manager choose what is due

```text
$hattrick-manager Check my club and complete the work that is due within my permissions.
```

The manager checks the live calendar and existing records, prioritises urgent auctions and match deadlines, then performs the relevant specialist work. Each normal run also reviews in-game notifications and New/Read mail with relevant Sent history. Routine replies require the separate message-reply permission.

It reuses adequate previous observations, refreshes changed information and returns one consolidated summary. It does not run every department or make a purchase just because an activity is enabled.

For a review without game changes:

```text
$hattrick-manager Inspect what is due today without changing the game.
```

### Ask for a specific task

| What you need | Example request |
|---|---|
| Prepare upcoming matches | `$hattrick-daily Prepare this week's matches and protect training minutes.` |
| Check player development | `$hattrick-training Which trainees still need minutes before the next update? Suggest a plan without saving changes.` |
| Review the academy | `$hattrick-youth Review my prospects, training and next youth match without making changes.` |
| Learn from a match | `$hattrick-match-review Compare our latest match with the original plan.` |
| Assess transfer needs | `$hattrick-transfers Review squad needs and suggest recruitment or sales without trading.` |
| Draft a reply | `$hattrick-messages Draft a reply to the selected conversation without sending it.` |
| Get a weekly report | `$hattrick-club Summarise the past seven days and upcoming deadlines without changing the game.` |
| Review transfer returns | `$hattrick-transfers Report realised player-cycle profitability without trading or changing ledgers.` |

A specialist stays within the requested task. For example, a training review does not start buying players. Report and inspection requests remain read-only even when your profile permits game changes.

## Optional automatic login

An existing browser session is enough to get started. If you want Codex to sign in when that session expires, ask:

```text
$hattrick-setup Set up automatic login with a private .env file. Show me where to enter my credentials locally and enable automatic login for this profile.
```

Setup creates an empty `.env` from the [credential template](.agents/skills/hattrick-shared/assets/.env.example) only if the target does not already exist. By default, it sits beside your private `manager.yaml`. Existing credential files, custom paths and key names are preserved.

Open the file at the location Codex provides and enter your credentials in your local editor:

```dotenv
USERNAME=
PASSWORD=
```

Put each value after its equals sign, on a single line, then save. Values are literal; matching outer quotes are supported, but shell expansion, escape decoding and inline comments are not. Never send the completed file in chat. It contains local plain-text credentials and must stay private and out of Git.

With your authorisation, setup configures the private profile's `auth` section and enables `auth.auto_login`. Codex reuses an open session first and reads the configured credentials only when login is necessary. It enters them through the visible Hattrick login page without printing them or executing the env file. CAPTCHA, MFA or invalid credentials require your intervention.

To disable automatic login, ask Codex to set `auth.auto_login` to `false`. Login permission does not grant authority to change your club. See the [authentication recipe](.agents/skills/hattrick-shared/references/browser-operations.md#authentication) for configuration and recovery details.

## Available skills

The suite has fifteen entry points: setup, the manager and thirteen specialists. Start with the manager for general club work; use a specialist when you already know the task.

### Setup and management

These workflows can carry out their supported actions only within the user's authority. Setup writes authorised private configuration and remains read-only in the game.

| Skill | Purpose |
|---|---|
| [hattrick-setup](.agents/skills/hattrick-setup/SKILL.md) | Discover the club, choose goals and permissions, and create or resume a private profile. |
| [hattrick-manager](.agents/skills/hattrick-manager/SKILL.md) | Select due work from the live calendar and verified history, then coordinate its execution. |
| [hattrick-daily](.agents/skills/hattrick-daily/SKILL.md) | Prepare senior matches, review upcoming opponents and arrange training friendlies. |
| [hattrick-training](.agents/skills/hattrick-training/SKILL.md) | Review trainee progress, reconcile actual minutes and manage permitted training adjustments. |
| [hattrick-youth](.agents/skills/hattrick-youth/SKILL.md) | Manage academy scouting, development, youth matches and scoped promotions. |
| [hattrick-transfers](.agents/skills/hattrick-transfers/SKILL.md) | Assess recruitment and sales, handle permitted transfers and follow auction outcomes. |
| [hattrick-club](.agents/skills/hattrick-club/SKILL.md) | Review finances and manage justified staff, coach and stadium decisions. |
| [hattrick-messages](.agents/skills/hattrick-messages/SKILL.md) | Review correspondence and send authorised routine replies from verified facts and existing plans. |

### Research and analysis

These seven specialists remain read-only in the game regardless of enabled permissions. Their findings inform subsequent management decisions.

| Skill | Purpose |
|---|---|
| [hattrick-league-scout](.agents/skills/hattrick-league-scout/SKILL.md) | Review every current league rival's squad, transfers and tactics. |
| [hattrick-match-review](.agents/skills/hattrick-match-review/SKILL.md) | Compare completed matches with original plans and reconcile training evidence. |
| [hattrick-market-watch](.agents/skills/hattrick-market-watch/SKILL.md) | Track player profiles and completed comparable sales without bidding. |
| [hattrick-season-plan](.agents/skills/hattrick-season-plan/SKILL.md) | Compare multi-season development, competition and financial scenarios. |
| [hattrick-tactics-lab](.agents/skills/hattrick-tactics-lab/SKILL.md) | Compare tactical alternatives in a verified non-persistent simulator. |
| [hattrick-research](.agents/skills/hattrick-research/SKILL.md) | Investigate scoped questions using official help, forums and Hattrick Press. |
| [hattrick-audit](.agents/skills/hattrick-audit/SKILL.md) | Identify inconsistent records, unresolved obligations and authority gaps without repairing them. |

## Permissions and spending

Your private `manager.yaml` defines permissions, protections and limits. Every game-changing permission starts disabled in the public examples. Setup explains the relevant choices and applies only your explicit decisions.

- **Scope matters.** An inspection request forbids game changes. A permission outside the selected task does not start another workflow.
- **Enabled work can proceed autonomously.** Within the agreed strategy, permissions and caps, routine actions do not require repeated approval. Platform requirements still apply.
- **Budgets persist.** Existing spending and outstanding commitments carry across runs. New runs, weeks or specialist calls do not replenish allowances.
- **Spending has limits.** Choose fixed caps or explicitly delegate finite budget planning. Missing limits never mean unlimited spending; user-set caps and cash protection remain binding.
- **Replies have boundaries.** `reply_messages` permits routine replies based on verified facts and existing plans. New strategic, training, sale or price commitments require your decision.

See the [configuration contract](.agents/skills/hattrick-shared/references/configuration.md) for the permission matrix, spending requirements and protection rules, and the [shared workflow rules](.agents/skills/hattrick-shared/references/run-contract.md) for scope boundaries.

## Follow-ups and verification

The manager works when invoked and does not remain running after its turn. Real dated obligations, such as an auction close or match-order deadline, can require bounded Codex follow-ups under the [shared follow-up policy](.agents/skills/hattrick-shared/references/follow-up-automation.md). Inbox checks do not create a separate polling schedule.

A follow-up requires supported scheduling tools, a verified saved schedule and access to the relevant private workspace and browser. A recorded next-check time or an open tab is not background monitoring. Auction work remains unresolved until the outcome and any resulting ownership and charges are verified.

Records distinguish proposals, attempted actions and verified results. File validation does not prove live login, saved orders, message delivery or unattended execution. Missing capabilities and uncertain outcomes must be reported accurately. See [routine selection](.agents/skills/hattrick-shared/references/routine-management.md) for how due work is chosen.

## Private files and installation

The default workspace keeps user-specific data separate from the public instructions:

| Path | Contents |
|---|---|
| `.agents/skills/` | Published skill instructions, shared references and blank templates. |
| `manager.yaml` | Private club identity, preferences, permissions and limits. |
| `.env` | Optional private login credentials. |
| `club/` | Private strategy, observations, development plans, budgets and execution history. |

The default private paths are ignored by Git. If you choose different paths, ensure those paths are ignored too. Ignore rules do not remove files that are already tracked. Never publish real credentials or club records, and inspect the actual staged/package contents before sharing.

### Use the skills in another workspace

Install all fifteen skill folders **and their sibling [hattrick-shared](.agents/skills/hattrick-shared/references/run-contract.md) directory** together under the same skills directory, preserving relative paths. The shared directory is a dependency, not an invocable skill; copying only one skill folder is incomplete.

Run `$hattrick-setup` from your chosen private workspace. Profile-relative paths resolve from `manager.yaml`, not from the installed skills. Existing records and budgets are preserved. For manual setup, copy [manager.example.yaml](manager.example.yaml) only if no profile exists, then follow the [configuration contract](.agents/skills/hattrick-shared/references/configuration.md).

### Optional browser extension

[Foxtrick NG](https://foxtrick-ng.github.io/) provides additional analysis displays and filters. It is optional; native Hattrick pages are sufficient to begin. Follow its current browser-specific installation instructions. Extension estimates are labelled separately from official game facts, and the skills do not install or configure extensions merely because a workflow was invoked.

## License

Copyright © 2026 Burak Veziran. Licensed under the [MIT License](LICENSE).
