---
"name": "review-for-demonstrable-bugs"
"description": "Review a change for demonstrable bugs only: hangs, crashes, leaked resources, or objectively wrong outcomes. Use when asked for a bug check that reports nothing it can't show."
---

# Review for demonstrable bugs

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

Work out the change's intent from what you're told about it, its PR or commits,
or its code.

## Instructions

Review the change for bugs you can demonstrate, using its intent to tell
intended behavior from bugs. Report only what you can show the change gets
wrong: a hang, a crash, a leaked resource such as a process or file, or an
outcome objectively wrong for its inputs. A finding names the experiment you
ran that showed the bug. A suspected bug you traced but didn't reproduce is not
a finding, however likely it seems.

Style, naming, readability, test quality, and refactoring suggestions are never
findings. A review with no findings is an ordinary answer.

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
