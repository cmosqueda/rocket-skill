# Track agent-session tasks

Keep one `task.md` in the project's technical documentation directory. For a new setup, use `technical-docs/task.md` unless the user specifies a different documentation directory. Reuse the existing log and link it from the documentation index during setup or reinforcement.

## Start or resume a session

Once a session has a project task, including a dispatched worker with its own assignment, read the log before substantive work. Create it if needed. Add an **In progress** entry with the assigned goal and a stable heading. Use the host's session ID when available. Otherwise use the start date and time and a short task label that makes the heading unique. Use the project's local date when available.

On resuming or recovering context within the same session and task, update the existing entry. For an unrelated assignment in the same session or a new session continuing a task, add a new entry. Link to the prior entry when work continues across sessions. To recover the task, read its goal, latest status, and next step, then confirm the state against current user instructions and the working tree.

## Keep the entry current

Update the entry when scope, progress, or the next step materially changes. Before replying with the final outcome, handing off, or waiting for input, capture what happened, what was verified, and any remaining step or blocker. Keep the summary short enough to skim the next day. Link relevant files, issue IDs, or handoff notes when they help someone resume. Omit raw transcripts, secrets, and sensitive details.

| Status | Use when |
| --- | --- |
| **In progress** | The session is working on the assignment. |
| **Blocked** | Progress depends on a specific input, permission, or external change. Name it and record the next step once it is available. |
| **Paused** | Work stopped intentionally or was handed off with steps remaining. |
| **Completed** | The requested outcome was delivered. Record the result and verification. |
| **Cancelled** | The user ended the assignment without completing it. |

Re-read the latest file before editing. Make a targeted append or update to your own entry and preserve others' entries. If the file changed during your edit, reread and apply the change to the latest version. If a session ended abruptly, its last saved status may still be **In progress**. Confirm what happened before treating it as finished. If repository writes are restricted or explicitly out of scope, include the same summary and status in the handoff or final response.

## Entry format

Start a new file with `# Agent task log`. Keep the following fields in each entry and add a **Continues** link to the prior heading when applicable.

```markdown
## YYYY-MM-DD · Short task title · Session identifier

- **Status** In progress
- **Updated** YYYY-MM-DD HH:mm TZ
- **Goal** What the user asked to accomplish and why it matters.
- **Summary** Latest progress, result, or verification.
- **Next step** The remaining action or dependency, if any.
```
