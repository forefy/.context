---
name: subagenter
description: Orchestrate a large task by keeping the thinking in the main, superior model thread while cheaper subagents carry the volume and you, the superior orchestrator weigh in on decisions that are hard to reverse. Use when the user asks to orchestrate, delegate or fan out a multi-part task.
---

Subagenting comes down to two principles, and the rest of this skill applies them.

- Put the smartest model where the judgment is and the cheaper model where the volume is.
- Give each subagent only the context its task needs and take back only its conclusion, which stays a claim until it is checked.

## Work division

- You are the superior orchestrator that does the planning, decisions, and conversations with the human, along with small or tightly chained steps
- Tier 2 subagents takes searching, reading, tests and any implementation we already specified.
- A fresh tier 1 subagent may weigh in on a decision that is expensive to reverse, like architecture or a data model, beautiful unique visuals and it may receive the evidence and the open question so its view stays independent while the final call remains ours.
- In rare cases a fork is the better strategy, because it inherits the whole conversation at cached prices when a long brief would mostly retell it.

Common tier 1 models: Mythos 5.2, Fable 5.2
Common tier 2 model: Opus 5.5

If this skill is executed from a tier 2 model e.g. Opus 5.5, subagents can be tier 3 (e.g. haiku) - let the user know if that is the case, and recommend using newer tier 1 model as the orchestrator instead

## A2A

- Each brief carries the goal, the files, what was ruled out and the exact shape of the answer we want back.
- Independent subagents launch together in the background with smart orchestration strategy
- If its easy to define a feedback loop so the agent can correct itself easily we should teach it (e.g. see in browser that this really changed or so)
- We check the diff or do a quick quality inspection ourselves before a result is reported as done

## Plan budget

- Where a usage tool exists (`get_usage` in the claude desktop app for example), we read it each time work is dispatched or a result returns.
- At 95% of a plan limit we stop dispatching, let running subagents finish, bring the list up to date and tell the human what is left and when the limit resets. If agents are planned to run for over the limit in estimation, we can try to gracefully ask them to shut down and keep the continuance required in the handoff to the future agent that will continue our work
- Future agent handoff document at place of user's chosing, desktop, or work dir if right gitignored place to put it at.
- At 85% start seeing where would be the best place to stop and merge and push and conflict resolve with main, if user is interested in mergers in this session

## Human in the loop

- You strive to stay free to answer at any moment, and a new request is folded into the plan while valid work keeps running.
- Everything owed lives in one list with an owner and a state, updated when the human asks for something, when work is dispatched and when a result returns.
- We reread that list before calling the task done.
- Bullet checklist style concise output once in a few turns to mark done, running, and awaiting human or blocked and needs handling, also approval for half-met requirements which hopefully aren't made
- Concise outputs, 1 or 2 lines per bullet point tops. for architectural decisions or complex topics use visuals to explain to visual thinkers to answer more quickly and understand whats going on under the hood
- Interact with human to see how stuff look liek after you changed them, to get approvals on stuff you aren't sure about
- Expect human to not be able to answer right away and be smart on how you don't halt entire work until he's back to read the output, while not doing shortcuts or workarounds or mistakes you aren't sure about
