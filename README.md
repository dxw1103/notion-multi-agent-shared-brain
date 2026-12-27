![Agent 随时换，记忆留在自己的 Notion。Grok Bot、Muse、Codex、Claude、WorkBuddy、豆包。](docs/images/shared.png)

# Notion 多 Agent 共享大脑 2.0

**你可以随时换 AI 助手，不必每次都从头介绍自己。** 把想让它们共用的资料、项目进度、长期偏好和做事方法留在自己的 Notion 里。用哪个助手、让它读什么、允许它写到哪里，都由你决定。

**Grok Bot · Muse · Codex · Claude · WorkBuddy · 豆包** 都可以按这套方法分工。每个助手需要单独连接 Notion，能读还是能写，取决于你使用的客户端和账号权限。[查看六款工具的接入方式与验证情况](examples/tools.md)

**[亲手切换六个助手](https://dxw1103.github.io/notion-multi-agent-shared-brain/) · [下载单文件说明书](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/SKILL.md) · [下载 ZIP](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/notion-multi-agent-shared-brain.zip) · [English](README_EN.md)**

## 换了助手，它怎么知道我说过什么？

假设你在筹备一场读书会。你用 Grok Bot 定时间，用 Muse 整理筹备进度，最后想换 Claude 或豆包写邀请。给助手接入同一份资料，并在支持的工具中配置记忆和技能，就能复用下面四样东西。

![共享信息是周日三点，共享上下文是场地还没定，共享记忆是邀请先说时间，共享技能是末尾加报名步骤。](docs/images/model.png)

| 共享什么 | 你留在 Notion 里的内容 | 换个助手有什么用 |
| --- | --- | --- |
| **信息** | 读书会改到周日下午三点 | 不会再沿用周六的旧时间 |
| **上下文** | 已经可以发邀请，但场地还没定 | 知道下一步要做什么，也知道不能编地址 |
| **记忆** | 你确认过，写邀请要先说时间，语气轻松 | 换了写作助手，也能沿用你的表达习惯 |
| **技能** | 读书会邀请的最后一行要写明怎么报名、带什么书 | 换助手也能按相同的步骤交稿 |

给新助手接好资料并启用邀请技能后，试着说 **「读取 Notion，周末读书会。按读书会邀请流程写一版。」**

> 周日下午三点，一起读书吧！地点定了再告诉你，带一本喜欢的书就好。<br>
> 想参加请回复「报名」，再告诉我你想分享的书名。

下次换成 Codex 做报名页，或让 WorkBuddy 整理待办，也可以接着用这些信息。**你可以只用其中两个，也能随时换掉任何一个。**

## 试一试，换个 Agent 会怎样？

[打开互动演示](https://dxw1103.github.io/notion-multi-agent-shared-brain/)，把周六改成周日，选「邀请＋报名回复」，保存后换个助手。再把偏好改成「先问问题」，看看开头变了，报名步骤还在不在。

![模拟在 Grok Bot 中修改时间，换 Claude 读取，再由豆包更新偏好，Muse 接着使用](docs/images/switch.gif)

演示使用虚构数据和预设句子，无需登录。它展示了共享原理，没有调用这六款产品。

## 一句话开始

先在你的 AI 工具里[连接 Notion](https://www.notion.com/help/notion-mcp)。如果助手也能读取公开链接，复制下面这一句。先检查，等你同意才搭建。

```text
请阅读 https://raw.githubusercontent.com/dxw1103/notion-multi-agent-shared-brain/v2.0.0/SKILL.md ，按这份说明书帮我搭建共享大脑。先只读检查现有配置，列出能复用的内容和需要我决定的事项，等我确认。
```

| 选哪种 | 适合谁 | 会用到什么 |
| --- | --- | --- |
| 基础 | 先让两个助手接上同一件事 | 私人资料入口、操作指南、交接板 |
| **标准（推荐）** | 还希望助手沿用你的偏好和做事步骤 | 先检查能否复用 Notion 的 Memories 和 Skills，缺一项也能先用交接板 |
| 进阶 | 资料多了，担心旧信息误导 AI | 增加记忆检查和复盘方法，按需运行，不自动删改 |

这是本项目的三种搭建范围。已有 Notion 官方操作指南或旧版交接板，可以直接复用。**已有用户不用搬家**，更新说明书与个人指令后，先让助手只读检查缺什么。

## 打不开链接？跟着这三步做

**1. 在自己的 Notion 里选一个私人页面。** 选两个常用助手，分别连接同一个 Notion 工作区。让它们各自读出测试页的标题和第一句话。负责搭建的助手还需要能创建页面和表格。另一个助手只读也能接手。

**2. 把说明书发给第一个助手。** [下载 SKILL.md](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/SKILL.md) 当附件发送，或者[复制全文](SKILL.md)。如果工具支持直接导入技能，可用 [ZIP 安装包](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/notion-multi-agent-shared-brain.zip)。一起发给它这段话：

```text
请按说明书，在〈我的私人页面链接〉下搭建共享大脑。
我用〈助手 A〉和〈助手 B〉，由我维护正式资料。
先检查有没有搭过，再告诉我准备建什么，等我确认。
我想共享项目进度和自己确认的偏好，敏感信息只留脱敏摘要。
```

**3. 给其他助手同一份入口。** 搭好后，把生成的[四行指令](templates/custom-instructions.md)填上指南和交接板链接，按各工具的方式分别配置。没有这个设置时，在新对话开头粘贴。**以后加一个新助手，重复这一步并检查权限即可，不用再建一套。**

第一次试用可以让 A 写「周末读书会改到周日下午三点，场地待定，写回 Notion」。再问 B「读取 Notion，周末读书会。几点开始，地点定了吗？」别在问题里透露答案。

## 怎么把自己的方法交给多个助手？

**记忆**告诉 AI「我喜欢先说时间」。**技能**是一份能反复使用的操作步骤，例如「先查场地，再写两句邀请，最后单独写报名方法」。

1. 先看[一份现成的读书会邀请技能](examples/book-club-invite.md)，也可以[下载这份练习](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/download/v2.0.0/book-club-invite.md)。
2. 如果 Notion 中有「Library → Skills」，可导入练习文件，启用后为各助手分别配置。[官方设置方法](https://www.notion.com/help/create-and-manage-skills)
3. 如果助手不能加载技能，可指定私有页面或粘贴步骤。手动副本需要自己更新。能读页面不代表能读取官方记忆或加载技能。

[跟着验证清单试一次，看看新助手到底读到了什么 →](examples/verify.md)

## 平时记住两句话

| 你说 | 助手怎么做 |
| --- | --- |
| **读取 Notion** | 按主题查看获准访问的资料、进度和相关记忆。只读时，告诉你做到哪了、什么没定、下一步是什么 |
| **写回 Notion** | 把新进展更新到同一条交接记录，保留备注和附件，核对后返回链接 |

新对话没有背景时，加上主题名即可。想让所有助手长期记住一条偏好，可以明确说「把写邀请时先说时间这条偏好，保存到我的长期记忆，只用于活动邀请」。日常写回不会擅自修改长期记忆。

偶尔发现助手还在用旧信息时，可以说 **「检查 Notion 记忆，只看周末读书会，先给建议，不要改。」** 它会标出可能过期、重复或冲突的内容。

## 数据放在哪里？换掉旧助手怎么办？

- **你管理原始资料。** 共享内容保存在你选择的 Notion 工作区。你能直接查看、修订和导出。这个项目不运营额外的共享数据库。
- **只共享你选中的内容。** 其他助手不会自动获得全部聊天、各家 AI 的内部记忆或电脑里的文件。授权读取后，内容会由相应服务处理，请核对账号和权限范围。
- **随时更换助手。** 先用新助手试读一条记录，再按需在 Notion 和旧工具的连接设置中撤销访问。撤销访问无法抹去旧工具已保存的历史内容。

<details>
<summary>更多场景、复盘与旧版升级</summary>

- [看六款工具如何分工，逐项检查读写权限](examples/tools.md)
- [还没有 Notion？复制摄影课练习到新对话](examples/handoff-example.md)
- [换电脑或手机时，怎么传文件](docs/images/files.png)
- [每周复盘和可选的自我进化练习](templates/weekly-review.md)
- 旧版用户只需更新说明书和个人指令，保留已有链接与表格。「复盘 Notion」可选，原来的长口令仍然可用。

</details>

## 官方资料与项目说明

这是 David 独立维护的开源实践。Notion 提供连接、个人记忆和技能管理能力，本项目提供中文口令、交接模板、使用边界与验证练习。

[连接助手](https://www.notion.com/help/notion-mcp) · [官方设置指南](https://developers.notion.com/prompts/setup) · [记忆管理](https://www.notion.com/help/view-your-notion-agent-memories) · [技能管理](https://www.notion.com/help/create-and-manage-skills) · [共享大脑产品介绍](https://www.notion.com/blog/notion-ai-more-for-less) · [Lore 技术实践](https://www.notion.com/blog/building-shared-memory-for-ai-agents-in-notion)

[六份资料分别能帮你做什么？](examples/sources.md)

如果你也成功换了一次助手，欢迎点 **Star**，或[分享你用的两个工具和试用结果](https://github.com/dxw1103/notion-multi-agent-shared-brain/issues/new/choose)。请勿提交私人链接、凭据或真实项目内容。

[David · 定心丸聊 AI](https://github.com/dxw1103) · [MIT](LICENSE) · [完整离线包](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest)
