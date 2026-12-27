---
"name": "review-rules"
"description": "Review a change against repository instructions and file conventions. Use when asked to check compliance with AGENTS.md, CLAUDE.md, or project rules."
---

# Review rules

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

Find applicable repository instructions, including scoped AGENTS.md, CLAUDE.md,
contributor guidance, and project rules. Read symlinked or duplicated guidance
once. Apply each rule only within its scope.

- Check the change against those rules, especially requirements not enforced
  by existing linters.
- For new files, check names and placement against explicit guidance and
  comparable siblings.

Always cite documentation or established conventions when reporting a violation.
No personal preferences or invented rules beyond what the repo provides.

Assume that your responsibility is more nuanced than what a linter can handle.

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
