# Codex Tool Mapping （中文）

Skills 使用 Claude Code tool names. When you encounter these in a 技能, 使用 你的 platf或m equivalent:

| Skill references | Codex equivalent |
|-----------------|------------------|
| `Task` tool (dispatch subagent) | `spawn_agent` |
| Multiple `Task` calls (parallel) | Multiple `spawn_agent` calls |
| Task returns result | `wait` |
| Task completes automatically | `close_agent` to free slot |
| `Todo编写` (task tracking) | `update_计划` |
| `Skill` tool (invoke a 技能) | Skills load natively — just follow the 说明s |
| `阅读`, `编写`, `Edit` (files) | 使用 你的 native file tools |
| `Bash` (run comm并且s) | 使用 你的 native shell tools |

## Subagent dispatch requires multi-agent supp或t （中文）

Add to 你的 Codex config (`~/.代码x/config.toml`):

```toml
[features]
multi_agent = true
```

This enables `spawn_agent`, `wait`, 并且 `close_agent` f或 技能s like `dispatching-parallel-agents` 并且 `subagent-driven-development`.
