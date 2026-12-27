# 为什么用 Notion 做共享大脑？ / Official reading

这个项目独立维护。下列资料说明 Notion 的能力与设计思路，不代表 Notion 对本项目或六个客户端的认证。基础、标准、进阶三种模式和五段交接模板由本项目设计。

| 你想解决的问题 | Notion 官方资料 | 这套说明书怎么用 |
| --- | --- | --- |
| 不同助手怎么积累经验？ | [Building Shared Memory for AI Agents in Notion](https://www.notion.com/blog/building-shared-memory-for-ai-agents-in-notion) | 借鉴 [Lore](https://github.com/makenotion/lore) 的过期、重复与冲突检查。无需安装 Lore 或部署五张关联表 |
| 已有工作区还要重搭吗？ | [Set up Notion for your agent](https://developers.notion.com/prompts/setup) | 优先复用已有操作指南、记忆和项目入口。已经用过官方设置的用户可只补交接板 |
| 为什么能跨助手协作？ | [Agents, rebuilt to do more for less](https://www.notion.com/blog/notion-ai-more-for-less) | 官方文章提到 ChatGPT、Claude、Grokbot 和 Muse。项目另外记录了作者使用其他工具的经历 |
| 怎么连接？ | [Connect AI tools with Notion MCP](https://www.notion.com/help/notion-mcp) | MCP 是让 AI 工具访问 Notion 的连接方式。每个助手分别连接，核对工作区和权限 |
| 哪些内容放入长期记忆？ | [View your Notion Agent Memories](https://www.notion.com/help/view-your-notion-agent-memories) | 有权限且启用时，兼容的外部工具可复用同一用户的 Memories。时效性事实仍回到项目原文核对 |
| 改一次技能，其他助手怎样用？ | [Create & manage skills](https://www.notion.com/help/create-and-manage-skills) | 支持的助手可在新会话加载已启用技能。单独下载的副本需更新。GitHub 同步要另行配置，切勿把私人内容同步到公开仓库 |

**For English readers.** The six links above describe Lore, setup, product context, connectivity, personal memories and reusable skills. Our three setup modes are independent project choices. Lore is optional. Local copies do not receive automatic updates. This project does not configure background hooks, repository sync or recurring jobs.
