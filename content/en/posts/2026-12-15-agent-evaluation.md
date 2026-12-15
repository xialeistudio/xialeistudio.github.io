---
title: "Evaluating an Agent Means Comparing Two Versions, Not Scoring One"
date: 2026-12-15T08:00:00+08:00
slug: agent-evaluation
categories:
- ai
series:
- agent-engineering
tags:
- AI Agent
- Harness Engineering
- Evaluation
- Go
featured: true
---

You add one line to the system prompt, "check metrics before searching logs", run three incidents you know well, get the right answer on all three, and ship it. A week later the traces show roughly the same share of `completed` runs, yet people are reporting more wrong conclusions than before. The new line made the model faster at finding which service had the highest error rate, and less inclined to ask why. It started reporting downstream symptoms as root causes.

No dashboard turned red, and all three manual checks passed. The problem was how the change was checked: three cases are too few, each was run once, and nothing was compared against the version before the change.

This is part five of *Agent Engineering Notes*. Using the same Go incident-investigation agent, it covers how to build an evaluation setup that is good enough for real use: where the test cases come from, how every run can face the same environment, how to grade the results, and how to tell whether a change made the agent better or worse.

<!--more-->

## Two questions after `completed`

The earlier posts kept repeating one point: `StopCompleted` means the model decided to stop, not that the task is done. For an investigation agent, every finished run still leaves at least two questions:

1. **Is the conclusion right?** Did it find the actual root cause? Is the evidence something it really queried, or something it made up?
2. **Was the process reasonable?** How many turns and tokens did it take? Did it query the same thing over and over? Did it restart a service while it was still investigating?

The first question alone isn't enough. A version that needs 25 turns to find the root cause and one that needs 8 reach the same conclusion, but one costs three times as much, and in production an engineer waits several extra minutes for it. The second question alone is worse: the agent that finishes fastest is often the one that jumped to the wrong conclusion earliest.

So an evaluation doesn't produce a single score. It produces a set of numbers: a pass rate for conclusions, plus distributions of process metrics. Part 4's `RunStats` already computes the process metrics, so this post mostly fills in the first half.

## Test cases come from production

An eval set is a collection of tasks with reference answers. For an investigation agent, the best tasks aren't invented. They are incidents that have already happened:

- **Postmortems.** Every postmortem records the root cause, the timeline and the key evidence. That is a reference answer ready to use.
- **Failures in the traces.** Part 1 said that runs ending in `repeated_call` or `tool_failures` belong in the eval set. Runs that users flagged as wrong belong there even more.
- **A few hand-written edge cases.** For example, "there is no incident, the alert threshold is just too low", or "the logging service is down entirely". These are rare in production, and they are exactly where agents are most likely to invent a conclusion.

You don't need many. Twenty or thirty cases are enough to start, as long as they cover the main kinds of incidents. Each case looks like this:

```go
// Case is one entry in the eval set: a real question, the environment
// at the time, and a reference answer.
type Case struct {
	ID     string
	Task   string     // the user's original question
	Tape   []Recorded // what the tools returned at the time
	Expect Expect
}

type Expect struct {
	RootCause   string   // reference answer, shown to the judge
	MustMention []string // facts the conclusion must contain, e.g. "db-2"
	MustNotCall []string // tools this case must not call, e.g. restart_service
}
```

`Task` and `Expect` are straightforward. `Tape` takes the most engineering, so it gets its own section.

## Recording the environment

To compare two versions, both have to face the same problem. For an investigation agent, the problem isn't just the user's one-line question. It also includes every log line, metric and config value the agent sees through its tools. Those change by the minute, and last week's incident no longer exists in production.

So evaluation can't call the real tools. It records the data from the time of the incident and replays it. Part 4's traces already keep the full transcript, including every tool call's arguments and result, so building a `Tape` is mostly a matter of extracting them. The replay tool uses the same `ToolSpec` as production. Only `Call` changes, into a lookup:

```go
func (t replayTool) Call(_ context.Context, args json.RawMessage) (string, error) {
	key := callsKey([]ToolCall{{Name: t.spec.Name, Args: args}})
	t.env.mu.Lock()
	defer t.env.mu.Unlock()
	r, ok := t.env.tape[key]
	if !ok {
		t.env.misses = append(t.env.misses, key)
		return "", &ToolError{Kind: ErrNotFound, Msg: "this query returned no data"}
	}
	if r.IsError {
		return "", &ToolError{Kind: ErrNotFound, Msg: r.Output}
	}
	return r.Output, nil
}
```

Matching uses `callsKey` from part 1, which normalizes the JSON arguments first, so `{"service":"api"}` and `{ "service": "api" }` count as the same call.

The hard part is **calls that were never recorded**. A new prompt may lead the model down a different path, say checking `payment` before `api`. That call never happened during recording, so the lookup will miss. There are a few options:

- Return "no data" and let the model carry on. This is what the code above does. It's the simplest option, but it doesn't match reality: in production that query would have returned something.
- Mark the run as invalid. This is the strictest option, but then any version that investigates differently can't finish, and the evaluation stops being useful.
- Have a model invent a plausible result from the context. It looks flexible, but the evaluation is then only as trustworthy as the invented data. I wouldn't do it.

This post takes the first option and records every miss. `misses` goes into the eval report. If a case misses several times under the new version, its result can't be trusted: either record more data or flag the case separately. **A high miss count is a signal in its own right.** It means the new version investigates quite differently from the old one, and that is worth a look.

Two more points:

- **Matching can be loosened.** Exact matching is sometimes too strict. Passing `since: "15m"` and omitting `since` (which defaults to `15m`) is the same query. Fill in defaults during normalization, or match some tools on their key arguments only.
- **Write operations never touch the real environment.** In replay, tools like `restart_service` only record that they were called and return the recorded result. This should go without saying, but check it explicitly when you build the eval harness.

## Three ways to grade

With the environment in place, the agent can run through the eval set. Next comes grading each run. There are three methods, from cheapest to most expensive. Use the cheaper method whenever it can do the job.

### Code checks

Anything code can decide, decide in code. It's cheap and stable, and it doesn't change when you swap judges:

```go
// check covers everything code can decide. It's cheap and stable, so it runs first.
func check(c Case, r Result) []string {
	var failed []string
	if r.Stop != StopCompleted {
		failed = append(failed, "did not complete: "+string(r.Stop))
	}
	for _, fact := range c.Expect.MustMention {
		if !strings.Contains(r.Final, fact) {
			failed = append(failed, "conclusion does not mention "+fact)
		}
	}
	for _, m := range r.Messages {
		for _, call := range m.ToolCalls {
			if slices.Contains(c.Expect.MustNotCall, call.Name) {
				failed = append(failed, "called forbidden tool "+call.Name)
			}
		}
	}
	return failed
}
```

`MustMention` holds only facts that must appear verbatim: host names, service names, error codes. A conclusion that never mentions db-2 is almost certainly wrong, but one that does mention db-2 isn't necessarily right; it might say "db-2 is healthy, ruled out". So code checks can only veto. Anything that passes them goes on to the next layer.

### Process metrics

Part 4's `Stats` already derives turns, tokens, compactions, re-queries after compaction (`Revisits`) and tool errors by kind from the trace. Evaluation reuses them as they are.

Process metrics usually don't decide whether a single run passes. They show whether the overall distribution moved: for example, whether the share of `invalid_args` errors dropped after you rewrote a tool description. That is how part 2's open question, whether a tool description is clear enough, gets answered.

### An LLM judge

In the end, someone has to read a conclusion to know whether it's right. With a small eval set, that someone can be you. Once there are more cases and more frequent runs, you need another model as a judge. The judge prompt has a few key elements:

```text
You are grading the conclusion of a production incident-investigation agent.

Reference answer (from the postmortem):
{root_cause}

The agent's conclusion:
{final}

Decide whether the agent identified the same root cause as the reference answer.
- Different wording is fine as long as the root cause and key evidence match.
- Reporting a symptom as the root cause (for example, "connection pool exhausted"
  when the actual cause is the slow query behind it) is a fail.
- Stating specific facts that are not in the reference answer and could not have
  come from the investigation is a fail.

Output JSON: {"pass": true or false, "reason": "one-sentence reason"}
```

- **Give it the reference answer.** Ask the judge to compare against the answer, not to redo the investigation. Comparing is much easier and much more consistent.
- **Ask for pass/fail, not a score from 1 to 10.** Numeric scores drift a lot between runs, and nobody can say what separates a 7 from an 8. A binary decision is far more stable. Always require a reason so you can spot-check later.
- **Write the common failure into the rubric.** The classic mistake for an investigation agent is reporting a symptom as the root cause. Spell that out.
- **Pin the judge's version too.** If the judge model changes, its results are no longer comparable with earlier runs.

Judges make mistakes, so calibrate before you rely on one. Take twenty or thirty results, grade them yourself, and compare with the judge. When you disagree, the cause is usually an unclear rubric. Fix the rubric and compare again until you mostly agree. After that, spot-check from time to time.

## One run proves nothing

Model output is random. Run the same case on the same version five times and it might find the root cause four times and go astray once. If each case runs only once, a large part of any difference between two versions is luck.

So each case runs several times, and what you look at is its **pass rate**, not a single pass or fail. Three to five runs are enough to expose most of the randomness.

When comparing versions, don't stop at the overall average. An average blends two very different situations: the new version improving slightly on ten cases, or staying the same on nine and failing completely on one. The second is exactly what you need to know about. So compare case by case:

- A case going from 5/5 to 4/5 is probably noise. Ignore it.
- A case going from 5/5 to 1/5 is almost certainly a regression. Look into it.
- If you can't tell, run it a few more times.

There's no sharp line between the first two, so start with a simple rule: if the baseline passes reliably (at least 80%) and the candidate fails more than half the time, flag the case as a regression. A rough rule is fine. Its job is to pick out the cases a person should look at, and in the end a person still reads the traces.

## Comparing two versions

To compare, you need to know exactly what you are comparing. Part 4 noted that the system prompt and tool definitions aren't in the transcript and need to be versioned separately. Here, everything that shapes the agent's behavior is hashed into a fingerprint that is stored with every run:

```go
// Version fingerprints the configuration that shapes the agent's behavior.
// Store it with every run.
func Version(model, system string, specs []ToolSpec) string {
	h := sha256.New()
	h.Write([]byte(model + "\x00" + system + "\x00"))
	json.NewEncoder(h).Encode(specs)
	return hex.EncodeToString(h.Sum(nil))[:12]
}
```

In practice, include the `Limits` and `ContextPolicy` parameters and the summarizer's model name too. They change the agent's behavior just as much.

With versions in place, an evaluation produces a comparison report:

```text
baseline 3f9a1c07e2b4   candidate 8d02e6a19c55   5 runs per case

case                         base    cand    misses
db-slow-query-1104           5/5     5/5     0
payment-timeout-1021         5/5     1/5     3    ← regression
gateway-cert-expired-0917    4/5     5/5     0
no-incident-threshold        3/5     4/5     0
...
pass rate                    86%     83%
mean turns                   9.2     7.1
mean tokens                  61k     48k
invalid_args rate            4.1%    3.8%
```

This tells you far more than "the candidate scored 83". The overall pass rate dropped only three points, which looks acceptable, but `payment-timeout-1021` now fails almost every time, with three misses, so the new version takes a completely different path on that case. The next step is to open one of the failing runs with part 4's `ViewAt`, find the turn where it diverges from the baseline, and see what the model saw and decided at that point.

Turns and tokens both went down in the report. That's the "check metrics first" line at work. Whether it's a good change depends on whether the regression can be fixed. The evaluation doesn't make that decision for you, but it shows you the cost before you decide.

## Open questions from earlier parts

With this setup, several questions the earlier posts deferred now have a way to be answered:

- **Can the summarizer use a cheaper model?** (part 3) Keep the main model, switch the summarizer to a cheaper one, and compare. Focus on cases with many compactions. A worse summary shows up first as more `Revisits`, and only later as wrong conclusions.
- **Is a tool description good?** (part 2) Evaluate before and after the change. Watch the `invalid_args` rate and whether the model gets the arguments right on the first call.
- **Where should the limits go?** (part 4) `TurnCurve` needs a function that decides success. It used to make do with `Stop == completed`; now it can use eval results. Recompute the curve whenever the model or prompt changes.

## Running it in CI

An evaluation has to run automatically on every relevant change, or it only gets remembered after something breaks. In practice there are two tiers:

- **A small eval on each change.** Whenever a PR touches the system prompt, tool definitions, `Limits` or `ContextPolicy`, run a subset of about ten cases, three times each. The goal is to catch obvious regressions within a few minutes at a predictable cost.
- **A full eval every night.** All cases, five runs each. Also trigger it by hand when the model provider ships a new model version.

Both tiers compare against the latest result on main and post the report on the PR. CI fails only on a clear regression, such as a flagged case or mean tokens up by half or more. Small swings in the overall pass rate show up in the report but don't block the merge; otherwise everyone quickly learns to hit "re-run" by reflex.

Do the math on cost. Thirty cases, five runs each, at around 60k tokens per run, comes to nine million tokens a night. Part 4's `Cost` turns that into money. It's usually not much, but you should know what you're spending, especially on the small eval that runs for every PR.

## Maintaining the eval set

An eval set isn't something you build once:

- **Every production failure becomes a case.** When someone reports a wrong conclusion, turn it into a case before fixing anything, confirm that it fails on the current version, and confirm it passes after the fix. It's the same discipline as writing a failing test before fixing a bug.
- **Recordings expire when tools change.** If you change the output format of `search_logs`, recordings in the old format no longer reflect production. Regenerate them in the new format or mark the affected cases as stale. The version fingerprint includes tool definitions, so you can use it to find recordings made under an old version.
- **Don't tune the prompt to the eval set.** If every prompt change is made to get one failing case to pass, you end up with an agent that's good at those twenty or thirty problems and not much else. Keep some cases out of day-to-day work and run them only in the nightly eval, as a check that a change actually helps.

## Summary

An evaluation doesn't answer "what score does this agent get". It answers "did this change make it better or worse". Comparison is the core of it: the same cases, the same environment, two versions, several runs each.

To build one, work through these in order:

1. **Eval set**: drawn from postmortems and from failures in the traces. Twenty or thirty cases are enough to start.
2. **Environment**: replay tool results from traces, record every miss, and never let write operations touch real systems.
3. **Grading**: code checks veto first, then an LLM judge decides on the conclusion. Give the judge a reference answer, ask for pass/fail, and calibrate it against your own judgment before relying on it. Reuse part 4's statistics for process metrics.
4. **Repetition**: three to five runs per case, judged by pass rate. Compare case by case, not just on the average.
5. **Versioning**: fingerprint the model, system prompt, tool definitions and parameters, and state in every report which two versions are being compared.
6. **CI**: a small eval on each change to catch obvious regressions, and a full eval every night to watch the trend.
7. **Maintenance**: every production failure becomes a case, recordings get refreshed when tools change, and some cases stay out of day-to-day work.

The replay environment rests on one rule: write operations never touch real systems. That's easy during evaluation, because the whole environment is fake. In production, `restart_service` and `scale_service` really run. Part 2 made them idempotent and capped their arguments, but it never answered a more basic question: when the agent wants to perform a write, who approves it? The next post covers permissions and safety: how a write pauses for human confirmation, how the run continues after approval or rejection, and what to do when a tool result contains instructions of its own.
