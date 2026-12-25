# Notion 多 Agent 共享大脑

**换个 AI，接着上次的进度干。** 把任务交接写进自己的 Notion，换工具时只报主题。

[下载 Skill ZIP](https://github.com/dxw1103/notion-multi-agent-shared-brain/releases/latest/download/notion-multi-agent-shared-brain.zip) · [直接复制 SKILL.md](SKILL.md) · [English](README_EN.md) · [反馈使用情况](https://github.com/dxw1103/notion-multi-agent-shared-brain/issues/new/choose)

> **你对 AI A 说**　把「周末手机摄影课」写回交接板。<br>
> **A 留下**　用同一个杯子在两处拍照。投影仪还没定。<br>
> **你对 AI B 说**　先读 Notion 共享大脑，接手「周末手机摄影课」，写两句开场白。<br>
> **B 接着写**　拿起手机，把同一个杯子放在窗边和房间深处，各拍一张。把两张照片放在一起看，哪一张里杯子的影子边缘更清楚？

[拿这条虚构记录试一遍 →](examples/handoff-example.md) 复制到新对话即可，无需连接 Notion。这个练习只演示交接效果。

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

```mermaid
flowchart LR
  A["AI A · 写下进展"] --> H["交接板 · 一个主题一行"]
  H --> B["AI B · 读取并接手"]
  B -->|获准后更新| H
  G["操作指南 · 谁能做什么"] -.-> A
  G -.-> B
  B --> U["你 · 确认后发布"]
  style H fill:#d1fae5,stroke:#059669,color:#064e3b
  style U fill:#ffedd5,stroke:#ea580c,color:#7c2d12
```

**使用边界**　每次接力由你发起。这个 Skill 不会在后台同步聊天、上传本地文件或授予权限。找不到记录时先核对工作区和页面访问权。请勿为了联调把页面设为公开。敏感级别只是标签，不能替代访问控制。

## 帮助下一位用户

跑通一次接力后，欢迎点 **Star** 收藏。更有用的是[留下一条脱敏反馈](https://github.com/dxw1103/notion-multi-agent-shared-brain/issues/new/choose)，告诉大家你用了哪两个工具、读到了什么、卡在哪一步。请勿贴私人链接或真实任务内容。

[MIT](LICENSE) · [@dxw1103](https://github.com/dxw1103)
