# Host Binding

The only file of this skill that names host tools. The gates name capabilities; the Charter records which tool each one uses in this run.

## Capabilities

| Capability | Required | Used by | Without it |
| --- | --- | --- | --- |
| Spawn a thread in another repo with a brief | yes | Spawn | cannot orchestrate: Intake stays a single thread |
| Send a message to another thread, waking it if idle | yes | Spawn, Listen, every Track line | cannot orchestrate: Intake stays a single thread |
| Fork a thread with its history | no | Spawn (`fork` Tracks) | spawn a new thread with the brief and the handoff |
| Async Worker that wakes its parent when done | no | start checks, deploy watches, live checks | run the check at the next wake, or inside the turn when it is short |
| Watch a PR | no | Merge | read PR state at each wake |
| Ask the human for a secret privately | no | Ship | a Needs-you access item |
| Read a thread's live state | no | Listen liveness | trust the Ledger and the last line's send time |
| Archive a thread | no | Settle | leave the settled thread open |

## Example Hosts

| Host | Cross-thread mechanism | Scope |
| --- | --- | --- |
| T3 Code | Orchestrator MCP (`t3_thread_launch`, `t3_thread_send`) | Cross-project threads and delegated subagents |
| Codex app | `codex_app` MCP (`list_threads`, `read_thread`, `send_message_to_thread`, fork) | Persistent app and local threads |
| Claude Code | `ListAgents` and `SendMessage`, plus Agent Teams | Cross-session messaging and multi-session teams |
| Cursor Projects | Coordinator with inspectable parallel agents; side-chat relay | Project-scoped and multiplayer coordinators |
| Plugins and local brokers | `opencode-mesh`, `opencode-courier`, Agent Intercom | Adds peer messaging to runtimes without built-in thread tools |

Tool names change between host versions. Confirm each tool exists in this session before the Charter binds it.

## Example: T3 Code

| Capability | Tool | Notes |
| --- | --- | --- |
| spawn | `t3_thread_launch` with the project, a worktree workspace on the base branch, model settings, and the brief | Returns while the worktree is still preparing. Provisioning can fail with no signal to the sender; the start check catches it. |
| send | `t3_thread_send` in auto mode | A Track's line arrives as a user turn that names the sending thread. Top-level threads never wake their parent on completion; only sent lines do. |
| fork | `t3_thread_transfer` with action `fork` | The fork keeps the full history. |
| async Worker | `delegate_task` | Completion arrives as a user turn. |
| watch a PR | `watch_pull_request` | Unwatch before settling. |
| secret | `request_secret` | The value never enters the chat. |
| read live state | `t3_thread_list`, `t3_thread_read` | `running` is an active run; an ended turn sends nothing, so only this read shows it. |
| archive | `t3_thread_organize` | |

Messages queue while the Orchestrator's turn runs and arrive after it ends.
