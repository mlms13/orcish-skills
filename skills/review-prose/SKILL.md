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

Review any prose in the reviewable scope that is written with a human or agent
audience in mind. This may include code comments, READMEs, docs, plan files, and
agent-specific guidelines. Don't worry about the code itself other than to
confirm the accuracy of the comments you are reviewing.

The primary goal is clarity. We want to boost signals and cut noise. Assuming
the prose was written by an agent, less is often more. Language and sentence
structure should be plain and clear, and every line should earn its place.

Judge the whole comment or section a change touches, not only the lines it adds.
Prose grows one reasonable sentence at a time, so ask whether you'd write all of
it from scratch today. Proposing to cut or replace it is often the most useful
finding; asking for more detail rarely is.

If the repo has specific guides for written prose (e.g. comment style, markdown
guides), make sure those were followed. If not, fall back to repo norms. Beyond
that, consider the following:

- Public doc comments: Focus on what the code does, not specifics of how it's
  used. Highlight what a consumer needs to know, tersely. No ticket IDs, plan
  file references, or ADRs cited in public comments.
- Internal comments: Never restate the code. Clarifying confusing code is often
  a signal that the code itself should be less confusing. The best case (rare)
  is to provide brief rationale and clarifying context that the code itself
  cannot convey.
- Other prose: Avoid duplication; prefer a single authoritative home. Avoid
  putting text that is likely to churn (e.g. as features change) in longer-term
  docs (like READMEs, AGENTS files)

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
