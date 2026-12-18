# hindsight-memory

长期记忆服务的 Agent Skill。配合远程 MCP 服务 `memory`（Endpoint：`https://mcp.pythonrust.icu:18891/mcp`，Streamable HTTP + Bearer 密钥）使用。

## 安装 Skill

安装到用户级 `~/.agents/skills/hindsight-memory`（dsh 等读取 `~/.agents/skills` 的客户端可直接发现）。需要 Node.js >= 22.20：

```bash
npx -y skills add python-rust/hindsight-memory-skill -g -a codex -y
```

> `skills` CLI 没有单独的 dsh 名称，`-a codex` 的全局安装目录就是 `~/.agents/skills/`。

确认安装结果：

```bash
ls ~/.agents/skills/hindsight-memory/SKILL.md
```

## 配置 MCP

把 `<YOUR_KEY>` 替换成管理员在后台签发的 `hbk_...` 密钥（每人单独一把，不要共用）。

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

配置完成后，在对话里说起“之前定过”“我们的约定”之类的问题，Agent 会自动按 Skill 的规范调用 `reflect` / `recall` / `memory_write` 等工具。
