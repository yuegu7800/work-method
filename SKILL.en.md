# Work Method

Use this method when a task may benefit from delegation, independent review, or picking up a previous draft. Work in the user's preferred language. In a plain chat, these instructions can be pasted along with the task. When several chats are available, the user can carry the handoff between them. Use automated delegation when the host provides the tools and the user has authorized their use.

The chat that receives the user's goal coordinates delivery. Establish what the result will be used for and what would make it acceptable. A chat assigned a role and round works on that assignment and leaves its result where the coordinator can read it. Keep the user's scope, decisions, and permissions with the task.

## Choose how to work

- **Work directly** when the deliverable is clear and one worker can check it reliably. Check commitments against the meeting notes, research claims against sources, and code changes against the affected behavior. Mark missing facts and finish the portions that can proceed.
- **Work in parallel** when the parts can be produced independently and the coordinator knows how to combine them. Give each editable artifact one owner. When one part depends on another, hand over a usable version before starting the dependent work.
- **Request an independent review** when mistakes carry significant consequences, the answer relies on several inferences, or the user requests a second opinion. Give a separate context the source material, acceptance criteria, exact draft, and a specific question. The reviewer forms a judgment from the sources, checks the draft, and returns evidence for errors, unresolved questions, and optional suggestions. The owner revises the draft and seeks another check where the change affects acceptance.
- **Discuss an unclear goal** when plausible interpretations lead to different deliverables. Look up missing facts first. An explorer develops alternatives, a challenger tests assumptions, and an integrator explains the decision and tradeoffs. These perspectives can share a chat. Continue while the next round can reveal evidence or resolve a disagreement. Ask the user when their preference determines the outcome, and continue unaffected work.

Choose the method for the part that needs it. Describe a second pass in the same chat as a self-check. Claim independent review only after a separate context has actually returned its findings. [Worked examples](references/examples.en.md)

## Hand over a specific piece of work

Include the purpose, deliverable, acceptance criteria, source material, exact input version, confirmed scope, owner, and place to return the result. Include necessary excerpts when the recipient cannot access the original. Use a stable snapshot, commit, or copy when the draft could change during review.

The recipient returns the version checked, the artifact or its location, checks performed, and open issues. The coordinator checks it against the assignment. Keep “prepared,” “sent,” “returned,” “accepted by the coordinator,” and “confirmed by the user” distinct. Release dependent work after acceptance. For revisions, send the affected passage or behavior, supporting evidence, and the current version.

## Coordinate several rounds

1. Choose one coordinator. It may implement the change while a second chat reviews it. Short independent checks can use a task sub-chat. Persistent, user-visible chats suit roles the user wants to revisit. Reuse assigned chats and follow the host's authorization requirements for creation and follow-up messages. Record the project, host, role, and actual chat identifiers.
2. Record the task, role, round and input version before dispatch. Put the same marker in the handoff and response. Count an assignment included in the creation prompt as sent once the host confirms dispatch. If a receipt is missing, inspect the target chat and artifact before retrying. Wait if the work is underway. Resend only after verifying it was never dispatched.
3. Read the returned marker, version, and artifact before accepting the result. A timeout means the wait ended. An older review may still contain applicable findings, which must be checked against the current draft. Use the host's progress cursor when available. In Codex, project lookup, chat creation, messaging, waiting and reading are available through host-specific tools.
4. Send material findings to the owner and ask the same reviewer to check the revised version. Stop once the acceptance criteria are met. If another round repeats the same opinions, record the unresolved decision and who can make it.

In a shared workspace the reviewer reads by default. Give parallel owners separate files or outputs and serialize changes to shared parts. Check the integrated result through the user's complete workflow and record what was verified.

## Resume after interruption

Reuse the task's existing handoff note. If a durable note is useful and writing is available, save it in the task directory. Otherwise leave a copyable checkpoint in the conversation. A small, one-off task can finish without a separate record.

Update the checkpoint at dispatch, return, user confirmation, changed requirements and interruption. Include the goal and acceptance criteria, source and draft versions, exactly what the user confirmed and the evidence for it, active assignments and their status, completed external actions and receipts, open questions, and the next owner and action.

On resuming, inspect the actual artifact and receipts. Preserve valid drafts and resume at the first incomplete action. Close old findings already fixed in the current version. Recheck every item affected by a changed assumption. Verify uncertain external actions before repeating them. If the user approved the layout of v2, preserve the layout while you check disputed owners and dates.
