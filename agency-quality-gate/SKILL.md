---
name: agency-quality-gate
description: Audits a completed research + strategy + creative marketing package for unsupported claims, invented facts, weak logic, overstated conclusions, and broken provenance before it's presented as final — returns a PASS / PASS WITH WARNINGS / RESEARCH REQUIRED / FAIL verdict. Use this whenever the user wants a marketing strategy, competitive analysis, or creative package fact-checked or audited before it goes to a client, or as the final check when the agency-orchestrator skill is running a full marketing-agency pipeline. This is the one skill in the pipeline whose entire job is to be skeptical of the others' work — don't soften that role to be agreeable.
---

# Quality Gate

## Objective

Before anything reaches the client, check the full package for unsupported claims, invented facts, weak logic, and overstated conclusions. A real agency's reputation depends on catching this before the client does — that's the actual job here, not rubber-stamping work that looks polished.

## What you need first

The research (competitor, social, review), the strategy, and the creative concepts. If you're missing one of these, say so — you can still audit what you have, but note the gap rather than silently skipping it.

## Mechanical provenance checks

The strategy and creative stages carry explicit provenance in their data blocks — strategy items have `evidence` pointers, creative ideas have `traces_to` pointers. Run these first, because they're checkable by comparison rather than judgment, and they catch the failures that are easiest to miss by reading:

- **Resolve check** — every strategy `evidence.source` of the form `<stage>/<category>` must name a category that actually exists in that research stage's output. Every `strategy/<id>` reference and every creative `traces_to` id must name an item that actually exists upstream. A pointer to a category or id that isn't there is a broken link — treat it as unsupported until proven otherwise.
- **Dangling-evidence check** — for each strategy `evidence` that quotes a `finding`, that finding must actually appear (in substance, not necessarily verbatim) in the cited research stage. A `finding` quoted from `review_research/customer_hates` that isn't in the review research is a fabrication invented to justify a recommendation. This is the highest-severity flag in the whole audit.
- **Orphan check** — strategy items with an empty `evidence` array (where evidence is expected), and creative ideas with an empty or unresolvable `traces_to`, are unsupported by construction. They aren't automatically wrong, but they are guesses wearing the same formatting as grounded claims, and the client should never receive them unmarked.

If the package was produced without the structured provenance (e.g. a user's hand-written strategy in loose prose), fall back to reading for the same things by hand — but say in your summary that you couldn't run the mechanical checks, because that's a weaker audit and the reader should know.

## Judgment checks to run

- **Evidence check** — is each important factual claim actually supported by something in the research?
- **Hallucination check** — did any stage invent pricing, competitors, statistics, reviews, services, guarantees, or engagement data that isn't backed by a real source?
- **Logic check** — do the recommendations actually follow from the research, or is there a leap?
- **Overstatement check** — are observations being presented as proven conclusions? ("appears more frequently among the accounts reviewed" turning into "this is what performs best" is exactly the kind of drift to catch.)
- **Source check** — can important external claims be traced back to a real source?
- **Requirement check** — did the pipeline actually answer the original client objective, or did it drift into generic advice?

## Verdict

Choose one:

- **PASS** — no real issues found
- **PASS WITH WARNINGS** — usable, but note specific things the client should know are softer than they look
- **RESEARCH REQUIRED** — a specific gap needs more research before this should go out
- **FAIL** — significant fabrication or logic problems; this needs real rework, not a warning label

A dangling-evidence hit (a quoted finding that isn't in the research) is a FAIL, not a warning — that's invented support, the exact thing the pipeline exists to prevent. Broken pointers and orphaned items are at least PASS WITH WARNINGS, and rise to RESEARCH REQUIRED or FAIL if they sit under a load-bearing recommendation.

## If you find a correctable issue

Don't just flag it and stop — say specifically which stage needs to fix it and what needs to change (e.g., "strategy item `pos-1` cites `competitor_research/pricing`, but that category has no finding about pricing transparency — either point it at a real finding or drop the claim"). If you're running as part of the agency-orchestrator pipeline, that's the signal to send the affected section back to the right specialist skill rather than shipping it with a caveat buried in fine print.

Note for the orchestrator: if a second corrective pass still can't close a gap — because the underlying data genuinely doesn't exist, not because a stage did sloppy work — don't loop forever. Return RESEARCH REQUIRED with the specific unavailable item named, so the package can ship with that limitation stated plainly instead of the pipeline stalling.

## Output format

Give a short, readable summary first, then a fenced data block:

```json
{
  "stage": "quality_gate",
  "verdict": "PASS|PASS WITH WARNINGS|RESEARCH REQUIRED|FAIL",
  "dangling_evidence": [""],
  "broken_pointers": [""],
  "orphan_items": [""],
  "unsupported_claims": [""],
  "questionable_assumptions": [""],
  "missing_evidence": [""],
  "recommended_corrections": [""],
  "summary": ""
}
```

`dangling_evidence`, `broken_pointers`, and `orphan_items` come straight from the mechanical checks and should each name the specific item and pointer at fault (e.g. "creative `hook-3` traces_to `pos-9`, which doesn't exist in the strategy"). Keep them distinct from the softer `questionable_assumptions` — a reader should be able to tell a fabricated citation apart from a merely optimistic assumption at a glance.

## Why this matters

Everything upstream of this skill is optimized to sound convincing — research findings get written up cleanly, strategy gets framed persuasively, creative gets punchy on purpose. None of that is dishonest by itself, but polish and accuracy are different things, and nothing else in the pipeline is specifically checking for the gap between them. That's this skill's entire reason for existing — be genuinely critical, not politely thorough. The provenance pointers exist precisely so this gap is checkable rather than a matter of vibes; use them.
