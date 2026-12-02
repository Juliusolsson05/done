# Project access: members see only the projects they are given

Refs #138.
Branch `feat/project-access` · Worktree `../done-wt/project-access` · Base `origin/main` @ 47d6c7e (2026-12-01)
Status: built; in review.

## Outcome

In a workspace, an owner chooses which projects each member can see and change. A member sees only those; an owner sees everything. The owner ticks projects per member in Settings → Workspaces → the workspace → the member. An owner can make another member an owner ("make Geart admin and see all").

## Owner's answers (1 Dec 2026)

- A new member sees **no projects** until an owner gives them some.
- Workspace tasks and notes **outside any project**: owners only.
- Existing members: not given everything; instead the owner makes Geart an owner, who sees everything. Members other than owners start with nothing.
- A member **can create a project** in the workspace; they and the owners see it.

## Evidence (origin/main 47d6c7e)

- The server decides visibility per space only: `spaces_of` → `In { id, kind, role }`; `merge` checks `is_in(space)`; `rows_since` sends every row of a space past the device's cursor (`crates/server/src/pg.rs`).
- A device drops every row of a space the reply no longer lists (`take_spaces`, `crates/core/src/replica.rs`), and a space with no cursor is read from 0. Rows the server refuses are retried once, then kept on the device only (`Refused`).
- A device's `gone` for a row with `space` set deletes it there when the device's copy is not newer (`merge` in replica.rs).
- Subtasks may carry `project_id = NULL` under a task with a project, so a task's project is its own or else its parent's.
- The web window, remote MCP and the bell read through `state`, `notes`, `finished`, `team_in`; live notes through `note_workspace`.

## Decisions

1. **Who sees what.** Personal space: its owner. Workspace owner: everything. Workspace member: a project they are granted, its tasks, subtasks, assignees and notes; nothing outside a project.
2. **Storage.** `project_access(space_id, project_id, account_id)`, PK `(project_id, account_id)`. Owners have no rows (they see all). `member.access_seq`: the space's counter when this member's access last changed.
3. **Sync without a new app.** When a member's access changes, `access_seq = bump(space)`. A device whose cursor for that space is above 0 and below `access_seq` is not listed that space in the reply, so it drops it (existing `take_spaces`); next round it has no cursor and reads the space from 0, filtered. Ruling: two rounds (about 15 s with the space empty) instead of a new "reset" field — works on every installed app version — cost if wrong: a short blank workspace after an owner changes access.
4. **A row leaving a member's view** (a task moved to a project they cannot see) is sent to them as a `gone` stamped one before the row's `changed`, so their device deletes its copy, and the real row (newer) still wins if access is later given.
5. **Writes.** A member's write to a row, parent or project they cannot see is refused. A member clearing a workspace task's or note's project (which would hide it from them) keeps the old project; the corrected row is sent back. A member's project-less new task or note goes to their own space, as today.
6. **Projects a member makes** in the workspace (or moves in) are granted to them.
7. **Assignees.** Only someone who can see the task (owner or granted). Taking a member's access to a project takes them off its tasks, as removing a member does.
8. **Roles.** Owners can make a member an owner and an owner a member (not the last owner). Changing a role resets that person's view (decision 3).
9. **Existing data.** On first start: every member (role `member`) gets `access_seq` past the space's counter, so their devices drop and re-read the workspace with nothing in it. Ruling: owner's answer — Geart is made an owner by hand after release — cost if wrong: Geart sees an empty Hop until then.
10. **The window.** Workspace page: each member row shows "All projects" (owner) or "N projects" with a checklist to give or take projects; the member menu gets "Make owner" / "Make member". The move dialog says only owners see a project moved in until it is shared. The assignee list shows only people who can see the task.
11. **Not in this change:** choosing projects in the invite itself; live presence (which note someone is in) still reaches every member of the workspace — note ids only, no text. Someone whose access ends while in a live note stays in that room until it closes.

## Tests

Server (`pg.rs`, Postgres): a member sees only granted projects through exchange, state, notes and the bell; granting brings older rows; revoking drops them on the device; a task moved to a hidden project leaves the member's device; a member cannot write, delete, assign into or reveal a hidden project; a member's new project is theirs; making someone an owner shows them everything; the upgrade resets existing members.

UI: `team.ts` helpers for "who can see this project" with tests.

## Verified

- `cargo test -p done-core -p done-mcp -p done-server` (Postgres): 72 server tests pass, among them three new ones: `a_member_sees_only_the_projects_given_and_loses_them_when_taken`, `a_member_s_own_project_is_theirs_and_an_owner_sees_everything`, `members_before_project_access_start_with_nothing_and_their_devices_let_go` (the upgrade, run on a database from before).
- Eleven older tests assumed every member sees every project; each now gives Geart the project first (`give`), so it still tests what it was written for. One changed on purpose: a member taking a workspace task out of its project now keeps it in the project (decision 5).
- UI: typecheck, 851 tests (new: `seesProject`, `projectOfTask`, `accessLabel`, the move dialog's wording), build. `cargo check -p done-app`.
- Ruling: a member's project made and used in the same sync counts as theirs at once (found by the tests: the task was refused) — cost if wrong: none.
- Ruling: a workspace may have several owners; an owner may leave while another owner stays — needed for "make Geart admin" — cost if wrong: an owner can leave a workspace they started.
- Not verified in a browser or the apps yet.
