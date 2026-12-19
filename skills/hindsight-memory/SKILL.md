---
name: hindsight-memory
description: 长期记忆读写规范。需要回忆过去的约定、决策、偏好或踩坑，写入值得长期保留的事实、沉淀速查卡，或查询/维护总览时使用。
---

# 长期记忆

记忆通过 hindsight-memory 工具读写：身份、可见范围和写入时间由系统自动记录，不用也不能自己指定；读取只返回你自己的记忆和团队共享记忆。工具名在部分客户端带前缀（如 `mcp__memory__reflect`），参数与默认值以工具描述为准。

## 概念

- **记忆**：一条事实或观察，带 `project` 归属标签，按仓库包含图关联；需要回忆时用 `reflect` 取综合结论，需要原文时用 `recall`。
- **速查卡**：一个值得复用的问答（`question`），答案由系统根据记忆生成并维护；`reflect` 会自动检索，`recall` 命中会附带 `quick_refs`。
- **总览**：系统按宽主题自动整理的长期资料（如整体架构、模块边界、关键约定），一个宽主题一篇，随记忆自动更新；阅读用 `search_overviews` / `get_overview` / `list_overviews`。

## 读

1. 宽问题（整体架构、模块边界、关键约定）先 `search_overviews`（中文关键词，`project` 可选）找总览，命中后 `get_overview(overview_id)` 读全文，直接据此回答；不确定有哪些总览用 `list_overviews`。总览没命中、不相关或内容过时，再走下面两步。
2. 任务开始，或用户提到“之前 / 上次 / 我们定过”，或涉及已有约定、决策、踩坑时，先用中文关键词调 `reflect`（`project` 必填）。默认综合所给项目 + 全部子仓库/嵌套子仓库（按仓库包含图向下展开）+ `general`（自动带上）；只查直接项目传 `expand: false`。
3. 需要具体事实原文、多条条目、按 `types` / `version` 过滤时用 `recall`；`reflect` 结论不够细时再 `recall`，或换更聚焦的中文 `query` 重试。没查到就说没查到，不要编造。

- `query` 用中文关键词或短语（英文标识符、函数名、错误码原样保留），不要用英文整句。
- 结果默认极简：`recall` / `list_memories` / `get_memory` 每条默认只有 `text`（有真实 commit 版本时附带 `version`；`recall` 关联命中附带 `relation: "related"` 与 `via` 路径）；`reflect` 返回综合后的 `text`。需要 `id`、日期、`state` 等定位信息才传 `detail: "full"`。
- `recall` / `reflect` 默认覆盖所给项目 + 全部子仓库/嵌套子仓库 + `general`（自动带上），关联命中带 `relation` 与 `via`（从查询项目到来源项目的路径）。`related_projects` 是可达项目的嵌套树（键为项目名，嵌套为包含路径，`{}` 为叶子）；`linked_projects` 是配套/横向联系提示（如 rson-rpc 与 openrpc-ts），不会自动带入记忆，需要时按提示里的项目名单独查。`expand: false` 时只查所给项目本身 + `general`，`related_projects` 仍会列出。
- `recall` 优先返回观察，被观察覆盖的原始事实不再重复；未整理的原始事实仍会出现。只取原始事实传 `types: ["world", "experience"]`。
  - **事实**（`world` / `experience`）：带写入时的 `version`，可按 commit 过滤。
  - **观察**（`observation`）：后台综合多条事实的结论；带真实版本的事实只在同版本内整理，观察带对应 `version`；`version:all` 是未指定版本的通用/历史观察。需要核对具体版本时读原始事实。
- 条目带真实 commit 版本时默认返回 `version`（`version:all` 不返回），无需传参。`version` 参数只在要按某次代码提交筛选时传（同时命中该版本与 `version:all` 通用条目）；不知道、非开发或与代码版本无关时不传。`reflect` 的版本归因与跨版本冲突分析由系统在综合结论里自动完成，调用方不用指定版本。`list_tags(prefix?)` 可查看现有标签（如 `version:`）。

## 写

- 只存未来会话用得上的：决策及理由、约定/规范/流程、配置与版本约束、工具链与代码风格偏好、踩坑结论、待办与负责人。一条一事，写清主体和结论；不存寒暄、临时状态、整段对话、密钥。
- `content` / `context` 统一用中文，英文标识符、函数名、错误码、命令、配置键原样保留。
- 共享还是个人：对别人也有用选 `memory_write`，只对自己有意义选 `memory_write_private`，拿不准选共享；写入后可见范围改不了。
- **共享记忆不写只在本机成立的东西**：本机绝对路径、被 git 忽略或未提交的文件、本机环境（主机名、内网 IP、端口、代理、本地工具版本）、仅本地的分支/stash/改动、凭据在本机的存放位置。判断标准：刚 clone 仓库的同事能照着做吗？不能就写 `memory_write_private`。仓库文件写相对路径。
- 写入是异步的：刚写完立刻查可能查不到，不要因此重写或反复确认。
- 参数：`content` 必填；`project` 必填（见下节）；`version` 可选，代码相关时传当前短 sha（`git rev-parse --short HEAD`），不要写进 `content`；`context` 可选，给后台提炼的补充背景。

```
memory_write(content: "数据库迁移脚本必须可回滚，PR 描述写明回滚步骤", project: "server", version: "a1b2c3d")
memory_write_private(content: "我偏好用 advisory lock 而非 Redis 锁做下单互斥", project: "server")
```

## project：闭集与仓库包含图

- 只能填已登记项目（工具描述会列出全部合法值，也可调 `list_projects`）；需要新项目让用户去后台登记，不要自编或拿别的项目顶替。
- 必填：`memory_write`、`memory_write_private`、`recall`、`reflect`、`save_quick_ref`、`create_overview`；可选过滤：`list_memories`、`search_overviews`、`list_overviews`。没有具体项目（如非开发同事）传 `general`。
- 写入/速查卡/总览的 project 支持单个名或数组；数组只记最具体仓库（如 `["desktop", "ai-gateway"]` 只记 `ai-gateway`），父仓库查询会沿包含图自动带出子仓库，不必手打父仓库标签。写共享子仓库只传子仓库名（如 `ai-gateway`、`contracts`）即可被 desktop 和 server 两边查询看到。
- 读取按有向包含图向下展开：查 `desktop` 自动覆盖 tauri-sync、openrpc-ts、contracts、rson-rpc（经 contracts 嵌套）、ai-gateway；查 `server` 自动覆盖 contracts、rson-rpc、ai-gateway；两个主仓库互不关联。子仓库只向下展开、不向上回到主仓库。数组表示「或」，各自展开后合并；`expand: false` 关闭展开。
- `general` 是内置项目，放跨项目通用知识（非开发同事常写在这里），不可删改；所有按 project 的读取（`recall` / `reflect` / `list_memories` / 总览搜索与列表）都会自动带上 `general`，无需显式传。写入、速查卡、总览的归属标签仍只按显式传入的 project，不自动加 `general`。

## 速查卡

- 用户要求沉淀，或刚靠记忆答出一个值得复用的问答（尤其综合了多条记忆或 `reflect` 结论）时，调 `save_quick_ref(question, project, scope?)`；临时性追问不用建。
- `question` 用中文写问题本身（不要写答案）；答案由系统生成并自动维护。同项目同范围已有近似问题会直接返回已有 id，不用查重。`scope` 默认 `team`，可选 `private`（仅自己可见）。
- 生成完成前查询暂不会用到它，不用重试或重建。生成后 `reflect` 自动检索；`recall` 命中时附带 `quick_refs`（`question` + 现成答案 `content`），直接采用。

## 总览

- 用户要求沉淀一个宽主题，或发现某个宽主题值得长期维护时，调 `create_overview(name, source_query, project, scope?)`：`name` 用中文写简短标题，`source_query` 写清要覆盖的问题和范围。总览宜少而精，一个宽主题一篇；单个问答用 `save_quick_ref`。近似总览会返回已有 id，不用查重。
- 总览正文由系统异步生成并自动刷新，不能手写：改标题或范围用 `update_overview(overview_id, name?, source_query?)`（只传要改的字段；改 `source_query` 会在后台整篇重建）；内容明显过时、漂移或大改后用 `refresh_overview(overview_id, mode?)`（平时自动刷新，非必要不调；`mode: "full"` 忽略旧内容全量重写）；`delete_overview(overview_id)` 不可恢复，确认无用、重复或用户明确要求才用，不确定先问用户。
- 生成或刷新后稍后用 `get_overview` 读取，不用反复查询。

## 记忆过时或写错了

- 没有修改工具：直接写一条新事实说明现状，系统会在后台把新旧说法整理成当前状态；不必先查旧说法复述，也不要重复写同一件事。想保留“当时是这么定的”，靠事实的 `version` 标签。
- 只有原始事实不该存在（范围写错、误写敏感信息、内容完全无用）才作废：`list_memories`（用 `q` 过滤并传 `detail: "full"` 拿 id）→ `get_memory` 确认 → `invalidate_memory(memory_id, reason)`。观察不能直接作废（会报错），随源事实更新。作废不可恢复；标签或范围写错了只能找管理员。
