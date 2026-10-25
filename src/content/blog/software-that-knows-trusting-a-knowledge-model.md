---
title: 'Software that knows, in detail: trusting a knowledge model'
description: 'We trust code we do not read because tests run it. Three knowledge models of one law, run against each other, show how to trust a knowledge model.'
pubDate: 2026-10-27
tags: ['software-that-knows', 'ontology', 'shacl', 'coding-agents']
series: 'software-that-knows'
companion: 'software-that-knows-where-the-magic-happens'
draft: true
---

*A companion to [part 11](https://almilo.com/blog/software-that-knows-where-the-magic-happens/) of the series ["Software that knows"](https://almilo.com/series/software-that-knows/).*

> **Outline for review.** Each section gives its purpose, the points to make,
> the facts that support them, and the figure or table it needs. The facts come
> from the three branches of part 11: the Turtle files, read with rdflib, and 131
> scenarios run on the SHACL engine of each branch. Notes for the author are at
> the end.

> **Words in this article.** *Knowledge model*: the Turtle file of a run (the
> ontology with its questions, rules and values). *LLM*: the language model that
> the coding agent uses. *Run*: one session of the coding agent. *Engine*: the
> SHACL engine of the application. The text never says "model" alone.

## Intro: what do we trust?

Purpose: state the question.

- We do not read most of the code we run. We trust it because tests run it: it
  passes or it fails. Code is a verifiable domain.
- Part 11 moved the knowledge out of the code into a knowledge model, written
  by a coding agent in less than an hour. The code is now generic; the
  knowledge model holds what the application decides.
- A law is not a verifiable domain: there is no compiler for a correct reading
  of the FamZG. So how do we trust a knowledge model that nobody wrote by hand?
- Thesis: a knowledge model is executable, so it is testable. Independent
  knowledge models of the same source are each other's test. Where they agree,
  trust grows; where they disagree, the disagreement shows the decision that a
  person must make.

## A knowledge model can be run

Purpose: show that a knowledge model is not a document to read but a program
to run, and that this changes the question of trust.

- The engine of each run executes its knowledge model: the questions are SHACL
  shapes, the rules are SHACL-SPARQL constraints.
- So we can do with a knowledge model what we do with code: give it inputs,
  look at the outputs.
- The problem moves: a test needs a reference (an oracle). For code, the
  specification is the reference. For a knowledge model, the knowledge model
  *is* the specification. Who says what the right output is?
- Two sources of reference: the source text, through traceability (each rule
  cites its article, part 11), and other knowledge models of the same source.

## Three knowledge models, written independently

Purpose: present the material as an experiment in N-version programming.

- The three runs of part 11: same prompt, same source, no shared context.
- They differ in form. Short table: 11 to 15 questions, 6 to 13 conditions for
  when to ask, 12 to 16 rules, English or German, flat or nested answers,
  the conditions for a right in each rule (runs 1 and 3) or in one SPARQL
  target (run 2).
- So a comparison of the text cannot tell whether they say the same. See the
  section on canonicalization.
- Figure: the three mechanism diagrams (where the conditions for a right sit).

## Equivalence by behaviour

Purpose: define equivalence as the article uses it, and say how it was measured.

- Two knowledge models are equivalent for a set of answers when their engines
  give the same results for them: the same decision, the same amounts, the same
  dates.
- Three levels, from strict to loose:
  1. Same decision (no right, child allowance, education allowance, FLG).
  2. Same decision, amounts and dates.
  3. Same results, also the kind of each next step.
- The test inputs come from the knowledge models themselves. Their values of
  the law mark the boundaries, and the test takes one value on each side:
  - income CHF 7,559 and 7,560 (the minimum income);
  - taxable income CHF 45,360 and 45,361;
  - the month before, the month of and the month after the 15th, 16th, 20th
    and 25th birthday, with each kind of education, and incapable of work or not;
  - an education that starts before the 15th birthday, in the month of the
    application, or after the application;
  - the application dates 2024-12-31, 2025-01-01, 2026-12-31, 2027-01-01;
  - each relation to the child, and the income of the child.
- 111 boundary scenarios, plus the 20 hand-written scenarios of the comparison.
- The questions and the results had to be mapped by hand between the three
  knowledge models, because their vocabularies differ. Say so; see "What would
  make this cheaper".

## The result: equivalent in the core

Purpose: the main evidence for trust.

Table (111 boundary scenarios):

| Family of scenarios | Scenarios | Same decision | Same amounts and dates | Same results |
| --- | --- | --- | --- | --- |
| Income limits | 15 | 15 | 15 | 12 |
| Age limits | 60 | 60 | 60 | 60 |
| Start of the education | 6 | 4 | 4 | 4 |
| Date of the application | 12 | 7 | 7 | 3 |
| Relation to the child | 16 | 10 | 10 | 10 |
| Income of the child | 2 | 1 | 1 | 1 |
| **All** | **111** | **97** | **97** | **90** |

- In the core of the FamZG, the income and age limits, all 75 scenarios give the
  same decision, amounts and dates. This holds although the three knowledge
  models compute the age limits in different ways (string functions or
  `YEAR()`/`MONTH()`, one rule or two, the right checked in each rule or once).
- When the decision is the same, the amounts and dates are also the same (97 of 97).
- Pairs: runs 1 and 2 agree on 110 of 111 decisions; run 3 agrees with each of
  them on 97.
- Point: different form, same behaviour. This is the evidence that part 11
  claimed ("equivalent knowledge models decide the same") but could not show
  with one test case.

## Where they disagree, and why

Purpose: show that disagreement is not noise. Each one has a cause that a
person can name and decide.

The 14 different decisions have 4 causes:

1. **Rules from the ordinances that only run 3 applies** (5 scenarios). A
   stepchild that does not live in the household (FamZV Art. 4), a foster child
   with payment (FamZV Art. 5), a child that earns more than the maximum pension
   (AHVV Art. 49bis). Runs 1 and 2 give an allowance; run 3 refuses. Runs 1 and
   2 marked these topics as open points.
2. **An education that starts after the application** (4 scenarios). Three
   different answers: run 1 refuses (for a 17-year-old), run 2 gives no allowance
   but tells the person to apply, run 3 gives the future education allowance.
   Only run 2 marked this case, as an open point. In run 3, the result
   contradicts its own interpretation "results for the month of the application".
3. **An application before 2025** (3 scenarios). Runs 1 and 2 give CHF 215, the
   amount valid from 2025; run 2 adds a warning. Run 3 gives no result, because
   its values have dates. Here the majority (2 of 3) is wrong, or at least
   unsafe: the amount before 2025 was lower.
4. **An answer option that one run left out** (2 scenarios). Run 3 has no option
   "other relation"; the case cannot be entered.

The other differences (same decision, other results) are of kind, not of
decision: "counts as not employed" as a next step (run 1) or a value (runs 2
and 3), agriculture as a next step or a refusal, and the warning of run 2
outside 2026.

- Table: the 14 scenarios, with the decision of each run.
- Point: the comparison found two decisions that no run marked as an
  interpretation (causes 2 and 4) and one rule that contradicts its own
  interpretation (run 3, cause 2). "Mark every interpretation" did not find them;
  the happy path did not find them; the comparison did.

## What agreement does not prove

Purpose: the limits of the method, stated plainly.

- **Majority is not truth.** In cause 3, two runs agree and the third is right
  to refuse. Disagreement is a signal to look, not a vote.
- **Shared errors.** The three runs used the same LLM, the same prompt, and a
  law the LLM may have seen in training. They can share an error. All three
  read "completes the 25th year of age" as the 25th birthday: agreement does
  not make this reading correct. Shared interpretations still need a person.
- **The scenarios set the reach.** Equivalence holds for the scenarios that
  were run. Boundaries from the values of the law are a good start, not a proof.
- **Independence is partial.** Other LLMs, other prompts or a knowledge model
  written by a person would give more independent versions.

## Does RDF canonicalization help?

Purpose: answer the obvious question of a reader who knows RDF: can we compare
the knowledge models as graphs?

What RDF Dataset Canonicalization (RDFC-1.0, W3C) does: it gives each blank
node a stable label, so that the same graph always serializes to the same
N-Quads and the same hash.

Experiment on the three knowledge models (rdf-canonize, RDFC-1.0):

- Each knowledge model has 39 to 50 blank nodes. Shuffled and with new blank
  node labels, the same graph gives the same canonical hash. A plain sorted text
  comparison says "different".
- One extra space in one SPARQL query gives a different hash, but the same
  behaviour. The rules are SPARQL strings; to RDF they are opaque literals.
- Between the three knowledge models: 0 or 1 shared canonical triples. With the
  three namespaces mapped to one: 1 to 17. All three share 1 triple (the link to
  the FamZG).

Conclusion:

- Canonicalization answers "is this the same graph?", not "does it decide the
  same?". It shows identity, not equivalence.
- It helps where identity is the question:
  - a fingerprint of the accepted knowledge model: the owner accepts one hash,
    and the application loads only that hash;
  - a clean diff between two versions of one knowledge model, without noise
    from blank node labels;
  - a check that a new generation or a new serialization changed nothing.
- It does not help to compare independent knowledge models. That needs
  execution.

## A process to trust a knowledge model

Purpose: turn the findings into steps a reader can follow.

1. **Trace.** Every rule and every value cites its source; a person checks each
   requirement against the source (part 11).
2. **Check the structure.** Automatic: each rule and value has a source, no
   knowledge of the source in the code, and a list of the provisions that no
   rule cites.
3. **Write more than one.** Two or three runs cost minutes and a few dollars
   (part 11: USD 5 to 10 each).
4. **Test them against each other.** Generate the scenarios from the boundaries
   in the values of the law; run all knowledge models; compare decisions,
   amounts and dates.
5. **Decide each disagreement,** and the interpretations that all runs share.
   Each decision becomes an acceptance test case.
6. **Freeze and fingerprint.** Accept one knowledge model, record its canonical
   hash, and run the acceptance test cases on each new version.

The review is then smaller than reading the whole knowledge model: the shared
interpretations once, and the disagreements.

## What would make this cheaper

Purpose: link to "Freeze what the agent built" in part 11.

- The comparison needed a mapping by hand between the questions and results of
  the three knowledge models, because each run made its own vocabulary.
- With one vocabulary, or at least one fixed schema for the answers and the
  results, the comparison is automatic. The vocabulary is then a contract twice:
  with the generator, and with the verifier.
- Part 11 said someone has to choose one vocabulary to freeze the generator.
  This article adds a second reason: comparable knowledge models.

## How we'd know it's wrong

- Independent knowledge models agree on a reading that an expert rejects, more
  often than they disagree.
- Scenarios from the boundaries miss differences that a person who runs the
  process finds at once.
- Deciding the disagreements takes longer than reviewing one knowledge model
  line by line.
- With a larger source, the knowledge models disagree in so many places that the
  list is no longer a focus.

## Notes for the author

Delete this section before publishing.

- **Check before publishing.** The minimum amounts before 2025 (CHF 200 and 250,
  as far as I know). The article uses them to say that runs 1 and 2 are wrong for
  2024. Check against the FamZG version of 2024.
- **Date.** `pubDate` 2026-10-27 is a placeholder.
- **Figures.** Proposed: (1) the three mechanism diagrams, (2) the table of
  scenario families as a chart, (3) the 14 disagreements, by cause. PNG versions
  go under `public/images/software-that-knows/`, with alt text; `image` is not
  set yet.
- **Repeatability.** The scenario generator, the comparison and the
  canonicalization test are in the session scratchpad. They should go to the
  `software-that-knows` repository, so that readers can repeat the experiment.
- **The comparison page.** It is a private claude.ai artifact. Link it, make it
  public, or rebuild it on the blog.
- **The two defects.** Run 2 continues to ask about the child after "agriculture";
  run 1 asks about the education at every age. They do not change a decision, so
  they are not in the tables above. Mention them in "Where they disagree", or leave
  them for the comparison page.
