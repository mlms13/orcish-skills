---
"name": "review-for-completion"
"description": "Review whether a change satisfies its claimed acceptance criteria and tests their behavior. Use when asked whether a ticket or scoped PR is complete."
---

# Review for completion

## Scope

If told what to review, use that.

Otherwise, inspect `git status --short`; prefer unstaged changes, or staged if
no unstaged exist. If all work is committed and the branch holds a single unique
commit, use that. Stop and ask before reviewing an entire multi-commit branch.

## Context

Identify the change's tickets from what you're told, or from the branch,
commits, or PR body. Only what you're asked, or the PR's title or description,
can limit the change to less than the tickets' ACs: the one exception to
requiring every AC in full. If the tickets or their ACs cannot be established,
report that instead of reviewing.

## Instructions

Judge the change against its tickets' acceptance criteria, and read them before
the diff. Require every AC in full. Don't invent requirements.

- Map each required AC, as its ticket words it, to implementation evidence. Flag
  unmet, partial, or quietly reinterpreted criteria, however rare the case.
- Does each required AC have a test that would fail on regression? Check the
  tickets' edge cases and unhappy paths. Check for repo norms before requiring a
  test for every edge case.

Name each finding's AC and anything unverified. Your summary lists anything
else unverified, and each AC the change says it omits.

## Verifying Findings

Verify findings by reading and tracing the code, not by running it. Don't rerun
existing test suites, builds, or other checks; trust that CI has those covered.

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
