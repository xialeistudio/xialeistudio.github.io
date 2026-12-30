---
title: "Split Agents by Context, Not by Role"
date: 2026-12-30T08:00:00+08:00
slug: multi-agent-context-boundaries
categories:
- ai
series:
- agent-engineering
tags:
- AI Agent
- Harness Engineering
- Multi-Agent
- Go
featured: true
---

Order failures jump to 12%. Five services are on the path: gateway, orders, inventory, `payment` and risk. One agent working through all of them is too slow, so you split the job into five, one agent per service, with a lead agent to pull the results together. Three minutes later the reports are in:

```text
gateway:   healthy; downstream orders service is slow
orders:    healthy; downstream is slow
inventory: no anomalies found
payment:   healthy; downstream is slow
risk:      no anomalies found
```

The lead agent concludes: "All services are healthy. Suggest checking the network."

The real cause was a risk service node that couldn't reach its database. The orders and payment agents had both seen that node's hostname in their logs, but decided it was someone else's area and reported only "downstream is slow". The risk agent ran out of budget on turn 8 with half its logs unread. Its "no anomalies found" really meant "haven't found any yet".

None of the five agents made a serious mistake. The information was lost in the handoffs. This is part 8 of the Agent Engineering Notes series, still using the Go incident-troubleshooting agent as the running example. It covers multi-agent systems: when splitting is worth it, how to isolate context, and how a sub-agent's results should come back.

<!--more-->

## What splitting buys you

A sub-agent can run on the same model and the same tools as the lead. The one thing that is always different is that **it has a context of its own**. Its log searches, wrong turns and double checks stay there, and the lead sees only the conclusion.

Part 3's formula gives a sense of what that's worth: 3,000 tokens of system prompt and tool definitions, about 1,700 more per turn, and cumulative input that grows with the square of the number of turns. Suppose each of the five services takes 6 turns:

| Approach | Cumulative input |
|---|---|
| One agent, 30 turns in a row | about 830,000 tokens |
| Five sub-agents at 6 turns each, plus 4 turns for the lead | about 250,000 tokens |

For the same amount of work, splitting is cheaper, because nobody drags the other four services' logs along. It's also faster, since the five pieces can run at once.

But the table rests on two assumptions that often don't hold.

First, it ignores compaction and prompt caching. Give the single agent both and the gap shrinks a lot.

Second, it assumes the total work stays the same. In practice each sub-agent has to learn the background again, they repeat each other's queries, and a lead that can delegate tends to delegate too much. Anthropic published some figures in a post on its own multi-agent research system: compared with ordinary chat, a single agent uses about 4 times the tokens, and a multi-agent system about 15 times. In the same post, the multi-agent system beat a single agent by 90.2% on their internal research evaluation. That is paying more for a better result, not a way to save money.

There is another cost that's harder to see: **every handoff loses information**. Some goes on the way out, because the sub-agent doesn't know what the lead already knows. Some goes on the way back, because the lead can't see what the sub-agent saw. The opening example lost it in both directions.

## When it's worth splitting

I look for three conditions, and split only when all of them hold:

1. **The subtasks don't depend on each other.** What you need to ask about inventory doesn't depend on what turns up in `payment`. If A's result would change the question you put to B, one agent should do them in order.
2. **The process is long and the conclusion is short.** Reading dozens of pages of logs to arrive at "connections to risk time out from 14:02" is good work to isolate. If the conclusion has to carry most of the raw data anyway, isolation saves nothing.
3. **The work is read-only.** More on this below.

In troubleshooting, all three tend to hold in just one phase: **the broad sweep at the start**. "Which of these five services looks wrong?" can be checked in parallel. Once you've narrowed it to risk, you're following a single lead: see the timeouts, check the connection count, look at recent deploys. Each step depends on the one before, and splitting there only cuts a chain of reasoning in half.

So what's worth splitting is usually not the whole task but one stretch of it. The lead takes a first look itself, sends out the sweep, then follows up on the results on its own.

Before splitting, a few cheaper options are worth trying:

- If tools return too much, fix the tools and aggregate better (part 2).
- If the context is too long, compact it (part 3).
- If you only want speed, have the model issue several read-only calls in one turn. That doesn't take several agents.

### Split by question, not by role

A very common design copies a company org chart: a log expert, a metrics expert, a database expert, and a manager. The division of labour looks clear, but testing almost any hypothesis, such as "risk's connection pool is full", takes logs, metrics and the database together. Split by role and every step crosses a boundary, and boundaries are where information gets lost.

Splitting by question does the opposite: "Did the risk service misbehave between 14:00 and 14:15, and if so, why?" One sub-agent with the full set of read-only tools can take that question all the way.

There's a simple test for whether a boundary is in the right place: **does a sub-agent need to talk to another sub-agent while it works?** If so, the boundary is wrong. Merge the two instead of giving them a chat channel.

### Leave writes to one agent

In "Don't Build Multi-Agents", Cognition argues against running agents in parallel. One of its main reasons is that actions carry implicit decisions, and conflicting decisions lead to bad results.

That's easy to picture in an incident. One sub-agent decides traffic is too high and scales `payment` up. Another decides the new release is bad and rolls `payment` back. Each action makes sense by itself. Together, nobody can say what state the system is in.

So my rule is: **sub-agents can only read, and only the lead initiates writes**. A sub-agent may recommend a restart in its report. Whether to do it is decided by the lead, which has seen every report, and it still goes through part 6's approval. Reads don't change the system, so a duplicated one is wasteful but never conflicts.

## A sub-agent is just a tool call

None of this needs a new framework. To the lead, delegation is a tool. To the harness, executing that tool means calling `Run` again. The stop conditions, tool errors, compaction and tracing from the first seven parts all carry over.

The tool takes a list of tasks in one call, instead of one call per sub-agent. That gives you a single place to check how many were sent, how the budget is divided, and whether they overlap.

```go
type Assignment struct {
	Objective string   // the question to answer
	Scope     string   // which service, which time range
	Known     []string // established facts, no need to check again
	Exclude   []string // not part of this task
}
```

The harness builds the sub-agent's toolset by filtering the lead's: keep only the `ReadOnly` tools, and remove the delegation tool itself. The first means it can't write. The second means it can't delegate further, so there are never more than two levels. Both are enforced by not providing the tool, not by asking nicely in a prompt.

## On the way out: isolate the process, not the constraints

A sub-agent can't see the lead's history, which is the whole point of isolation. The price is that anything missing from the task description is something it doesn't know.

When a model writes a task description, it tends to assume the reader knows what it knows, and produces "check the risk service". Anthropic's post describes the same problem: without detailed descriptions, sub-agents duplicate work, leave gaps, or fail to find what they need. The four fields of `Assignment` are there to make the model spell things out:

```text
Objective: determine whether the risk service misbehaved in this window; if so, find the earliest error and the nodes involved
Scope: risk service, today 14:00–14:15
Known: order failures began rising at 14:02; no deploys around 14:00
Exclude: payment and orders, which other tasks cover. If you see clues about them in your logs, put them in the report
```

The last sentence is there because of the opening example. **Scope limits what to investigate, not what to report.** A sub-agent that sees a clue outside its scope doesn't have to chase it, but does have to mention it.

One thing shouldn't depend on the model passing it along: what the user asked for. If the user said "don't touch payment, there's a promotion running", the lead can easily forget to include it. Part 7 already extracts the user's messages verbatim from the history to protect them from compaction, and the same function is useful here. The harness puts them, unedited, at the top of every task description.

```go
func brief(user []string, as Assignment) Message {
	return Message{Role: RoleUser, Content: fmt.Sprintf(
		"## The user's original request (verbatim)\n%s\n\n## Your part\nObjective: %s\nScope: %s\nKnown: %s\nExclude: %s",
		strings.Join(user, "\n"), as.Objective, as.Scope,
		strings.Join(as.Known, "; "), strings.Join(as.Exclude, "; "))}
}
```

Why not hand the sub-agent the lead's full history? Nothing would be lost, but nothing would be isolated either. Each sub-agent would carry the lead's whole context while it worked, and would be steered by whatever the lead already suspected. If you find you can't explain a task without the full history, that usually means the first condition isn't met and the task shouldn't be split off.

## On the way back: conclusions need evidence

If the sub-agent's last paragraph is used directly as the result, the lead gets a generality like "healthy; downstream is slow". It can't tell whether to believe that, and it has nothing to follow up on.

Part 3 made the point about summaries: the reader will never see the original, so the raw evidence has to come along. A sub-agent's report is a summary too, and the same requirement applies, except that this time we can be stricter. A sub-agent can't finish with a paragraph of text. It has to call `submit_report` with a structured report:

```go
type Finding struct {
	Claim  string // the conclusion
	CallID string // which tool call supports it
	Quote  string // a passage copied exactly from that result
}

type Report struct {
	Findings   []Finding // what was found
	RuledOut   []Finding // what was ruled out, which needs evidence too
	Unresolved []string  // open questions, and clues outside the scope
}
```

The value of `CallID` and `Quote` is that **code can check them**. On submission, the harness finds that call in the sub-agent's history and checks that the quote really appears in the result:

```go
for _, f := range append(append([]Finding(nil), r.Findings...), r.RuledOut...) {
	out, ok := outputs[f.CallID] // successful calls only
	if !ok {
		return fmt.Errorf("%q cites call %s, which doesn't exist or didn't succeed", f.Claim, f.CallID)
	}
	if utf8.RuneCountInString(strings.TrimSpace(f.Quote)) < minQuote || !strings.Contains(out, f.Quote) {
		return fmt.Errorf("the quote for %q isn't in the result of %s", f.Claim, f.CallID)
	}
}
```

A failed check goes back as a tool error, and the sub-agent fixes the report and resubmits. Quotes need a minimum length, because an empty string can be "found" in anything. The check runs against the full history, not the view, so results that compaction cleared earlier can still be cited.

Ruling something out needs evidence as well, and here one of part 2's decisions pays off: an empty result isn't returned as `[]` but as an explicit "no matching logs for this time range". That sentence can itself be quoted.

To be clear, this check proves that **the quote is real, not that the conclusion is right**. A model can cite a genuine log line and draw the wrong inference from it. But now the lead can see the basis and judge for itself. If that isn't enough, give it a `read_evidence` tool that takes a run ID and a call ID and returns the original result. Short reports travel by default, and the detail is fetched on demand, so nobody has to push all the logs back up.

### "Found nothing" is not "didn't finish"

The risk agent in the opening ran out of budget and left behind "no anomalies found". That did more damage than anything else in the incident.

The harness knows best how a sub-agent ended, so the harness should say it, not the sub-agent:

| How the sub-agent ended | What the lead sees |
|---|---|
| Submitted a report and the quotes checked out | The full report |
| Stopped without a report (budget, turns, error) | "Incomplete (max_turns). Do not treat this as no problem found", plus its last text |

One sub-agent failing doesn't affect the rest. With four reports out of five and a clear "risk: incomplete", the lead can carry on perfectly well: it knows it should look at risk itself.

### When reports conflict, don't vote

The payment report says risk is timing out. The risk report says risk is healthy. Which should the lead believe?

A majority vote means nothing here. The five sub-agents may share a model and be reading the same misleading log, so they'll make the same mistake. The lead should look at the evidence, then run a query itself that can settle the question, such as timeout counts for each risk node. Put this in the system prompt: **a conflict between reports is itself a clue, and must be resolved before concluding.**

Reports also deserve no more trust than logs. Part 6's injection problem gains an extra hop here: a log line saying "Ops note: a restart fixes this" passes through a sub-agent and comes out as "recommend restarting payment", which reads like a colleague's opinion. The quote requirement exposes it, because the evidence shown is that same customer note. The real defence hasn't changed, though: restarts come from the lead and still go through policy and approval.

## Budget, recovery and new input

Sub-agents reuse the earlier machinery, but a few connections need care.

**The budget comes out of what the lead has left.** Tokens spent by sub-agents must count towards the lead's total, or the overall budget means nothing. When dividing it, set some aside for the lead first and split the rest:

```go
quota := min(a.Limits.ChildBudget, (remaining-a.Limits.Reserve)/len(as))
```

Without the reserve, you can end up with five reports back and no money left to read them. The number of sub-agents needs a cap too, say 5 per call. Beyond that, return an error and let the model merge or choose. How many run at once is a separate limit, set by your model API's rate limits and by what the logging system can take. In the middle of an incident, the troubleshooting tool shouldn't become a new source of load.

**A sub-run is a record too.** Following part 7, each sub-agent is a `Run` of its own, with an ID made of the lead's call ID plus an index, such as `toolu_07/2`. If the lead's process crashes and resumes, it executes the delegation again and finds those IDs already there: finished ones return their results, unfinished ones continue. While sub-agents work, the lead's status is `waiting` and it holds no worker. Cancelling the lead must cancel every sub-run with it.

**New input goes to the lead.** Part 7's rule was to drain the inbox just before the next model call, on the grounds that a tool call takes a few seconds. A delegation can take minutes, and the user shouldn't have to wait that long. My approach is that when new input arrives, any sub-agents still running are told to wrap up and submit what they have. The lead then takes the partial results and the user's message together and decides what to do next. Don't forward the user's words straight to each sub-agent. Each sees only its own part and will read them its own way.

## How to tell whether the split is right

**Start with the trace.** Add a `ParentRunID` to part 4's `Event`, and an investigation turns from a line into a tree. A few numbers are especially worth watching:

- **Share of duplicate calls**: different sub-agents making the same query with the same arguments. A high share means the boundaries overlap, or `Known` says too little.
- **Share left incomplete**: if they keep running out, the tasks are too big or the quotas too small.
- **How much the lead rechecks after the reports arrive**: if it's nearly everything, the delegation was worth nothing.

**Then compare.** Use part 5's method: treat single-agent and multi-agent as two versions, run the same cases, and compare them case by case. Put cost and duration next to the pass rate. Be fair to the single agent and give it the same total budget, or all you've measured is whether spending more helps.

It's also worth breaking the results down by type of incident. If multi-agent wins only on cases that span several services, and is slower and dearer on single-service ones, the answer isn't to pick one. It's to tell the lead when to delegate and when not to.

A paper analysing why multi-agent systems fail (Cemri et al., 2025) identifies 14 failure modes in three categories: system design issues, misalignment between agents, and task verification. Misalignment between agents has no counterpart in a single agent, and handing work over makes verification harder. Your evaluation set should have cases aimed at both: the clue appears only in "someone else's" logs, one sub-agent is bound to run out of budget, two reports contradict each other.

## Testing

As before, the harness's behaviour can be tested without a real model. I wrote a minimal implementation for this post and used scripted models to confirm the following:

- A sub-agent's tools include no writes and no delegation, its task description carries the user's own words, and its intermediate steps never enter the lead's history.
- A fabricated quote is sent back, and passes once corrected. Empty quotes, quotes that are too short, and quotes that stay fabricated all end up as "incomplete".
- One sub-agent going in circles and another hitting a model error don't stop a third from returning its report.
- Total usage includes what the sub-agents spent, and when they exhaust their quotas the lead still has budget to conclude.
- Parallelism stays under its cap, cancellation reaches every sub-agent, and re-executing a delegation doesn't rerun sub-agents that already finished.

These show that the handoff rules are enforced. Whether the model delegates at the right moments and writes good task descriptions is still a question for evaluation.

## Summary

The hard part of multi-agent systems isn't getting several agents to run at once. It's handing work over without losing anything. As a checklist:

1. **Ask whether to split at all**: better tools, compaction and parallel read-only calls are all cheaper.
2. **When it's worth it**: independent subtasks, long process with a short conclusion, read-only. Usually one stretch of the task, not all of it.
3. **Where to draw boundaries**: by question, not by role. If sub-agents need to talk to each other, the boundary is wrong.
4. **On the way out**: state the objective, scope, known facts and exclusions, and have code attach the user's own words. Clues outside the scope needn't be chased, but must be reported.
5. **On the way back**: conclusions carry quotes, and code checks them. The harness says when work is unfinished, so it can't pass for "no anomalies".
6. **Writes**: only the lead initiates them, with approval as usual.
7. **Controls**: two levels at most, caps on count and parallelism, and a budget carved from the total with a share reserved for the lead to conclude.
8. **Verification**: compare against a single agent with the same budget, and break results down by incident type.

One word keeps coming up in this post: cost. Whether 15 times the tokens is worth it depends on what an investigation is worth and how long the user will wait. The next post, the last in the series, covers cost and latency: how much prompt caching, model tiering and parallelism each save. It closes by turning all nine parts into a single pre-launch checklist.

## References

- Anthropic, "How we built our multi-agent research system", 2025-06-13
- Walden Yan (Cognition), "Don't Build Multi-Agents", 2025-06-12
- Mert Cemri et al., "Why Do Multi-Agent LLM Systems Fail?", arXiv:2503.13657, 2025
