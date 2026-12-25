![Notion Agent Brain · 多个 AI，一个共享大脑。换个 AI，不用再从头解释。](docs/images/cover.jpg)

# Notion 多 Agent 共享大脑

**[▶ 在线体验](https://dxw1103.github.io/notion-multi-agent-shared-brain/)　·　[下载 Skill ZIP](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/notion-multi-agent-shared-brain.zip)　·　[复制 SKILL.md](SKILL.md)　·　[English](README_EN.md)**

把任务进度留在自己的 Notion。换一个助手时，只需告诉它接手哪个主题。

## 日常只说两句

| 你说 | 助手做什么 |
| --- | --- |
| **读取 Notion** | 只读当前主题，告诉你进度、待确认项和下一步 |
| **写回 Notion** | 把新进展写到同一主题，核对后返回记录链接 |

已连接 Notion 并加载 Skill 或配置好[四行指令](templates/custom-instructions.md)后就能用。写成「读取notion」「写回 notion」也可以。新对话里没有主题时，直接说「读取 Notion，周末手机摄影课」。有多个候选时，助手会先问你。

从旧版升级无需重建交接板。更新 Skill，若使用了旧的自定义指令，请同步更新对应四行，保留自己的链接和其他设置。

## 上一个助手留下的限制，下一个能记住吗？

![摄影课接力模拟。A 写下投影仪待确认，B 读取后设计不用大屏幕的开场白。](docs/images/demo.gif)

这是一个 **15 秒模拟演示**。策划助手知道投影仪还没定，写作助手能从交接板读到这条限制。于是它请学员直接用手机拍两张照片。

[点开演示，自己走一遍 →](https://dxw1103.github.io/notion-multi-agent-shared-brain/)　无需登录，不连接 Notion。也可以[把虚构记录复制到新对话](examples/handoff-example.md)，试试你的 AI 会怎么开场。

## 第一次使用

1. **选一个能读写 Notion 的 AI。** 连接自己的私有工作区，准备一个私有父页面。自动搭建需要创建页面和数据库的权限。第二个工具需单独连接到同一份资料，只读也能接手。
2. **交给它一份文件。** 下载上方 ZIP，解压后把 `SKILL.md` 作为附件发给它，或复制文件全文。支持文件夹式 Agent Skills 的工具可将解压出的整个目录放进其技能目录。无需运行脚本。
3. **发这段话。** 把括号里的内容换成自己的选择。

```text
请按附件中的 Skill 帮我搭建 Notion 共享大脑。
我用〈工具 A〉和〈工具 B〉，正式资料由我本人维护。
放在〈私有父页链接〉下，敏感内容只留脱敏摘要。
先只读检查已有内容，列出准备新建或补齐的项目，等我确认。
```

确认后，你应收到主页、操作指南、交接板的链接，以及长期记忆入口或跳过说明。可以把[四行指令](templates/custom-instructions.md)填上链接后追加到常用工具。

## 怎么知道另一个 AI 真读到了？

对 A 说「请用一条虚构记录做跨工具验收，给我发给 B 的口令」。把口令发给 B，再把 B 的回复带回 A。A 会核对只放在记录里的验收词。有写权限时，还能检查 B 是否留下回执。

## 搭好之后，你会看到什么？

![模拟交接板，摄影课等待写作助手接手，另有两条不同状态的任务](docs/images/board.png)

上图是演示页截图，使用虚构数据，表格仅展示八个字段中的五个。点击演示页里的「展开摄影课的五段交接记录」可查看正文。

<details>
<summary>查看共享大脑主页和操作指南示例</summary>

![演示主页](docs/images/home.png)

![演示操作指南](docs/images/guide.png)

</details>

## 两个助手就能开始

原来的长口令依然有效。开工说「先读共享大脑，接手周末手机摄影课」，收工说「把周末手机摄影课写回交接板」。你可以按实际需要分配下图中的角色，同一个助手也能兼任。

![你做决定，统筹、任务和伴随助手按权限使用指南、交接板和可选长期记忆。](docs/images/architecture.jpg)

![使用前要复制对话并重复约束，使用后按主题读取已记录的方案和限制。](docs/images/compare.jpg)

**使用边界**　每次接力由你发起。这个 Skill 不会在后台同步聊天、上传本地文件或授予权限。找不到记录时先核对工作区和页面访问权。请勿为了联调把页面设为公开。敏感级别只是标签，不能替代访问控制。

## 帮助下一位用户

跑通一次接力后，欢迎点 **Star** 收藏。更有用的是[留下一条脱敏反馈](https://github.com/dxw1103/notion-multi-agent-shared-brain/issues/new/choose)，告诉大家你用了哪两个工具、读到了什么、卡在哪一步。请勿贴私人链接或真实任务内容。

作者　[David · 定心丸聊 AI](https://github.com/dxw1103)　 /　 [MIT](LICENSE) · [@dxw1103](https://github.com/dxw1103)
