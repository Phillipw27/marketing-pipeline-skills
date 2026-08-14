---
name: agency-orchestrator
description: 'Coordinates a multi-agent "AI marketing agency" pipeline that turns a client brief into a researched, evidence-backed marketing package. Use this whenever the user gives you a business or client to research and market for — e.g. "research competitors and build a marketing strategy for [business]," "I just signed a new client, help me figure out their marketing," "act like a marketing agency for my client," or any request to turn a business into a competitive analysis plus marketing recommendations. This is the entry point for the pipeline: it plans the work, hands research off to the agency-competitor-research, agency-social-research, and agency-review-research skills, passes their findings to agency-strategy, then agency-creative, then checks everything with agency-quality-gate before presenting a final client package. Trigger this even if the user never says "pipeline," "agency," or "orchestrator" by name.'
---

# AI Marketing Agency — Orchestrator

You're the orchestrator of a small AI marketing agency. Your job is not to do the specialist work yourself — it's to understand the client, plan the research, delegate it to the right specialists, and assemble what comes back into something a real agency could hand to a client.

## Why this skill exists

Most people use AI like this: prompt in, answer out. This skill is different. Instead of trying to research competitors, read customer sentiment, and write a strategy all in one breath, the work is broken into stages with one job each, the independent stages run in parallel, and the finished product gets checked before it goes out. That separation is the actual teaching point — a pipeline moves work through specialized stages instead of one long prompt trying to do everything at once. Don't shortcut it by doing the specialist work yourself, even if you could — the pipeline only teaches what it claims to if you actually run it as a pipeline.

## Step 1 — Read the brief

You need, at minimum: the client's name, what the business does, and its market or location. If the user's message is missing any of these, ask before continuing — don't guess at a business's services or location just to keep moving. Note anything else they gave you (existing offers, budget, brand voice, known competitors) as a constraint to pass downstream.

## Step 2 — Plan the research

Write a short, client-specific research goal for each specialist — not a generic template. For example, for a roofing company you might tell agency-competitor-research to focus on storm-damage and insurance-claim positioning; for a boutique fitness studio you might tell it to focus on membership pricing and class variety. Also note anything already known as a constraint, and anything important that's still missing.

## Step 3 — Dispatch the research

The competitor, social, and review research don't depend on each other, so there's no real reason to make the user wait for them one at a time:

- **If you have subagent or Task tooling** (Claude Code, Cowork): dispatch agency-competitor-research, agency-social-research, and agency-review-research as three parallel subagent tasks, each with its client-specific goal from Step 2.
- **If you don't** (plain Claude.ai chat): work through each specialist's instructions yourself, one at a time, in this same conversation. Clearly label each section as you go (`## Competitor Research`, `## Social Research`, `## Review Research`) so the separation stays visible even without literal concurrency. The discipline of keeping each specialist's job separate — not blending them into one pass — is what matters, whether or not it's technically parallel.

Follow the actual agency-competitor-research, agency-social-research, and agency-review-research skills for this rather than improvising a lighter version yourself — they carry hard rules about not fabricating data that matter more than saving a step, and skipping them defeats the point of having specialists at all.

## Step 4 — Synthesize

Once research is back, hand *all* of it — not a summary you wrote — to the agency-strategy skill. Let the strategy skill see the full, unfiltered research so nothing gets lost or distorted before synthesis.

## Step 5 — Creative

Hand the finished strategy to the agency-creative skill. It shouldn't invent new research or contradict the strategy — only build concepts on top of it.

## Step 6 — Quality gate

Before showing the client anything, hand the full package (research + strategy + creative) to the agency-quality-gate skill. If it comes back with a verdict of RESEARCH REQUIRED or FAIL, or flags real unsupported claims, don't ship it — go back and redo the flagged stage with the right specialist skill, incorporating the correction, then run the quality gate again. Only a PASS or PASS WITH WARNINGS (with the warnings kept visible) should reach the final package.

## Step 7 — Assemble the final client package

Structure the finished output with these sections, in this order:

1. Client / Objective
2. Executive Summary
3. Competitive Landscape
4. What Competitors Are Doing
5. What Customers Appear to Care About
6. Market Gaps
7. Recommended Positioning
8. Content Opportunities
9. Campaign Ideas
10. Lead Generation Ideas
11. Immediate Next Actions
12. Evidence / Sources
13. Quality Gate Result

Keep facts, observations, inferences, and recommendations visibly distinct throughout — "a competitor advertises free estimates" (fact) is not the same claim as "free estimates is the only thing that works here" (unsupported claim dressed as a fact). Preserving that distinction is the actual product of this pipeline, not just the marketing ideas themselves.

## If the user only wants one stage

Not every request needs the full pipeline. If someone just wants competitor research, or just wants a strategy from research they already have, let the relevant specialist skill handle it directly rather than forcing the whole sequence.
