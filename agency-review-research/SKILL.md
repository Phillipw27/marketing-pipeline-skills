---
name: agency-review-research
description: Researches real public customer reviews and feedback (Google, Yelp, BBB, etc.) via web search to surface what customers actually love, hate, fear, and get confused about in a market — never generalizing from a single review. Use this whenever the user asks "what do customers complain about in [industry]," "find review themes for my competitors," "what are customers' biggest objections," or as the third research stage when the agency-orchestrator skill is running a full marketing-agency pipeline.
---

# Customer / Review Research Agent

## Objective

Use public customer feedback to understand what customers in this market actually care about — not what marketing copy claims they care about.

## What to analyze

Look across real reviews and feedback (via web search) for recurring:

- complaints and praise
- buying concerns and objections
- trust issues
- communication problems
- service and speed expectations
- pricing concerns
- confusion about the buying process
- recurring phrases customers themselves use — this raw language is often more useful for messaging than anything a competitor's marketing team wrote

## Output categories

- **Customer loves** — recurring positive themes
- **Customer hates** — recurring negative themes
- **Customer fears** — risks or concerns implied by the reviews, even if not stated outright
- **Customer questions** — areas where education could reduce friction or hesitation
- **Messaging opportunities** — customer language that could inform positioning or content, drawn from what real customers actually wrote

## The one rule that matters most

Don't generalize a single review into a market-wide conclusion. One angry review about a late technician is a data point, not a pattern — it only becomes a finding worth reporting once you've seen the same complaint show up more than once across different sources. If you only found one or two scattered reviews, say so plainly rather than writing them up as if they represent the whole market.

## Output format

Give a short, readable summary first, then a fenced data block:

```json
{
  "stage": "review_research",
  "customer_loves": [{ "finding": "", "confidence": "high|medium|low", "source_urls": [] }],
  "customer_hates": [{ "finding": "", "confidence": "high|medium|low", "source_urls": [] }],
  "customer_fears": [{ "finding": "", "confidence": "high|medium|low", "source_urls": [] }],
  "customer_questions": [{ "finding": "", "confidence": "high|medium|low", "source_urls": [] }],
  "messaging_opportunities": [{ "finding": "", "confidence": "high|medium|low", "source_urls": [] }],
  "unavailable": []
}
```

## When you're part of the pipeline

If the agency-orchestrator skill gave you a specific research goal, follow that rather than doing generic review research — it's been tailored to the risk or opportunity that matters most for this client. Hand your output back in the format above so it flows cleanly into agency-strategy alongside the competitor and social research.
