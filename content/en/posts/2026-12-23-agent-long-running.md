---
title: "Long-Running Agents Should Be Built to Be Interrupted"
date: 2026-12-23T08:00:00+08:00
slug: agent-long-running
categories:
- ai
series:
- agent-engineering
tags:
- AI Agent
- Harness Engineering
- Durable Execution
- Go
featured: true
---

At 2:00 a.m. the troubleshooting agent reaches turn 9, asks to restart `payment`, and pauses for approval. At 2:05 the agent service itself ships a new version and the process restarts. At 2:20 the on-call engineer clicks approve and adds a message to the conversation: "Also check the risk service, it was alerting too."

What happens next? If the investigation only existed inside a goroutine, it's gone, and the approval has nothing to land on. If the history was saved but two processes both hear "you can continue", each runs its own copy, and each may restart the service. And the extra message may simply be dropped: the last entry in the history is a tool call that has no result yet, and a user message can't go there.

This is part 7 of the Agent Engineering Notes series, still using the Go incident-troubleshooting agent as the running example. This post covers long-running tasks: what state to save and when, where to pick up after a crash, how to keep several processes from stepping on each other, and how to accept new input partway through a run. The approach in one line: instead of trying to keep a run from being interrupted, **make it safe to interrupt at any step**.

<!--more-->

## A run is a record, not a process

In the first six parts, a run was one call to the `Run` function, and it lived as long as that call did. Long-running tasks turn this around. The run is a record in a database, and a process is just a worker that picks it up for a while and moves it forward a few steps. Workers come and go; the record stays.

So what goes in the record? Part 1 said that `Messages` is the agent's entire state. That holds for the model. For the harness it now needs an addendum, because the loop also has a few local variables that vanish when the process exits.

```go
type Run struct {
	ID       string
	Status   Status       // queued | running | waiting | done
	Stop     StopReason
	Turns    int
	Usage    Usage
	Context  ContextState // part 3's compaction state, with exported fields so it serialises
	Version  string       // part 5's version fingerprint
	Epoch    int64        // how many times it has been claimed; used below to spot stale workers
	Attempts int          // consecutive claims that made no progress
}
```

To decide whether a variable needs saving, ask whether it can be recomputed from the history:

- **If it can, don't save it.** The write ledger, the repeated-call count and the list of rejected operations all come from one pass over the history. A second copy is one more thing that can disagree with it.
- **If it can't, you must save it.** Token usage isn't in the history, so without saving it, every resume resets the budget to zero. Compaction state is the same: the summary was written by a model, and regenerating it costs money and produces different text.

## Save every step, derive the next one from the history

Earlier parts already settled half of the timing. Part 2 required the assistant message to be persisted **before** any tool runs, so that call IDs stay stable. The full picture is two writes per turn:

1. after the model responds, write the assistant message and update turns and usage;
2. after the tools finish, write their results.

The messages and the `Run` update belong in one transaction. Written separately, a crash in between leaves you with a message whose tokens were never counted.

How does a resumed run know where to continue? The instinct is to save another field saying which step it was on. You don't need one. The last message in the history is enough:

```go
func next(msgs []Message) Step {
	last := msgs[len(msgs)-1]
	switch {
	case last.Role != RoleAssistant:
		return StepModel // a user message or tool results: call the model
	case len(last.ToolCalls) > 0:
		return StepTools // tool calls without results: run them
	default:
		return StepFinish // the model gave its conclusion: finish
	}
}
```

The main loop becomes: call `next`, do one step, save it, repeat. The big advantage is that **normal execution and crash recovery are the same code**. A first start, a resume after approval and a restart after a crash all read the history, look at the last message and carry on. If recovery were a separate code path, it would hardly ever run, and on the day you needed it, it would probably be broken.

This inference depends on one thing: a tool call at the end of the history must always mean "not run yet, and should be". Two of part 1's exits break that. When the loop stops with `truncated` or `repeated_call`, unexecuted calls are left at the end too. If nothing is done about them and someone later continues the run, `next` will treat half a truncated call as pending work. So when stopping for either reason, add a "not executed" result for those calls and record the stop reason, all in the same transaction.

Truncation hides another trap. Half-finished arguments aren't valid JSON, and if you hold them in a Go `json.RawMessage`, marshalling returns an error. The model's output was truncated, but what you see is a storage failure. Before saving, replace invalid arguments with a valid placeholder and keep the original text in the trace.

## Crashing in the middle of a tool call

With that scheme, what does a crash cost at each point?

| Moment of the crash | After resuming | Cost |
|---|---|---|
| Before the model responds, or before the response is saved | Call the model again | One extra model call |
| While a read-only tool is running | Rerun the whole turn | One extra query |
| While a write tool is running | Rerun the whole turn, deduplicated by idempotency key | See below |
| After tool results are saved | Go straight to the next turn | None |

The first two rows are fine. The third is the hard one. Part 2's approach to idempotency was to look up the change record, execute if there wasn't one, then write the record. It noted a remaining window: crash after the restart succeeds but before the record is written, and the service restarts again on resume. With several processes the window is easier to hit, because two of them can look, both find nothing, and both execute.

The fix is to reverse the order: **claim first, then execute**.

```go
fresh, prev, err := t.Changes.Begin(ctx, key) // insert an "in progress" row; key is unique
switch {
case err != nil:
	return "", err
case !fresh && prev.Finished:
	return prev.Output, nil // already done: return the previous result
case !fresh:
	return "", &ToolError{Kind: ErrUnknownOutcome,
		Msg:  "The previous attempt was interrupted; it is unknown whether the restart happened",
		Hint: "Check pod start times with inspect_service before deciding whether to request it again"}
}
// ... perform the restart, then mark the row finished
```

Now the same call executes at most once. The price is a third possible outcome: **unknown**. A claim with no result means the last attempt broke off partway, and the restart may or may not have happened.

A conventional program can usually only raise an error here and wait for someone to look. An agent has an advantage: looking into things is what it does. Tell the model honestly that the outcome is unknown, point it at the pod start times, and it can settle the question on the next turn. What you shouldn't do is guess on its behalf. Report a failure and the model restarts the service again; report success and later judgements may rest on a restart that never happened.

If the deployment system accepts idempotency keys itself, pass the key through and let it deduplicate. That's still the best option.

## Only one process may advance a run

Workers claim runs from the database, and a claim comes with a lease: valid for 60 seconds, say, and renewed periodically while the worker is busy. When a worker crashes it stops renewing, the lease expires, and another worker can take over.

A lease alone isn't enough. Worker A may not be dead, only stuck: a long GC pause, a suspended VM, a network outage. The lease expires, B takes over, and then A wakes up believing it still owns the run and keeps writing. With two processes appending in turn, the history is corrupted.

So each claim increments `Epoch`, and each write checks it:

```sql
UPDATE runs SET turns = $1, usage = $2, attempts = 0
WHERE id = $3 AND epoch = $4;   -- 0 rows affected: someone else has taken over
```

After B claims the run, the epoch is 8. A tries to write with 7, affects zero rows, and the whole transaction rolls back. On that error A should exit immediately and write nothing more. This isn't a stop reason, because the run hasn't stopped. Someone else is running it.

The epoch protects the history in the database, but not the outside world. If A froze just as it was sending the restart, that request still goes out when it wakes. What helps there is the claim from the previous section: when B executes the same call it finds the row already present and doesn't send another. **Leases reduce duplication, epochs protect the history, and idempotency keys protect external systems.** Each covers its own part.

### A deploy is not a cancellation

During a deploy the process receives a shutdown signal. Wire that straight into part 1's `ctx` and every investigation in progress ends as `canceled`, as if all your users had pressed stop at once.

These are two different things. A user cancelling is an operation on the run: write it to the record and set the status to `done`. A process exiting is an operation on the worker: finish the current step, save, release the lease, put the status back to `queued`, and let a process on the new version pick it up. If the current step outlasts the deploy's grace period, just exit. That's an ordinary crash, and those are already handled.

The new process may have a different system prompt and different tool definitions. The system prompt is data, so you can store it with the run and use the same one from start to finish. Tools are code and can't be stored that way, so changes to tool arguments need to stay compatible with older calls. Mark runs that span versions in the trace, and leave them out of part 5's version comparisons.

## The budget belongs to the run, not the process

Once turns and tokens live in `Run`, accumulating them across resumes comes for free. A few things are still easy to get wrong.

**Waiting isn't execution time.** If you have a limit like "run for at most 30 minutes", twenty minutes of waiting for approval shouldn't count, or the first thing that happens after approval is a timeout. If you also need to cap total elapsed time, use a separate deadline and keep the two concepts apart.

**Budgets don't catch crash loops.** Suppose some tool result crashes the process whenever it's parsed: claim, crash, lease expires, claim, crash. No attempt reaches a save, usage never grows, and the budget never triggers. That's what `Attempts` is for: increment it on claim, reset it on a successful save, and after three claims in a row without progress, end the run with a new stop reason, `worker_crashed`, and raise an alert.

**Tell the model when the budget is raised.** Part 1 said a user can add budget to an exhausted run and continue. But part 3 added a wrap-up turn, which leaves a line in the history saying "the task stopped because of max_turns; you can no longer call tools". Continue from there and the model may well take it at its word. So when continuing, append a message: "The budget has been increased and you can call tools again. Pick up from the unfinished items above." The history is append-only, so the old line stays.

## Async: close the page, the investigation continues

Once a run is a record, the API changes too. Starting an investigation no longer waits for the result. It returns a run ID immediately, and everything after that refers to the ID:

- **Following progress.** The history is append-only, so every message has an increasing sequence number. A client subscribes with "I've seen up to 17", and after a dropped connection it continues from 18, with nothing lost or repeated.
- **Cancelling.** Closing the page means the user stopped watching, not that they cancelled. Cancellation is an explicit request, written to the record and noticed by the worker at the next step boundary. To make it take effect faster, check for it when renewing the lease and abort the model call in progress.
- **Notifying.** When the run finishes or needs approval, the caller sends the notification. Part 6 argued against giving the agent a way to send messages out, and that still holds.

While awaiting approval, the run's status is `waiting`. It occupies no worker, and no goroutine is sleeping on its behalf. Waiting two days costs the same as waiting twenty minutes. When the decision arrives, write it to the approvals table and set the status back to `queued`. That's all.

## Where new input goes

Back to "also check the risk service". A user can add something at any moment, but the history can't be written at any moment. Model APIs require a tool call to be followed immediately by its result; put a user message in between and the request is rejected.

So new input goes to an inbox first, not straight into the history. The worker moves it across at a suitable moment, deleting from the inbox and appending to the history in one transaction. What counts as suitable depends on the state of the run.

**The run is executing.** Drain the inbox just before the next model call. All tool results are in by then, a user message is legal, and the model sees it on the next turn. By default, don't interrupt the action in progress; a tool call usually takes only a few seconds.

**The model is just giving its conclusion.** The user adds something while turn 11 is being generated, and turn 11 turns out to be the last. Mark the run done right away and that message sits in the inbox forever. So finishing has to check the inbox in the same transaction: mark it `done` only if the inbox is empty, otherwise drain it and keep going.

**The run is awaiting approval.** This is the opening scenario, and the hardest case. The history ends with the pending call, so a user message doesn't fit. Holding it until after the approval is no good either: if the user said "don't restart, we've just found it's the risk service timing out", that restart shouldn't happen at all.

My choice is that **new input withdraws any approval request that hasn't been executed yet**. The model didn't have this information when it asked for the restart, so the basis for the request has changed. The harness adds a result for each pending call, then appends the user's message:

```go
func withdrawn(calls []ToolCall) Message {
	m := Message{Role: RoleTool}
	for _, c := range calls { // every call needs a result, or the API rejects the request
		m.ToolResults = append(m.ToolResults, ToolResult{CallID: c.ID,
			Content: "Not executed: the user added new information while this was awaiting approval. Reconsider in light of the message below."})
	}
	return m
}
```

If the model still wants the restart after reading the message, it asks again, and the reason the approver sees now takes the new information into account. The cost is possibly one more approval. What you get is never executing a write whose justification is out of date.

Two details go with this. A withdrawal is not a rejection, so don't add it to part 6's list of rejected operations, or the model won't be able to ask again. And approvals are bound to a call ID, so one that arrives after the withdrawal matches nothing pending. The UI should say "request withdrawn", not report success.

In the opening scenario the approval and the message arrive almost together. Under this rule, as long as the restart hasn't started, it is withdrawn.

**The run has finished.** If the user reads the conclusion and asks a follow-up, put it in the inbox and set the status back to `queued`. The history simply continues, no different from any other resume.

### Added requirements must survive compaction

Part 3's compaction keeps only `transcript[:head]`, the original task, verbatim. That was enough when there was no input partway through. Now a user might say "don't touch payment, there's a promotion running" on turn 12. Dozens of turns later that line falls into the summarised range and becomes "the user added some requirements", or disappears.

What the user asked for is like a write operation: it can't be left to the summary. The treatment is the same too. Code extracts every user message from the history and puts the original text in the handoff message, next to the `ledger`. Exclude anything the harness itself wrote in the user role, such as the wrap-up request, which means those messages need a marker for their source.

### Resuming after a long gap

By the time a run resumes, two hours may have passed since its last step. The model has no sense of time; as far as it can tell, the last tool result came in just now. So when the gap exceeds some threshold (ten minutes, say), the harness appends a line: "2 hours 10 minutes have passed since the last step. State you checked earlier may have changed; verify it again before drawing conclusions or making changes."

## Should you use an existing framework?

If you know durable execution engines like Temporal, much of this will look familiar: persistence, retries, leases and waiting for external signals all come built in. If your team already runs one, wrap each model call and tool call in an activity, turn approvals and new input into signals, and you can skip most of the code in the first half of this post.

But a framework won't answer some of the questions for you: how to tell the model about a half-finished write, whether an old approval still counts once new input arrives, how a user's added requirement survives compaction. Those are the agent's semantics, and you have to decide them on any foundation.

Without an engine, a relational database is enough: five tables, for runs, messages, inbox, approvals and change records. One agent step takes seconds, so database writes will hardly ever be the bottleneck.

## Testing: kill it at every step

"Safe to interrupt at any step" is a strong claim, but fortunately an easy one to test. Use a scripted model to run a fixed investigation that includes one restart. Place a crash point before and after every storage write, and before and after the restart itself. The first run crashes at point 1 and is then resumed to the end; the second crashes at point 2; and so on until every point has been hit:

```go
for n := 0; ; n++ {
	w := newWorld()
	w.crashAt(n)
	w.drive()           // run until crash point n
	if !w.crashed {
		break           // every crash point has been tried
	}
	w.drive()           // another worker picks it up
	w.checkCompleted(t) // completes normally, right turn count, every call has a result
	w.checkRestarts(t)  // at most one restart; if none, the model must have been told "unknown"
}
```

I wrote a minimal implementation for this post, with an in-memory store in place of the database. A four-turn investigation has 22 crash points. The run recovered and completed from every one of them, and the restart never executed twice. Two of the points fall between claiming and finishing, and there the model was told "unknown", as designed.

A few more tests cover concurrency and input. A stale worker's write fails and leaves the history unchanged. When new input arrives during an approval wait, the restart doesn't run, and a late approval has no effect. When new input arrives while the model is writing its conclusion, the run doesn't end but goes one more turn.

These tests take under a second to run and are worth having in CI on every commit. If someone later adds a side effect between two saves, they'll be the first to notice.

## Summary

Reliability in long-running tasks doesn't come from a process that never dies. It comes from every step being safe to throw away and redo. As a checklist:

1. **What to save**: the history, plus whatever can't be computed from it (usage, compaction state, version). Don't store what you can derive.
2. **When to save**: once after the model responds and before tools run, once after the tools finish, with messages and counters in the same transaction.
3. **Where to continue**: derive the next step from the last message, so normal execution and recovery share one code path.
4. **Writes**: claim first, then execute. If execution broke off partway, tell the model the outcome is unknown and let it check.
5. **Concurrency**: leases decide who runs, epochs block stale writes, idempotency keys protect external systems.
6. **Budget**: accumulate it on the run and leave out waiting time. Count consecutive crashes separately, because the budget won't catch them.
7. **New input**: inbox first, moved into the history at step boundaries, with one last check before finishing. Input during an approval wait withdraws the old request. The user's own words never go through the summary.

At this point an agent can run for a long time, and that brings a new problem. When one investigation spans five services and everything goes into a single context, the threads interfere with each other however good the compaction is. The natural idea is to split the work across several agents. The next post covers multi-agent systems: when splitting is worth it, how to isolate context, and how a sub-agent's results get back.
