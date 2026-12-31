<!-- development-standards begin -->
# Development standards

Apply these defaults to code changes. Read-only reviews do not require a new branch. Follow project-specific build, test and deployment instructions. Keep credentials, private data and production configuration out of commits, logs and test fixtures.

## Before editing

1. Identify the repository, intended base and task scope. Run `git status --short --branch --untracked-files=all`, `git worktree list` and `git status`. Inspect staged and unstaged diffs. Check for unresolved conflicts or interrupted Git operations. Record the starting commit and pre-existing changes.
2. Fetch the relevant remote if configured and accessible. Check divergence from the intended base. Never silently pull, rebase or change a user-managed checkout. If offline, report the unverified base. Use a known local base only when appropriate.
3. Use one dedicated branch per independent task and one isolated checkout per concurrent writer. A clean status cannot prove exclusive access. For local parallel work, create a separate worktree from the verified base. For a dedicated cloud checkout or existing isolated worktree, reuse it. Respect platform-managed branches and detached checkouts. Never develop directly on main or another protected branch.
4. Continue known same-task edits. Report unexpected changes before writing. Leave unrelated work intact and use a clean separate checkout for a new task. If isolation fails, changes overlap or the task depends on unknown edits, pause affected edits and ask. Never automatically stash, reset, clean, discard, overwrite, amend or force-push away someone else's work.
5. Identify the project's documented checks and run relevant baseline tests when feasible. Record existing failures. If the Superpowers worktree skill is available, use its setup and baseline guidance subject to these safeguards. No plugin is required.

## During implementation

- Keep changes reviewable and scoped to the request. Add a regression test for a bug when practical. Use synthetic fixtures. Avoid unrelated formatting and dependency churn.
- Recheck unexpected file changes before writing. Do not resolve conflicts in unrelated files. Avoid sharing mutable databases, ports or build output between parallel tasks.
- Never deploy, push, publish or open a PR without authorization from the user or an authorized workflow.

## Before handoff

- Run relevant tests, lint, type checks, build and existing security checks. Compare against baseline. Review the complete change against the recorded base, including staged, unstaged and new files. Check for secrets and unintended generated files. Run `git diff --check` and `git diff --cached --check`.
- When committing, stage explicit paths or individual hunks only. Never use blanket staging. Inspect `git diff --cached` and `git status` first. If the index includes someone else's work, stop before committing. Never bypass checks. Keep one PR per independent task when submitting.
- Verify final status. Report branch or detached commit, changed files, checks and results, skipped checks, remaining changes and risks. Remove only your own disposable worktree after its work is safely retained and cleanup is authorized.
- At task completion, update relevant documentation, record outstanding work in GitHub issues, and commit and push task changes as authorized. Link existing issues instead of creating duplicates. If an action is blocked or lacks authorization, report what remains.
- End the handoff with "Ready to archive" when the work is verified, changes are safely retained and follow-ups are tracked. Otherwise say "Not ready to archive" and identify the next action.
<!-- development-standards end -->
