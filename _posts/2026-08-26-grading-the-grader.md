---
layout: post
title: "Grading the grader: what I found when I hand-checked my LLM judge"
date: 2026-08-26
---

We run an AI triage assistant inside our helpdesk. When a ticket lands, it pulls similar historical tickets from a vector store, drafts an internal analysis note with recommended next steps, drafts a customer reply in the assigned engineer's own voice, and routes the ticket to the right specialist. It's been credited with cutting resolution time by roughly half and ticket volume by about 30 percent.

The brains of that system are prompts, and prompts drift, get edited, and occasionally get "improved" into something worse. So we built the standard machinery around them: a golden set mined from our own operational history (3,200+ cases, each pairing what the model said with what the engineer actually did next), an LLM judge that scores new prompt candidates against it, and a regression gate that replays the frozen cases before any prompt change ships. On top of that sits a weekly optimizer: it collects the judge's critiques from production traces, drafts a revised prompt, and if the candidate beats the incumbent, it lands in my inbox on Monday morning for a one-click approve or reject.

Tidy loop. Self-improving system. One question I hadn't answered: **who grades the grader?**

## The hand-check

Before letting the judge's scores drive anything permanent, I sat down and did the boring thing. I took a sample of its verdicts and re-graded them myself, blind, the way I'd review an engineer's ticket work.

The judge matched my review on **6 of 10 verdicts**.

That number alone would have been bad enough. The pattern in the misses was worse: **every single disagreement was the judge grading good work too low.** Not one hallucinated pass, not one inflated score. It was systematically punishing responses that were, by any operational standard, correct.

A judge that's too generous is dangerous in an obvious way. A judge that's too harsh is dangerous in a quieter one, and in a self-optimizing loop, it's the quieter one that gets you.

## The defects weren't in the model

My first instinct was that the judge model wasn't capable enough. Wrong. When I traced each miss back, both root causes were in **the grading checklist I had written**, the rubric the judge was told to grade against.

Defect one: the checklist penalized a header that our own pipeline adds to every note *by design*. The judge was docking points for something the model had no control over and that we had deliberately built.

Defect two: the checklist punished the model for declining to act on stale, already-closed tickets. Skipping those is the *correct* decision. It's exactly what a good engineer does. The rubric read restraint as failure.

The model was fine. The measurement was broken. I had encoded my own bugs into the rubric and then built an automated system to enforce them at scale.

## The part that still bothers me

Here's the bit that turned this from an interesting finding into a lesson I won't forget: by the time I caught it, **one of those phantom defects had already leaked into two proposed prompt revisions.**

Think about what that means mechanically. The judge critiques production traces. The optimizer reads those critiques and drafts prompt changes to fix the "problems." Two candidate prompts were already being reshaped to stop doing something that was never wrong, to remove a correct behavior in order to satisfy a defective rubric.

That's the failure mode of every closed optimization loop: it doesn't optimize toward *good*, it optimizes toward *whatever the judge rewards*. If the judge is miscalibrated, you don't get a noisy system. You get a confident, efficient system marching in the wrong direction, with graphs that look great.

The human gate is what saved us. The optimizer can propose, but nothing ships without a person looking at it, and a winning candidate is published-but-switched-off, so approving it is one click and rolling it back needs no deployment. That gate existed because twenty years of operations taught me to never tell a customer something's fixed until I've reproduced the problem and verified the fix. Same instinct, one layer up.

## Round two: it's almost always the labels

The finding generalized. We later audited a severity-scoring judge (the one that decides how urgent an alert is) by running a four-way comparison across 99 production alerts.

Of 39 scored errors, **34 traced back to the labels, not the model.** The golden set had been labeled using timing-derived signals (how fast a ticket was handled), which turn out to encode staffing levels and time-of-day at least as much as actual severity. We rebuilt the set from intrinsic ticket properties instead (engineer triage tags, customer rank, outage language) and fed customer rank through to the judge. Measured recall went from 55% to 65% with precision held.

Same lesson from a different angle: when your eval says the model is wrong, the model is the *last* thing you should suspect. Check the rubric. Check the labels. Check what you asked for before you blame what you got.

## What I'd tell anyone building an eval stack

**A judge score is a claim, not a measurement, until you've checked it against a human.** The hand-check took me an afternoon. The defects it caught had already survived weeks of the system "working."

**Grade the disagreements, not the agreements.** Ten verdicts was enough to expose both defects, because I looked hard at every mismatch instead of admiring the match rate.

**A miscalibrated judge is worse than no judge**, because it feeds every downstream system (prompt optimization, model comparisons, regression gates) with confident, wrong signal.

**Keep a human gate on anything the loop can change about itself.** Not because the automation isn't good, but because the automation cannot detect that its own measuring stick is bent.

None of this is exotic. It's the same discipline as any production system: instrument it, verify the instrument, and never trust a green dashboard you haven't personally checked against reality at least once.

---

*Parts of the tooling behind this work are open source at [github.com/johngilligan2](https://github.com/johngilligan2).*
