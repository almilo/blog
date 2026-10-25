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

> **Outline for review.** One short block for each section: what it says, and
> the few facts it needs. Notes for the author are at the end.
>
> **Words.** *Knowledge model*: the Turtle file that a run wrote. *LLM*: the
> language model of the coding agent. *Run*: one session of the coding agent.
> The text never says "model" alone.

## The problem: what do we trust?

- We do not read most of the code we run. We trust it because tests run it.
  Code is a verifiable domain.
- Part 11 moved the knowledge out of the code into a knowledge model that a
  coding agent wrote in less than an hour. Nobody reads it line by line either.
- A law is not a verifiable domain: there is no compiler for a correct reading.
  So how do we trust a knowledge model?

## The idea: run knowledge models against each other

- A knowledge model is executable: a generic engine runs it. So it can be
  tested like code, by its behaviour.
- But a test needs a reference, and here the knowledge model *is* the
  specification.
- Possible answer: knowledge models written independently from the same source
  are each other's reference. Where they agree, trust grows. Where they
  disagree, there is a decision for a person. (Safety-critical engineering calls
  this N-version programming.)

## The experiment

- The three runs of part 11: same prompt, same law, no shared context. Their
  knowledge models look different: 11 to 15 questions, 12 to 16 rules, English
  or German, the conditions for a right in each rule or in one place.
- So they cannot be compared by reading. They are compared by running them.
- The test cases come from the knowledge models themselves: their values of the
  law mark the limits (ages, income limits, dates), and each test takes one
  value on each side of a limit. About 110 cases.

## What it shows

- **Same behaviour, different form.** In the core of the law, the income and age
  limits, all three give the same decision, amount and dates in every case
  (75 of 75). Overall: 97 of 111.
- **Each disagreement has a cause a person can name:**
  - rules from the ordinances that only one run applied (stepchild, foster
    child, income of the child);
  - an education that starts after the application: three different answers,
    and only one run had marked the case;
  - an application before 2025: two runs give the 2025 amount, one gives no
    result;
  - an answer option that one run left out.
- **It finds what the other checks missed.** Two of these decisions were not
  marked as interpretations by any run, and the happy path could not see them.
- Figure: one simple chart, agreement in the core against the disagreements by
  cause.

## What agreement does not prove

- **The majority is not the truth.** For 2024, two runs agree and the third is
  right to refuse. A disagreement says "look here", not "vote".
- **Shared errors stay hidden.** The runs used the same LLM, the same prompt,
  and a law the LLM may know from training. All three read "completes the 25th
  year of age" as the 25th birthday. Shared interpretations still need a person.
- **The test cases set the reach.** Limits from the values of the law are a good
  start, not a proof.

## A way to trust a knowledge model

1. Trace each rule to its source, and check it (part 11).
2. Write two or three knowledge models; a run costs minutes and a few dollars.
3. Run them against each other on cases from the limits of the law.
4. A person decides each disagreement and the shared interpretations. Each
   decision becomes an acceptance test case.
5. Accept one knowledge model, and test every new version against these cases.

The review becomes smaller than reading the whole knowledge model: the shared
interpretations once, then the disagreements.

One condition makes this cheap: a common vocabulary. Here, the questions and
results of the three runs had to be matched by hand. With one vocabulary, the
comparison is automatic. It is a second reason to freeze one vocabulary, as
part 11 proposed for the generator.

## How we'd know it's wrong

- Independent knowledge models agree on readings that an expert rejects.
- Cases from the limits miss differences that a person who runs the process
  finds at once.
- Deciding the disagreements takes longer than reviewing one knowledge model.
- With a larger source, the disagreements are too many to give a focus.

## Notes for the author

Delete this section before publishing.

- **Check:** the minimum amounts before 2025 (CHF 200 and 250, as far as I know).
  The point about the majority depends on it.
- **Date:** `pubDate` 2026-10-27 is a placeholder.
- **Repeatability:** the scenario scripts are in the session scratchpad; they
  could go to the `software-that-knows` repository.
