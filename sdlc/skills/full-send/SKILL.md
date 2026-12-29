---
name: full-send
argument-hint: "<feature description>"
description: Take a feature from request to merged PR without supervision. Build it, pass lints and tests, verify locally, open a PR, get CI green, verify on the PR's preview environment, and merge only when confidence is high. Run only when the user asks for full-send or uses the skill directly.
use_when: User requests "full send".
---

# Full send

Ship one feature to a merged PR unsupervised. Ask only through `AskUserQuestion`. Back every check with its command and output on the PR.

## Blockers

Stop when continuing means guessing at something the user cares about: ambiguity in what to build, a failure needing a product decision, CI failing outside the diff, a missing or broken preview, a merge needing approval, or anything under "Never".

1. Comment the state and blocker on the PR, if one exists.
2. `unwatch_pull_request` if watching; re-watch after the answer.
3. Send a one-line `PushNotification`, if available.
4. `AskUserQuestion`: concrete options, recommended first, what you tried.

Don't ask about conventional defaults (branch name, commit wording, test runner). Pick one and log it.

## Decision log

Log decisions as they happen in `<scratchpad>/full-send/decisions.md`:

- **From the user:** each question and answer and what it changed, plus unprompted direction (scope changes, corrections).
- **Made without asking:** each judgment call (default, interpretation, rejected finding, cut scope, fallback): choice, main alternative, why.

Copy it into the PR's Decisions section. After the PR exists, update the body with each new decision (`pull_request_*` edit, else `gh pr edit <n> --body-file <body.md>`). No secrets or personal details.

## T3 Code

Prefer `t3-code` tools when present. They are deferred: load with ToolSearch; try a name once before treating it as absent.

- **Delegation:** use `delegate_task` for children on another provider's model or with explicit settings (Codex review, Codex implementer). Call `orchestrator_capabilities` once first; model in `target`, settings in `target.options`; set `role`; `isolation: "shared"` unless it needs its own checkout. Make `task` self-contained, no secrets. Follow `next`, don't poll `task_status`; `task_cancel` unneeded children. Each re-review is a new `delegate_task`. Same-provider children use `Agent`. If a model is unavailable, say so and use the step's fallback. Children never watch PRs.
- **PR tools:** use `pull_request_*` (create, read, comment, edit, reply, mark ready, merge) and `ci_logs`/`ci_rerun` over `gh`. Use `gh` for `--attach` uploads unless the T3 tool takes files.
- **Watching:** link with `link_pull_request` (automatic after `pull_request_create`), then `watch_pull_request` with `until: "merged"`. No other polling (sleep, loops, `gh --watch` on the PR, Monitor, ScheduleWakeup).
- **Background commands:** register each one you wait on with `t3_background_wait`.

## 1. Understand, ask up front

The user is likely present now. Read the request, CLAUDE.md, relevant code, and CI config. Find the lint/typecheck/test commands (from `.github/workflows`), how to run the app, where previews come from (bot comments, deployments API), and whether merging needs an approving review. Check `gh auth status` and that the tree is clean or holds only this feature. If `.jj/` exists, use jj and `jj:commit-push-pr`.

Ask everything in one `AskUserQuestion`. With no preview environment, ask: merge on local verification, or stop at an open PR?

## 2. Branch

Use the app-made worktree, else branch from an updated default branch as `claude/<short-slug>`.

## 3. Build, simplify, review

Implement in the repo's style with tests that fail without the change. Use `build-with-review` if the user asked for subagents or cross-model review.

Then run, in order, on the uncommitted diff:

1. **Simplify** (below).
2. Codex review (`gpt-6.3-astra`, effort high), given the intent and diff, report-only: `delegate_task` to Codex with `role: "review"`, else `codex:review --model gpt-6.3-astra --effort high`. Apply findings you agree with.

If Codex is unavailable (not in `orchestrator_capabilities`, skill/CLI missing, or errors), run **Review** instead; note the fallback and cause in the PR, step 9 comment, and summary.

Revert edits that change requested behavior or leave the feature's scope. A finding needing a product decision is a blocker. Rerun both passes after any non-trivial later fix.

### Simplify

Keep behavior identical; don't hunt bugs. Fix in the diff:

- **Reuse:** duplicates of existing helpers, utils, types, or components.
- **Simplification:** dead code, needless indirection, unused params, redundant state or conditionals, copy-paste, comments restating code.
- **Efficiency:** repeated work in loops, N+1 queries, serial awaits that could be parallel, needless allocations or re-renders.
- **Altitude:** logic at the wrong layer, or code ignoring repo conventions.

### Review

Trace each hunk's inputs and callers for: logic and off-by-one, null/empty values, error paths, async races, cache/state invalidation, security (injection, authz, leaked secrets), contract breaks for other callers, migration and compatibility, tests that pass without the change, CLAUDE.md violations.

Keep a finding only with a concrete failure (input, then wrong result) confirmed by code or a test. Fix confirmed ones; note any left and why.

## 4. Verify locally

Log in `<scratchpad>/full-send/evidence.md`, captures beside it: each check's command, exit code, and output tail; step 3 changes and unfixed findings.

1. Run everything CI runs (format, lint, typecheck, full tests) and fix failures. Needing a disabled rule, skipped test, or looser threshold is a blocker.
2. Use the feature: main flow, one or more edge/error cases, mobile viewport if layout changed. For UI, drive the browser pane and save PNGs (`screenshots` skill, or `npx -y playwright screenshot --full-page <url> <file>.png`); for motion or multi-step interaction, record a short `.mp4`/`.webm` (`preview_recording_start`/`stop`, or Playwright `recordVideo`). For API/CLI, record each call and output.
3. Mark each requirement pass/fail.

Don't open the PR until everything passes.

## 5. Open the PR

Use the repo's template, else:

```markdown
## What
## Why
## Verification
### Local
- [x] Simplify pass: <changes>
- [x] Codex review (gpt-6.3-astra, high), or Review fallback and why: <fixed; left and why>
- [x] `<command>`: exit 0, <summary>
- [x] <requirement>: <did and saw>
  ![<state shown>](./<file>.png)

<details><summary>Command output</summary>
<evidence log tails>
</details>

### CI
### Preview
## Decisions
### From the user
- <question or direction> → <answer>; <what it changed>
### Made without asking
- <choice> (over <alternative>): <why>
```

End with the session's PR attribution line.

If anything is visible (UI, styling, rendered output, animation), attach proof: reference each file as `![alt](./file.png)` beside its requirement and run `gh pr create --body-file <body.md> --attach './file.png#<alt>'` (one per file, max 50). PNGs for states, video for motion. On partial upload failure gh still creates the PR and exits non-zero; re-add missing files with `gh pr edit <n> --attach`. If `gh` lacks `--attach`, link the step 9 Artifact instead. With nothing to attach, use `pull_request_create` when available.

Register the PR: `link_pull_request`, else `ccd_pr` `get_status`/`bind_pr`.

## 6. Get CI green

Auto-fix is authorized. Monitor with the first available:

1. `watch_pull_request` (`until: "merged"`, main thread). Handle existing comments, then end the turn. Don't re-call it on a wake. Act on each wake (failed check, required checks passed, comment/review, conflict); use `ci_logs`/`ci_rerun` when available. A required-checks wake isn't a merge decision: check non-required ones too, backgrounding `gh pr checks <n> --watch` for pending ones.
2. `ccd_pr` `set_monitor` with `auto_fix: true`; wait for `<ci-monitor-event>`; note auto-fix in the PR.
3. Background `gh pr checks <n> --watch --fail-fast`.

Wait for every check. On failure: read the log, fix, rerun step 4 checks, push, log it. On conflict: sync with base (`ccd_host` `sync_with_base_branch` in an app worktree), resolve, retest, push. Rerun failures unrelated to the diff up to twice. Still failing, or the same check failing three times after fixes, is a blocker. When green, fill the CI section with each result and run URL.

## 7. Verify on the preview

Find the preview URL and confirm it's built from the head SHA. Repeat the step 4 main flow, watching console and network for errors; save screenshots, and video for motion. Log in only with allowed test/seed credentials, else it's a blocker. Fill the Preview section (URL, SHA, actions, results) with captures inline via `gh pr edit <n> --body-file <body.md> --attach ...`.

## 8. Merge or ask

Merge only if all hold:

- Every requirement passed locally and on preview.
- All checks green on head; preview built from head.
- Final `gh pr diff` has no debug code, unrelated changes, secrets, or TODOs.
- No unresolved review comments; merging needs no bypass.
- You're certain production won't break. Check what tests and preview missed: migrations, real data shape and volume, prod-only config/secrets/flags, third-party integrations, infra or deploy changes, other callers, clean rollback. Any doubt fails this.

Otherwise comment the specific risk, unwatch, and `AskUserQuestion` for review with the risk and what you verified. Leave the PR open.

Merge (prefer squash) via `pull_request_*`, else `gh pr merge`; delete the branch; confirm merged. Then wait for every default-branch run on the merge commit, deploys included (`gh run list --commit <sha>`, background `gh run watch <id> --exit-status`). Rerun an unrelated failure once. If it still fails or the change caused it, comment the run on the PR and raise a blocker offering a revert or fix-forward PR. Never push either to the default branch.

## 9. Report

Post a final PR comment (`gh pr comment <n> --body-file <comment.md>`, `--attach` final-state captures if visible): outcome (merge commit or why you stopped), CI links, preview URL and SHA, post-merge run results, requirement checklist, step 3 reviewer (and why if fallback), decisions since the PR opened, and what a reviewer should double-check.

Publish the evidence log and captures as one Artifact and link it; it's private, so the comment must carry the proof. If publishing fails, use `SendUserFile`. Unwatch before handing back if the PR is still open. End with the same summary and the PR link.

## Never

- Merge with `--admin` or bypass protection/rulesets.
- Commit or force-push to the default branch, or force-push a branch others pushed to.
- Use `--no-verify`, or disable, skip, or delete tests or lint rules.
- Merge with any check red or pending, on a stale preview, while unsure about production, or without an answer after asking.
