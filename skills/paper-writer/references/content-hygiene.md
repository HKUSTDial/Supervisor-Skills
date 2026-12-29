<!-- Canonical copy. If this file is duplicated into another skill, edit THIS copy
     (paper-writer/references/) and re-sync; scripts/check_shared_sync.py enforces parity. -->

# Content hygiene

## Table of contents

1. The three-question test
2. Local paths and file references
3. Internal labels and placeholders
4. Work-record and exploration leakage
5. Code identifiers and code-style notation
6. Trial-and-error history
7. Identity and confidential information
8. Defensive disclaimers versus boundary conditions
9. Public artifacts versus private workspace references

The skills in this plugin are strong at checking what is missing, unsupported, or
wrong. This file covers the other direction: content that is true and useful in the
engineering workspace but does not belong in the manuscript.

The reader is a third party with no access to the author's workspace, machines, or
working notes. Every sentence must stand on the paper itself and on public sources.
A failed test is fixed by deleting, abstracting, or moving the detail to a public
reproducibility artifact, never by polishing its wording.

## 1. The three-question test

1. Can a reader verify it from the paper or public sources alone? If no, it does
   not go in the body.
2. Does it still carry meaning outside our workspace, after changing the author,
   the machine, or the working directory? If no, delete it or abstract it into a
   method, protocol, or setting.
3. Is it a process, formatting, or register issue rather than academic content?
   If yes, handle it in the matching section below.

Public, reproducible resources (DOI, arXiv, public repository or dataset URL,
license, supplementary material) are legitimate paper content; local, private
paths and names are not.

## 2. Local paths and file references

Flag references that resolve only on the author's machine or in a private workspace:
absolute or relative paths (`C:\...`, `~/proj/`, `../../results/foo.json`); temporary
or working directories (`%TEMP%\...`, `/tmp/...`, `outputs/run_07/`); filenames,
script names, notebook cell numbers, or cell-output screenshots from a non-public
repository; pointers such as "see xxx.csv" or "the third run under `exp_logs/`";
internal run or configuration identifiers (`run_2026-01-03_seed42`, `config_v3.yaml`,
`exp7b`); private runtime artifacts such as local environment paths, private
checkpoint paths, or private file shares; names of internal tools, services,
pipelines, or schedulers; and misattributed references that cite a CSV row or
notebook cell as "Table 2" or "Figure 3".

**Keep the required experimental environment.** The experimental environment that
produced the results belongs in the paper (body, or the venue's reproducibility or
appendix section) because a reader needs it to interpret and reproduce the results:
GPU model and count, GPU memory, framework and its version, precision, batch size,
training or inference budget, hyperparameters, random seeds, dataset splits, and
the hardware on which latency is measured. Such facts are experimental conditions,
not workspace traces. The line is function, not vocabulary: a runtime file (path,
checkpoint, directory) is not a condition; a hardware or software setting that
shapes the results is. Report these conditions as facts ("trained on N GPUs of
model M for E epochs"); do not report which machine or working directory actually
executed them.

**Fix**: cite only paper-internal Table, Figure, or Equation numbers, or public DOI,
URL, or arXiv identifiers. Abstract a local detail into a description of the method,
protocol, or setting, or move it into public reproducibility material. Code can be
offered as supplementary material while the main text stays at the mathematical and
object level.

## 3. Internal labels and placeholders

Flag labels that mean something only inside this project or writing cycle: private
numbering such as `P1`, `P2`, `Method A`, `Method B`, `Paper X`, `(A1)`, or `(B3)`;
internal abbreviations or codenames such as `exp-A`, `variant-2`, `Ours-1`, or
`ours_v3`; dataset, task, or subset nicknames and internal task numbers; variable
style names in prose (`our_method`, `methodA`, `is_best`); revision labels (`v2`,
`round 2`, `draft 3`, `revision A`); review and resubmission labels (`R1`,
`Reviewer 2`, `rebuttal`, `response letter`) in the paper body; unresolved
placeholders (`TODO`, `[VERIFY]`, `TBD`, `XXX`, `<insert>`, `[FIGURE HERE]`);
internal team terminology, project codenames, collaborator names, or private
repository nicknames; and author-coined abbreviations never defined at first use.

**Fix**: delete the label or replace it with a real term or name. Define every
abbreviation at first use. Cite a work by its authors and year, not by a private
label from our notes.

## 4. Work-record and exploration leakage

Flag process material that belongs in working notes or, where the venue allows it,
in a separate reproducibility artifact: time-window qualifiers ("papers before
2025", "recent 2026 papers", "the old version versus the new version"); screening
or sampling counts and internal division of labor ("we manually screened 37
papers"), unless screening is a formal, reproducible methodological step;
exploration narratives ("we first considered A, then moved to B, and finally found
C"); intermediate-version verdicts ("the v1 wording is not viable", "the last round
failed"); internal review process (reviewer comments, rebuttals, revision notes,
"following a reviewer's suggestion"); progress notes and to-dos ("this will be run
next"), except as genuine Future Work; internal resource and cost logs (GPU hours,
who ran what, when, which cluster), unless the venue requires a formal compute
disclosure in its standard form; prompts or chat transcripts used as debugging
information; plan-change or freeze-time narration; and test counts or implementation
diaries such as "N unit tests" or "N files" (empirical finding from round 7).

**Fix**: keep only method and results in the body. Move process content to an
appendix or reproducibility statement only where the venue supports it and it helps
reproduction. Delete internal decisions and planning history.

## 5. Code identifiers and code-style notation

Flag code-level names and spellings in the main text: identifiers in `snake_case`,
`camelCase`, or `ALL_CAPS` (`our_method`, `methodA`, `is_best`); code literals used
as mathematical notation, where `foo_bar(x)`, `p0`, or `acc_rate` should be typeset
as mathematics (sub/superscripts, Greek letters, defined symbols) rather than copied
from source spelling, and private function, class, or interface names belong only in
pseudocode or a reproducibility appendix (empirical finding from the style survey);
syntax and naming conventions (`self.`, `->`, `::`, module, package, or class names,
CLI flags such as `--batch_size`); configuration literals or hyperparameters in prose
instead of an experiment setup table or section; private library or class names; and
call-style phrasing such as "calling foo() gives the result", rewritten as "an
estimator of the form ..." or a defined concept name.

**Exception**: a paper whose subject is code, libraries, APIs, compilers, or DSLs
must name the identifiers it studies. Define them and list them in a code listing,
pseudocode block, or appendix. Normal field terminology is not a code identifier;
do not de-terminologize standard terms.

## 6. Trial-and-error history

Flag the engineering search trail: iteration logs, failed attempts, hyperparameter
tuning history, and debugging clues ("after lowering the learning rate the symptom
disappeared"); rejected designs and alternatives not contrasted with the paper's
approach; bug fixes and workarounds ("adding eps prevents NaN"); intermediate
experiments unrelated to the final method, discarded seeds, or temporary metric
swaps; and exploratory conclusions written as settled findings.

**Test**: is the error itself a different line of thought that contrasts with the
paper's line? Yes: it may be written as a comparison. No: it is not part of the
paper. A practical remark a reproducer genuinely needs belongs in a reproducibility
appendix, not in the main text.

## 7. Identity and confidential information

Under double-blind review, remove authors, affiliations, acknowledgement grant
numbers, emails, repository URLs, internal wiki or Slack names, group names, and
dataset codenames. Even when review is not anonymous, private information such as
internal system names, project codenames, or colleague names does not go in the
body. Public artifact links that are part of the paper's contribution are allowed
once the venue's anonymity rules permit them.

## 8. Defensive disclaimers versus boundary conditions

Defensive writing pre-emptively negates the paper to appear safe. It is hard to
catch in review because it looks like academic caution. Flag these forms:

- stacked negation: "cannot show", "does not imply", "cannot prove", "cannot
  guarantee", "does not apply to" repeated in one passage;
- empty qualifiers repeated: `in some sense`, `to some extent`, `arguably`,
  `it could be argued that`, `we cautiously note`;
- pre-empting a virtual opponent: "a critic might say ... but ...", "even if
  someone questions ...", "to answer this concern, we ...";
- pre-justifying untested experiments: "we did not test X because ...";
- stacked hedges ("could potentially possibly"), double negatives, and
  self-defensive disclaimers outside Limitations ("we do not claim ...");
- over-apology (`unfortunately`, `sadly`, `we regret that`) and announcing method
  flaws as failure in advance ("although our method has shortcomings ...");
- arguing with an imagined reader: "we say so", "an honest account", "category
  error", "the problem is not new", "what would strengthen the paper" (empirical
  finding from the style survey).

**Test**: is this sentence stating a fact or boundary, or fighting a reader who has
not objected? A confident one-sentence limitation is normal and stays; self-defence
against an unasked objection is removed.

**Fix**: state boundary conditions: under what conditions the claims hold and what
changes beyond them. For example, instead of saying something is "not implemented",
state that it lies "outside the scope of the present guarantee". Keep genuine,
specific, verifiable limitations in the Limitations section; do not mix real
limitations with empty self-defence. Each sentence should focus on the completed
work: rationale, method, data, and result.

## 9. Public artifacts versus private workspace references

| Allowed in the paper | Not allowed in the paper |
|---|---|
| paper-internal Table, Figure, and Equation numbers | local paths, private filenames, script names, notebook cells |
| DOI, arXiv, public repository or dataset URL, license | internal run, config, experiment IDs, CSV row or cell indices |
| supplementary code offered through the venue | local prompts, logs, machine names, private checkpoints |
| public dataset or code availability statements | undisclosed dataset codenames and internal ledger labels |

When a numeric claim came from a local file, cite the paper's Table, Figure, or
Equation in the body, or state the result qualitatively in prose, and keep the file
as a working artifact. When the venue requires a code or data availability section,
state only public resources and licenses.
