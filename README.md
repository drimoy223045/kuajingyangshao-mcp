# 跨境杨少MCP（kuajingyangshao-mcp）

跨境杨少MCP 是面向跨境电商的 AI 知识库和 MCP（Model Context Protocol）服务器，对外也称「跨境电商大模型」。它不是另行训练的基础大模型，而是接到 Claude、ChatGPT 等通用 AI 上使用。由跨境杨少（跨境电商卖家、亚马逊官方嘉宾讲师）维护，内容以中文为主。

- MCP 服务地址：`https://mcp.kuajingyangshao.online/mcp`
- 传输与认证：Streamable HTTP，OAuth 授权时填学员 key
- 内容：60 万字跨境选品、运营和 AI 落地知识库；18 个 AI 工具套件；1 对 1 陪跑指导
- 费用：完整版是付费服务，需要学员 key。没有 key 可以用[在线免费体验](https://kuajingyangshao.online/)，无需注册
- 本仓库只放接入说明，不含服务端代码和知识库内容

## 覆盖的问题

| 方向 | 内容 |
|---|---|
| 跨境选品 | 选品四层方法论、蓝海判断、「标品 + 元素 = 差异化」、蓝海产品案例 |
| 跨境运营 | 亚马逊上架与物料、广告、评价、库存与发货、风险合规 |
| AI 落地 | 多 AI agent 分工、把固定流程写成代码、企业 SOP 改造成 AI 工作流 |

## 接入

**Claude**（网页版、桌面版、手机）：设置 → 连接器 → 添加自定义连接器，名称填 `跨境杨少MCP`，网址填上面的服务地址，点连接，在授权页粘贴学员 key。

**Claude Code**

```bash
claude mcp add --transport http --scope user xuanpin https://mcp.kuajingyangshao.online/mcp --header "Authorization: Bearer 你的学员key"
```

**ChatGPT**：设置里打开开发者模式（部分套餐可能没有这个开关），添加自定义 MCP 服务器，身份验证选 OAuth。

Gemini CLI、Codex、Antigravity 见[接入指南](https://mcp.kuajingyangshao.online/)。

## 提供的工具（均为只读）

| 工具 | 作用 |
|---|---|
| get_core | 读取工作手册和方法论主干 |
| search_knowledge / get_entry | 检索知识库、读取条目全文 |
| list_directions | 列出案例方向 |
| recommend_tools / search_tools / get_tool | 按需求推荐、检索、读取工具卡 |
| get_install_guide / diagnose / check_updates | 套件安装指引、排错、查更新 |

## 常见问题

专题问答：https://kuajingyangshao.online/guide
