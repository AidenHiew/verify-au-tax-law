---
name: verify-au-tax-law
description: Use when stating, relying on, or hardcoding any Australian tax or super rate, threshold, date, or rule — before locking any statutory parameter into a tool, working paper, or advice. Triggers on phrases like "the threshold is", "the rate is", "applies from", or any figure asserted from memory.
---

# Verify AU Tax Law

## Overview

LLMs (and humans) confidently misstate tax figures. In a regulated context a wrong rate, threshold, or commencement date is a liability. **No statutory parameter is "known" until verified against a primary source — memory does not count.**

This is a discipline skill. Follow it even when you're confident.

## The rule

Before stating or locking any rate, threshold, date, or rule, you MUST:

1. **Retrieve the primary source.** Order of authority:
   - Legislation — `legislation.gov.au` (the Act/regulation, by section).
   - Registered regulations — Federal Register of Legislation.
   - ATO published guidance — for administrative/interpretive positions.
   - Explanatory Memorandum / Treasury consultation — context only, not authority.
   - **Secondary sources are leads, not authority.** Law-firm alerts, industry-body summaries (ASFA, CPA, etc.), and news articles point you to the provision — they do not substitute for reading it. Never lock a parameter off a secondary source.
2. **Cite to section level** — e.g. `ITAA 1997 s.296-30`, not "the super rules."
3. **Check status** — is it law (assented/registered) or still **draft / in consultation**? Draft parameters may not be locked.
4. **Check effective date** — which income year does it apply from? Is there a transitional provision?

## Status gate

```dot
digraph verify {
    "Need a tax parameter" [shape=box];
    "Found in primary source?" [shape=diamond];
    "Registered / assented?" [shape=diamond];
    "Cite + lock" [shape=box];
    "Mark DRAFT — do not lock" [shape=box];
    "Do not state. Find source first." [shape=box];

    "Need a tax parameter" -> "Found in primary source?";
    "Found in primary source?" -> "Do not state. Find source first." [label="no"];
    "Found in primary source?" -> "Registered / assented?" [label="yes"];
    "Registered / assented?" -> "Cite + lock" [label="yes"];
    "Registered / assented?" -> "Mark DRAFT — do not lock" [label="no / consultation"];
}
```

## Red flags — STOP

- "The threshold is $X" (from memory, no source open)
- "I'm fairly sure the rate is…"
- Hardcoding a figure to "fill in the citation later"
- Treating an EM example or a draft regulation as final law
- "A reputable law firm / industry body says it's $X" — that's a lead, read the Act
- Reusing a parameter from last year without checking indexation

**All of these mean: open the primary source and cite it before proceeding.**

## Output

Record each verified parameter as: `value | source (Act + section) | status (registered/draft) | effective income year | date checked`. Hand this straight to `au-tax-engine-discipline`'s assumption register or an `ato-working-paper` source column.
