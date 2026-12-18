---
name: hindsight-memory
description: 长期记忆的读写规范。需要回忆过去的约定、决策、偏好或踩坑，要写入值得长期保留的事实、沉淀速查卡，或查询/维护总览时使用。
---

# 长期记忆

身份、可见范围、写入时间由服务端盖章；读取只含自己的记忆和团队共享记忆，别人的 private 不可见。

## 工具

| 工具 | 用途 |
| --- | --- |
| `memory_write` / `memory_write_private` | 写入团队共享 / 仅自己可见的记忆 |
| `reflect` | **默认首选**：跨多条记忆综合出结论；默认只综合直接命中的项目（`expand: true` 才沿共享 project 标签多跳关联） |
| `recall` | 精确检索原始条目；需要具体事实原文、多条相关结果或按 `types` 过滤时用 |
| `search_overviews` | 按中文关键词检索总览（系统自动整理的长期资料），返回摘要和 `id` |
| `get_overview` | 按 `overview_id` 读取总览全文（Markdown） |
| `list_overviews` | 列出当前可见的总览，可按 `project` 过滤 |
| `create_overview` | 把值得长期保留的宽主题写成总览，系统后台生成并自动维护 |
| `update_overview` | 改总览标题或整理范围（改 `source_query` 会整篇重建） |
| `refresh_overview` | 手动刷新总览：默认增量，`mode: "full"` 全量重写 |
| `delete_overview` | 删除总览，不可恢复 |
| `save_quick_ref` | 把值得复用的问题存成速查卡，系统自动生成并维护答案 |
| `list_projects` | 列出已登记的 `project` 及说明 |
| `list_memories` | 按时间浏览，可按 `q`/`type`/`project`/`version` 过滤，支持 `limit`/`offset` |
| `get_memory` | 按 `memory_id` 读单条 |
| `invalidate_memory` | 作废一条不该存在的记忆 |
| `list_tags` | 查看已有标签，可用 `prefix` 过滤（如 `version:`） |

工具名在部分客户端里带前缀（如 `mcp__memory__reflect`）。

## project：多标签闭集

- `project` 只能填已登记项目（工具描述会列出全部合法值，也可调 `list_projects`）；需要新项目让用户去后台登记，不要自编或拿别的项目顶替。
- 写入、`recall`、`reflect` 必填：单个项目名或数组（至少 1 个）。漏传、留空、空数组、未登记都会报错；没有具体项目（如非开发同事）传 `general`，仍须显式传。
- 写入传数组会打上全部这些项目标签（如 `["client", "subrepo"]`）；子仓库在不同端用法不同，就分开写两条，各带 `["client", "subrepo"]`、`["server", "subrepo"]`。读取按「任一标签命中」：查询数组是「或」，命中任一即可（如 `["desktop", "server"]` 返回属于任一者的记忆；查 `["client"]` 也命中 `{client, subrepo}`）。
- `recall` 默认只返回直接命中；有关联项目时顶层附带 `related_projects`（沿共享 project 标签能连到的其他项目名，不含内容），可按这些项目再查，或传 `expand: true` 一并带出关联结果（关联结果在 `detail: "full"` 下才带 `relation`/`via_projects`/`hops`）。`reflect` 默认不混入其他项目，`expand: true` 才沿共享标签多跳关联。
- `general` 放跨项目通用知识，内置不可删改；不自动穿透、不参与关联扩展，需要时显式查 `["general"]`。
- `list_memories` 的 `project` 可选，数组按「或」筛选，不做扩展；`list_tags` 用 `prefix`；`get_memory` 只按 `memory_id` 读取。

## 速查卡

- 用户要求沉淀某个问答，或你刚靠记忆答出一个值得复用的问题（尤其是综合了多条记忆、或用 `reflect` 得出的结论）时，调 `save_quick_ref(question, project, scope?)` 存成速查卡；临时性追问不用建。`question` 用中文写清问题本身（不要写答案）；答案由系统根据记忆生成并自动维护，不需要你写答案，也不用判断答案是否稳定。同范围、同项目下已有近似问题会直接返回已有 id，不用先查重。
- `project` 必填，规则同上；`scope` 默认 `team`（团队共享，只读团队记忆），可选 `private`（仅自己可见，读团队和你自己的 private 记忆）。
- 后台生成完成前，查询暂不会用到该速查卡，不用重试或重建；你不需要再查、改、删。
- 速查卡生成后 `reflect` 会自动检索；`recall` 命中时会在结果里附带 `quick_refs`（`question` + 现成答案 `content`；`detail: "full"` 时另带 id/scope/projects 等）。看到现成答案直接采用，不必再检索。

## 总览（overviews）

- 总览是系统按宽主题整理和维护的长期资料（如整体架构边界、关键约定），由记忆自动增量生成并定期全量重建；每个宽主题一篇。
- 遇到整体架构、模块边界、关键约定这类宽问题时，先用 `search_overviews`（中文关键词，`project` 可选）找总览；命中后用 `get_overview(overview_id)` 读全文，直接据此回答。不确定有哪些总览时用 `list_overviews` 浏览。
- 总览没命中、不相关、内容过时，或需要具体事实原文时，仍用 `reflect` / `recall`。速查卡（`quick_refs`）只来自 `save_quick_ref`，不会混入总览。
- 用户要求沉淀一个宽主题（如"把 desktop 的架构边界整理成总览"），或你发现某个宽主题值得长期维护时，可用 `create_overview(name, source_query, project, scope?)`：`name` 是简短中文标题，`source_query` 写清要整理的问题和范围（中文），`project` 必填闭集，`scope` 默认 `team`、可选 `private`。总览宜少而精，一个宽主题一篇；单个问答沉淀用 `save_quick_ref`。同范围已有近似标题或范围时直接返回已有 `id`，不用先查重。生成异步，刚建完不用重试，稍后用 `get_overview` 读取。
- 维护已有总览：`update_overview(overview_id, name?, source_query?)` 改标题或整理范围（只传要改的字段；改 `source_query` 会在后台按新范围整篇重建，稍后用 `get_overview` 读取）；`refresh_overview(overview_id, mode?)` 手动刷新（平时自动刷新，只有内容明显过时、漂移或大改后才用，`mode: "full"` 忽略旧内容全量重写）；`delete_overview(overview_id)` 删除总览，不可恢复，只在确认无用、重复或用户明确要求时用，不确定先问用户。总览正文不能手写，只能通过改范围或刷新重建。

## 读

- **默认首选 `reflect`**：任务开始时、用户提到"之前""上次""我们定过"时、涉及已有约定、决策理由或踩坑时，用中文关键词调 `reflect`，它跨多条记忆综合给出结论；默认只综合直接命中的项目，沿共享 project 标签多跳关联综合才传 `expand: true`。
- **`recall` 用于补充取证**：需要具体事实原文、多条相关条目，或按 `types` / `version` 过滤时才用 `recall`。它返回零散事实，结论要自己拼，不要靠反复 `recall` 凑结论；`reflect` 结论不够细时再 `recall` 看原文，或换更聚焦的中文 `query` 再 `reflect`。没查到就说没查到，不要编造。
- **`query` 用中文关键词或短语**（英文标识符、函数名、错误码原样保留），不要用英文整句或纯英文短语；`reflect` 和 `recall` 都一样。记忆统一用中文存储，中文 query 检索效果最好。
- 默认返回极简：`recall` / `list_memories` / `get_memory` 每条只有 `text`、`type`，结果里的 `version` 与 `detail` 无关，只在记忆带真实 commit 版本时出现，无真实版本不返回占位值；`reflect` 只返回综合后的 `text`；`list_projects` 默认只有名称和说明（`detail: "full"` 带计数）。**`detail: "full"` 只在确实需要 `id`、日期、`relation`、`state`、计数等定位/匹配信息时才传**，只想读内容、找答案时不要传，避免冗余字段占上下文。
- 需要 `id` 时（如 `get_memory` 看详情、`invalidate_memory` 作废），先用 `recall` 或 `list_memories` 传 `detail: "full"` 找到 `id`，再按 `id` 操作。
- `version` 参数只在要按某次代码提交筛选时传；不知道当前版本、非开发或与代码版本无关时不要传（不传可跨版本召回，不要编造版本号）。
- `recall` 优先返回观察，已被观察覆盖的原始事实不再重复返回；尚未整理的原始事实仍会出现。两类行为不同：
  - **事实**（`world` / `experience`）：带写入时的 `version`，可按 commit 过滤；只取原始事实传 `types: ["world", "experience"]`。
  - **观察**（`observation`）：后台综合多条事实的结论，永远跨版本，不受 `version` 过滤；查旧版本时不要当成那个版本的认知。

## 写

- 只有显式调用写入工具才会存。写入异步：刚写完立刻 `reflect` / `recall` 可能查不到，不要因此重写或反复确认；观察要等后台整理后才反映新事实，期间可能仍是旧说法。
- 只存未来会话用得上的：决策及理由、约定/规范/流程、配置与版本约束、工具链与代码风格偏好、踩坑结论、待办与负责人。一条一事，写清主体和结论；不存寒暄、临时状态、整段对话、密钥。
- **正文统一用中文**：`content` 和 `context` 都用中文，英文标识符、函数名、错误码、命令、配置键原样保留，不要整句写英文。
- 共享还是个人：对别人也有用选 `memory_write`，只对自己有意义选 `memory_write_private`，拿不准选共享。写入后可见范围改不了，只有管理员能改。
- **团队共享记忆不写只在某台机器上成立的东西**：本机绝对路径（`/Users/...`、`C:\...`）、被 git 忽略或未提交的文件、本机环境（主机名、内网 IP、端口、代理、本地工具版本）、仅本地存在的分支/stash/改动、凭据在本机的存放位置。判断标准：刚 clone 仓库的同事能照着做吗？不能就写 `memory_write_private`。仓库文件写相对路径，约定只写约定本身；例：写 `本地跑集成测试需设置 SKIP_AUTH=1`，不写 `在 /Users/colin/work/server/.env.local 里加 SKIP_AUTH=1`。

## 写入参数（只有四个）

| 参数 | 填什么 |
| --- | --- |
| `content` | 正文，中文（英文标识符、错误码等原样保留），一条一事（必填） |
| `project` | 1~N 个已登记项目名或数组（必填，见上节） |
| `version` | 可选。代码相关事实传当前 HEAD 短 sha（`git rev-parse --short HEAD`）；拿不到、非开发或与代码版本无关时不传（默认跨版本通用） |
| `context` | 可选，给后台提炼用的补充背景（如为什么这么定），中文，不进入正文 |

不要把版本号写进 `content`。

```
memory_write(content: "数据库迁移脚本必须可回滚，PR 描述里写明回滚步骤", project: "server", version: "a1b2c3d")
memory_write(content: "客户端使用 subrepo 时默认开启本地缓存，key 前缀 app:", project: ["client", "subrepo"], version: "a1b2c3d")
memory_write_private(content: "我偏好用 advisory lock 而非 Redis 锁做下单互斥，少一个依赖", project: "server")
```

## 记忆变了或写错了

没有修改工具。写一条新的说明现状即可：系统会在后台把新旧说法综合成反映最新状态的观察，不必先查旧说法复述，也不要重复写同一件事。想保留"当时是这么定的"，靠事实的 `version` 标签，别指望观察。

```
memory_write(content: "订单服务已改用 PostgreSQL advisory lock 做下单互斥，锁超时 5 秒", project: "server")
```

只有原始事实不该存在（可见范围写错、误写敏感信息、内容完全无用）才作废：`list_memories`（用 `q` 过滤，传 `detail: "full"` 拿 id）定位 → `get_memory` 确认为原始事实 → `invalidate_memory(memory_id, reason: "...")`。观察不能直接作废（会报错），随源事实更新。作废不可恢复；标签或范围写错了只能找管理员。
