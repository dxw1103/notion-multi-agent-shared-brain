![Notion Agent Brain — Many agents. One shared brain.](docs/images/cover-en.jpg)

# Notion Agent Brain

[Download ZIP](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/notion-multi-agent-shared-brain.zip) · [Interactive demo (中文)](https://dxw1103.github.io/notion-multi-agent-shared-brain/) · [Skill](SKILL.md) · [中文](README.md)

One assistant saves a short handoff in your private Notion workspace. The next reads it by topic.

![Simulated handoff using a fictional photography class](docs/images/demo.gif)

**Simulation in Chinese, using fictional data.** A plans an exercise but cannot confirm a projector. B reads that constraint and opens with a hands-on activity using a cup and a phone. You decide whether to publish.

**Try it in a blank chat** without connecting Notion.

> Take over this fictional photography class. Beginners have a phone and a cup. We decided to photograph the same cup by a window and farther inside. A projector is unconfirmed. Write a two-sentence opening that ends with an observation question. Use no tools.

Check whether the lesson can start without a projector. In a live handoff the next assistant retrieves these constraints from the board.

## Set up

1. Connect an assistant to a private Notion parent page. It needs page and database creation rights for full setup. Connect your second assistant separately. Read access is enough to resume a task.
2. Unzip the download and attach `SKILL.md` to the first chat or paste its contents. The instructions are in Chinese. Use a multilingual assistant and request English output.
3. Send the following prompt with your own details.

> Use the attached skill to set up a shared Notion hub under [private page link] for [A] and [B]. Use English labels and replies. I maintain official records. Keep sensitive details out. Check for existing pages first and wait for my approval before writing.

After approval, expect links to a hub, operating guide, handoff board and optional memory page. Ask A to run a fictional handoff test. Send its test prompt to B, then bring B’s reply back to A to verify the hidden test word. Verify write access separately.

## Daily use

- **Read Notion** (读取 Notion) summarizes the current topic without writing.
- **Write back to Notion** (写回 Notion) saves progress to the matching handoff, checks the result and returns its link.

Spacing and capitalization are flexible. Name the topic in a fresh chat. If the topic is ambiguous, the assistant asks before selecting a record. Update the skill or your saved instructions without rebuilding the board.

Longer prompts still work.

- Tell A “Save our photography lesson progress to the handoff board.”
- Tell B “Read the shared Notion hub and resume the photography lesson. Draft the opening.”

You initiate each handoff. There is no background sync or automatic file sharing. Keep pages private. Sensitivity labels do not enforce permissions.

If this helped, star the repo or [share a sanitized test result](https://github.com/dxw1103/notion-multi-agent-shared-brain/issues/new/choose). Omit private links, personal data and credentials.

[MIT](LICENSE) · [@dxw1103](https://github.com/dxw1103)

[David · 定心丸聊 AI](https://github.com/dxw1103) · [Feedback](https://github.com/dxw1103/notion-multi-agent-shared-brain/issues/new/choose)
