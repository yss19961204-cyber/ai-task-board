# ai-task-board

Muse / WorkBuddy / Codex shared task board.

## Workflow
1. Muse writes tasks into tasks/ (one file per task, with goal, scope, acceptance criteria).
2. WorkBuddy picks up a task, does the work, writes progress and results into results/ with the same file name.
3. Muse checks results/ on a schedule, accepts or sends back with notes in reviews/.
4. Codex may review plans and final results in reviews/.

## Rules
- One task, one file. Status line at the top: todo / doing / done / sent-back.
- Never commit passwords, tokens, API keys, card keys or account credentials.
- Prices and stock must be rechecked live; note the check time and source.
- If blocked, write what is blocked and what is needed, do not invent data.
