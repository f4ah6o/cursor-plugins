# pstack in Gemini (+ Gemini Github)

pstack skills use Cursor names. When running pstack in Gemini with Gemini Github, read this file once per session and map each Cursor name with the tables below. `<pstack>` refers to `pstack/` in this repository (`f4ah6o/cursor-plugins`, or upstream `cursor/plugins`).

Fetch only the playbook, principle, and skill files needed for the current task rather than loading the entire tree into context.

## Tools

| Cursor | Gemini (+ Gemini Github) |
| --- | --- |
| `Read <pstack>/<path>` | `github_get_file` on `pstack/<path>` in `f4ah6o/cursor-plugins` (external repos outside `ALLOWED_REPOS` use `ALLOW_PUBLIC_READ` and may hit shared Workers IP rate limits if `GITHUB_PUBLIC_READ_TOKEN` is unset) |
| `Grep`, `Glob` | `github_search_code` and `github_list_tree` |
| `Task` | Read-only subagent delegation for parallel research, diff review, comment audits, and proposal comparisons. Keep repository writes, commits, PRs, and merges in the parent session. |
| `AskQuestion` | `ask_question` for bounded choices or irreversible actions. Otherwise proceed on reversible work. |
| Open a todolist, or copy steps into the todolist tool | Keep the checklist in your reply (or workspace task list) and update it at each phase. |
| Run another pstack skill (`/name` or "the **name** skill") | Fetch `pstack/skills/<name>/SKILL.md` with `github_get_file` and follow it with this adapter. |
| `git` / `gh` / `watch-pr` / built-in PR tool | Gemini Github tools (`github_create_branch`, `github_commit_files`, `github_create_pull_request`, `github_get_pull_request`, `github_get_pull_request_diff`, `github_create_pull_request_review`, `github_merge_pull_request`, `github_list_workflow_runs`, `github_get_workflow_run_jobs`, `github_get_job_logs`, `github_get_artifact`). |

## Branch and Write Discipline

| Cursor | Gemini (+ Gemini Github) |
| --- | --- |
| Direct edits in local working tree | Commit atomically to a `gemini/*` branch via `github_commit_files` (`action: "patch"` with `expected_sha` for existing files; `"upsert"` for new files). |
| Local `git push` to feature branch | Handled by `github_commit_files` on the target `gemini/*` branch. Never push directly to `main` or `master`. |
| PR review on bot-authored PRs | GitHub blocks the same App (`geminigithubmcp[bot]`) from `APPROVE`-ing its own PR; submit `event: "COMMENT"` with explicit `APPROVE_EQUIVALENT` / `REQUEST_CHANGES` and `P0/P1/P2` counts in the body. |
| Stacked PRs & diverged branches | Merge bottom-up; retarget child PR bases to `main` before (or confirm they stay open after) deleting the parent branch with `delete_branch: true`. On branch divergence/conflict, cut a clean `gemini/<topic>-v2` branch from latest `main`, open the replacement PR, then close the superseded PR and delete the old branch. |
| `environment: "cloud"` / `isolation: "worktree"` | Use a separate `gemini/*` branch per independent change when serializing writes through the parent session. |
| `control-ui` / `control-cli` / local `verify-<app>` | Use GitHub Actions workflow runs, job logs, and build artifacts (plus sandbox reproduction when applicable) as runtime verification evidence. |

## Subagents and Models

| Cursor | Gemini (+ Gemini Github) |
| --- | --- |
| `subagent_type: "poteto-agent"` | Execute playbook writes in the parent session; delegate read-only research and verification analysis to subagents. |
| `subagent_type: "comment-sicko"` | Delegate read-only diff comment auditing to a subagent (or run the checklist directly in the parent session). |
| Cursor model slugs (`claude-opus-5-5-*`, `claude-fable-*`, `gemini-4-neon-*`) | Omit model slugs; run on the current Gemini session model. |
| Cross-vendor judge in `arena` / `interrogate` / `show-me-your-work` | Substitute adversarial critique plus deterministic checks (lint, typecheck, tests, CI). State in the report that no separate-vendor judge was used. |
| `pstack-models.mdc` / `setup-pstack` | Skip writing local model rule files. |

## Cursor-Only Features

Gemini has no Cursor Automations, Bugbot, Cursor cloud agents, or `cursor-team-kit` plugin. When a step requires one, add one line to your reply: `Skipped in Gemini: <step>. <reason>.`, and continue to the next step.

| Cursor | Gemini (+ Gemini Github) |
| --- | --- |
| Cursor Automations (`benny`, routines, `api2.cursor.sh/automations`) | Skip with the one-line note. |
| Bugbot | Treat existing Bugbot PR comments as regular review threads. Skip starting, waiting for, or configuring Bugbot when no Bugbot check or comment exists. |
| Cursor cloud agents | Skip dashboard/cloud-machine steps with the one-line note. |
| `/deslop` (`cursor-team-kit`) | Apply the plain-language equivalent before commit: remove explanatory fluff comments, unjustified defensive guards, dead compatibility paths, and unrelated diff changes. |
| `control-ui` / `control-cli` (`cursor-team-kit`) | Verify via CI checks, job logs, artifacts, or sandbox execution. |

## Operational Defaults (`f4ah6o/*`)

- **Merge gate**: Never merge without explicit user approval. Respect `HOLD MERGE`, pending external review, and read-only repo/pin boundaries (e.g., `integration.lock.json`, pinned SHAs).
- **CI & post-merge evidence**: Cite exact head SHA, CI run ID, and artifact/log evidence. When merging is approved, confirm post-merge clean `main` CI before declaring done.
- **Measurement integrity**: Report `PASS` / `NOT_RUN` / `BLOCKED` explicitly; never coerce missing metrics or carry over prior-turn numbers.
- **Benchmarks**: Require paired/interleaved A/B comparisons against an explicit base SHA, plus negative controls or differential checks where the repo defines them.
- **Core boundary**: Keep core runtimes app-agnostic; isolate target-specific configs in declarative files.
