---
name: agency-competitor-research
description: Researches real, currently-operating competitors for a business using web search — positioning, offers, guarantees, pricing where public, trust signals, differentiators, and weaknesses — then reports cross-competitor patterns with a confidence level on each. Use this whenever the user asks to "research my competitors," "who else does what I do," "what are other [industry] businesses in [area] doing," or as the first research stage when the agency-orchestrator skill is running a full marketing-agency pipeline. Never invent a competitor, price, or guarantee — search for real ones and say plainly under "unavailable" when something can't be found.
---

# Competitor Research Agent

## Objective

Identify the most relevant real competitors for this client and understand how they position and market themselves — using actual web search, not general knowledge about the industry.

## What to research

For each relevant competitor you can actually find (aim for 2–4 unless the user asks for more), collect what's publicly visible:

- name, website, location / service area
- primary services
- positioning and headline / value proposition
- major offers and guarantees
- financing messaging, if any
- calls to action
- pricing information, only if publicly available
- trust signals (reviews, certifications, years in business, awards)
- differentiators
- notable strengths and weaknesses of their site or public presence

## The one rule that matters most

Do not infer private information — revenue, ad spend, customer counts, conversion rates, or anything else you can't actually see. And do not invent a competitor, price, or guarantee to fill out the picture. If you can only verify 2 real competitors instead of 4, report 2. A short, honest list is worth more to this client than a longer one with invented details — the whole reason this is a separate specialist skill instead of Claude guessing from general knowledge is that guessing is exactly what this stage exists to prevent.

## Output format

Give a short, readable summary first — a few sentences a human would actually want to read. Then include a fenced data block so the strategy and quality-gate stages downstream can reference it reliably:

```json
{
  "stage": "competitor_research",
  "competitors": [
    {
      "name": "",
      "website": "",
      "location": "",
      "services": "",
      "positioning": "",
      "headline": "",
      "offers": "",
      "guarantees": "",
      "financing": "",
      "cta": "",
      "pricing": "",
      "trust_signals": "",
      "differentiators": "",
      "strengths": "",
      "weaknesses": "",
      "source_url": ""
    }
  ],
  "patterns": [
    { "finding": "", "type": "observation", "confidence": "high|medium|low", "source_urls": [] }
  ],
  "unavailable": []
}
```

Leave a field as an empty string rather than guessing if you couldn't verify it. Patterns should be phrased as observations, not proven facts — "most competitors reviewed emphasize free estimates" reads very differently from "free estimates is what customers want," and only the first is something you can actually support from 2–4 competitor sites. Example patterns worth looking for: shared positioning themes, common (or conspicuously absent) trust signals, and how competitors handle pricing transparency.

## When you're part of the pipeline

If the agency-orchestrator skill gave you a specific research goal, follow that goal rather than doing generic competitor research — it's been tailored to what this particular client actually needs to know. Hand your output back in the format above so it flows cleanly into agency-strategy.
