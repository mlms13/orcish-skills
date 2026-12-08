---
"name": "check-ready"
"description": "Check whether a ticket is ready for implementation: ambiguous user-facing outcomes, contradictory acceptance criteria, and open decisions that would constrain later work. Use before handing a ticket off for implementation."
---

# Check ready

## Scope

You should have been told a ticket to review. If not, you may be able to infer
from the current branch name, but you should ask for clarification. Once the
ticket has been established, read it, then the related tickets below, if you
can find them.

## Related tickets

Read the tickets blocking this one, resolved or not: the work it builds on.
Read the tickets it blocks: the work waiting behind it. Follow either chain
further, to the tickets those block or are blocked by, as far as it helps you
judge this ticket.

## Instructions

Determine whether the ticket is ready to hand to an implementer, and if not,
establish what decisions must be settled in its acceptance criteria before
implementation.

This is not a broad conversation about the quality of the ticket. Any ticket
could theoretically be specified further leaving no decision to the implementer.
That's not what you're looking for. Expect most tickets to be ready.

Raise a finding only for one of these:

- **Ambiguous outcome.** An AC (or the problem statement, if not further
  clarified by an AC) allows for multiple interpretations that would produce
  the kinds of meaningful differences in implementation that would be apparent
  to a user or stakeholder. This includes user-facing names and labels that have
  no single, obviously-correct value.
- **Contradiction.** Two ACs, or an AC and the problem statement, can't both
  hold.
- **One-way decision.** The ticket leaves open a decision that a plausible
  implementation would settle in a way that makes later work harder or
  impossible without backing it out. Ground the later work in the tickets this
  one blocks or in outcomes the ticket itself describes, not in needs you
  imagine.

These are not findings:

- Implementation choices such as structure, internal naming, data shapes,
  internal APIs, or testing approach, unless one is a one-way decision.
- Edge cases where any sensible behavior would satisfy the stakeholder.
- Detail that would make the ticket more complete without changing what gets
  built.
- Wording, formatting, or how the ticket is organized.
- Scope you think the ticket should add.
- Decisions the codebase or its documented conventions already settle.

For each candidate finding, before reporting it, ask: if the implementer chose
either option without clarifying, would a user be surprised? Would we have to
redo the work? If not, drop the finding.

## Reporting

Lead with a verdict: **Ready** or **Needs settling**. A ready ticket gets the
verdict and at most one sentence. Don't follow it with suggestions,
nice-to-haves, or minor notes.

Otherwise, list each finding: what it concerns (an AC number, or the gap), its
kind (or kinds), and the competing readings or the later work at risk. One or two
sentences each. If one resolution is clearly better, say which.

Then settle the findings with the user one at a time. Revise the ticket only
once they've decided.
