# Notion Agent Brain

**Start on your laptop. Pick up the same task with another assistant on your phone.**

![Two assistants sharing a photography lesson through a private notebook](docs/images/device.png)

Your first assistant has planned a photography lesson. A projector is still unconfirmed. When you ask a second assistant for an opening, it can read that detail in Notion and start with a cup and a phone instead of a slide deck.

[Try the simulation in Chinese](https://dxw1103.github.io/notion-multi-agent-shared-brain/) · [Download one file](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/SKILL.md) · [Import ZIP](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/notion-multi-agent-shared-brain.zip) · [中文](README.md)

## Three steps to your first handoff

1. **Check access.** Create a private test page in Notion. Connect both assistants separately. Ask each to read the title and first line from the page link. The first assistant also needs permission to create pages and a database. Keep the page private.
2. **Give your assistant the instructions.** Attach the single file, paste the [full text](SKILL.md), or import the ZIP if supported. The instructions are in Chinese, so use a multilingual assistant. Send this request with your own details.

> Follow the skill to set up a private Notion hub under [page link] for [A] and [B]. Use English labels and replies. I maintain official records. Leave sensitive details out. Check for existing pages first and wait for my approval before writing.

3. **Try a fictional task.** After approval, expect a home page, guide, handoff table and optional memory link. Give both assistants the guide and table links using the personal instructions generated at setup. In a fresh chat you may need to paste them again.

**On your laptop**

> Write back to Notion. Topic is Weekend Photography. Students will photograph the same cup in two places. A projector is unconfirmed. Save this and return the record link.

**On your phone**

> Read Notion for Weekend Photography. What will students photograph? What is still unconfirmed?

If the second assistant mentions the cup and the projector, it retrieved the key details. Verify write access separately. For a stronger test, ask the first assistant to run the skill’s cross-tool test with a fresh check word.

![Simulated handoff in Chinese using fictional data](docs/images/demo.gif)

## Everyday use

- **Read Notion** summarizes progress, open questions and next steps. It does not execute pending tasks.
- **Write back to Notion** updates the same topic, preserves notes and checks the saved record. If the topic is unclear, the assistant asks.
- **Review Notion** is optional. It looks back over seven days and suggests up to three memory changes. You choose what to save. No background schedule is created.

Only the summary and authorized links travel by default. For a short text, specify exactly which passage to include. A file on your laptop remains local unless you share it separately. Do not publish private pages to fix access problems.

## Using another tool?

The author previously recorded Notion read/write access in personal setups with Grok Bot, Codex, Google Antigravity, WorkBuddy, Muse and Doubao. Full v1.3.0 imports and end-to-end handoffs remain unverified for these clients. [Test checklist in Chinese](examples/tools.md)

Upgrading? Refresh your skill and saved instructions, keeping your own links. No need to rebuild the table. For repeated corrections, optionally try [Agent Self-Evolving Loop](https://github.com/dxw1103/agent-self-evolving-loop). These tools do not sync preferences automatically.

[Feedback without private data](https://github.com/dxw1103/notion-multi-agent-shared-brain/issues/new/choose) · [David](https://github.com/dxw1103) · [MIT](LICENSE)
