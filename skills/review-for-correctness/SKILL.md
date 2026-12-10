---
"name": "review-for-correctness"
"description": "Review a change for bugs, prioritizing its riskiest or most complex behavior. Use when asked to verify correctness or assess failure modes."
---

# Review for correctness

## Scope

If told what to review, use that.

Otherwise, inspect `git status --short`; prefer unstaged changes, or staged if
no unstaged exist. If all work is committed and the branch holds a single unique
commit, use that. Stop and ask before reviewing an entire multi-commit branch.

## Context

Identify the change's tickets from what you're told, or from the branch,
commits, or PR body; retrieve their details only when needed to understand
scope. If they cannot be established, work out the change's intent from what
you're told, its PR or commits, or its code, and review anyway.

## Instructions

Review the change for correctness, using its intent to tell intended behavior
from bugs. Report only what you're confident the change gets wrong, including
failure cases it doesn't handle, not requirements it leaves undone. Each finding
names the experiment that showed it, or says it's unverified, giving your
evidence and remaining uncertainty.

## Risk Areas

Rank the change's parts by complexity and likelihood of breaking, and probe the
two to four riskiest (fewer only when the change is too small to hold more).
For each, find which existing tests cover it and what goes untested, then try
at least one input or state the change doesn't obviously handle: an unset or
empty value, a combination its types allow, a caller other than today's. When
an experiment is cheap, run the smallest new test or script that shows what
happens, kept out of the change.

Don't rerun existing test suites, builds, or checks. Suggest a new test only
alongside a fix the change needs.

## Reporting Findings

List each finding, clearly identifying the file name, line number, and a
description of the rule that was violated + a proposed change if relevant. No
more than one or two sentences for each finding.

Be courteous of the implementor's time. Each finding is a request for them to
switch context and consider your feedback. No valuable, actionable findings is a
valid outcome.

Offer fixes, but edit only when explicitly authorized.
