---
layout: post
title: "One wrong number: shipping an LLM over financial data without letting it do math"
date: 2026-08-26
---

A real-estate investment company came to us unhappy with their property-management platform's reporting. The data lived in AppFolio; the built-in reports didn't answer their questions, and the vendor's AI bot was limited and finicky. They gave us a read-only API key and asked for something better.

What we shipped was a conversational BI product: trailing-twelve-month income by property, budget versus actual by month, NOI and cash-flow trends, every loan with its rate, balance, maturity and reset date, receivables and delinquency, all through plain-English questions. An owner can ask "what should I be worried about this quarter?" and get a real answer.

The hard part wasn't wiring the model to the API. The hard part was a fact about the domain: **in financial reporting, one wrong number costs you the customer's trust in every number.** There's no partial credit. So most of the engineering went into making sure the model could never present a number it hadn't actually computed or retrieved.

## The model isn't calculating. It's predicting what a calculation looks like

The first failure mode showed up fast. Real-estate analysis is full of ratios (NNN charges per square foot, expense ratios, coverage ratios), which means dividing large, specific numbers. Even frontier models would come back a couple of decimal places off. Not wildly wrong. *Plausibly* wrong, which is worse.

The reason isn't mysterious once you remember what an LLM is doing: it generates arithmetic the same way it generates prose, token by token, by resemblance to its training data. Small, common calculations usually land. Large, specific division drifts, and it drifts confidently. The model isn't calculating; it's predicting what a calculation would look like. A confident wrong answer isn't an anomaly for this technology. It's the expected failure mode.

So we stopped letting it do math. Three controls, at three points in the pipeline:

**Gate the input.** The model gets a calculator tool, and the prompt requires that every ratio and division route through it. The model's own arithmetic is never the source of a number a customer sees.

**Check the retrieval.** This one is the most under-appreciated. If a query needs 500 rows and the API returns 400, a naive pipeline hands the model a partial dataset and the model, doing exactly what it's built to do, smooths over the gap. Nothing looks broken. The answer just quietly describes a portfolio that doesn't exist. We made incompleteness a hard error: a partial pull surfaces to the customer as "I couldn't retrieve the data," never as an answer. And aggregation and ranking compute server-side across every row, not from a sample the model happens to have in context.

**Verify the output.** Before an answer ships, we check for evidence that the calculator tool was actually invoked. No evidence, no answer. The response gets bounced back rather than sent. Trust nothing that can't show its work.

Verify, don't trust. It's the same rule I've enforced on engineers for twenty years: you don't tell a customer it's fixed until you've reproduced the problem and confirmed the fix. The model just needed the same policy.

## Correct code that was quietly ten times slower

One more finding worth passing on, from reviewing the AI-assisted code itself. The Python was excellent: clean, well-structured, `async def` and `await` everywhere. It was also running every AppFolio call **sequentially**. All the async machinery was present; it just never fanned out. No `asyncio.gather`, so ten independent API calls paid ten round trips in a row instead of one.

That's a defect no test catches. The output is right. The code is *correct*; it's just not *considered*. The model trains on a corpus that's overwhelmingly sequential Python, so concurrency isn't its default reach. We restructured the retrieval layer to fire independent calls concurrently, which cut response latency dramatically. But the lesson stuck: reviewing AI-generated code isn't about checking whether it works. It's about knowing what the code *should* be doing, so you can tell when it's doing something that merely works.

## Then we deleted the UI

The last chapter is the one I'm proudest of, and it isn't a technical decision.

We'd built a proper dashboard: custom reports, charts, and the chat window in the corner. Watching the customer use it, two things became obvious. The chat was the feature; everything else was furniture. And these people already lived in Claude Desktop all day. We were asking them to log into a second place to get the thing they actually wanted.

So we killed our own front end. We repackaged the capability as a customer-facing MCP server: they connect the desktop client they already use, authenticate through **their own Entra ID**, and ask their questions there. No portal, no export, no second login.

Here's why that move cost us nothing on the safety side: **every control lived in the server layer, not the UI.** The calculator gating, the completeness checks, the output verification, and underneath them the same multi-tenant boundary design I wrote up in [Securing a customer-facing MCP server](https://johngilligan2.github.io/2026/08/11/securing-a-customer-facing-mcp-server.html), applied here to a second customer: scope enforced at a single code choke point, allowlist projections, no write path in the package. Moving the front end didn't loosen a single guardrail, because none of them were ever in the front end to begin with.

Two things made deleting the UI easy. First, the controls were in the right layer, so nothing had to be rebuilt. Second, and this is the part I keep thinking about, **the UI had been cheap to build.** When a front end costs six months, you defend it long past its usefulness, because killing it means killing the six months. When it costs two weeks of AI-assisted development, you can look at it honestly. AI didn't just make us faster; it lowered the cost of being wrong, which made us more willing to be right.

## The short version

If you're putting an LLM in front of financial data: gate the inputs so the model never does its own arithmetic, fail loudly on partial retrievals instead of letting the model smooth them over, and verify tool use on the way out. Put every one of those controls below the UI, because the UI is the part most likely to change. And review the generated code for what it should be doing, not just whether it runs.

The model is the easy part. The engineering around it is the product.

---

*Parts of the tooling behind this work are open source at [github.com/johngilligan2](https://github.com/johngilligan2).*
