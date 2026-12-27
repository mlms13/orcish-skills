---
"name": "review-prose"
"description": "Review comments, READMEs, docs, plans, and other non-code text for clarity, brevity, and duplication. Use when asked to review prose or comment style."
---

# Review prose

## Scope

If told what to review, use that.

Otherwise, inspect `git status --short`; prefer unstaged changes, or staged if
no unstaged exist. If all work is committed and the branch holds a single unique
commit, use that. Stop and ask before reviewing an entire multi-commit branch.

## Instructions

Review the prose in scope, whether it's for people or agents: code comments,
READMEs, docs, plans, and agent guidelines. Check the code only to confirm that
the prose is accurate.

The goal is clarity: plain language, simple sentences, and no line that doesn't
earn its place.

Judge the whole comment or section a change touches, not only the lines it adds.
Prose grows one reasonable sentence at a time, so ask whether you'd write all of
it from scratch today. Proposing to cut or replace it is often the most useful
finding; asking for more detail rarely is.

Follow the repo's guides for prose, or its norms if it has none. Beyond that:

- **Public doc comments:** tersely say what a consumer needs to know about what
  the code does, not how it's used. No ticket IDs, plan files, or ADRs.
- **Internal comments:** never restate the code. The best ones (rare) give
  rationale that the code can't show. If a comment explains confusing code,
  suggest clearer code instead.
- **Other prose:** keep each fact in one place, and keep details that are likely
  to churn out of long-lived docs, such as READMEs and AGENTS files.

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
