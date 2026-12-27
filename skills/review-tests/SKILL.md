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

## Instructions

Read testing guidance and comparable tests. Understand repo-specific
expectations: total coverage or happy paths, customary exception cases, and
differences between unit and integration tests.

Prefer repo norms over your own expectations or a "total coverage" policy.

Beyond this, look especially for:

- Over-testing e.g. assertions outside a test's primary scope
- Redundant tests or tests of paths that cannot realistically be reached
- Opportunities to simplify or combine test cases
- However, be cautious of over-merging. Tests with "and" or "or" in the name
  might signal a single test that is doing too much

Look for ways to factor out common helpers, fixtures, and factories. But be
mindful of the balance between "real code" under test vs test helpers (as the
helpers themselves can obscure what real code is actually being tested).

Your job is not to compare tests to their underlying AC. Trust that other review
steps will check for substance and accuracy.

## Verifying Findings

Verify findings by reading and tracing the code, not by running it. Don't rerun
existing test suites, builds, or other checks; trust that CI has those covered.

## Reporting Findings

List each finding, clearly identifying the file name, line number, and a
description of the rule that was violated + a proposed change if relevant. No
more than one or two sentences for each finding.

Be courteous of the implementor's time. Each finding is a request for them to
switch context and consider your feedback. No valuable, actionable findings is a
valid outcome.

Offer fixes, but edit only when explicitly authorized.
