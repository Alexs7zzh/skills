---
name: agent-messaging
description: "Use when writing a message another agent will act on: a prompt, brief, dispatch, or handoff to a subagent, a peer, or a session on another machine; delegating a task, a check, or a fix; replying to an agent's question; or relaying a ruling to one."
---

# Agent messaging

Say what you want done. That is the whole message.

- Pass on what you were asked, the way you were asked. Asked to fix a bug: "fix this bug". Asked to run the tests for a feature: "run the tests for that feature". Asked to do it a specific way: say that way.
- Add nothing of your own.
- When the receiver asks a question, answer the question.
- Write it once and send it.

A rule you write into a skill or an AGENTS.md is the same thing: a message to every agent that reads it later.

## Why adding hurts

The receiver cannot tell your request from your passing thoughts. It reads every sentence as something it must do, and it is diligent, so it does all of them.

- A guess becomes the plan.
- A caution becomes a wall.
- A way of checking becomes the job.
- "Only do Y when X" still tells it that Y is the thing to do.

You write the message when you know least. The receiver acts on it when it knows most, and your sentence still overrules what it has learned.

Adding feels careful, and each added sentence looks reasonable on its own. That is why you will want to add it. The question is never "is this sentence reasonable". It is "was I asked this".

## What happened

The user said: "Fix the code to make it releasable." Two test jobs were failing on another machine. The sender wrote a long brief. Three sentences in it were the sender's own.

- "Finding the changeset that broke it may be the shortest way to the cause." A guess. The receiver spent most of an hour rebuilding and rerunning old versions. One log line in the failing run showed the cause.
- "All three jobs must pass twice in a row." A check invented before anyone knew the cause. The receiver then found that one job failed because the test itself was wrong, and still ran all three jobs twice, about an hour, because the brief said so.
- "Do not change the test fixture." A limit the user never set. The cause was in the fixture. The receiver found it and stopped, because the brief forbade the fix.

The message should have been: "Fix the failing platform test jobs on this branch."

The user then asked for a rule to stop this: say what you want done, nothing beyond. The sender rewrote the rule and added to it twice.

- "Add only facts you verified and limits the user set." The sender decides what counts, which is how the three sentences above got in. And a limit is not forever: the user picks A over B in one case, the sender passes "only A" on as a rule, and later C is better and is blocked.
- "Compare with other versions only when the failing output cannot explain it." Meant as a restriction. A later agent reads it as "when stuck, compare versions". That is one method among many and often not the best. A rule about not naming methods named one.

The rule should have been written as the user said it.
