# Track agent-session tasks

Keep one `task.md` in the project's technical documentation directory for unfinished work. For a new setup, use `technical-docs/task.md` unless the user specifies a different documentation directory. Reuse the existing log and link it from the documentation index during setup or reinforcement.

## Start or resume a session

Once a session has a project task, including a dispatched worker with its own assignment, read the log before substantive work. Create it if needed. Add an **In progress** entry with the assigned goal and a stable heading. Use the host's session ID when available. Otherwise use the start date and time and a short task label that makes the heading unique. Use the project's local date when available.

On resuming or recovering context within the same session and task, update the existing entry. For an unrelated assignment in the same session or a new session continuing a task, add a new entry. Link to the prior entry when work continues across sessions. To recover the task, read its goal, latest status, and next step, then confirm the state against current user instructions and the working tree.

## Keep the entry current

Update the entry when scope, progress, or the next step materially changes. Before handing off or waiting for input, capture what happened, what was verified, and any remaining step or blocker. Keep the summary short enough to skim the next day. Link relevant files, issues, draft pull requests, or handoff notes when they help someone resume. Omit raw transcripts, secrets, and sensitive details.

| Status | Use when |
| --- | --- |
| **In progress** | The session is working on the assignment. |
| **Blocked** | Progress depends on a specific input, permission, or external change. Name it and record the next step once it is available. |
| **Paused** | Work stopped intentionally or was handed off with steps remaining. |

Before wrapping up a completed assignment, remove its entry once the requested outcome is verified. For implementation work, finish the implementation and its verification first. If review, deployment, or another step is still part of the assignment, keep the entry with that next step. Remove entries the user explicitly cancels. Remove earlier sessions' entries for the same assignment only when their remaining work is confirmed resolved. When updating an older log, prune entries explicitly marked **Completed** or **Cancelled**. Use the final response, PR, or issue to record the outcome and verification. Keep the file and its heading when no entries remain.

Re-read the latest file before editing. Apply targeted changes and preserve unrelated entries, including when resolving conflicts across branches. If a session ended abruptly, its last saved status may still be **In progress**. Confirm completion from the issue, merged change, or owner before removing an entry with an unfinished status. Age alone is insufficient. If repository writes are restricted or explicitly out of scope, report the status in the handoff or final response.

## Share work across clones

Commit the shared project agent instructions and technical docs, including `task.md`, through the team's normal Git workflow. Agents that load those instructions can maintain `task.md` with ordinary file access. Developers can also update it by hand.

At task start or resume, compare the checkout with the relevant shared branch and check accessible open issues, draft pull requests, and published branches for overlapping work. Refresh remote-tracking refs when access allows without merging into the working tree. If shared sources are unavailable, use the latest available local refs and mention the gap when it affects the task.

Use an existing shared issue or draft pull request to make unfinished work visible before merging, and link it from the task entry when available. Changes in a private working tree become visible when the developer shares them. Include changes to affected technical docs in the normal PR review, including contributions made without an agent. Publish changes through the project's established workflow when authorized.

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
