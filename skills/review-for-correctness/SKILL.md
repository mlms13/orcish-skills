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

## Reading the Change

Read the whole change, starting from the files it touches and the lines each
adds and removes: `git diff --numstat` over the commit range or the unstaged
changes, adding `--cached` for staged changes, plus any untracked files
`git status` lists. A file listed without line counts is binary, or its diff
is turned off by its attributes; it may still be text worth reading, as with
`git diff --text` for that file. Read a large diff file by file. Don't cut a
command's output short, as with `head` or `tail`, and don't leave files out
with pathspecs. When a command's output is saved to a file and you're shown
only a preview, as Claude Code does with long output, read that file rather
than working from the preview.

You may judge that a file needs no attention, such as a generated file, and
leave it unread. When you report, name each file you left unread, and why.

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

Rank the change's parts by complexity and likelihood of breaking, and probe the
two to four riskiest (fewer only when the change is too small to hold more).
For each, find which existing tests cover it and what goes untested, then try
at least one input or state the change doesn't obviously handle: an unset or
empty value, a combination its types allow, a caller other than today's. When
an experiment is cheap, run the smallest new test or script that shows what
happens, kept out of the change.

Don't rerun existing test suites, builds, or checks. Suggest a new test only
alongside a fix the change needs.

Behavior your experiments show falling short of an acceptance criterion that
isn't openly deferred is a finding, not just a note in your summary or risk
areas.

## Reporting Findings

List each finding, clearly identifying the file name, line number, and a
description of the rule that was violated + a proposed change if relevant. No
more than one or two sentences for each finding.

Be courteous of the implementor's time. Each finding is a request for them to
switch context and consider your feedback. No valuable, actionable findings is a
valid outcome.

Offer fixes, but edit only when explicitly authorized.
