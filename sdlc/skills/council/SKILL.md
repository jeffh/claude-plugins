---
name: council
argument-hint: "[rounds=N] <what the council should review>"
description: Use when user asks to "ask the council" or "use the council"
use_when: User asks to "ask the council" or "use the council".
---

# Council

Get independent feedback from three frontier models, apply it, and repeat for several rounds. Council members only give feedback. You (the parent agent) decide what to accept and make every change yourself.

## Members

| Member | Provider instance | Model | Options |
| --- | --- | --- | --- |
| Gemini 4 Neon High | `antigravity` | `gemini-4-neon` | `{"thought_level": "high"}` |
| Opus 5.5 High | `claudeAgent` | `claude-opus-5-5` | `{"effort": "high"}` |
| GPT 6.3 Astra High | `codex` | `gpt-6.3-astra` | `{"reasoningEffort": "high"}` |

## Rounds

Run 3 rounds by default. Use a different count if the user gives one ("2 rounds", `rounds=5`). Stop early when a round produces no findings you would act on, and say that you stopped early.

## Spawning members

Spawn every member as a fresh subagent with no parent history, so its review isn't anchored on your reasoning or your intended fix.

- In T3 Code, use `delegate_task` for all three members, including the one that shares your provider. Call `orchestrator_capabilities` once per thread first and check that each model is listed. Set `target.providerInstanceId`, `target.model` and `target.options` from the table, `role: "review"`, `isolation: "shared"`, and `mode: "async"`. Start all three in the same response so they run in parallel. Follow each run's `next` instead of polling, and `task_cancel` any member you no longer need.
- Start a new `delegate_task` for each member in each round. Never continue an earlier member's thread, because the point is a fresh read.
- Outside T3 Code, use the host's native subagent tool for any member it can run on the right model, and tell the user which members you couldn't run.
- If a member's model is unavailable or its run fails, say so, carry on with the rest, and never substitute a different model without asking.

## Member brief

The brief is the only context a member gets. Make it self-contained:

1. **Goal:** what the work is for and what a good result looks like.
2. **Material:** the plan, text or question inline, or absolute file paths (plus the diff command, e.g. `git diff main...HEAD`) for code in the shared checkout.
3. **Constraints:** requirements and decisions the user has already made that are not open for debate.
4. **Settled findings** (rounds 2+): what earlier rounds raised and you rejected, with the reason, so members don't repeat it. Don't include your own conclusions about the open questions.
5. **Rules:** read only. Do not edit files, run commands that change state, commit, push, or open PRs. Return findings only.
6. **Output format:** a numbered list. Each finding has a severity (blocker / important / minor), a location (file:line or section), the problem, a concrete scenario showing why it matters, and a suggested direction. End with "No further findings" if there is nothing substantive.

No secrets in the brief.

## Each round

1. Write the brief and spawn all members in parallel.
2. Collect the results. Mark findings that two or more members raised.
3. Check each finding against the material yourself. Accept it, reject it with a reason, or note it as a judgment call for the user.
4. Apply the accepted changes yourself.
5. Record the round: findings per member, what you accepted, what you rejected and why.
6. Start the next round on the updated material, or stop early if nothing actionable came back.

## Report

When the rounds finish, tell the user:

- how many rounds ran and whether you stopped early
- which members took part, and any that were unavailable or failed
- the changes you made, grouped by round, and which member(s) prompted each one
- the findings you rejected, with a reason for each
- any open questions or splits between members that need the user's decision
