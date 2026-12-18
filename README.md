# hindsight-memory

长期记忆服务的 Agent Skill。配合远程 MCP 服务 `memory`（Endpoint：`https://mcp.pythonrust.icu:18891/mcp`，Streamable HTTP + Bearer 密钥）使用。

## 安装 Skill

通过 [skills CLI](https://github.com/vercel-labs/skills) 安装（需要 Node.js >= 22.20）：

```bash
# 安装到当前项目（写入 .agents/skills/ 及检测到的 agent 目录）
npx skills add python-rust/hindsight-memory-skill

# 全局安装（当前用户所有项目可用）
npx -y skills add python-rust/hindsight-memory-skill -g -a codex
```

> `-a codex` 的全局安装路径是 `~/.agents/skills/hindsight-memory/`，dsh 以及其他读取 `~/.agents/skills` 的客户端都可以直接使用。如果你的客户端有专门的 `-a` 名称（如 `claude-code`、`cursor`），也可以换成对应名称；`-a '*'` 会安装到所有检测到的 agent。

只查看仓库内容不安装：

```bash
npx skills add python-rust/hindsight-memory-skill --list
```

更新已安装的 Skill：

```bash
npx skills update
```

## 配置 MCP

把 `<YOUR_KEY>` 替换成管理员在后台签发的 `hbk_...` 密钥（每个同事单独一把，不要共用）。

### 通用 MCP 配置（JSON）

适用于 Claude Code、Cursor、Cline、Windsurf 等使用 `mcpServers` 的客户端：

```json
{
  "mcpServers": {
    "memory": {
      "type": "http",
      "url": "https://mcp.pythonrust.icu:18891/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_KEY>"
      }
    }
  }
}
```

Claude Code 也可以直接用命令行添加：

```bash
claude mcp add --transport http memory https://mcp.pythonrust.icu:18891/mcp \
  --header "Authorization: Bearer <YOUR_KEY>"
```

### dsh 配置

编辑 `~/.dsh/profiles/<profile>/cordis.patch.yml`（桌面端即 `~/.dsh/profiles/desktop/cordis.patch.yml`），追加：

```yaml
# --- hindsight memory MCP ---
- insert:
    - id: mcp-hindsight-memory
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: memory
        transport: streamable-http
        url: https://mcp.pythonrust.icu:18891/mcp
        headers:
          Authorization: Bearer <YOUR_KEY>
        toolCallTimeoutMs: 120000
# --- end hindsight memory MCP ---
```

保存后重启 dsh（或新开一个会话）。

配置完成后，在对话里说起“之前定过”“我们的约定”之类的问题，Agent 会自动按 Skill 的规范调用 `recall` / `reflect` / `memory_write` 等工具。
