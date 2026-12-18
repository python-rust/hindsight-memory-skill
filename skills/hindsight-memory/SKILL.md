---
name: hindsight-memory
description: 长期记忆的读写规范。需要回忆过去的约定、决策、偏好或踩坑，或要写入值得长期保留的事实、沉淀高频速查卡时使用。
---

# 长期记忆

身份、可见范围、写入时间由服务端盖章。

## 工具

| 工具 | 用途 |
| --- | --- |
| `memory_write` / `memory_write_private` | 写入团队共享 / 仅自己可见的记忆 |
| `recall` | 语义 + 关键词检索；默认只回直接命中（关联项目见 `related_projects`） |
| `reflect` | 跨多条记忆综合推理；`recall` 结果不满意时升级用它 |
| `save_quick_ref` | 把一个高频问题存成速查卡，系统自动生成并维护答案 |
| `list_projects` | 列出可用的 `project` 值 |
| `list_memories` | 按时间浏览；默认 text/type（带真实版本时含 version），`detail: "full"` 另带 id 等定位信息 |
| `get_memory` | 按 ID 读单条；默认 text/type（带真实版本时含 version），`detail: "full"` 另带 id/日期/state |
| `invalidate_memory` | 作废一条不该存在的记忆 |
| `list_tags` | 查看已有标签，可用 `prefix` 过滤（如 `version:`） |

工具名在部分客户端里带前缀（如 `mcp__memory__recall`）。写入工具只有 `content`、`project`、`version`、`context` 四个参数。

## project：多标签闭集

- `project` 只能填已登记项目，工具描述里列出了当前全部合法值；需要新项目就让用户去后台登记，不要自编或拿别的项目顶替。
- 写入、`recall`、`reflect` 的 `project` 必填：单个项目名或项目名数组（至少 1 个）。漏传、留空、空数组、未登记都会直接报错。没有具体项目（例如非开发同事）就传 `general`，仍须显式传。
- 一条记忆可带多个项目标签：写入时传 `project: ["client", "subrepo"]` 会打上两个标签，表示同时属于两者。子仓库在不同端用法不同，就分开写两条，各带 `["client", "subrepo"]` 和 `["server", "subrepo"]`。
- **查询时 `project` 数组是「或」**：命中任一项目即可，适合一次查多个相关项目（如 `["desktop", "server"]` 返回属于 desktop 或 server 的记忆）。
- 读取按「任一标签命中」匹配：查 `["client"]` 命中带 `project:client` 的记忆（含 `{client, subrepo}`）；查 `["client", "subrepo"]` 命中带两者任一标签的记忆。
- `recall` 默认只返回直接命中；存在关联项目时附带 `related_projects`（沿共享 project 标签能连到的其他项目名，不返回其内容）：想查就用这些项目当 `project` 再 `recall`，或传 `expand: true` 一并带出关联结果（`detail: "full"` 时关联结果才标 `relation: "related"`、`via_projects`、`hops`）。`reflect` 默认沿共享标签做多跳关联扩展综合，传 `expand: false` 只看直接命中。
- `general` 放跨项目通用知识，内置不可删改；不自动穿透，也不参与关联扩展，需要时显式查 `["general"]`。
- `list_memories` 的 `project` 可选，数组按「或」筛选，不做扩展；`list_tags` 用 `prefix`；`get_memory` 只按 `memory_id` 读取。

## 速查卡

- 同一类问题已重复出现、或明显会被反复问到且答案稳定时，调用 `save_quick_ref(question, project, scope?)` 存成速查卡（`question` 用中文写）；一次性问题不要建。`project` 必填，规则同上；`scope` 默认 `team`（团队共享，全团队可见，只读团队记忆），可选 `private`（仅自己可见，读团队记忆和你的 private 记忆，不含别人的 private）。
- 系统在后台生成答案，并在相关记忆整理后自动增量更新；生成完成前 `recall` 暂不附带，不用重试或重建。你不用再查、改或删；同范围、同项目集下已有近似问题时直接返回已有 id。
- `recall` 命中时会附带 `quick_refs`（`question` + 现成答案 `content`；`detail: "full"` 时带 id/scope/projects 等），直接采用，不必再检索或 `reflect`。

## 读

- 任务开始时、用户提到"之前""上次""我们定过"时、涉及已有约定或踩坑时，先 `recall`。
- **`query` 用中文写关键词**：用中文关键词或短语（英文标识符、函数名、错误码原样保留），不要用英文整句或纯英文短语。`recall` 和 `reflect` 都一样；库里的记忆统一用中文写，中文 query 检索效果最好。
- `recall` 返回的是零散事实（默认只回直接命中），结论要你自己拼。**结果不满意就升级 `reflect`**：没直接答案、太零散、互相矛盾，或需要综合多条追原因/找规律时，用相同或更完整的 `query`/`project` 调 `reflect`，不要反复 `recall` 或硬答；`reflect` 返回综合后的结论。没查到就说没查到，不要编造。
- 默认返回极简：`recall` / `list_memories` / `get_memory` 每条只有 `text`、`type`，记忆带真实 commit 版本时附带 `version`（没有真实版本不返回占位值）；`list_projects` 只有名称和说明。**`detail: "full"` 只在确实需要额外定位/匹配信息时才传**（`id`、日期、`relation`、`state`、项目计数等）；只是想读内容、找答案时不要传，避免冗余字段占用上下文。
- 需要 `id` 时（如 `get_memory` 看详情、`invalidate_memory` 作废），先用 `recall` 或 `list_memories` 传 `detail: "full"` 找到 `id`，再按 `id` 操作；平时不要默认带 `full`。
- `version` 可选：只有要按某次代码提交筛选时才传；不知道当前版本、非开发或与代码版本无关时不要传（不传可跨版本召回）。结果的 `version` 与 `detail` 无关：brief / full 都只在记忆带真实版本号时出现，无版本不会返回占位值。
- 结果只含你自己的记忆和团队共享记忆，别人的 private 不会出现。
- `recall` 优先返回观察，已被观察覆盖的原始事实不再重复返回；尚未整理的原始事实仍会出现。两类内容行为不同：
  - **事实**（`world` / `experience`）：带写入时的 `version`，传 `version` 可按 commit 过滤。只取原始事实就传 `types: ["world", "experience"]`。
  - **观察**（`observation`）：后台综合多条事实的结论，永远跨版本，不受 `version` 过滤。查旧版本时不要把它当成那个版本的认知。

## 写

- 只有显式调用写入工具才会存。写入是异步的：刚写完 `recall` 可能查不到；观察要等后台整理后才反映新事实，期间可能仍是旧说法。
- 只存未来会话用得上的：决策及理由、约定/规范/流程、配置与版本约束、工具链与代码风格偏好、踩坑结论、待办与负责人。一条一事，写清主体和结论；不存寒暄、临时状态、整段对话、密钥。
- **写入正文用中文**：`content` 和 `context` 都用中文写，英文标识符、函数名、错误码、命令、配置键原样保留，不要整句写英文；统一用中文存储，之后用中文 query 才能稳定检索到。
- 共享还是个人：对别人也有用就选 `memory_write`（团队共享），只对自己有意义就选 `memory_write_private`；拿不准选共享。写入后可见范围改不了，只有管理员能改。
- **团队共享记忆不写只在某台机器上成立的东西**：本机绝对路径（`/Users/...`、`C:\...`）、被 git 忽略或未提交的文件、本机环境（主机名、内网 IP、端口、代理、本地工具版本）、仅本地存在的分支/stash/改动、凭据在本机的存放位置。判断标准：刚 clone 仓库的同事能照着做吗？不能就说明它依赖你的本地环境。
  - 仓库文件写相对路径（`scripts/rollback.sh`）；约定只写约定本身；纯本机状态若确实有用，写 `memory_write_private`。
  - 例：写 `本地跑集成测试需设置 SKIP_AUTH=1`，不写 `在 /Users/colin/work/server/.env.local 里加 SKIP_AUTH=1`。

## 写入参数

| 参数 | 填什么 |
| --- | --- |
| `content` | 记忆正文，用中文写（英文标识符、错误码等原样保留），一条一事（必填） |
| `project` | 1~N 个已登记项目名或数组（必填，见上节） |
| `version` | 可选。代码相关事实传当前 HEAD 短 sha（如 `a1b2c3d`）；与代码版本无关的通用知识、非开发场景或不知道版本时不传（默认跨版本通用） |
| `context` | 给抽取器的补充背景，用中文写，不进入正文 |

不要把版本号写进 `content`。

```
memory_write(content: "数据库迁移脚本必须可回滚，PR 描述里写明回滚步骤", project: "server", version: "a1b2c3d")
memory_write(content: "客户端使用 subrepo 时默认开启本地缓存，key 前缀 app:", project: ["client", "subrepo"], version: "a1b2c3d")
memory_write_private(content: "我偏好用 advisory lock 而非 Redis 锁做下单互斥，少一个依赖", project: "server")
```

## 记忆变了或写错了

没有修改工具。写一条新的说明现状即可：系统会在后台把新旧说法综合成反映最新状态的观察，不必先 `recall` 找旧说法复述，也不要重复写同一件事。想保留"当时是这么定的"，靠事实的 `version` 标签，别指望观察。

```
memory_write(content: "订单服务已改用 PostgreSQL advisory lock 做下单互斥，锁超时 5 秒", project: "server")
```

只有原始事实不该存在时（可见范围写错、误写敏感信息、内容完全无用）才作废：`list_memories`（用 `q` 过滤，传 `detail: "full"` 拿 id）定位 → `get_memory` 确认是原始事实 → `invalidate_memory(memory_id, reason: "...")`。观察不能直接作废（会报错），由整理随源事实更新。作废不可恢复；标签或范围写错了只能找管理员。
