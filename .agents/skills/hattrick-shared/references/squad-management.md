# Training, squad and transfer management

Read the private strategy and current state. Training direction, priority trainees, competition goals and sales policy are user choices. Never impose playmaking, three trainees, a particular formation or an automatic sale milestone on a new club.

## Training and match allocation

Use [match operations](match-operations.md) for the editor and verification boundaries, and [friendly operations](friendly-operations.md) for booking routes, eligibility and travel costs.

Inspect the active training type, intensity, stamina share, weekly update time and eligible fixtures. Use current official rules to determine the positions and maximum credited minutes for that training type. Keep completed minutes, future allocations and estimated improvement separate. Account for substitutions, injuries, suspensions, transfers and possible extra-time rules where relevant.

Preserve the chosen training direction unless change_training is true and the strategy authorises the specific change. If unset, observe the existing choice and request a strategy decision instead of switching it. For playmaking, consult midfield-management.md; for other types, use game/knowledge.md and verify the applicable manual.

An unavailable starter or empty training slot does not itself grant authority. set_lineups is required for personnel/formation/individual-order changes; set_tactics for named tactic and attitude. arrange_friendlies is required to book a second eligible match. Before booking, check cup and existing friendly commitments. Invitations are not confirmed fixtures.

Maintain a viable goalkeeper, defence, attack, bench, stamina and formation experience around the trainees. Refresh opponent evidence before choosing tactics. Never overwrite user-edited orders blindly; reconcile them with the last saved record. Do not sacrifice the strategy's training continuity solely for a speculative rating increase.

## Recruitment

Use [transfer operations](transfer-operations.md) for search filters, bid controls, automatic-bid exposure and player-specific sale deductions.

Inspect existing squad coverage before assuming purchases are necessary. Assess candidates using observed player IDs, age in years/days, relevant skills, specialty, form/stamina, wages, dates, comparable prices and resale horizon. Do not apply an imported age cutoff or premium without evidence.

buy_players must be true and the purchase plan fully funded under configuration.md. A shortlist or a winning bid is not a player available in the squad. Verify auction outcome, membership, fees, deadline and match eligibility. Account for all outstanding commitments across runs. Never spend expected sale revenue or restart a plan budget automatically. If price exceeds the cap, let the candidate go.

Keep candidates, bids, completed purchases and cash movements as separate states in records/transfers.md. Log uncertainty and inspect before retrying.

## Sales

sell_players must be true. Apply the user's strategy and protected IDs, not a generic assumption that all trainees can be sold. Current starters can be sale candidates only if strategy permits and a viable replacement/training-continuity plan exists. Do not dismantle a competitive unit in one step. A desired future purchase is not a secured replacement.

Record current skills, age, form, acquisition cost if known, dated comparable completed sales, sample size, market uncertainty, fees and net proceeds, continued-training alternative, replacement and squad impact. The target player's starred old purchase price on Transfer Comparison is not current market value. Distinguish asking prices from completed sales; a skill increase is not proof that selling now is optimal.

Before listing, record an evidence-based acceptable price floor and proposed opening price. Ensure the actual auction protects that floor and complies with the listing-fee ceiling/cash constraints. Never use a low opening price hoping bids will rescue it. Check board-reserve deductions separately from gross proceeds. An expired listing does not authorise lowering the floor. Report a completed sale only after verifying its result and funds.

## Dismissals

dismiss_players must be true and the evidence must show no meaningful net sale value and no necessary squad/training role. Under an existing explicit grant, do not invent a mandatory failed listing or repeatedly ask for the same approval; tool requirements remain applicable.

Unknown value is not zero. Low TSI, age or low form alone is insufficient. Check experience, leadership, club tenure and potential future-coach use, verifying current conversion eligibility/cost before assigning value. A possible coach candidate awaiting assessment is not ready for dismissal. This check does not authorise changing the coach.

Exclude all configured protected IDs and the live current coach from sale/dismissal. Match live IDs, not names alone. If identity is unresolved, leave the player pending. A coach change does not erase explicit protection.

Inspect starters, bench, conditional orders, goalkeeping cover and training allocation. If removal requires order repairs, both the relevant removal flag and set_lineups are required. Recheck after each departure. Respect the per-run count and fee limits. Record evidence, ID, role impact, actual fee, wage saving and verified outcome; dismissal is not sale income.
