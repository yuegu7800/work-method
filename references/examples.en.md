# Work Method examples

## Office work

> The chair said, “I'll ask Zhou whether they can help with testing.” Give me a reminder to follow up before our next meeting.

For a personal reminder, write “Ask the chair before the meeting whether Zhou will join testing.” If the table will assign team responsibilities, compare each owner's commitment with the source. The chair agreed to ask. Zhou's participation and the deadline for asking are both open. The user's reminder date belongs in the personal reminder.

## Research

> Group A volunteered for writing training. Those who finished said they felt more confident. Group B used random assignment, and the trained class earned higher anonymous writing scores. Can I say the training works for all writers?

A single chat can check these summaries. Group A measured confidence among completers. For group B the report can say “The trained class received higher anonymous scores in this comparison.” Broader or longer-term claims need further evidence. With two full papers, assign one paper to each reader. Ask for population, comparison, outcome, and page numbers. The coordinator checks whether the outcomes can be combined.

## Writing

> Is the sister's sacrifice also a form of control? Write two candidate scenes in which she receives a letter meant for her brother.

In one scene she turns the opportunity down on his behalf before telling him at dinner. In the other, she puts the letter on the table and says he can choose, then clears away the second place setting. The challenger checks whether the distinction survives when explanations of motive are removed. The integrator returns both scenes for the author to read side by side. The author can choose one or keep both.

## Development in NovelOS

Three characters took turns in an author's discussion room. During development, two persistent chats handled implementation and review. The role chats and the product's visible count sometimes disagreed.

| Round | Review question | Implementation result |
|---|---|---|
| 34 | The fifth reply had finished in the challenger's chat, but the room showed four. Could the product verify it against its original send and count it once? | 151 targeted tests passed. The isolated environment recovered the fifth reply. The live room still showed four, so the handoff identified the exact outstanding check. |
| 35 | After the broader checks, use the updated product to reconcile the fifth reply in the original room. | The fifth reply was counted without a resend. The sixth was then sent, but the room could not confirm its origin. The implementer retained the original record for review. |
| 36 | The sixth reply existed in full and its original batch had closed. Could the room recover the count while preserving that batch and send? | The sixth reply was counted in its original batch. After the author supplied a counterexample, each character answered once more. The two batches contained nine replies with no resends. |

A manual check of the ninth reply returned HTTP 409. A subsequent normal read counted that same attempt. The nine replies met the acceptance criterion. The cause of the manual error remained open. The handoff for the sixth reply gave both chats a concrete test: the original room should count it exactly once, with zero new sends during reconciliation.

## Resume a quote

> The client approved the layout of v2. Two findings about v1 have arrived. Quantity should be four and shipping is missing. V2 already shows four units at 50 yuan each, subtotal 200 yuan. The order specifies 20 yuan shipping. Complete the revision.

Close the quantity finding, retain the approved layout, and show goods at 200 yuan, shipping at 20 yuan, and a total of 220 yuan. Record the amounts as checked against the order and the layout as confirmed by the client.
