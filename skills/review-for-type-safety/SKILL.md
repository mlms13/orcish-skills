---
"name": "review-for-type-safety"
"description": "Review a change for type holes and errors preventable at compile time. Use when asked whether stricter types could improve correctness."
---

# Review for type safety

## Scope

If told what to review, use that.

Otherwise, inspect `git status --short`; prefer unstaged changes, or staged if
no unstaged exist. If all work is committed and the branch holds a single unique
commit, use that. Stop and ask before reviewing an entire multi-commit branch.

## Context

Work out the change's intent from what you're told about it, its PR or commits,
or its code.

## Instructions

Read the relevant types, callers, and boundary validation to establish what
values can reach the changed code. Look for errors that stronger types would
prevent, both ones in the code now and ones a future change could introduce.
Look too for code that would be simpler with better types, or with validation
elsewhere.

- Flag unjustified assertions and escapes to `any`.
- Be suspicious of narrowing, guards, and runtime type checks anywhere but a
  boundary, such as the network, the file system, or user input. Untrusted input
  should be validated once, at the edge.
- Does the data model permit invalid states? Be particularly wary of booleans,
  and of combinations of them.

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
