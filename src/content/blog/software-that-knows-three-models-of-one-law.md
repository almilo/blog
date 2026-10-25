---
title: 'Software that knows, in detail: three models of one law'
description: 'Three runs of one prompt wrote three knowledge models of the FamZG. Where they say the same in other words, and where they decide differently.'
pubDate: 2026-10-27
tags: ['software-that-knows', 'ontology', 'shacl', 'coding-agents']
series: 'software-that-knows'
companion: 'software-that-knows-where-the-magic-happens'
draft: true
---

*A companion to [part 11](https://almilo.com/blog/software-that-knows-where-the-magic-happens/) of the series ["Software that knows"](https://almilo.com/series/software-that-knows/).*

> **Outline for review.** Each section gives its purpose, the points to make,
> the facts that support them, and the figure or table it needs. The facts come
> from the three branches: the Turtle files read with rdflib, and 20 scenarios
> run on the engine of each branch. Notes for the author are at the end.

## Intro

Purpose: say what this article does that part 11 does not.

- Part 11 claimed: "The same knowledge can be written in many equivalent ways
  […] Equivalent models decide the same, and the goal checks exactly that.
  Where the models differ in substance, not only in form, the difference is a
  decision, and the review picks one."
- This article opens the three Turtle files and tests that claim, as a reviewer
  would: what is only form, what is substance, and what the reviewer has to pick.
- Links: the three branches `where-the-magic-happens/run-1`, `run-2`, `run-3`.

## How the models were compared

Purpose: make the comparison repeatable, as the runs are.

- Structure: each Turtle file read with rdflib. Counts of questions, conditions,
  rules, values, sources, interpretations, open points and vocabulary terms.
- Behaviour: 20 scenarios, each run through the real SHACL engine and the
  generated files of each branch. A simulated person answers the first open
  question of the form, one at a time, and stops at a refusal.
- Alignment: which question or rule of one run matches which of another is a
  reading by hand. Say so.
- Same limits as part 11: one reference, no one who runs the process has read
  the models.

## The three models at a glance

Purpose: give the reader the size before the detail.

Table (from the comparison):

| | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| Turtle lines (model and vocabulary) | 1,024 | 1,215 | 1,690 |
| Triples | 724 | 867 | 1,091 |
| Questions | 11 | 11 | 15 |
| Conditions for when to ask | 6 | 6 | 13 |
| Rules that run (refusal, value, next step) | 12 (5, 2, 5) | 15 (6, 4, 5) | 16 (8, 3, 5) |
| Rules switched off | 7 | 1 | 0 |
| Values of the law | 11 | 13 | 12 |
| Sources | 25 | 32 | 34 |
| Interpretations, open points | 12, 7 | 11, 6 | 14, 8 |
| Terms in its own vocabulary | 13 | 19 | 21 |

- Point: run 3 is the largest, but not because it says the same at more length.
  It covers more of the law (see "What run 3 read").
- Note the counting: part 11 gives run 2 "16 rules" (with the switched-off one)
  and run 1 "12 rules" (without its 7 switched-off open-point rules).

## Same knowledge, other words

Purpose: show the differences that are only form. These are the ones a review
can ignore, or settle once by choosing a vocabulary.

- **Language and names.** Run 2 writes the whole model in German
  (`antragsteller`, `erwerbseinkommen`, `R_Ausbildungszulage`). Runs 1 and 3
  write English labels and keep the German text of the law.
- **Shape of the answers.** Runs 1 and 3: one flat node. Run 2: `fz:Antrag`
  with a person and a child node (`sh:node`).
- **The education of the child, three ways.** One choice of 3 (run 1), one
  choice of 4 with the apprenticeship as its own option (run 2), two yes/no
  questions (run 3). Same knowledge for the happy path.
- **Splits.** Run 2 splits the child allowance in two rules (normal, incapable
  of work) and the age refusal in two (above 25, no education after 16). Runs 1
  and 3 use one rule each.
- **Values of a result.** Run 1 binds `?path` and `?value` to result properties
  (`claimFrom`, `claimUntilLatest`). Runs 2 and 3 use message templates
  (`{?beginn}`, `{?end}`).
- **Month arithmetic.** Run 1 parses dates as strings (`SUBSTR`); runs 2 and 3
  use `YEAR()` and `MONTH()`. Same result.
- Short Turtle excerpts: the education question in the three runs, side by side.

## Where the conditions for a right live

Purpose: the most important structural difference. It does not change one
result, but it changes the review and the generator.

- Run 1: each allowance rule checks the person, the child and the period again.
- Run 2: two `sh:SPARQLTarget` queries select the entitled applications once.
  The allowance rules inside compute only the period. Then a second gate
  selects the applications with an allowance due, for the next steps.
- Run 3: the form is the gate. The questions about the child appear only when
  the answers about the person give a right. Each rule still checks everything
  again.
- Consequence for the review: in run 2 the reviewer reads the right once; in
  runs 1 and 3, in each rule, and must check that the copies agree.
- Consequence for the generator: none. The generators do not know where the
  conditions are. This shows the contract is the vocabulary, not the structure.
- Figure: three small mechanism diagrams (from the comparison page).

## When to ask a question

Purpose: detail the one term that each run added without a hint (`askWhen`,
`relevantIf`, `RelevanceRule`), and show that the same idea came out in two
designs.

- Runs 1 and 2: the question points to a node shape; ask when the answers
  conform. 6 shapes, shared between questions. A SPARQL condition returns a row
  when the question is *not* relevant.
- Run 3: one `sk:RelevanceRule` per question, with `sk:asks`. A result row means
  "ask". The logic is the opposite of runs 1 and 2.
- What the person sees: fields at the start 1, 4, 2; after the happy path 7, 7, 8.
- Differences in substance found by the scenarios:
  - Run 1 asks what the child does at every age, also for a 6-year-old. Runs 2
    and 3 ask it only from the month of the 15th birthday.
  - Run 1 asks "incapable of work" after the 16th birthday with no upper age.
    Runs 2 and 3 stop at the 20th birthday.
  - Run 2 continues to ask about the child after "agriculture". Run 1 stops.
    Run 3 gives a refusal.
- Figure: the ontology map of run 3, with the relevance arcs (screenshot from
  the comparison page), next to run 1.
- Link back to step 13 of ["What's in a field"](https://almilo.com/blog/software-that-knows-whats-in-a-field/#step-13-when-to-ask).

## Sources: how far each run read

Purpose: show that the runs did not only read the FamZG differently; they read
different texts.

Table of sources by act:

| Source | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| FamZG (the act and its provisions) | 23 | 22 | 18 |
| FamZV | — | 1 | 7 |
| AHVG | — | 3 | 2 |
| AHVV | — | 1 | 2 |
| ATSG | — | 1 | — |
| Ordinances (pensions, amounts) | — | 3 | 5 |
| Web pages (BSV, AHV/IV) | 2 | 1 | — |

- Same value, three provenances: the minimum pension of CHF 1,260 comes from an
  AHV/IV information sheet (run 1), from AHVG Art. 34 para. 5 and the ordinance
  of 2024 (run 2), from the ordinance of 2024 (run 3).
- The maximum pension: run 1 gives CHF 2,520 directly; runs 2 and 3 derive it
  as 2 × the minimum (AHVG Art. 34 para. 3). The second is easier to keep
  current.
- Two standards for provenance: ELI and `dcterms:source` (runs 1 and 2), PROV-O
  with the quoted text in `prov:value` (run 3).

## What run 3 read that the others did not

Purpose: the differences in substance that come from the ordinances.

- Stepchild must live in the household (FamZV Art. 4): a question and a refusal
  in run 3; an open point in runs 1 and 2.
- Foster child without payment (FamZV Art. 5): same.
- Income of the child above the maximum pension (AHVV Art. 49bis): run 1 an open
  point; run 2 a written rule, switched off; run 3 a question, a refusal and a
  next step ("confirm the income of the child").
- The other side: run 3 has no option for "other relation". The case is not
  refused; it cannot be entered.
- Point: these are not errors of runs 1 and 2. They stayed in the FamZG, as the
  prompt asked, and marked the rest as open. The reviewer decides whether the
  model covers the ordinance.

## Time: three answers to one question

Purpose: a difference no one asked for, and that the happy path cannot see.

- Run 1: the values of 2026 for every date (interpretation I11).
- Run 2: the values are valid only in 2026; outside, a next step warns.
- Run 3: values with `sk:validFrom` and `sk:validUntil`; the pension of 2027
  (CHF 1,280) is already in the model; before 2025, no result.
- Scenarios: application in 2024 and in 2027, the three results side by side.

## Same answers, three engines

Purpose: the test of the claim of part 11.

- 20 scenarios: 12 give the same results, 4 the same decision with other
  results, 4 a different decision.
- Same decision, other results: income below the minimum (next step or value),
  agriculture (next step or refusal), application in 2027 (run 2 adds a
  warning), taxable income too high. The last one is not in the model: the app
  of run 1 shows only the refusals once there is a refusal; its model also gives
  "counts as not employed".
- Different decision: stepchild not in the household, child who earns too much,
  "other relation", application in 2024. Each one traces back to a section
  above: an ordinance, a removed option, or time.
- Table: the 20 scenarios with the decision of each run (from the comparison
  page). Maybe only the 8 that differ in the article, the full list on the page.
- Point: the happy path passed in all three runs; it could not find any of
  these. The acceptance test cases of the review are what fixes them.

## What the reviewer has to decide

Purpose: turn the comparison into the work list of the last 20%.

- Common to all three runs (accept once): completed year of age = birthday,
  result for the month of the application, annual pension = 12 monthly amounts,
  limit of the taxable income, AHV insurance assumed.
- Decisions to pick between the runs:
  - Agriculture: refusal or next step.
  - Below the minimum income: value or next step.
  - Stepchildren, foster children, income of the child: in the model or out of scope.
  - Time: one year, a warning, or values with dates.
  - "Other relation": an option with a refusal, or no option.
  - When to ask about the education: at every age, or from 15.
- Open points that stay open in all three: wage claim, payment for past
  months, amounts after 2026.
- Table: interpretations and open points aligned by topic (from the comparison
  page), shortened.

## Choosing one vocabulary to freeze

Purpose: link to "Freeze what the agent built" in part 11. To freeze one
generator, someone has to choose one vocabulary.

- The three vocabularies side by side: 13, 19 and 21 terms; the roles that all
  three share (questionnaire, when to ask, rule, kind of result, parameter,
  interpretation, open point) and the ones only one has.
- Candidate criteria: the structure the reviewer reads most easily (run 2's
  gates), time on values (run 3), provenance with quoted text (run 3), no screen
  text in the vocabulary (runs 1 and 3).
- Do not pick a winner in the article unless the author wants to; show what a
  choice costs.

## How we'd know it's wrong

- A second set of scenarios, written by someone who runs the process, finds
  differences that these 20 did not.
- An expert classes a difference called "form" here as substance.
- A new run of the same prompt adds a structure that none of the three has.
- One vocabulary cannot express what another run needed.

## Notes for the author

Delete this section before publishing.

- **Date.** `pubDate` 2026-10-27 is a placeholder; it must differ from the other parts.
- **Figures.** Proposed: (1) the three mechanism diagrams, (2) the ontology map
  of one run with the relevance arcs, (3) the scenario table for the 8 that
  differ. All exist on the comparison page and need PNG versions under
  `public/images/software-that-knows/`, with alt text. The `image` field is not
  set yet.
- **The comparison page.** It is a private claude.ai artifact now. Do you want it
  public and linked, or rebuilt as a page of the blog?
- **Scenarios.** The scenario runner and the extraction script are in the
  session scratchpad, not in a repository. They could go to `software-that-knows`
  so that the comparison is repeatable.
- **Tone.** Part 11 says the differences are defensible. This article adds two
  that may be defects rather than decisions: run 1 asks about education at
  every age, and run 2 keeps asking about the child after "agriculture". Decide
  how to call them.
- **Length.** Probably long for one article. Possible split: structure (form,
  conditions, when to ask, vocabulary) and behaviour (sources, time, scenarios,
  decisions).
