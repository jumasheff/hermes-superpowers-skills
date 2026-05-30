# Hermes Agent Tool Mapping

Superpowers skills were originally written with Claude Code terminology. In Hermes Agent, use these equivalents:

| Skill references | Hermes equivalent |
|-----------------|-------------------|
| `Skill` tool / invoke a skill | `skill_view(name="skill-name")`; use `skills_list(category="superpowers")` to discover skills |
| `TodoWrite` / task list | `todo(todos=[...])`; keep exactly one item `in_progress` |
| `Task` tool / dispatch a subagent | `delegate_task(...)`; for parallel independent tasks use one `delegate_task(tasks=[...])` batch |
| `Read`, `Write`, `Edit`, `MultiEdit` | `read_file`, `write_file`, `patch`; use `search_files` instead of shell `grep/find/ls` |
| `Bash` | `terminal`; for long bounded jobs use `background=true, notify_on_complete=true`; for long-lived servers use `background=true` and verify readiness |
| `EnterPlanMode` / `ExitPlanMode` | No direct Hermes mode; write durable plans to repo docs or `.hermes/plans/` as appropriate |
| `run_in_background` on shell tools | `terminal(background=true, ...)` plus `process` polling/logging when needed |

## Hermes subagent rules

- Child agents are isolated: pass all relevant context, file paths, requirements, and constraints in `context`.
- Prefer narrow `toolsets` such as `["terminal", "file"]` for code work or `["file"]` for document review.
- Child summaries are self-reports. The controller must verify by inspecting files, git status/diff, and rerunning relevant tests/checks.
- Hermes child agents cannot ask the user directly. If they return `NEEDS_CONTEXT` or `BLOCKED`, the controller gathers/decides and re-dispatches with added context.
- Do not let subagents commit unless explicitly requested; the controller should review untracked files (`git ls-files --others --exclude-standard`) and stage explicit files only.

## Hermes skill registry

Global/default profile skills live under `$HERMES_HOME/skills` (default `~/.hermes/skills`). Support files should be under `references/`, `templates/`, `scripts/`, or `assets/` so `skill_view` exposes them as linked files.
