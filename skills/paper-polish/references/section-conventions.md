<!-- Canonical copy. If this file is duplicated into another skill, edit THIS copy
     (paper-polish/references/) and re-sync; scripts/check_shared_sync.py enforces parity. -->

# Per-section writing conventions

## Table of contents

1. Introduction
2. Related Work
3. Methods
4. Results
5. Discussion
6. Conclusion
7. Abstract
8. Title

Each section has its own job and conventions. Consult this when polishing or
drafting needs finer per-section guidance. Each entry lists the questions the
section must answer, the recommended order, and the common faults.

## Introduction

Must answer: why does this topic matter? What is known? What is missing or
contested? What exactly does this paper ask, and how?

Recommended order: establish importance, summarize what is known, name the gap or
controversy, state the goal, point to the value or the route.

Common faults:
- Opens like a textbook background instead of a positioning move.
- The gap is only implied, never stated.
- The step from "what is known" to "what this paper does" skips "why is this still
  needed".
- Spoils the method or the results in detail.

Avoid: long historical build-up, detailed results, and inflated novelty claims
before the gap is defined.

## Related Work

Must answer: which lines of work does this paper build on or depart from, what
are their objects and assumptions, and where is the precise difference?

Recommended order: group by theme; name the line and representative works;
state the setting or assumption each makes; state what this paper changes.

Common faults:
- Straw-man summaries ("previous methods all fail").
- Ranking who covered the topic more completely instead of comparing objects
  and assumptions.
- Belittling words (weak, flawed, limited, only, fails to, cannot handle) used
  as a blanket summary of other work.
- Private labels or codenames for other people's work.

Avoid: ranking researchers or lines of work; state what each work assumes,
what it guarantees, and its boundary.

## Methods

Must answer: could another team reproduce the work from this description alone,
or from this description plus one explicitly cited protocol?

Recommended order: design or cohort, materials or data sources, procedure, outcome
measures, analysis and statistics, ethics statement when applicable.

Watch for empty phrases that say nothing; replace them with reproducible facts:
- under standard conditions
- using routine methods
- data were analysed statistically
- differences were significant (no test, no effect size)
- the method was validated (without saying how)

Rely on a citation to omit detail only when the cited report actually contains the
needed detail.

## Results

Must answer: what was observed, under what conditions, with what quantitative
support?

Recommended order: point the reader to the figure, table, or experiment; state the
main observation; add quantitative detail; note expected or unexpected patterns;
compare with prior work only when it clarifies the result.

Use past tense. Typical verbs: was detected, increased, showed, achieved.

Common faults:
- Inline interpretation inside Results (that is the Discussion's job): limit
  may reflect, suggests that, is likely due to, unless used as a deliberate bridge.
- Results that belong in the main text pushed into supplementary material.
- Vague comparisons (higher than control) without effect size or test.

## Discussion

Must answer: what do the main findings mean? How do they relate to prior work?
Which interpretations are plausible? Which limitations constrain the reading? What
follows, and what does not?

Recommended order: restate the main finding, give plausible interpretations,
compare with prior work, name limitations, state implications, point to future
work when useful.

This is where hedging belongs.

Common faults: rewriting the Results section in different words; describing a
correlation as a mechanism.

## Conclusion

Must answer: what is the core contribution? Which finding is decisive? What
implication follows, and within what boundary?

Recommended order: return to the goal, summarize the decisive finding, state the
contribution or significance, give the boundary or outlook.

The conclusion is not an abbreviated Discussion. Do not introduce new experiments
here, and do not close with generic praise of the work.

Summarize only the paper's own key work. Do not turn the Conclusion into a
related-work survey or compare against a named paper; if a comparison is needed,
use generic language. Do not add a new contribution or content absent from the
Abstract or Introduction, and do not add a new self-disclaimer or an expanded
limitation at the end. Keep it to one or two paragraphs (about half a page at
most) and avoid empty impact talk.

## Abstract

Must answer: what problem or gap? What was done? What was found? Why should the
reader care?

Recommended order: background, specific gap, approach, key results (with numbers
when available), implication.

Stay selective: a detail that does not affect the editor's or reader's first
judgment usually does not belong in the abstract. Inflation in the abstract counts
exactly as it does in the body.

## Title

Must answer: which few words make the paper findable, accurate, interesting, and
not overclaimed?

Targets: searchable, specific, restrained, defensible.

Usable patterns:
- [core object] in / through / by [mechanism or setting]
- [process] shapes [outcome] in [system]
- [feature / pattern / framework] of [phenomenon]

Avoid: "A study of..." openings with no information, vague hooks, unverified
"first", stacked jargon.
