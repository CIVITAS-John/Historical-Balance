# The Southern Passage

In the ports of the southern seas, the Zheng trade under the name Tungning. Dutch merchants and naval stations threaten that traffic and the sea route to West Borneo and the tributary courts. The Maritime Houses ask for cheap passage and open markets. Southern-expedition officers want the squadron sent south; mainland-first officers want those ships available across the strait. The court can buy time, show that its fleet can keep the route open, or press a demand through diplomacy and war.

The entry runs alongside the mainland claim and the court faith debate. Tungning starts behind: the Dutch squadron in the Indies outguns its fleet, and an idle court drifts toward losing the disputed Borneo parcels. Ten years gives it time to turn the balance. A victory can strengthen the Zheng mandate if Tungning keeps a grant it defended. Short of victory, the pressure the court has allowed decides the settlement, and each settlement has a Dutch side as well as a Tungning one.

## Opening

- **Entry:** Start `fh_je_southern_passage` once, after the day-eight diplomacy retry, if the founding country still holds at least one tracked grant and has a qualifying rival. Keep the entry through a change of tag on the founding country; do not recreate it for a successor or reopen it after closure.
- **Opening grants:** Record successful setup grants when they are made, then keep only those still held after the retry. Track Sintang (`STG`), Selangor (`SEL`), and Bulungan (`BLG`) and the Lanfang parcels `x1C7417`, `x2A3D46`, and `xE02CB6`. Freeze that list at opening. A court counts while it survives under Tungning’s direct overlordship; a parcel counts while Tungning directly owns it. The separate Sambas and Pontianak pacts and later acquisitions do not enter the list.
- **Rival:** Record the living Dutch East Indies (`DEI`) if available. Otherwise use the Netherlands (`NET`) if it directly owns ordinary land in West Java. If the DEI disappears mid-entry, make the same fallback once and reset the demonstration streak. If a qualifying temporary territorial goal removes the rival’s eligibility, wait for that war’s permanent terms before making the switch. Keep Tungning’s original fleet baseline and the original deadline.
- **Opening effect:** Apply **−10% trade advantage** to Tungning’s West Borneo state while the journal is open and the state contains a tracked Lanfang parcel. This includes a conflict hold. Remove the effect on closure or loss of eligibility. It may return if Tungning regains a tracked parcel while the entry is still open.

## Dutch pressure

Start at **10/200**. Warn once at **50** and **125**, the first two settlement thresholds. Sum the monthly factors before clamping the bar to 0–200. Pressure decides how the dispute settles if neither victory route finishes first (see [Outcomes](#outcomes)), so every point the court removes counts.

| Monthly change | Condition |
| --- | --- |
| +1 | Ongoing Dutch pressure |
| +1 | The effective Dutch squadron exceeds Tungning’s naval projection |
| +1 | The effective Dutch squadron exceeds **150%** of Tungning’s naval projection |
| +1 | Tungning is in default or uses at least 75% of its credit |
| +1 | The recorded rival embargoes Tungning |
| −1 | Tungning’s naval projection is at least **150%** of the effective Dutch squadron |
| −1 | The demonstration is under way and the fleet meets its requirements |
| −1 | Relations with the rival are at least +20 |
| −1 | The rival or its direct Dutch overlord is fighting a war that does not involve Tungning; count this once |
| −1 | Tungning still holds a tracked Lanfang parcel and its West Borneo trade center is larger than the rival’s largest trade center in Indonesia |
| −1 | Great Britain (`GBR`) or the East India Company (`BIC`) has an active defensive pact with Tungning or guarantees its independence; count this once |

Use nominal trade center levels. Tungning needs a trade center above level zero; a rival with no trade center in Indonesia has level zero for the comparison.

The effective Dutch squadron is the force the Dutch can keep in the Indies. Use the rival’s own naval projection, plus **20%** of the Netherlands’ while the Netherlands is its direct overlord. If the Netherlands is the rival itself, use **40%** of its projection. When Tungning’s history starts, the DEI’s Koloniale Marine also receives **five frigates and five troopships** on top of vanilla’s one frigate and six troopships; troopships add no projection. At the 1836 start the squadron is 600 + 480 = **1,080** against Tungning’s **500**. That is more than 150% of Tungning’s fleet, so Tungning begins well behind. It needs **750** to stop the second fleet factor, **1,080** for parity and the Military Challenge, and **1,620** to outgun the squadron by half. The Dutch home navy grows, so parity has to be maintained. Save Tungning’s projection at opening.

From the 1836 start, over the ten-year window:

| The court’s course | Net monthly drift | Pressure at the deadline | Settlement |
| --- | --- | --- | --- |
| Nothing changes | +3 | 200 by about month 64 | Every parcel ceded |
| Fleet above 750, below parity | +2 | 200 by about month 95 | Every parcel ceded |
| Reaches and keeps fleet parity | +1 | 130 | Cession demand |
| Parity, Tariff Challenge every other year | +1; −60 in total | 70 | Dutch terms |
| Parity, Tariff Challenge every year | +1; −120 in total | 10 | The Dutch drop the matter |
| Fleet at 150% of the squadron | 0 | 10 | The Dutch drop the matter |

Debt and an embargo push each row toward cession. Good relations, a larger trade center, British protection, and a running demonstration pull it down.

At **200 pressure** or on the **tenth anniversary**, check for success before settling. If a scheduled monthly check falls on the anniversary, run it once before resolving expiry. Show the deadline, each monthly factor, the fleet comparison, the settlement thresholds, and the current demonstration streak.

## Court actions

- **Tariff Challenge:** Reduce pressure by **12** and give the Maritime Houses **+2 approval for one year**. For the same year, reduce the maximum export tariff by **10 percentage points** (`state_tariff_export_add = -0.10`). This offsets the Anping Trade Charters’ full opening rate and gives partial relief under vanilla Mercantilism or Protectionism. Require one of those laws and a market whose tariff policy Tungning controls. The revenue cost depends on the duties it actually charges. End the relief if either condition is lost, a conflict hold begins, or the entry closes. Leave import duties, subventions, and per-good settings unchanged. The **12-month cooldown** does not extend the deadline.
- **Military Challenge:** Once per entry, require a fully active interest in Indonesia, no default, and naval projection at least equal to both the effective Dutch fleet and **120%** of Tungning’s opening projection. Lose **20 relations** with the rival and start the demonstration. Each month the fleet still meets these requirements removes one point of pressure, even if the streak never reaches 24. Give the Maritime Houses **−2 approval** and the Army and Fleet **+2** under a southern-expedition leader, **−2** under a mainland-first leader, or zero otherwise, for **one year**. While the demonstration runs, pay **+20% naval goods costs**. The increase lasts through setbacks; it leaves army goods and wages alone. A hold or closure ends the cost. Approval records the decision at the time and runs for its stated term.

Both actions require an active dispute. Show the full cost and any unmet requirement before committing.

## Events

Every third monthly pulse during the active dispute, roll a **10%** chance to draw one eligible event. On draw, start a shared **12-month cooldown** and allow **30 days** for a response. Dismissing a petition or letting it expire has no effect. Recheck its conditions and the recorded rival on response; a hold, closure, or rival switch cancels pending choices.

| Event | Eligible while | Choices |
| --- | --- | --- |
| **Merchants ask for escorts** | Tungning still owns a tracked Lanfang parcel | Fund escorts (**−5 pressure**, **+10% naval goods costs** for one year), or let merchants arrange their own passage (**+5 pressure**, **+10% trade advantage** in Tungning’s eligible West Borneo state for six months). |
| **The Dutch fleet is called away** | The rival or its direct Dutch overlord is fighting a war that does not involve Tungning | Send out the squadron (**−5 pressure**, **−5 relations** with the rival, **+10% naval goods costs** for one year), or keep ships on their usual routes (**+5 pressure**, **+2 Maritime Houses approval** for six months). |

Use Yang Jingyuan for the merchants if he is alive and still in Tungning; otherwise use an unnamed shipping delegate. Use a serving officer or an unnamed captain for the fleet report. Reuse one escort cost modifier so two escort choices cannot stack with each other. A paid escort can overlap the demonstration and ends at expiry or when the dispute closes. The local event modifier ends early if its state stops qualifying and does not return on recapture.

## Ways to secure the passage

- **Naval demonstration:** After the Military Challenge, meet the same interest, projection, and default requirements at **24 consecutive monthly checks** and retain at least one opening grant. A failed check or loss of a held grant resets the streak. The next passing monthly check can start a new streak with the holdings that remain. Recapture does not erase a reset. Check the demonstration before settling on a shared tick.
- **Enforced goal:** Tungning must enforce a native goal that transfers ordinary state territory in Indonesia from the recorded rival to Tungning. **Humiliation** also counts in a direct play between Tungning and the rival if the rival held ordinary land in Indonesia when they became opponents. This gives the country-level demand a southern context and excludes humiliation added to another country’s dispute. A treaty port alone, occupation, a goal benefiting an ally, and white peace do not count. The challenge is optional.
- **Conflict hold:** Whenever Tungning and the rival itself are on opposing sides of a war, save that exact play and rival, whether or not the dispute is due. A play that has not reached war holds only if the two are already opposed in it when the dispute falls due. If there is more than one, use the earliest qualifying play. Freeze the pressure and the demonstration; suspend both actions and cancel pending events. The anniversary and the pressure cap cannot settle the dispute during the hold. Only an enforced goal in the saved play can win during it.
- **End of a hold:** If the saved conflict ends without a qualifying goal, check which side conceded any other goal in it. If only the rival’s side conceded, lower pressure by **24**; if only Tungning’s side conceded, raise it by **24**. A white peace or concessions on both sides change nothing. Goals taken by occupation count only once the peace confirms them. Then hold any other war in which the two are still opposed. Otherwise settle the dispute if the anniversary has passed or pressure has reached 200, and resume it if not: the streak continues from where it stopped, and a running demonstration takes up its cost again. Tariff relief removed by the hold does not return. A play begun after the dispute fell due cannot extend it.

## Outcomes

Apply the matching [Southern Passage aftermath](outcome-modifiers.md#southern-passage) once. A hold allows only enforcement until the saved conflict ends. Then apply the [end-of-hold](#ways-to-secure-the-passage) pressure change and, if the dispute is due, run the checks below without starting a new hold, except for another war already under way and the Dutch play that a refused cession demand opens.

1. **Secure by enforced goal.** Read the irreversible enforcement before reacting to ownership or subject changes from the same settlement. Take the surviving-grant snapshot after those changes. A backdown or separate capitulation can qualify, even if it removes the last grant or the old rival.
2. **End the Dutch play.** If the saved hold is the Dutch play that a refused demand opened, settle it as described in [The cession demand](#the-cession-demand) before checking grants or the rival.
3. **Lose all grants.** If no grant survives and there was no qualifying enforcement, close without ceding anything.
4. **Lose the rival.** If a grant survives, try the Dutch fallback before closing. Continue against a valid fallback if the dispute has not yet fallen due.
5. **Secure by demonstration.** Require a valid rival, a complete streak, and a surviving grant. Enforcement takes priority if both routes qualify together.
6. **Settle by pressure.** When pressure or the anniversary brings the dispute due, or a hold ends on a dispute that is due, read the pressure (frozen during a hold, then moved by its peace) and apply one settlement:

| Pressure | Settlement | Tungning | The Dutch rival |
| --- | --- | --- | --- |
| Below 50 | **The Dutch let the matter drop** | Keeps everything | Loses a little prestige |
| 50–124 | **Dutch terms accepted** | Keeps its land; its West Borneo trade suffers | Its Batavia trade gains |
| 125–199 | **The cession demand** | Cedes one parcel, or refuses | Takes the parcel, presses by force, or humiliates Tungning |
| 200 | **Dutch demands prevail** | Cedes every tracked parcel it still owns | Takes the parcels |

Apply the rival’s effects to the rival recorded at settlement, DEI or Netherlands. Put its trade effect on the rival’s West Java state while the rival owns it; give no local effect if it does not, and remove the effect if the state changes hands. Transfer land only to the current qualifying rival, and recheck each owner before transfer. The opening tributaries, other subjects, and unrelated territory keep their existing status, except for land a Dutch war goal takes natively.

### The cession demand

If Tungning owns no tracked parcel, apply the cession aftermath without transferring land and close. Otherwise, send Tungning the demand for the first tracked parcel it still owns, in the order `x1C7417`, `x2A3D46`, `xE02CB6`. The dispute stays due: pressure stays frozen, and actions, events, and the demonstration stay suspended. Clear any earlier hold that has ended. Allow **30 days**; ceding is the default, and a hidden timer cedes an unanswered demand. On answer, cede the first tracked parcel Tungning still owns; if none is left, apply the cession aftermath without land. If the rival or every grant was lost while the demand was pending, close as the matching outcome instead.

Either answer that costs Tungning standing angers the groups tied to the parcels: the Maritime Houses, the whole Army and Fleet, and Hakka pops, whose kongsi settled West Borneo. Ceding and humiliation raise their radicals by **2%**; losing West Borneo by force raises them by **5%**, as the full concession at 200 does. Defeating the Dutch play does not.

- **Cede:** Transfer the named parcel. Close as **A parcel ceded**.
- **Refuse while protected:** Tungning is protected if its direct overlord is a major or great power (`country_rank >= rank_value:major_power`). The Dutch cannot press the claim against a protected court by force, so they humiliate it instead. Close as **Humiliated by the Dutch**. Tungning keeps its land.
- **Refuse while unprotected:** The rival opens a `dp_conquer_state` play against Tungning, with Tungning’s West Borneo state as the primary goal. The goal covers the whole state, not one parcel, so refusing raises the stakes. Save the play and rival as a hold under the conflict-hold rules. If the rival cannot open the play, treat the refusal as protected. That happens when either side is at war or already initiating or targeted by a play, the two have a truce, Tungning is the rival’s subject, or Tungning owns no ordinary West Borneo state with a tracked parcel. Check the next day that the play exists; if it does not, settle as humiliation.

When the Dutch play ends:

| Result | Condition | Closes as |
| --- | --- | --- |
| Tungning enforces a qualifying goal against the rival in the play | As for the enforced-goal victory | **Secure by enforced goal** |
| Tungning still owns a tracked parcel | The Dutch backed down, made peace without their goal, or lost | **The Dutch demand defeated** |
| Tungning owns no tracked parcel | The Dutch goal was enforced, or the parcels were lost in the war | **West Borneo taken by force**; nothing more is transferred |

Only the two victories (enforcement and demonstration) trigger the [naval discount’s five-year decline](01-mainland-claim.md#opening-effects) if a foothold has not already started it. Both set the success flag and record the opening grants Tungning still holds. The [Zheng mandate](05-constitutional-settlement.md#zheng-dynasty) checks whether Tungning currently keeps any of those grants; an enforced-goal victory without a surviving grant still gets its aftermath but gives no mandate progress. Settlements give no mandate progress, including a defeated Dutch demand; a court that wants the mandate from that war must enforce its own goal. After closure, surviving holdings become eligible for the [Southern Compact](07-reunification-of-china.md#the-home-and-southern-settlements).

## Implementation order

1. **Opening and bar.** Record grant provenance in `common/scripted_effects/fh_tungning_setup.txt:128` and `common/scripted_effects/fh_tungning_diplomacy.txt:170`; start from the hidden retry in `events/fh_tungning_events.txt:89`. Use `fh_is_tungning_founder` (`common/scripted_triggers/fh_mainland_claim.txt:1`), nontransferable native journal outcomes, and one scripted bar with localized, phase-gated monthly factors (`common/scripted_progress_bars/fh_mainland_claim.txt:1`). Schedule the guarded tenth anniversary as journal 02 does (`common/scripted_effects/fh_court_faith.txt:2`). Do not infer opening grants for old saves from present ownership.
2. **Actions and events.** Add `fh_southern_passage` scripted buttons, triggers, modifiers, on-actions, events, and localization alongside the corresponding journal 01/02 files. Reconcile the current phase before any action or response; apply pressure through one effect that checks the endpoints. Reuse the Army and Fleet stance checks (`common/scripted_triggers/fh_mainland_court.txt:1`) and the event guards (`common/scripted_effects/fh_court_faith.txt:299`). Check grant losses on ownership and subject changes, with monthly reconciliation as a backstop. Use state owner and creation hooks to strip West Borneo effects from ineligible states.
3. **Conflict and settlement.** Save the rival and play scope while they are opponents. Use native goal hooks to read the precise goal type and target before transfers. Confirm permanent enforcement with vanilla `on_wargoal_enforced` (`common/on_actions/00_code_on_actions.txt:3736` in vanilla). Match temporarily executed goals by their exact scope when permanent enforcement is later confirmed. Use play end and backdown hooks to reconcile holds. Defer loss, fallback, and concessions while enforcement and transfers from the same settlement are pending, even if the wider war continues. Use one guarded resolution effect, one effect that picks the settlement from the pressure, and vanilla `transfer_province` for the fixed parcels. Send the cession demand as a 30-day event with a pending-answer state that blocks reconciliation from settling twice, and a hidden timer that cedes an unanswered demand. Open the Dutch play from the rival’s scope with vanilla `create_diplomatic_play`, `target_country`, and `target_state` (`events/soi_events/00_ep1_kazakh_events.txt:275` in vanilla), then save it as the hold, both directly and from `on_diplomatic_play_started`. Use a static modifier for the humiliation (−20% prestige, as vanilla’s `modifier_humiliated_by_austria`, for the native 60 months), not a scripted humiliation pact: the pact breaks once a forced duration it was never given runs out. Record the result before applying aftermath, clear the opening and preparation effects, and show the actual transfer and aftermath in the recap.
4. **Zheng mandate.** Before closing a victory, write `fh_southern_passage_secured` and only the applicable `fh_southern_passage_secured_{stg,sel,blg,x1c7417,x2a3d46,xe02cb6}` flags. The consumer already exists at `common/scripted_triggers/fh_constitutional_mandates.txt:137`. Keep the snapshot fixed after closure.
5. **AI.** Prefer tariff relief when it can move pressure toward a better settlement and its revenue cost is manageable. Challenge only if the fleet clears both thresholds, at least 24 checks remain before the tenth anniversary, and the treasury can sustain the cost. A governing southern-expedition leader favors the challenge and a viable native play; a mainland-first leader favors keeping ships available during mainland mobilization. Use local action weights and native war eligibility; leave journal 01’s mobilization strategy in control. Qing tributary status can limit a play; it does not end the journal or block a demonstration. On the cession demand, the AI refuses when protected. When unprotected, it refuses only if its army projection is at least the rival’s and its fleet at least matches the squadron; otherwise it cedes.

## Static checks and limits

- Use journal 01’s **±2 approval**, **+10% goods costs**, and **+10% local trade advantage** as the short-term benchmarks (`common/static_modifiers/fh_mainland_court.txt:1`). With the full **−50%** naval supplier discount, the demonstration leaves **−30%** naval goods costs, or **−20%** with escorts. After the discount expires, those costs are **+20%** and **+30%**, respectively. Check **+10 prestige and local +10% trade advantage for four years** for a demonstration; **+15 and local +15% for six years** for enforcement. Allow **+5** for accommodation or loss of the rival, **+10** for defeating a Dutch demand, **−5** and local −20% for Dutch terms, **−20% prestige** for humiliation, **−10** with one parcel, and **−10** with every parcel. Cessions and humiliation also raise radicals among the Maritime Houses, the Army and Fleet, and Hakka pops. The Dutch side mirrors them: −5 and −10 prestige when the Dutch back down, local +20% for terms, and +10 prestige for humiliation. Trace tariff relief under each eligible law, after a law or market change, and with no duties selected.
- Trace a failed setup grant, loss and recapture of one parcel, a court changing overlord, loss of all grants, the Dutch fallback, a stale event response, and a change of tag. Check that a foreign state inherits no local effect and that a lost aftermath companion cannot restart on recapture.
- Trace a war that starts and ends before the dispute is due, one that outlasts the anniversary, a hold ending with only a Dutch concession and with only a Tungning concession at 30, 110, and 180 pressure, concessions on both sides, and a second war still under way when the first ends. Trace a successful 24th check at the deadline, a hold ending in white peace, a rival backdown, simultaneous enforcement and loss of the last grant or rival, a goal benefitting an ally, and an unrelated play started after the hold. Check the typed goal hooks and exact goal ID against the installed scripts and standalone checks. Temporary occupation cannot award victory unless the exact goal later becomes permanent.
- Trace each settlement threshold at exactly 49/50, 124/125, and 199/200; a hold that freezes pressure in each band; a demand whose named parcel is lost before the answer; a demand that expires; refusal under a major-power overlord, a minor-power overlord, and no overlord; a rival at war or under truce when Tungning refuses; the Dutch play ending in backdown, white peace, Dutch enforcement, and Tungning enforcement; the Dutch Batavia effect after West Java changes hands; subject-only cessions; one award per closure across reloads, and the mandate check after losing a grant secured at victory. Run `git diff --check` and standalone Tiger after scripting. Follow [AGENTS.md](../../AGENTS.md) for static validation.

Apart from the DEI’s five extra frigates and five extra troopships, this plan leaves starting forces, other journal rules, existing treaty terms, and native diplomatic play rules unchanged. The only play it creates is the Dutch play after a refused demand.
