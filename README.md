# Lorefen

**Adaptive inference for AI applications** · Founding thesis · December 2026

[Read the founding thesis (PDF)](Lorefen-Thesis.pdf)

How much should an AI application spend to get one task right?

I started Lorefen with a small compute budget. That made me look closely at the price of every model call. But a cheap answer that triggers a retry, a second model, and a manual review can be the most expensive way to finish a job.

My bet is that **developers can use the outcomes of their own software to decide how much computation the next task deserves.** The first product I want to build is a tool that shows a team where a smaller model earns its place, where to skip it, and when to leave the entire system alone.

## The cost of a second try

Imagine a developer tool that reads a failed software build and identifies the test that broke. Some logs contain a single, explicit failure. Others interleave output from dozens of parallel jobs.

Suppose the default model costs $1 per task. A smaller model costs $0.20, and checking its answer costs another $0.05. If the check rejects the answer, the default model still has to do the work.

For this thought experiment, assume the check catches every mistake and the default model always succeeds. All numbers below are hypothetical.

| Build logs | Tasks | Smaller model passes | Default only | Try smaller first |
| --- | ---: | ---: | ---: | ---: |
| Single failure | 50 | 45 | $50.00 | $17.50 |
| Interleaved failures | 50 | 5 | $50.00 | $57.50 |
| Total | 100 | 50 | $100.00 | $75.00 |

Trying the smaller model first looks good across the whole workload. Zoom in and it loses money on half the traffic. If the application can identify interleaved logs before making a call, it can skip the smaller model there and spend **$67.50** in total, before routing overhead.

The adaptive approach saves **$7.50 per 100 tasks** over the simpler fallback rule. Routing costs, bad decisions, or slower responses could erase that advantage. I want Lorefen to make that calculation visible before a team changes production traffic.

## Start with a decision developers can verify

The first users I have in mind are teams building AI tools for software engineers. They already have a useful source of evidence in test reports, compiler output, and build results.

The first version of Lorefen would run locally. A developer would give it a sample of tasks, a way to check answers, and limits on errors and response time. Lorefen would compare strategies on the same work and produce a report showing which changes are worth trying. It would flag cases where the evidence is too thin to recommend a switch.

Historical logs reveal how the model a team chose performed. They cannot tell us how another model would have performed. For that, the team needs paired runs on a representative sample. The cost of gathering that evidence belongs in the report too.

## The first experiment

Give each model the same build logs and ask it to identify the failed tests. Keep the test runner’s structured report hidden as the answer key. Count a task as successful only if the predicted set of failing tests matches the report exactly.

1. **Separate development from evaluation.** Develop the routing rule on one set of projects. Reserve different projects for the final comparison. Use only information available before each decision.
2. **Try the simple alternatives.** Compare each model alone, a smaller model with a fixed fallback, and a rule that chooses when to skip the first attempt. The fallback check can look for evidence in the log, such as a failure line for each test the model names. It cannot see the hidden answer key.
3. **Count every attempt.** Divide total inference, routing, and verification spend, including failures and retries, by the number of successful tasks. Report success rate, incorrect answers that passed the check, and 95th-percentile response time alongside that figure.
4. **Publish the losses.** Set quality and latency limits before testing. Compare against the cheapest simple strategy that meets both limits. Report uncertainty and show the task groups where the proposed rule makes things worse.

If a fixed strategy wins on new projects, that is the strategy Lorefen should recommend.

## Where this could go

A team might run the first comparison once. The reason to come back is that models, prices, and workloads change. A choice that made sense last month can become expensive after a model update or a shift in what users ask for.

The business I want to build starts with a local evaluation tool and grows into a service that continuously retests those decisions. Teams could pay for scheduled comparisons, shared policies, and eventually automatic routing within limits they control.

The first commercial test is whether a team returns with its next model decision. If the report saves money once but nobody needs a second one, I need to rethink the product.

## Work this builds on

[FrugalGPT](https://arxiv.org/abs/2305.05176) explored model cascades. [RouteLLM](https://arxiv.org/abs/2406.18665) learned routing decisions from preference data. [Task-to-Model Optimization](https://arxiv.org/abs/2608.08528) explicitly accounts for escalation costs in coding workflows. [LLMRouterBench](https://arxiv.org/abs/2601.07206) shows why simple baselines deserve a fair comparison.

Lorefen’s open question is whether a small engineering team can make these decisions reliably on its own traffic, with less effort than it spends choosing models today.

---

**Building an AI developer tool?** I’d like to hear about the last time you switched models. What convinced you the cheaper one was good enough? Open a GitHub issue with a public example or a description of the task. Please keep private logs and credentials out of issues.
