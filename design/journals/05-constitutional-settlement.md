# Who Shall Rule the Eastern Sea?

The Zheng once issued orders in the name of Great Ming while keeping the seals in their own hands. Once the mainland claim is settled, the court must decide whose authority the new charter will name. A republic speaks through its assembly. A restoration puts a Zhu on the throne and a Zheng at the head of the cabinet. If the Zheng keep the throne, they claim the mandate in their own right.

## Opening

- **Entry:** `fh_je_constitutional_settlement`.
- **Requires:** Reassertion or final renunciation, including abandonment at the Taiping fork. Open immediately on settlement, independently of mobilization. A pending Qing offer or unanswered fork does not settle the claim.
- **Display:** Show each mandate’s points, target and signed monthly change on its bar. Hover the rate for active influences. After final renunciation, show the Ming bar at zero and explain the permanent lock.
- **Subjects:** The Republic and Zheng routes are available to a Qing tributary. A constitutional change does not end the relationship or remove other subject restrictions.
- **Opening effect:** The rival mandates give Tungning **−5 base legitimacy** while the debate is open. Remove the penalty on ratification, before checking the follow-up’s legitimacy requirement.

## Mandates

Each mandate runs from **0 to 400**. Sum monthly drift before applying it. There is no drift cap. Clamp totals after every change. Renunciation alone locks Ming support at zero.

### Republic

- **Starts at:** 0.
- **Monthly drift:** +1 each for governing Intelligentsia and Trade Unions; +1 once for a Radical or Reformer leading either governing group. Wealth Voting +1, Census +2, Universal or Labour Suffrage +3, Autocracy −1. Censorship −1, Right of Assembly +1, Protected Speech +2. Guaranteed Liberties adds +2 separately. Official Protestantism +1, Confucianism −1. Legitimacy below 50 +1; Royalist or Traditionalist ruler −1.
- **Action:** **Convene a Civic Congress** with optional backing from the governing School of Practical Learning or Trade Unions. The scholars make a case for examinations and public schools under an elected government. The Ming Estates take the approval penalty.

### Ming restoration

- **Starts at:** 30 after reassertion; locked at zero after renunciation.
- **Monthly drift:** +1 each for governing Ming Estates and Ritual Academies; +1 if a Traditionalist or Royalist leads a governing group and −1 while Tungning is a subject. Add only the highest mainland tier:

| Mainland reach | Ming mandate each month |
| --- | ---: |
| One fully owned mainland core | +1 |
| Two fully owned mainland cores | +2 |
| Four fully owned mainland cores | +3 |
| Nanjing | +4 |
| Beijing | +5 |
| Both imperial capitals | +6 |

While campaigning after reassertion, taking Beijing (+30), Nanjing (+20), and holding both together (+40) each give a separate choice between Ming and Zheng support. Each fires once, including on refresh of an older campaign. Retaking a lost seat cannot repeat the award.

Count all regions of the [reunification core](07-reunification-of-china.md#opening-and-progress), even without a southeastern foothold. Use the same direct ownership and treaty-port rules. Chartered subjects and occupations do not count. The court loses **8 points each month** it does not directly hold ordinary Taiwan under the same ownership rule or Taiwan is under enemy occupation. The Taiwan penalty applies even at maximum mainland reach.

- **While the faith debate is active:** Add +1 if the ancestral side leads the bar and has nominated Confucianism; subtract 1 if the Christian side leads with a Christian nomination and the Catholic Missions are in government. During the settlement audience, use the frozen bar and nominations until the court acts. A tie, no leading nomination, or an interrupted debate gives no drift. This measures support for the rites in the proposed constitution; it changes neither official faith nor Devout identity.
- **After the faith debate:** Add +2 under a settled Confucian court or +1 under a settled Mahayana court. Under a settled Catholic or Protestant court, subtract 1 only if State Religion is in force; a church settlement under Freedom of Conscience or Total Separation has no penalty. If a later native law changes the official religion away from the settled faith, stop using that outcome’s drift. No faith can block restoration.
- **Action:** **Invite the Zhu Court** with optional backing from the governing Ming Estates, or the governing Devout while they are the Ritual Academies. The invitation promises to recognize the estates, titles, and public rites of the Zhu court. The Maritime Houses take the approval penalty.
- **Requires for ratification only:** Independence, direct and unoccupied Taiwan, and a current [mainland foothold](01-mainland-claim.md#mainland-foothold). An open reconquest journal by itself does not qualify.
- **Invitation:** Campaign immediately after reassertion. Support can reach 400 while ratification is blocked.

### Zheng dynasty

- **Starts at:** 60.
- **Monthly drift:** +1 under Monarchy with legitimacy of at least 60; +1 while the Armed Forces are in government; +1 at 90 legitimacy or above. Legitimacy below 50 costs 1, below 25 costs 2 instead. A non-Zheng monarch costs 1; loss or occupation of Taiwan costs 4.
- **The southern mandate:** Add **+1 per month** after successfully securing [The Southern Passage](03-dutch-east-indies.md#outcomes), while Tungning still holds any recorded southern grant from that settlement. Add another **+1** while the Philippines is under Tungning: either Manila is held by directly subject `PHI`, or Tungning directly owns [Manila and Cebu](04-philippines.md#settlements). An independent ally does not count. This check can credit native diplomacy or conquest after the window closes. The two bonuses stack, disappear separately on loss, and never require a faith or mainland foothold. Opening holdings alone do not count as securing the passage.
- **Action:** **Petition for a Zheng Mandate** with optional backing from the governing Army and Fleet or Ming Estates. Either officer wing can back the Zheng dynasty. The School of Practical Learning takes the approval penalty.

## Endorsements

All three actions share a three-month cooldown. Add 20 to the chosen mandate and subtract 8 from each rival. A governing sponsor adds 5 more and receives +2 approval for six months. Without a sponsor, pay 5% Authority for three months. The named opponent takes −2 approval for six months either way. If both possible supporters qualify, use the first listed. Record the last explicit endorsement.

## Court events

Each quarter, roll a 35% chance to draw one eligible petition. Petitions share a six-month cooldown. Backing a petition adds 10 to its mandate and gives the petitioning group +1 approval at a cost of 5% national Authority for six months; rejecting it subtracts 10 and gives that group −2 approval for six months. Neither option counts as an endorsement. Recheck eligibility before applying either choice.

| Petition | Eligible while | Approval group |
| --- | --- | --- |
| Civic delegates | Census Voting, Universal or Labour Suffrage | Intelligentsia |
| Zhu envoys | Tungning reasserted, is independent, and holds both Taiwan and a foothold under the invitation rules | Ming Estates |
| Zheng officers | Army and Fleet in government | Army and Fleet |
| Petition from the southern ports | Either southern mandate condition is active | Maritime Houses |

## Ratification

- **Threshold:** Prompt automatically at 400 when eligible, including on regaining missing requirements. Present every eligible choice if multiple mandates qualify. Deferral silences repeat prompts while eligibility lasts; manual ratification remains available.
- **Republican victory:** Presidential, Parliamentary and Council Republic lock the result immediately. Freeze the debate and skip deferral. Require Democracy, compatible subject status and laws; if blocked, show the requirements and resume automatically. An ordinary 400-point Republic also needs a legal transition.
- **Recommendation:** Prefer a ready endorsement, then Zheng, Republic, Ming. The AI weighs laws, holdings and government, preferring negotiation unless the winner leads both rivals by at least 50.
- **Terms:** Apply the [ratification aftermath](outcome-modifiers.md#constitutional-debate) once and open the corresponding follow-up.

| Mandate | Negotiation (Prestige) | Declaration (Authority) |
| --- | --- | --- |
| Republic | The assembly chooses a Zheng President under Parliamentary Republic. | The first Zheng President holds executive power under Presidential Republic. |
| Ming | The Zheng choose a Zhu prince who shares the outgoing Zheng ruler’s interest group and ideology. | The ancestral injunctions reserve the throne to the Zhu. |
| Zheng | The Prince of Ningjing or Zhu envoys yield the claim by *shànràng*. Guarantee their title, estates and rites in the deed. After renunciation the deed concerns Tungning alone. | Heaven has withdrawn its favour from the Ming. No abdication is needed. |

For either republican choice enact the indicated law immediately, even if already a republic. Keep eligible voting laws, adopting Wealth Voting if needed, including when leaving Labour Suffrage. Seat the adult Zheng ruler, then an adult Zheng heir, otherwise an adult cadet. Normal elections and parliamentary turnover resume thereafter.

Either Ming choice adopts the existing Ming empire tag (`MIG`), seats the chosen Zhu monarch immediately, restores Monarchy and replaces surviving Port and Village Registers with Mandate of Heaven. Keep compatible voting laws; otherwise introduce Landed Voting if Democracy is researched and Command Economy is absent. The six-month test governs the cabinet and charter.

## Follow-up journals

For each route, maintain the listed ongoing requirements for six consecutive months. Reset the streak when any of them fails. Recheck eligibility before recording completion. Each follow-up uses its own aftermath; the ratification tone does not change its requirements or effects.

### The Taiwan Convention — Republic

- **Requires:** Parliamentary, Presidential or Council Republic.
- **Requires:** Wealth Voting, Census Voting, Universal or Labour Suffrage.
- **Requires:** Legitimacy of at least 60.
- **Effects:** Display **Republic of Tungning** while a valid republican law is active. Apply [The Taiwan Convention’s aftermath](outcome-modifiers.md#the-taiwan-convention) on completion.
- **Continuity:** Keep the same playable country, subjects, treaties, religion, and surviving claims.

### The Southern Court Reborn — Ming restoration

- **Requires:** Independence, Monarchy, a voting law (Landed Voting, Wealth Voting, Census Voting, or Universal Suffrage), directly held and unoccupied Taiwan, the current mainland foothold, and legitimacy of at least 60. If voting was blocked at ratification, enact it through ordinary law play. The stronger eligible group between the Ming Estates and Maritime Houses must be in government. Compare their current clout if both are non-marginalized; break a tie for the Ming Estates. If one is marginalized use the other, and if neither qualifies the cabinet cannot be formed.
- **If a requirement is lost:** Pause the follow-up and reset the streak. Show which group must enter government and update that requirement if clout changes. Recheck the coalition, laws, territory, and both officeholders before completion.
- **A Zhu crown:** Show two distinct candidates before ratification. The Zheng nominate ten-year-old Zhu Yunheng, who shares his Zheng patron’s interest group and ideology. His patron governs as regent until the prince comes of age. Under the native regency the prince occupies the heir slot; no successor of his own is appointed. The imperial household prefers the living, local Prince Zhu Yucheng (`fh_tungning_ming_claimant`), otherwise another adult Zhu or a cadet. Both candidates adopt the current state faith before the audience and reaffirm it at accession. The household nominee takes a Zhu heir. Neither nominee serves as the other’s heir. Mark the Zhu dynasty for native inheritance.
- **The Zheng household:** On either Ming settlement, the Zheng patron becomes the family magnate. At his death the former Zheng heir has precedence if alive, local and adult, then the eldest eligible adult Zheng. If none remains, generate a Min cadet of the late magnate’s faith. This passes the family position, not the regency, the cabinet office or specific holdings.
- **A Zheng cabinet:** One week after ratification, refresh party support and check the Zheng patron’s original interest group. If it is in opposition, its entire party forms the government; an unaffiliated group joins the existing cabinet. Leave a group already in government in place. Under the compact the regent and First Minister are separate people. If the adult Zhu succeeds instead, the Zheng incumbent takes leadership of his own group before the handover. Use that adult Zheng as **First Minister** if still eligible after the handover; otherwise choose a living adult Zheng in Tungning (prefer the outgoing Zheng heir if eligible) or create one cadet. Record the dynastic office separately from the native ruler. Assign the First Minister to the stronger bloc as its actual interest group leader. The other Zheng branch can still join the coalition normally; one character cannot head both groups. Save the outgoing ruler and heir before the transfer. Choose the fallback when the cabinet is formed, without repeating the enthronement. The compact applies only to the first emperor. The proclamation preserves the imperial household nominee’s politics.
- **The rites:** A settled Confucian court can present the ancestral rites as public ceremonies. Mahayana delegates can attend under their own patronage. Under Christianity the Zhu can keep them as dynastic ceremonies without requiring church participation. If faith is undecided, defer that description to the faith settlement; the rites do not convert the court, monarch, or cabinet.
- **Once the charter takes effect:** Keep the Ming tag and its existing territorial names. Apply [The Southern Court Reborn’s aftermath](outcome-modifiers.md#the-southern-court-reborn) on completion. Use a persistent constitutional decision and status text to represent the Zheng First Minister as head of government; use vanilla ruler, government composition, and votes for actual authority. If the minister dies, leaves the country, loses the group leadership, or his bloc leaves government, mark the office vacant. Allow a new appointment only when the more powerful eligible bloc, measured as at the founding, is in government. Replacing a vacant minister costs 5 base legitimacy for six months after a successful appointment. This refreshes on another replacement; the founding cabinet is exempt. Do not reshuffle a serving minister on a routine clout change. If the laws or crown cease to qualify, suspend appointments without repeating the enthronement or reward. Territorial loss after the settlement does not automatically dethrone the Zhu. No land transfers; the [capital audiences](07-reunification-of-china.md#where-the-government-sits) decide where the court sits.

### A Mandate of Our Own — Zheng dynasty

- **Requires:** Monarchy and Appointed or Elected Bureaucrats.
- **Requires:** At least three Government Administration levels in Tungning’s Taiwan and legitimacy of at least 60.
- **Succession:** Confirm the crown with a living Zheng monarch. If there is a Zheng heir but another monarch reigns, wait for succession. If there is no eligible Zheng heir, offer a fictional Zheng cadet once without removing the incumbent.
- **Effects:** Display **Kingdom of Tungning** and apply [A Mandate of Our Own’s aftermath](outcome-modifiers.md#a-mandate-of-our-own) on completion.
- **Limits:** Grant no mainland claims and leave the Ming lock in place.

## Static checks

- Verify both opening routes, including a pending Qing offer and concurrent mobilization. Check the permanent Ming lock, full support before eligibility, and deferral. Verify forced republican victory, legal blockers and first presidential succession.
- Verify simultaneous thresholds, falling below the threshold before ratification, and all three follow-ups. Check that losing a requirement resets the streak and that rewards apply once.
- Trace the Ming tiers with a treaty-port enclave, a chartered inland region, and loss or occupation of Taiwan. Trace competing faith nominations, each settled faith, a suspended debate, and a later law change. No nomination can alter the official religion or Devout.
- Verify Southern Passage success with a retained or lost grant, direct and subject rule over Manila, loss of Cebu or Manila, and a Philippine campaign after the original window. Neither southern bonus completes the Zheng follow-up on its own.
- Test both Zheng blocs as stronger, an equal-clout tie, the stronger group outside government, absence of the original candidates, a Zheng heir at restoration, and later cabinet vacancy. Confirm the Zhu native ruler and Zheng group leader are distinct and that a Zhu succeeds normally. Check law or dynasty changes without a second reward.
- Key cosmetic names to the outcome and current governing law. Keep the `TWG` tag and preserve existing treaties, religion, and unrelated laws on all routes.
- Vanilla references: `common/journal_entries/01_french_monarchism.txt`, `common/laws/00_governance_principles.txt`, and `common/dynamic_country_names/00_dynamic_country_names.txt`.
