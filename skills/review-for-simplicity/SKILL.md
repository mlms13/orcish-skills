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

Read the contracts the change touches, comparable implementations, and nearby
abstractions.

- Is the implementation more complicated than the requirement demands?
- Find meaningful structural simplifications that preserve behavior; avoid
  stylistic rewrites or abstractions without a concrete benefit.
- Check for duplicated existing logic, opportunities to reuse it, and whether
  a refactor would remove the duplication.

### Question Implementation Choices

If you have the tickets' ACs, look for code that exists only because of a choice
the implementer made, such as rebuilding safety checks a tool provides because
the change bypasses them. Raise a finding about the choice only if:

- neither the ACs nor the repository's documented conventions require it, and
- an alternative meets every AC and makes that code unnecessary, not merely
  smaller.

Mark the finding as coming from an implementation choice: name the choice, all
the code that depends on it, and the alternative. Check the alternative against
each AC first; if you aren't sure it meets them all, don't raise the finding.

### Simplify Acceptance Criteria

In extremely rare cases, a single, poorly-worded AC from the ticket itself might
lead to a more complex implementation than would otherwise be necessary. If you
have the tickets' ACs, check to see if most of the effort is coming from one AC,
and whether that AC could be worded differently to still produce a valid outcome
with much less code. If so, raise a finding proposing that change to the
ticket: name the ticket and the AC, and give the wording you propose.

Again, this shouldn't happen often, and the cost of flagging it is exceptionally
high (as it involves the human needing to re-scope and approve the ticket
itself), but catching a rogue AC that forces a needlessly heavy implementation
can also be very valuable.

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
