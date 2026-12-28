---
"name": "review-for-simplicity"
"description": "Review a change for unnecessary complexity and duplicated logic. Use when asked whether an implementation could be structurally simpler."
---

# Review for simplicity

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

Read the contracts the change touches, comparable implementations, and nearby
abstractions.

- Is the implementation more complicated than the requirement demands?
- Find meaningful structural simplifications that preserve behavior; avoid
  stylistic rewrites or abstractions without a concrete benefit.
- Check for duplicated existing logic, and whether reusing it or refactoring
  would remove the duplication.

If you have the tickets' ACs, look for two more things:

- **Code that exists only because of a choice the implementer made**, such as
  how it represents data or where it checks it. Consider each such choice, not
  just the first you find. Raise a choice only if neither the ACs nor the repo's
  documented conventions require it, and an alternative you've confirmed meets
  every AC, and costs users nothing, makes the code unnecessary, not merely
  smaller. Name the choice, all the code that depends on it, and the
  alternative.
- **An AC that adds far more complexity than it's worth.** This is rare. Name
  the ticket and AC, and propose wording that would still give a valid outcome
  with much less code.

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
