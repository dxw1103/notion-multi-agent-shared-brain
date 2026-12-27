![Agent 随时换，记忆留在自己的 Notion。Grok Bot、Muse、Codex、Claude、WorkBuddy、豆包。](docs/images/shared.png)

# Notion 多 Agent 共享大脑

**你可以随时换 AI 助手，不必每次都从头介绍自己。** 把想让它们共用的资料、项目进度和长期偏好留在自己的 Notion 里。用哪个助手、让它读什么、允许它写到哪里，都由你决定。

**Grok Bot · Muse · Codex · Claude · WorkBuddy · 豆包** 都可以按这套方法分工。每个助手需要单独连接 Notion，能读还是能写，取决于你使用的客户端和账号权限。[查看六款工具的接入方式与验证情况](examples/tools.md)

**[亲手切换六个助手](https://dxw1103.github.io/notion-multi-agent-shared-brain/) · [下载单文件说明书](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/SKILL.md) · [下载 ZIP](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/notion-multi-agent-shared-brain.zip) · [English](README_EN.md)**

## 换了助手，它怎么知道我说过什么？

假设你在筹备一场读书会。你用 Grok Bot 定时间，用 Muse 整理筹备进度，最后想换 Claude 或豆包写邀请。只要让它们读取同一份笔记，就能带走三样东西。

![共享信息是周日三点，共享上下文是场地还没定，共享记忆是邀请先说时间。](docs/images/model.png)

| 共享什么 | 你留在 Notion 里的内容 | 换个助手有什么用 |
| --- | --- | --- |
| **信息** | 读书会改到周日下午三点 | 不会再沿用周六的旧时间 |
| **上下文** | 已经可以发邀请，但场地还没定 | 知道下一步要做什么，也知道不能编地址 |
| **记忆** | 你确认过，写邀请要先说时间，语气轻松 | 换了写作助手，也能沿用你的表达习惯 |

现在打开一个新对话，只说 **「读取 Notion，周末读书会。帮我写一句邀请。」**

> 周日下午三点，一起读书吧！地点定了再告诉你，带一本喜欢的书就好。

下次换成 Codex 做报名页，或让 WorkBuddy 整理待办，也可以接着用这些信息。**你可以只用其中两个，也能随时换掉任何一个。**

## 试一试，换个 Agent 会怎样？

[打开互动演示](https://dxw1103.github.io/notion-multi-agent-shared-brain/)，把周六改成周日，点「写回 Notion」，再选另一个助手。接着把偏好改成「先问问题」，看看邀请的第一句话怎么变。

![模拟在 Grok Bot 中修改时间，换 Claude 读取，再由豆包更新偏好，Muse 接着使用](docs/images/switch.gif)

演示使用虚构数据和预设句子，无需登录。它展示了共享原理，没有调用这六款产品。

## 第一次用，三步就够了

**1. 在自己的 Notion 里选一个私人页面。** 选两个常用助手，分别连接同一个 Notion 工作区。让它们各自读出测试页的标题和第一句话。负责搭建的助手还需要能创建页面和表格。另一个助手只读也能接手。

**2. 把说明书发给第一个助手。** [下载 SKILL.md](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/SKILL.md) 当附件发送，或者[复制全文](SKILL.md)。如果工具支持直接导入技能，可用 [ZIP 安装包](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/notion-multi-agent-shared-brain.zip)。一起发给它这段话：

```text
请按说明书，在〈我的私人页面链接〉下搭建共享大脑。
我用〈助手 A〉和〈助手 B〉，由我维护正式资料。
先检查有没有搭过，再告诉我准备建什么，等我确认。
我想共享项目进度和自己确认的偏好，敏感信息只留脱敏摘要。
```

**3. 给其他助手同一份入口。** 搭好后，把生成的[四行指令](templates/custom-instructions.md)填上指南和交接板链接，分别放进每个助手的自定义指令里。没有这个设置时，在新对话开头粘贴。**以后加一个新助手，重复这一步并检查权限即可，不用再建一套。**

第一次试用可以让 A 写「周末读书会改到周日下午三点，场地待定，写回 Notion」。再问 B「读取 Notion，周末读书会。几点开始，地点定了吗？」别在问题里透露答案。

## 平时记住两句话

| 你说 | 助手怎么做 |
| --- | --- |
| **读取 Notion** | 按主题查看获准访问的资料、进度和相关记忆。只读时，告诉你做到哪了、什么没定、下一步是什么 |
| **写回 Notion** | 把新进展更新到同一条交接记录，保留备注和附件，核对后返回链接 |

新对话没有背景时，加上主题名即可。想让所有助手长期记住一条偏好，可以明确说「把写邀请时先说时间这条偏好，保存到我的长期记忆，只用于活动邀请」。日常写回不会擅自修改长期记忆。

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

如果你也成功换了一次助手，欢迎点 **Star**，或[分享你用的两个工具和试用结果](https://github.com/dxw1103/notion-multi-agent-shared-brain/issues/new/choose)。请勿提交私人链接、凭据或真实项目内容。

[David · 定心丸聊 AI](https://github.com/dxw1103) · [MIT](LICENSE) · [完整离线包](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest)
