---
title: "With Caching, an Agent's Cost Is in New Tokens, Not Long History"
date: 2026-12-31T08:00:00+08:00
slug: agent-cost-latency
categories:
- ai
series:
- agent-engineering
tags:
- AI Agent
- Harness Engineering
- Prompt Caching
- Go
featured: true
---

The troubleshooting agent kept getting "the last ten minutes" wrong, so someone added a line at the top of the system prompt:

```text
Current time: 2026-12-31 14:31:07
```

It was a tiny change. The evaluation pass rate didn't move, and it shipped. At the end of the month, the bill showed each investigation costing four times what it used to. There had been no errors and no alerts, and the agent behaved exactly as before.

The timestamp has one-second precision, so it was different on every turn. It also sits ahead of the entire history. Each time it changed, the prompt cache for the tens of thousands of tokens behind it was useless, and every turn was processed again at full price.

This is part 9 of the Agent Engineering Notes series, and the last one. It still uses the Go incident-troubleshooting agent as the running example, and covers cost and latency: how much prompt caching, model tiering and parallelism each save, and which apparent savings aren't savings at all. It ends by turning all nine parts into a single pre-launch checklist.

<!--more-->

## Find out where the money goes

Part 3 gave an estimate: 3,000 tokens of system prompt and tool definitions, about 1,700 more per turn, and cumulative input that grows with the square of the number of turns. Here I split the 1,700 into 400 tokens of model output and 1,300 of tool results, and price them at Claude Opus 5.6 rates. As of December 2026, those are, per million tokens:

| Item | Price | Relative to plain input |
|---|---|---|
| Plain input | $4 | 1x |
| Cache write (kept for 5 minutes) | $5 | 1.25x |
| Cache read | $0.20 | 0.05x |
| Output | $20 | 5x |

Prompt caching matches on prefixes. If this turn's request starts exactly like the last one, the shared part is billed at the read price and only the new part at the write price. An agent appends to the previous turn every time, which makes it a natural fit.

I wrote a small program that adds up the cost turn by turn under these assumptions:

| One 15-turn investigation | Cumulative input | Cost |
|---|---|---|
| No caching | about 220,000 tokens | $1.01 |
| Caching, stable prefix | about 220,000 tokens | $0.29 |
| Caching, timestamp at the top of the system prompt | about 220,000 tokens | $1.24 |

Every dollar figure in this post is calculated this way. None of them come from a production bill. A different provider or different token counts will change the results, but the relative sizes are a useful guide.

The first conclusion is simple: **caching saves about 70%. It is the largest of the three levers, and it doesn't affect quality.** The last row matters too. With an unstable prefix you don't just miss the read price, you also pay a 25% write premium every turn, which makes it dearer than no caching at all.

The second conclusion is more useful. Break the $0.29 down:

- Cache reads (resent history): $0.04, or 13%
- Cache writes (what each turn adds): $0.13, or 46%
- Model output: $0.12, or 41%

Without caching, most of the money goes on resending old content. With it, nearly 90% goes on **new content**: how much the tools return and how much the model writes. With these numbers, it takes around a hundred turns before reading history accounts for half the cost.

That changes the order of work. Get caching right first, then look at the size of tool results and model output, instead of rushing to compress the history.

## Keep the prefix stable

Caching has one rule: compare byte by byte from the start, and everything after the first difference is a miss. The usual order is tool definitions, then the system prompt, then messages. The earlier the change, the more it costs.

None of the following raises an error. They just make the bill bigger:

- **A time, request ID or username in the system prompt.** Move it into a message. The time can go in the first user message and stay fixed for the run. Better still is part 2's approach: let the tool accept a relative time such as "the last 10 minutes", compute it in code, and state the actual range in the result.
- **Building the tool list by ranging over a map.** Go randomises map iteration order, so the tool definitions can come out in a different order each time, and they sit at the very front. Sort by name first.
- **Adding or removing tools mid-run**, for example dropping the write tools on entering a "read-only mode". Keep the list fixed and let part 6's policy refuse the calls that aren't allowed.
- **Editing the system prompt mid-run.** Append new instructions as a message at the end.
- **A sliding window.** Drop the oldest message every turn and the history misses every turn.

Some earlier design choices, made for other reasons, pay off here. Part 4 required the view to be deterministic, so that the same history always produces the same context, and used a test to enforce it. The same property means that when another process picks up a run, as in part 7, the prefix is still identical and will hit as long as the cache hasn't expired.

This is easy to test. Run a few turns with a scripted model and assert that, when no compaction has happened, this turn's messages begin with last turn's messages, and the tool definitions and system prompt are byte-for-byte the same. One detail: scripted turns finish within milliseconds, so a timestamp with one-second precision probably won't change, and the test will pass when it shouldn't. Inject a fake clock and move it forward a few seconds per turn, and the line from the opening gets caught.

### Caches expire

By default the cache lasts 5 minutes, and every hit resets the timer. In a running loop the turns are seconds apart, so this isn't a concern. The case that does expire is the one from part 6: pausing for a human to approve something.

Suppose the run waits twenty minutes after turn 10. By the time it resumes the cache is gone, and the whole context has to be written again. This investigation goes from $0.29 to $0.38.

Some APIs offer a one-hour cache, with writes at twice the plain input price. Using it for the whole run costs about $0.37, much the same as expiring once. So the test is simple: it's worth switching only if runs average more than one pause of between 5 minutes and an hour. If most runs never need approval, keep the default.

### Count usage correctly

Part 4 said `Usage` would need fields for caching:

```go
type Usage struct {
	InputTokens  int // total input, including the two below
	CacheRead    int // the part read from cache
	CacheWrite   int // the part written to cache
	OutputTokens int
}

// Price is per million tokens.
type Price struct{ In, CacheRead, CacheWrite, Out float64 }

func (p Price) Of(u Usage) float64 {
	fresh := u.InputTokens - u.CacheRead - u.CacheWrite
	return (float64(fresh)*p.In +
		float64(u.CacheRead)*p.CacheRead +
		float64(u.CacheWrite)*p.CacheWrite +
		float64(u.OutputTokens)*p.Out) / 1e6
}
```

"Including the two below" is an important comment. Providers count differently. Some include cache hits in total input. Others report them separately, and `input_tokens` is only the small part that didn't go through the cache. Claude's API is the second kind.

Copy that number straight into `InputTokens` and more than the reports will be wrong. Part 3 uses `InputTokens` to judge how big the context is, and part 1 uses it to check the token budget. Turn caching on and the number suddenly becomes tiny. Compaction never triggers and the budget never runs out, until the run hits the window limit. So **settle on one definition in the layer that adapts the model API**: `InputTokens` is always the total.

With these fields, part 4's statistics gain one more metric, the cache hit rate: `CacheRead / InputTokens`. In the example above, 88% is normal for 15 turns. Put an alert on it. When caching breaks, every feature carries on working, and the hit rate is the only thing that shows it before the bill does.

## Compaction is no longer about saving money

Part 3 introduced two watermarks and left a question open: what should `CompactAt` and `CompactTo` be? With caching included, a hundred turns come out like this (assuming only old tool results are cleared, with no summary cost counted):

| Compaction | Times compacted | No caching | Caching |
|---|---|---|---|
| None | 0 | $35.66 | $3.37 |
| 100k down to 40k | 2 | $23.84 | $3.11 |
| 50k down to 20k | 4 | $13.63 | $2.56 |
| 50k down to 48k | 36 | $17.78 | $9.95 |

Every compaction changes the prefix, so the compacted history has to be written to the cache again. The last row compacts more often than once every three turns. Its context is smaller, yet it costs three times as much as never compacting. Part 3 said to compact in batches, not every turn. This is the price of ignoring that.

Now look at the first two rows. Without caching, compaction saves a third. With caching, going from 100k to 40k saves less than 8%. Compaction is still necessary, but the main reasons are now the other two from part 3: the window is a hard limit, and stale information misleads the model.

So set these two parameters by quality, not by cost. Use evaluation to find the context length at which conclusions start to get worse, and put `CompactAt` below it. Keep `CompactTo` well away from it, so that at least a dozen or so turns pass between compactions.

## Model tiering: switch at context boundaries

Another common idea is to use a cheap model for the easy steps and an expensive one for the hard steps. Take Claude Sonnet 5.6, whose prices are all half of Opus 5.6's:

| Setup | Cost |
|---|---|
| Opus for 15 turns | $0.293 |
| Sonnet for 15 turns | $0.147 |
| Sonnet for the first 10 turns, Opus for the last 5 | $0.287 |
| Sonnet for 30 turns | $0.329 |

The third row surprises people. Two thirds of the turns ran on a half-price model, and the total fell by just 2%. The reason is that **caches aren't shared between models**. When Opus takes over, the history from the first 10 turns is all new to it and has to be paid for again at the write price. Switching back and forth is worse still.

The fourth row is a different trap. If the cheap model takes twice as many turns, it isn't cheap. And the user is waiting through all of them.

So don't switch models in the middle of a context. **Switch at its boundaries.** Part 8 said to split agents by context, and the same goes for model tiers. Our agent has three such places:

- **Summaries.** To turn 40,000 tokens of history into a 1,500-token summary, Opus costs $0.19 without the cache, and Haiku 5.5 about $0.005. There is also a middle way: stay on the main model, keep the same tool definitions, system prompt and history, and just append "please summarise". The old content is billed at the cache read price, for about $0.04 in total, and the quality is a safer bet.
- **Sub-agents.** Part 8's example had five sub-agents at 6 turns each and 4 turns for the lead. Moving the sub-agents to Sonnet takes the total from $0.63 to about $0.36. A sweep has a clear scope, and its conclusions carry quotes that code checks, so it suits a cheaper model.
- **The evaluation judge.** It runs offline and no user sees it. Work that nobody is waiting for can also go through a batch API, typically at half price.

Treat each switch as a new version and compare it the way part 5 does. The number to compare isn't cost per run. It's **cost per successful investigation**: total spend divided by the number of correct conclusions. A model at half the price with half the success rate saves nothing, and leaves people a pile of wrong conclusions to clean up.

If your model lets you adjust reasoning effort, try that first. One model turned down a notch is usually much simpler than maintaining two.

### The multi-agent bill, revisited

Part 8 worked out that investigating five services takes a single agent 830,000 cumulative input tokens, against about 250,000 when split, and said caching would shrink that gap a lot. Here are the numbers:

| Approach | No caching | Caching |
|---|---|---|
| One agent, 30 turns | $3.56 | $0.66 |
| Five sub-agents at 6 turns each, plus 4 for the lead | $1.23 | $0.63 |

The token counts differ by more than three times and the cost is almost the same. That's before counting the background each sub-agent has to relearn and the queries they repeat. The reasons to split are isolation and speed, not money.

## Latency: fewer turns first, then faster turns

The time a user experiences is roughly:

```text
total ≈ turns × (wait for first token + output tokens ÷ output speed + slowest tool) + waiting for people
```

Assume 1 second to the first token, 80 output tokens per second, and 2 seconds per tool. Fifteen turns take 15 × (1 + 5 + 2) = 120 seconds. These values are illustrative, so substitute your own from the trace. A few things stand out.

**Caching only affects the first term.** It cuts the time spent processing input, and the effect grows with context length, but it doesn't make output any faster.

**Output is often the largest term.** Here it's 75 seconds, and those are also the most expensive tokens. Have the model write a sentence or two of reasoning before a tool call, not a long analysis, and you save on both. Reasoning counts as output too, though, and squeezing it too hard hurts conclusions, so confirm with evaluation.

**Parallelism pays by reducing turns.** Part 2 already runs read-only calls in parallel, but if the model issues one call per turn, that code has nothing to do. Say it explicitly in the system prompt: "Issue independent queries together in the same turn." Suppose the original 15 calls fit into 8 turns, at 700 output tokens each:

| | 15 turns, 1 call each | 8 turns, about 2 calls each |
|---|---|---|
| Time | 120 s | 94 s |
| Cost | $0.29 | $0.26 |

That's about a fifth less time and a tenth less money. It isn't dramatic, because there is just as much to look up and just as many arguments to write. If the tools themselves are slow, say 10 seconds per log query, parallelism gains much more.

To see whether the model is cooperating, track the average number of calls per turn in the trace. If it stays near 1, either the prompt isn't working or the tools are cut so finely that the model has to go one step at a time. In that case, go back to part 2 and merge some.

**Sub-agents launched together can't use each other's cache.** An entry can only be read once the first response has started coming back. If five sub-agents set off at the same moment, each writes the same system prompt and tool definitions. You can start one, wait for it to begin responding, then start the rest. With 3,000 shared tokens the saving is small. With tens of thousands it's worth doing.

**The longest term is often waiting for people.** If approval takes five minutes on average, the twenty-odd seconds saved above don't matter. The work to do then is part 6's: allow the operations that are always approved unchanged, and make the approval page readable at a glance.

Finally, when you can't make the wait shorter, make it easier to bear. Part 4's event stream already knows what each step is doing, so show it: "Checking `payment` error logs, 14:00 to 14:15". Two minutes of a spinner and two minutes of visible progress feel completely different. And if the person on call sees it heading the wrong way, they can correct it through part 7's inbox.

## Pre-launch checklist

All nine parts, as one list you can tick off.

**The loop** (part 1)

- [ ] Every stop reason is an explicit enum value, and callers know how to handle each one
- [ ] Turns, tokens, repeated calls and consecutive tool failures all have limits, and every exit path has a test

**Tools** (part 2)

- [ ] Tools are shaped around questions, with reads and writes separate
- [ ] Results are aggregated; truncation, empty results and the actual query range are stated
- [ ] Error messages tell the model what to do next
- [ ] Writes have idempotency keys, and argument limits live in code

**Context** (part 3)

- [ ] History is complete and append-only; the model gets a view derived from it
- [ ] Compaction happens in batches; code preserves the user's own words and executed writes, not the summary

**Observability** (part 4)

- [ ] You can reconstruct the context the model saw on any turn
- [ ] You look at the distribution of stop reasons, and set limits from data
- [ ] Traces follow production-data rules for access and retention

**Evaluation** (part 5)

- [ ] Twenty or thirty cases from real incidents, each run several times, with two versions compared case by case
- [ ] Model, prompt, tool definitions and parameters are all part of the version; production failures go into the set

**Permissions** (part 6)

- [ ] Code decides whether an operation may run, from the tool and its arguments; writes no rule covers need confirmation by default
- [ ] Approvals expire, and rejections are remembered
- [ ] The evaluation set has injection cases, and the agent has no way to send data out

**Long-running work** (part 7)

- [ ] Kill the process at any step and the run continues, without repeating a write
- [ ] If a write was cut off halfway, the model is told plainly that the outcome is unknown
- [ ] Only one process advances a run at a time, and budgets accumulate across resumes

**Multi-agent** (part 8; skip if you don't split)

- [ ] You've confirmed that better tools, compaction and parallel calls aren't enough
- [ ] Sub-agents are read-only, code checks the quotes behind their conclusions, and unfinished work says so

**Cost and latency** (part 9)

- [ ] Tool definitions, system prompt and history form a byte-stable prefix, with a test to enforce it
- [ ] The adapter layer applies one definition of usage, and the cache hit rate has an alert
- [ ] Models only change at context boundaries
- [ ] You track cost per successful investigation and its P90, not the average cost per run

You don't need every box ticked before launch. My advice is to **ship a read-only version first**. The loop, tools, tracing and twenty or thirty evaluation cases are enough to save the person on call a good deal of time, and the worst outcome is a wrong conclusion. Open up writes once the permissions and long-running groups are fully ticked. Leave multi-agent for last. You may well never need it.

## A note at the end of the year

I published part 1 on November 16, under the title "The Hard Part of an Agent Loop Is Knowing When to Stop". It listed eight stop reasons. The series has since added `context_overflow`, `awaiting_approval` and `worker_crashed`.

Looking back over all nine, they keep making the same point: **the model makes the judgements, and the harness keeps their consequences under control.** Stop when it's time to stop. Ask a person when a person should decide. Pick up after a crash, leave a trail when something goes wrong, and know what it all cost. Models will be replaced and prices will change, and the numbers in this post may be out of date within a year. This work will still need doing.

Today is the last day of 2026, and the series ends here too. Stop reason: `completed`.

Thank you for reading this far. If you happen to be on call tonight, I hope the alerts stay quiet and the phone doesn't ring. Happy New Year to all of you. In 2027, may your loops all terminate, your jobs all resume, your conclusions all have evidence, and your changes all roll back.

See you next year.

## References

- Anthropic, Claude developer documentation: "Pricing", accessed December 2026
- Anthropic, Claude developer documentation: "Prompt caching", accessed December 2026
