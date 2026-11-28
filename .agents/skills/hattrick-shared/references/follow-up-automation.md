# Time-bound follow-up automation

This policy applies across the coordinator and all thirteen specialist workflows. When a run discovers a real obligation that needs a later check or action, choose and configure a Codex follow-up automatically; the user does not need to ask for a reminder. This is a Codex automation, not a Hattrick site feature, browser poller, or background service. The manager's per-invocation inbox check creates no separate periodic schedule; a reply awaiting a response alone is not a time-bound obligation. Scoped specialist follow-ups keep their scope and do not automatically start correspondence.

## Source of truth and event identity

Keep pending follow-ups in the chosen profile's existing `routine.md`, alongside workflow coverage. Do not create per-skill copies or new budgets. Domain ledgers such as `auctions.md`, `matches/<id>.md`, `youth.md`, and `operations.md` remain authoritative for their details and financial exposure. The automation is only a wake-up mechanism; it does not replace those records.

Give each obligation a stable event key, such as `auction:<player-id>`, `senior-orders:<match-id>`, `training:<season-week>`, `youth-match:<match-id>`, or `promotion:<player-id>`. Record:

- owning workflow, relevant profile/workspace, and canonical record;
- source event and exact deadline or expected availability, preserving the game's displayed time and the profile's IANA timezone;
- chosen wake time and why it must run then;
- expected inspection/action and the permissions or funded plan it depends on;
- automation ID, target conversation/project, recurrence/expiry, next occurrence, and last confirmed scheduler status;
- last live observation, outcome, and state: `pending`, `scheduled`, `delivered`, `unresolved`, `complete`, `cancelled`, or `blocked`.

Allow one active automation per event key and checkpoint. A pre-deadline action and post-event reconciliation are separate checkpoints for the same game event. Update a checkpoint when its deadline changes; remove stale duplicates. Combine events only when one wake time can safely cover them under the same authority. Never merge scopes in a way that turns a read-only workflow into a game-changing one.

## Choose when to wake

Classify the obligation:

- **Action before a cutoff:** wake early enough to inspect live state, take any permitted action, and verify it before the actual cutoff. Examples include a transfer auction, senior or youth order lock, and a booking window.
- **Result or update expected later:** wake when Hattrick is expected to expose the result, then confirm it in the live UI. Examples include auction settlement, a match report, or a training update.
- **Several stages:** use a separate checkpoint for each real decision point. An auction can need a pre-close decision, another check after an extension/outbid, and a final settlement reconciliation.

Choose the time from the observed game deadline and the work needed; do not apply one fixed lead time to every event. Convert between game-displayed time and the profile timezone explicitly, using the IANA zone for daylight-saving changes. A past or uncertain deadline must be reconciled before scheduling.

Do not schedule speculative opportunities, vague intentions, or routine scans that have no actionable event. A watched player can be recorded for the transfer workflow; only that owning workflow may schedule an auction decision, and only its current permissions can authorize a bid. A periodic report is scheduled only when the user has established that cadence.

## Create a bounded Codex automation

Before every real schedule, inspect the currently available Codex automation tool and its accepted timing, target, and cancellation options. The OpenAI Agents API documents one-time schedules, but that does not establish that the local Codex desktop connector exposes a dedicated one-time mode. At the time this policy was written, the local connector advertises recurring heartbeat/cron automations; a heartbeat rule with one occurrence (`COUNT=1`) was accepted for a single future wake-up. Recheck the live tool contract rather than assuming it still works the same way.

Prefer a verified one-time wake-up. If only recurring automations are available, use a one-occurrence rule when accepted; for a sequence of checks, require a finite occurrence count/end time or reliable self-cancellation after resolution. Set a hard stop appropriate to the event, tell the scheduled run to cancel any remaining recurrence when complete, and verify the saved automation ID and next occurrence. Never leave a permanent or frequent generic poller. If finite stopping or cancellation cannot be confirmed, record the event as `blocked`/unscheduled and tell the user the concrete limitation. Do not claim that a timestamp in `routine.md` is a schedule.

Target one dedicated Hattrick follow-up conversation for all scheduled Hattrick work, separate from interactive management chats. Read its thread ID, host, title, and project from the selected profile's private `routine.md`. If no usable target is registered, create one local conversation inside the selected Hattrick project, initialize it with the shared follow-up instructions, and record its identity before scheduling. Point every event automation from the coordinator and all specialists at this same conversation; do not create one chat per event or target whichever conversation happened to discover the event. Keep each saved automation prompt self-contained: workspace/profile path, event key and checkpoint, owning skill and references, canonical record paths, expected check, and stop condition. For a standalone project automation, select the actual Hattrick project through the app's project list; never invent a project ID. Re-read `manager.yaml`, strategy, protections, ledgers, and live state at wake time. Never put credentials or secrets in the automation prompt.

An automation grants no game authority. At wake time, the owning workflow must apply the current `manager.yaml` flags, strategy, protections, exclusions, and shared funded limits. Global inspect-only/report-only mode remains in force. Read-only workflows stay read-only; when a later action belongs to another workflow, route the follow-up to that owner rather than acting outside scope.

## Run, update, and close

On every wake, check the current time, club identity, event key, canonical record, and live Hattrick page through the documented visible browser UI. Follow the shared authentication recipe when access is needed. Verify whether the event is still open and whether its deadline, status, or outcome changed before deciding what to do.

- If the event is resolved, verify the result in the owning ledger, update `routine.md` and the journal, and delete/pause any remaining recurring automation. A successful delivery alone does not prove the Hattrick action or outcome.
- If it is still pending, record the live evidence and compute the next necessary checkpoint. Update the same automation or replace it without leaving duplicate active schedules. Re-check through every meaningful extension/change until the obligation is resolved or a real blocker is reported.
- If permissions, budget, browser access, or the schedule target prevent the required action, do not exceed authority or present the event as monitored. Record exposure, mark the blocker, and notify according to the profile's problem preferences.

For transfers, a submitted bid remains an obligation through outbids, extensions, closure, buyer/price verification, roster arrival, first wage, and actual charges. Do not submit a new bid at the end of a run unless the current run can finish the obligation or a bounded, verified follow-up automation can continue it. Never treat an open tab or a recorded next-check time as background monitoring.

Successful skill validation proves only the written procedure. It does not prove that an automation was saved, will run on time, can access the selected local records/browser, or completed an in-game action. Record the exact verification achieved.
