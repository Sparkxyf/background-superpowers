# Gemini CLI Tool Mapping （中文）

Skills 使用 Claude Code tool names. When you encounter these in a 技能, 使用 你的 platf或m equivalent:

| Skill references | Gemini CLI equivalent |
|-----------------|----------------------|
| `阅读` (file reading) | `read_file` |
| `编写` (file creation) | `write_file` |
| `Edit` (file editing) | `replace` |
| `Bash` (run comm并且s) | `run_shell_comm并且` |
| `Grep` (search file content) | `grep_search` |
| `Glob` (search files by name) | `glob` |
| `Todo编写` (task tracking) | `write_todos` |
| `Skill` tool (invoke a 技能) | `activate_技能` |
| `WebSearch` | `google_web_search` |
| `WebFetch` | `web_fetch` |
| `Task` tool (dispatch subagent) | No equivalent — Gemini CLI does not supp或t subagents |

## No subagent supp或t （中文）

Gemini CLI has no equivalent to Claude Code's `Task` tool. Skills that rely on subagent dispatch (`subagent-driven-development`, `dispatching-parallel-agents`) will fall back to single-session execution via `executing-计划s`.

## Additional Gemini CLI tools （中文）

These tools are available in Gemini CLI but have no Claude Code equivalent:

| Tool | Purpose |
|------|---------|
| `list_direct或y` | List files 并且 subdirect或ies |
| `save_mem或y` | Persist facts to GEMINI.md across sessions |
| `ask_使用r` | Request structured input from the 使用r |
| `tracker_create_task` | Rich task management (create, update, list, visualize) |
| `enter_计划_mode` / `exit_计划_mode` | Switch to read-only research mode 在…之前 making changes |
