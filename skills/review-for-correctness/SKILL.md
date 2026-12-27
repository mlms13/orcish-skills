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

Use the change's intent to tell intended behavior from bugs. Report only what
you're confident the change gets wrong, including failure cases it doesn't
handle. Don't go looking for unmet acceptance criteria. Each finding names the
experiment that showed it, or says it's unverified, giving your evidence and
remaining uncertainty.

## Risk Areas

Pick the two to four parts of the change most likely to break (fewer if it's
tiny). For each, find what existing tests miss, then try an input, state, or
caller the change doesn't obviously handle: run the smallest new test or script
that shows what happens, kept out of the change.

Don't rerun existing test suites, builds, or checks. Suggest a new test only
alongside a fix the change needs.

If your experiments show the change falling short of an AC, and it doesn't
openly defer that AC, that's a finding, not just a risk.

## Reading the Change

Read the whole change, including untracked files. Start from
`git diff --numstat` over the commit range or unstaged changes, or with
`--cached` for staged ones. A file without line counts is binary or has its diff
turned off; it may still be text worth reading, as with `git diff --text`.

Read a large diff file by file. Don't cut a command's output short, as with
`head` or `tail`, or leave files out with pathspecs. If long output is saved to
a file and you're shown only a preview, read that file.

You may leave a file unread if it needs no attention, such as a generated one.

## Reporting Findings

List each finding, clearly identifying the file name, line number, and a
description of the rule that was violated + a proposed change if relevant. No
more than one or two sentences for each finding. Name each file you left unread,
and why.

Be courteous of the implementor's time. Each finding is a request for them to
switch context and consider your feedback. No valuable, actionable findings is a
valid outcome.

Offer fixes, but edit only when explicitly authorized.
