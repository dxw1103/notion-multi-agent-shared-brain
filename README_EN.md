![Switch agents. Keep your context.](docs/images/shared-en.png)

# Notion Agent Brain 2.0

Keep the information, project decisions, preferences and reusable procedures you choose in **your own Notion workspace**. Switch between Grok Bot, Muse, Codex, Claude, WorkBuddy and Doubao without rebuilding your notes. Each assistant needs its own authorized connection. Clients and permissions vary.

[Switch agents in the simulation](https://dxw1103.github.io/notion-multi-agent-shared-brain/) · [Download SKILL.md](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/SKILL.md) · [Import ZIP](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/notion-multi-agent-shared-brain.zip) · [中文](README.md)

## What follows you?

Imagine planning a book club with one assistant and asking another to draft the invitation.

- **Information** — The meeting moved to Sunday at 3 pm.
- **Context** — Invitations can go out, but the venue is still undecided.
- **Memory** — You like casual invitations that lead with the time.
- **Skill** — End each invitation with a separate sign-up line asking which book guests will bring.

Ask the next assistant to read the book club notes and draft a line. “Sunday at 3 pm, come share a book you love! We’ll send the venue once it’s confirmed. Reply with your name and book choice to join.”

![Simulated agent switching with fictional data, in Chinese](docs/images/switch.gif)

The demo uses preset responses and never contacts the six services.

## Start with one prompt

> Read https://raw.githubusercontent.com/dxw1103/notion-multi-agent-shared-brain/v2.0.0/SKILL.md and help me set up a private shared Notion hub. Check what already exists, explain what can be reused in English and wait for approval before writing.

**Basic** uses a guide, a source index and a handoff table. **Standard** adds available Notion Memories and Skills. **Advanced** adds instructions for optional reviews and memory checks. These are project choices. Existing users can reuse their guide and tables.

## Connect once per assistant

1. Create a private test page in Notion. Connect each tool separately and ask it to read the first line. The setup assistant needs permission to create pages and a database.
2. Attach the single file, paste [its contents](SKILL.md) or import the ZIP if supported. Use a multilingual assistant for the Chinese instructions.

> Use the skill to set up one shared hub under [private page link] for [A] and [B]. Use English labels and replies. I maintain official records. Check for existing pages and wait for approval before writing.

3. Give each assistant the generated instructions with the same guide and handoff board links. Add the optional memory link to the guide. To switch, give a new assistant the same authorized entry points and test a read. No second database is needed.

**Write back to Notion** updates the current handoff. **Read Notion** retrieves relevant authorized information, progress and preferences. Name the topic in a new chat. **Review Notion** optionally proposes memory updates for your approval.

## Reuse a workflow and check stale information

[Try the book club skill](examples/book-club-invite.md). Import it in Notion Library → Skills if available, enable it and configure each compatible agent separately. Open a new chat and ask for a draft plus the skill version and source. If native loading is unavailable, give the agent the approved steps manually. Local copies require manual updates.

Ask “Check Notion memories for the book club, report only” to identify possible conflicts, duplicates and outdated information without changing records. Repeated corrections can be tested separately with [Agent Self-Evolving Loop](https://github.com/dxw1103/agent-self-evolving-loop).

[Official references and independent project scope](examples/sources.md) · [Verification exercise in Chinese](examples/verify.md)

The author recorded Notion read/write access in personal setups with Grok Bot, Muse, Codex, WorkBuddy and Doubao. [Notion documents Claude access](https://www.notion.com/help/notion-mcp). This does not establish native skill installation or complete workflow support in every client. [Verification checklist in Chinese](examples/tools.md)

Your workspace holds the shared records. Private chats, provider-specific memories and local files do not transfer automatically. Authorized providers process the information they receive. Revoke unused connections after testing a replacement. Revocation does not erase previously stored copies.

[Feedback without private data](https://github.com/dxw1103/notion-multi-agent-shared-brain/issues/new/choose) · [David](https://github.com/dxw1103) · [MIT](LICENSE)
