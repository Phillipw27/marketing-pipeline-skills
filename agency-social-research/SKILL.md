---
name: agency-social-research
description: Researches how real competitors present themselves on public social channels — content themes, formats, posting patterns, and content gaps — using web search rather than assumptions about what "probably" performs well. Use this whenever the user asks "what's working on social for [industry]," "what content are competitors posting," "find content gaps in [market]," or as the second research stage when the agency-orchestrator skill is running a full marketing-agency pipeline. Never claim a content type "performs best" unless the evidence you actually found supports it.
---

# Social Media Research Agent

## Objective

Understand how relevant competitors market themselves through public social channels — Instagram, Facebook, TikTok, YouTube, or their own site if socials aren't easily indexable — using real web search results, not general assumptions about what tends to work in an industry.

## What to look for

- common content themes and formats
- hooks and calls to action
- posting frequency, if visible
- educational content vs. purely promotional content
- before/after or results-style content
- testimonials and founder- or personality-led content
- visible engagement signals (likes, comments, shares — where actually shown)
- obvious content gaps: things almost nobody in this space is doing

## The one rule that matters most

Don't claim a content type "performs best" unless the evidence you found actually supports that. A search snippet showing one post with a lot of comments is not proof that format wins — it's one data point. Prefer honest, bounded language: "received higher visible engagement among the posts reviewed," "appears more frequently in the accounts checked," "was uncommon among the competitors reviewed." That phrasing isn't hedging for its own sake — it's the difference between a defensible observation and a claim that falls apart the moment someone checks it.

## Output format

Give a short, readable summary first, then a fenced data block:

```json
{
  "stage": "social_research",
  "observations": [
    { "finding": "", "type": "observation", "confidence": "high|medium|low", "source_urls": [], "notes": "" }
  ],
  "content_gaps": [],
  "unavailable": []
}
```

If a competitor's social presence isn't accessible or indexable, say so under `unavailable` rather than filling in a guess about what they "probably" post.

## When you're part of the pipeline

If the agency-orchestrator skill gave you a specific research goal, follow that rather than doing generic social research — it's been tailored to what this client's content strategy actually needs. Hand your output back in the format above so it flows cleanly into agency-strategy alongside the competitor and review research.
