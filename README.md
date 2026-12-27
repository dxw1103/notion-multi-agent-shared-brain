# Notion 多 Agent 共享大脑

**电脑上聊到一半，换到手机，另一个 AI 还能接着做吗？**

![电脑上的助手把摄影课进度记在共享笔记里，手机上的助手接着做](docs/images/device.png)

你和电脑上的 AI 定好了摄影课练习，但还不知道教室有没有投影仪。出门后，你想让手机上的另一个 AI 写开场白。

> **电脑上说**　写回 Notion。<br>
> **手机上说**　读取 Notion，周末手机摄影课。帮我写两句开场白。

手机上的 AI 读到「投影仪待确认」，就可以这样开场：

> 拿起手机，把同一个杯子放在窗边和房间深处，各拍一张。哪张照片里，杯子的影子边缘更清楚？

这里的 **Notion** 是两个助手都能打开的私人笔记本。**Skill** 是一份给 AI 的说明书，教它把进度、没定的事和下一步写在同一页。你说了才交接，电脑里的文件不会自动上传。

**[先试一遍，无需登录](https://dxw1103.github.io/notion-multi-agent-shared-brain/) · [下载说明书](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/SKILL.md) · [下载技能包 ZIP](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/notion-multi-agent-shared-brain.zip) · [English](README_EN.md)**

## 第一次用，照着做

![三步入门。先连接 Notion，再把说明书交给 AI，最后换一个助手试读。](docs/images/start.png)

### 1. 先确认 AI 能打开你的 Notion

在 Notion 新建一页私人笔记，取名「我的接力测试」，随手写一句不敏感的话。在 AI 工具里连接 Notion，允许它访问这页。把页面链接发给它，问：

```text
请只读这页，告诉我标题和第一句话。打不开就告诉我，不要猜。
```

答对才说明能读。自动搭建还需要允许第一个助手在该页下新建页面和表格。手机上的助手也要单独连接，能读就能接手。**不要为了让 AI 打开笔记，把页面设为公开。**

### 2. 选一种方式，把说明书交给 AI

| 你平常怎么用 AI？ | 选这一种就够了 |
| --- | --- |
| 会发附件 | [下载 SKILL.md](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/SKILL.md)，像发文档一样发给 AI |
| 只能发文字 | [打开说明书](SKILL.md)，复制全文到对话框，再加上下面这段话 |
| 工具里有「导入技能」 | [下载技能包](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/notion-multi-agent-shared-brain.zip)。若要求文件夹，解压到名为 `notion-multi-agent-shared-brain` 的文件夹 |

把下面这段话发给第一个助手，填上自己的工具名和私人笔记链接。

```text
请按这份说明书帮我搭建 Notion 共享大脑。
我在电脑用〈助手名〉，在手机用〈助手名〉。
放在〈粘贴私人笔记链接〉下面。正式资料由我维护，敏感内容只留脱敏摘要。
先检查有没有建过，列出你准备做的事，等我确认再动手。
```

确认后，你应该收到 **主页、操作指南、交接板** 的链接。交接板就是任务表，每件事占一行。长期记忆可以先跳过。把生成的[四行指令](templates/custom-instructions.md)补上链接，放进两个助手的自定义指令里。没有这个设置，就在新对话开头粘贴一次。

### 3. 换个助手，检查有没有接上

在电脑上发第一段。等拿到交接记录链接，再到手机的新对话里发第二段。

```text
写回 Notion。主题是「周末手机摄影课」。练习是给同一个杯子拍两张照片。
投影仪还没确认。下一步请手机上的助手写开场白。保存后把记录链接给我。
```

```text
读取 Notion，周末手机摄影课。练习要拍什么？还有什么没确认？
```

如果手机能说出「同一个杯子」和「投影仪待确认」，这次试读就成功了。手机只读也可以，写回权限需要另外测试。

![15 秒虚构演示，电脑写入摄影课进度，手机读取后写开场白](docs/images/demo.gif)

[打开互动演示，展开交接记录并做一道小测验](https://dxw1103.github.io/notion-multi-agent-shared-brain/) · [没有 Notion？用虚构记录试一遍](examples/handoff-example.md)

## 平时只要记住两句话

| 你说 | AI 会做什么 |
| --- | --- |
| **读取 Notion** | 告诉你做到哪了、什么还没定、下一步是什么。只读，不执行待办 |
| **写回 Notion** | 更新当前任务，保留备注和附件，重新打开核对后给你链接 |

写成「读取notion」「写回 notion」也可以。新对话里记得补上主题。遇到同名记录，助手会先问你。

## 手机上能看到电脑里的文件吗？

![摘要能接力，指定的短文可按需写入，原文件需要另给可访问的链接](docs/images/files.png)

想让手机接着改稿，可以说 **「写回 Notion，把刚才确认的两句开场白原文也放进去，其他聊天不要放。」** 如果是课件、视频或表格，请给接手人有权访问的链接。只有本机文件名时，手机上的助手只能用摘要继续。

## 常见问题

<details>
<summary>找不到记录、没有写入权限，怎么办？</summary>

先把同一条交接记录的链接发给第二个助手，确认它连接的是同一个工作区。能读不能写时，请它生成草稿，你可以自己贴进交接板。单独上传说明书不会授予 Notion 权限。

</details>

<details>
<summary>哪些工具试过？如何判断自己的版本能不能用？</summary>

作者在个人环境中记录过 Grok Bot、Codex、Google Antigravity、WorkBuddy、Muse、豆包的 Notion 读写实践。不同客户端、账号和权限可能不同。尚未逐个验证 v1.3.0 的技能导入与完整接力。

[查看六个工具的试用方法和验证清单](examples/tools.md)

</details>

<details>
<summary>交接板和操作指南长什么样？</summary>

下面是虚构示例。表格只展开了常看的五列。

![交接板](docs/images/board.png)
![主页](docs/images/home.png)
![操作指南](docs/images/guide.png)
![多个助手的分工](docs/images/architecture.jpg)
![交接前后对比](docs/images/compare.jpg)

</details>

<details>
<summary>想每周回顾一次，或已经在用旧版？</summary>

说「复盘 Notion」，助手会回顾近七天的进度，最多提出三条值得长期记住的建议。没有新发现可以一条也不提。由你决定保存哪一条。不会自动定时运行。[看一份周报示例](templates/weekly-review.md)

旧版用户更新说明书和已保存的四行指令即可，保留自己的链接，无需重建表格。原来的长口令仍可用。

</details>

如果帮你省下了一次重复解释，欢迎点 **Star**。也欢迎[告诉我在哪一步卡住了](https://github.com/dxw1103/notion-multi-agent-shared-brain/issues/new/choose)，请用虚构例子，别贴私人链接。

[David · 定心丸聊 AI](https://github.com/dxw1103) · [MIT](LICENSE) · [完整离线演示包](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/tag/v1.3.0)
