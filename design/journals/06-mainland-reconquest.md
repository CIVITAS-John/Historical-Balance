# The Return to the Mainland

A fleet can take a port. To govern the counties behind it, the court needs clerks who know whose names have gone missing from the rolls, who still holds the deeds, and which fields can pay the tax. The first mainland administration begins with those registers.

This journal is about establishing a mainland administration. Directly own all land except treaty-port enclaves in **one** [coastal core region or Nanjing](01-mainland-claim.md#mainland-foothold), clear any enemy occupation, and use **Incorporate State**. At **50% incorporation**, the foothold registers automatically. [The Reunification of China](07-reunification-of-china.md#opening-and-progress) opens separately when Tungning reasserts its mainland claim.

## Opening

- **Reassert:** The journal opens even without a foothold, including after reassertion at the [Taiping fork](08-taiping-rebellion.md#the-last-chance).
- **Gain a foothold:** Direct ownership under the [mainland claim rules](01-mainland-claim.md#mainland-foothold) also opens the journal. If the claim is unsettled, first record reassertion. If the Taiping choice is already pending, record the foothold but wait for the court to reassert.
- **After renunciation:** A foothold can still open the journal without starting mobilization, reviving Ming restoration, or altering a Qing treaty. Permanent abandonment at the Taiping fork closes this route.

## Mobilization after reassertion

Opening a separate front with **Fight Qing** or **Fight Taiping** starts mobilization on the first launch. Ordinary Return State demands do not. Mobilization lasts up to **three years**. Army and fleet formations regain Organization **25% faster**, but Investment Pool contribution efficiency falls **50%** for each profession, leaving less money for private construction. For the same period, the Ming Estates gain **+3 Approval** and the Maritime Houses lose **3 Approval**. The Army and Fleet gain **+3** under a mainland-first leader, lose **2** under a southern-expedition leader, and otherwise see no change. Use the officer stance when mobilization starts.

- **When it ends:** Mobilization ends after three years or when Tungning’s first war against Qing or its successor central government ends, whichever comes first. Count wars already underway at mobilization. If Tungning reasserts at the Taiping fork during the rebellion, mobilization also ends if the rebellion ends first. Reasserting after the rebellion ends starts ordinary mobilization.
- **A War Never Fought:** If Tungning neither fights a qualifying war nor delivers aid under its Taiping pact during fork mobilization, it loses **5 Base Legitimacy for one year**. The Army and Fleet also lose **3 Approval for that year** if their leader is mainland-first when mobilization ends. An ongoing war counts; a backdown or a pact without delivery does not.
- **The Failed Crossing:** Losing the first tracked war costs **10 Base Legitimacy for one year**, even if mobilization ended while the war was still going.
- **Constitutional debate:** The [debate](05-constitutional-settlement.md#opening) opens at reassertion, independently of mobilization.

## The Provinces of the Ming

On the first weekly reunification review after vanilla sets `china_shatters`, issue outstanding claims on all 26 Ming formation regions (the reunification core less Manchuria). Skip complete direct holdings and existing claims. Each surviving central government, Taiping, rival Ming, warlord or provincial government loses 10 relations once. An active journal opened after the breakup also qualifies.

Use ordinary Return State demands at normal cost. The breakup grants no special access to Unify China. The [civil war fronts](08-taiping-rebellion.md#join-the-civil-war) remain separate.

## Consolidate the foothold

Only a region where Tungning directly owns **all ordinary land** and none of that land is under enemy occupation can fill the bar. Actual treaty ports do not have to be recovered. For example, Macao can remain foreign while it is a treaty port. If it becomes ordinary foreign land again, it counts as missing. Owning only a treaty port or relying on a subject to hold part of a region is not enough.

The bar tracks the eligible region with the most **incorporation progress**. An incorporated state counts as complete. Show the leader and what is blocking each of the eleven regions: missing land and its owners, occupation, or an unstarted project. Point to where to start a project or use a decree. Losing an eligible region can lower the bar, but the journal stays open and does not reset incorporation projects.

At **50%**, registration is automatic. If the **Port and Village Registers** are active, their extra conscription ends permanently and their **+10 Acceptance in homelands** remains. Registration grants no land, instant incorporation, timed bonus, or radical change. Losing the foothold later does not undo registration. The coastal recovery play remains available when legal.

## Mainland integration

Use ordinary **Incorporate State** projects at normal speed and Bureaucracy cost. The founding Tungning government can issue special decrees in unincorporated [mainland core](07-reunification-of-china.md#opening-and-progress) states, including partial holdings but excluding treaty ports. These policies follow tag changes. A pending Taiping choice suspends them; abandonment ends them.

### State decrees

Set these policies in the usual state decree interface. Each uses **100 base Authority**, adjusted by Power Rank, while assigned. Each state can run one of these three policies at a time; remove the old one to switch. A project can progress without any decree.

| Decree | What it does in this state | What you give up |
| --- | --- | --- |
| **Keep the County Magistrates** | **+50%** of local Government Administration’s staffed base Bureaucracy and **25% fewer** new radicals from political movements. | **−50% incorporation speed**. |
| **Send Taiwan Commissioners** | **+2% incorporation speed** per Government Administration building level, uncapped. | Political movements create **25% more** new radicals. |
| **Open Public Relief Offices** | **+5% Food Security**. While unoccupied at 25% or higher Turmoil, reduce each Pop’s radical share by up to 0.5 percentage points monthly. | **−100% Tax Collection**, even when radical removal is inactive. No direct speed bonus. |

Commissioners count every built level each month, regardless of staffing or Turmoil. Twelve levels give +24%; thirty give +60%. Magistrates use staffed levels only for their Bureaucracy bonus. Occupation stops Relief from removing radicals.

## Implementation and static checks

1. Refresh Commissioners and Magistrates’ Bureaucracy monthly with a 35-day expiry. Clear decrees when the state changes owner or finishes incorporation. Apply the Magistrates’ speed penalty directly on the decree.
2. For `fh_je_mainland_foothold`, use [automatic registration](../../common/journal_entries/fh_return_to_mainland.txt) in place of the old readiness checks and manual audience. Keep the existing claim and ownership checks for opening. Use live ownership, occupation, and native `incorporation_progress` comparisons for completion. Share the direct ownership rule with reunification, but keep the registration flag and incorporation threshold out of its opening check. For display only, break ties in the order listed under [Mainland foothold](01-mainland-claim.md#mainland-foothold). Use native journal goal display (`current_value` and `goal_add_value` calculated to reach the fixed target). If exact numeric access is unavailable, round down in 10-point steps using the same trigger and leave exact progress in the state panel.
3. Preserve `fh_return_to_mainland_completed` and the existing levy retirement effect. Clear legacy pending registrations and readiness streaks without repeating an outcome or guessing which state an older save registered. Show the levy bonus the player is actually losing: the [current amendment](../../common/amendments/fh_law_amendments.txt#L62) grants +50% Conscription Rate; the recap shows the same value.
4. During mobilization, weight AI construction toward barracks and military supplies. For decrees, prioritize the coast and both national seats. Favor relief in severe unrest and remove it below 25%; favor commissioners in calm states with at least eight built levels and magistrates in staffed states with 25% to under 50% Turmoil.

**Static verification.**

- Check zero, inherited, partially staffed and 25+ building levels for each decree. Check switches, the pending Taiping choice, permanent abandonment, tag changes, and a victorious revolution. Verify that effects never stack or pass to a separate successor.
- Trace full and partial ownership, Macao as a treaty port or ordinary foreign land, treaty-port-only and subject holdings, occupation, recapture, state splits and merges, and incorporation completion. Check simultaneous acquisitions, automatic registration of just one region, loss and recovery, and old saves and reloads. The completed entry cannot repeat, and the levies stay off.
- Reassert without owning the southeastern coast: reunification opens independently of foothold registration.
- Trace reassertion, final renunciation, and a pending Qing offer. Check an early Qing war end, war lasting beyond expiry, backdown, defeat, a peace transfer that forces reassertion, and delivered versus unfulfilled Taiping aid. The no-war penalty only applies when Tungning did not follow through; the constitutional debate opens once.
- Check the breakup before and after reassertion, split ownership, overlapping government roles and lost claims after the event. Neither claims nor relation penalties repeat.
- Use standalone Tiger and `git diff --check` after scripting. Vanilla references: `common/decrees/00_decree.txt`, `common/journal_entries/06_morocco_lands_of_anarchy.txt`, `common/on_actions/00_code_on_actions.txt`, `map_data/state_regions/11_east_asia.txt`, and `common/treaty_articles/14_treaty_port.txt`. See the Balkan War button and play in `common/scripted_buttons/00_balkan_wars_buttons.txt` and `common/diplomatic_plays/00_diplomatic_plays.txt`.
- The Algerian Departments use native incorporation overseas (`common/journal_entries/01_algeria.txt`). Leave the playcheck to the user: verify Tungning can start from a single coastal foothold and its AI starts homeland projects. If the native rules block these projects, revisit the clock before adding a bypass. Keep global incorporation, AI, and migration rules unchanged.
