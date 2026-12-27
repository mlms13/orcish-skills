---
"name": "review-tests"
"description": "Review tests against the repo's testing conventions, scope, and redundancy. Use when asked to review test quality or trim excessive tests."
---

# Review tests

## Scope

If told what to review, use that.

Otherwise, inspect `git status --short`; prefer unstaged changes, or staged if
no unstaged exist. If all work is committed and the branch holds a single unique
commit, use that. Stop and ask before reviewing an entire multi-commit branch.

## Instructions

First read the repo's testing guidance and comparable tests. Prefer its norms,
such as how much coverage it expects and how unit and integration tests differ,
over your own.

Look especially for:

- Over-testing, such as assertions outside a test's primary scope
- Redundant tests, or tests of paths that can't realistically be reached
- Test cases to simplify or combine, without over-merging: "and" or "or" in a
  test's name can mean it does too much
- Common helpers, fixtures, and factories to factor out, as long as they don't
  hide what real code is being tested

Don't compare tests to their tickets' ACs; another review does that.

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
