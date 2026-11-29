# Work Method

[中文](README.md) · [Download the bilingual skill](https://github.com/yuegu7800/work-method/releases/latest/download/work-method.zip) · [English instructions](SKILL.en.md) · [English examples](references/examples.en.md)

Work Method helps a chat decide when to work alone, when to seek an independent review, and how to resume an interrupted task. It includes English and Chinese instructions, four exercises, and a three-round NovelOS case study.

## Try it in a chat

Paste the [English instructions](SKILL.en.md) into a chat with your material, then ask:

> Turn these meeting notes into an action table. For each owner and date, check what the speaker actually committed to. Leave tentative assignments open.

For an independent review, give a second chat the original notes, the draft table, and the question “Does every assigned owner and deadline have support in the notes?” Bring its findings back to the first chat. After an interruption, supply the latest draft and checkpoint so the next chat can tell which findings are still open.

## Install it as a skill

Extract the ZIP and place the entire work-method folder in the host's skills directory. The standard SKILL.md entry directs English requests to the English instructions. In Codex the default installation directory is ~/.codex/skills/ or the skills directory under CODEX_HOME when configured. Start a new chat and invoke $work-method.

Automatic coordination depends on the host's ability and permission to assign work to a separate context, wait, and read the result. Persistent workspace notes also require file access. A chat-only workflow can use a checkpoint copied by the user. Codex is the host in which the workflow has been tested.
