# Writing in Victoria 3’s voice

Write the event as a moment in the life of a country. **Gameplay first, flavor second.** The player should understand the situation and the political significance of the replies without reading the literary passage. They should be able to enjoy that passage without finding a rule hidden in it.

Before drafting, read a comparable installed vanilla event **and** its English localization. Follow the keys from the script to the words on screen. Check whose country receives it, what has happened before it opens, and what the player still controls. Read the surrounding chain so the same incident does not get introduced three times.

## How vanilla divides the work

| Example to look up | What to borrow |
| --- | --- |
| `warlord_china_events.100` in `events/warlord_china_events.txt` | A short description can carry an enormous political change. The meditation on the fall of an empire belongs to a separate voice. |
| `heavenly.1` and `heavenly.5` | Name the petitioners, what they want, and why we might object. Let a participant make their own case in the flavor. |
| `italian_unification.1` and `.4` in `events/italian_unification.txt` | A national triumph warrants rhetoric. A different political outcome warrants a different description. A speech can be longer than the account of the event. |
| `events/japan_events/ep2_meiji_restoration.txt` and `ryukyu_rivalry_events.txt` | Vary the speaker or passage with the political situation. Name the actual parties. A diplomatic reply can be a short instruction. |
| `je_risorgimento_reason`, `je_meiji_restoration_reason`, `je_warlord_china_reason` | Give the historical struggle a voice of its own. Set the exceptional rule or danger apart where the player can find it again. |

These are precedents, not templates. Borrow the register and division of work. Write original lines for our history.

## The event window

**Title (`.t`).** Name a dispute, institution, place, person or turning point. A phrase like *The Mandate of China* is enough. A striking image works if the description immediately makes its significance clear. No headline formula.

**Description (`desc`, usually `.d`).** Speak from the receiving country's perspective. Use “we” and “our” when they fit. State the development, then the tension it creates. Who wants what? Why now? What would we concede? For a report, say what has already changed. For a triumph, let the country take pride in it. Usually a few sentences suffice; a complicated settlement may need another paragraph.

**Flavor (`flavor`, usually `.f`).** Use the game's separate field. Give us a petition, a line from a sermon, a private exchange, a witness, a verse or a scene. Let a partisan be partial. Give the speaker a reason to notice this particular detail. A scholar may care where his sons sit the examinations; a merchant may care whose magistrate hears an appeal. Allow a sustained scene when the occasion earns it. A routine notice can dispense with flavor altogether.

**Options (`.a`, `.b`, …).** Answer in the voice of the government: an order, a concession, a refusal, a boast. Contrast the commitments, not merely the moods. “We shall swear allegiance under the charter” and “Surrender the seal and accept annexation” must never share a vague “Let the seal be brought.” An acknowledgment may express defiance or regret; it must not imply the player can prevent a completed act.

**Effects and warnings.** Let native effect tooltips show immediate results. Use game terms and verified concept links where the distinction matters. Reserve custom text for what the game cannot convey, such as a delayed penalty, an unusual counting rule, or the extent of a transfer to countries that do not exist yet. Put a deadline for doing nothing in a separate, visible line of the description. A warning buried in one option cannot serve a player who chooses neither.

## A worked example: The Island That Sheltered Us

- **Description:** Since the removal of our government to [capital], the scholars of Taiwan have petitioned for the island to be made a second capital. The merchants of Anping would sooner see it declared a free port.
- **Warning:** State that the settlement is permanent. Give the deadline, the cost of missing it and the date of the next hearing. Share the localization key with the decision.
- **Flavor:** “My father came to Taiwan with a copy of the Classics sewn into his coat. Here he sat the examinations, and here he examined my sons in turn. Must my grandsons now cross the strait to sit them?”
- **Options:** The Second Capital / The Free Port of Taiwan. The two policy names already distinguish the commitments. Their tooltips show the cost in Authority and the tradeoffs in Taiwan.

See `events/fh_reunification_policies.txt` and `localization/english/fh_reunification_policies_l_english.yml` for the actual scope and markup. The bracketed word above is an editorial abbreviation.

## Beyond events

- **Journal entries:** Explain what we are trying to accomplish and why. Give the player a way to act. Put live counts in progress displays, local obstacles on the map, and completion rewards in their outcomes. A returning player should be able to find a decisive exception without rereading the history.
- **Decisions and buttons:** Name the action. Distinguish summoning a debate from enacting a policy. A short rationale can explain why this action is available now.
- **Diplomacy and notifications:** Read both ends of the exchange. Name the other party, the terms and what remains possible after refusal. Recognition, submission and annexation are different acts.
- **Modifiers, requirements and map text:** Prefer familiar game vocabulary. Name the source of a lasting effect. Say what prevents progress and what counts instead. A failed requirement needs no period flourish.

## Revision pass

Read the title, description and replies together without the flavor. Can the player distinguish the choices? Then read the flavor alone. Does it belong to these people, in this place, at this moment? Cut the moral after a good last line. Vary the voices across the chain; every crisis need not pass through the hands of a clerk.

Check each assertion against the trigger and effects. Try the least convenient valid campaign on paper: a republic, a vacant ministry, a subject holding the only southern port, a deadline missed twice. If the facts change, branch the description. If only the speaker changes, branch the flavor. Use names, titles and scopes available in that branch, and read them with sample values. Never invent a war, treaty, officeholder or consequence to make a scene work.
