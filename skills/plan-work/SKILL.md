---
"name": "plan-work"
"description": "Use when the user wants to plan a goal, feature, or project too big for one ticket, break work down into tickets, think through a big idea before building it, or continue a plan started earlier."
"created": "2026-04-27"
---

# plan-work

Work out a plan with the user: start from a goal, and break it into pieces one
layer at a time until every piece is roughly a ticket. You propose, ask, and
record; the user decides.

The user follows along in a graph of the plan, and another agent may have to
pick it up without this conversation. So the plan's files are the record: save
each thing as it's agreed, not at the end.

## Before You Start

Run `orc ticketing print --provider markdown`. Naming no plan, it fails, and
its error says which folder plans live in and which plans are there. If
instead:

- `orc` isn't found, stop. Point the user to
  https://github.com/mlms13/orcish#running-orc-locally to set it up.
- `markdown` isn't a known provider, stop. Their orcish is too old to show
  local plans, and needs updating.

Don't plan without it, or keep the plan somewhere else instead.

If one of those plans is already for this goal, continue it. Read all of its
tickets first. The one labeled `current` is where the conversation stopped.
Don't reopen what its tickets say was decided.

## Agree on the Goal

Learn enough from the code, docs, and existing tickets to understand the
request. Then restate it as a "done when": a sentence or two on what will be
true for the people who use the result. Agree on that before anything else.

Also tell the user that they don't need to hold ideas back to keep the plan
small. Once everything is broken down, a later pass looks for the earliest
version worth using.

Save the goal as the plan's first ticket, then give the user the command that
shows the plan (see [The Plan's Files](#the-plans-files)).

## Go Deeper, One Ticket at a Time

Begin with the goal. For the current ticket:

1. Settle the questions whose answers would change how it breaks down.
2. If it's ticket-sized, park it. Otherwise, agree on its direct pieces.
3. Move to its first piece, and finish everything under that piece before
   starting the next one.

Open each message with where you are, such as "Goal › Publish the plan › Copy
to a tracker", and how many tickets are still open.

### Asking How Something Should Work

- Ask one question at a time, and wait for the answer.
- Give two to four real options, each with what choosing it would mean. Say
  which you recommend and why.
- Look up whatever the code, docs, or tickets can tell you instead of asking.
- Skip questions that wouldn't change what gets built. An implementer can
  settle those.
- When the answer belongs to some other ticket, note the question there and stay
  on this one.

### Agreeing on a Layer

Propose only the current ticket's direct pieces, each with a line on what it
covers. Then ask whether they add up to the whole: is anything missing, and does
anything not belong? Don't go into any piece until the user agrees.

Check the layer before you show it:

- **Every piece is a part of this ticket**, not a part of another piece. For the
  goal "plan work and watch it as a graph", a good first layer is "break a goal
  into tickets", "see the plan as a graph", and "publish the plan". "Store
  tickets in local files" doesn't belong beside them, since it's part of how we'd
  see the plan.
- **The pieces aren't steps.** What to build first is a separate question, for
  after the breakdown.
- **Finishing every piece would finish the ticket.** If something would be left
  over, it's a missing piece.

Two to five pieces is usual. Many more suggests that you've mixed two layers.

### Parking a Ticket

Park a ticket when it's roughly one deliverable that someone could build and
review on its own, and no open decision would change what gets built. Say that
you're parking it, and what you recorded, so the user can object.

A parked ticket holds a short description, the decisions made with the reason
for each, and any notes a later reader would need. Include options the user
turned down, if someone might propose them again. Don't write acceptance
criteria yet. They'd go stale as the rest of the plan takes shape.

### When a Layer Turns Out Wrong

Going deeper often shows that an earlier layer missed a piece, or split things
in the wrong place. Say so, go back to that ticket, and agree on its pieces
again before you continue. Update its files to match, keeping any decisions
that still hold.

## Finish

When no ticket is open, read the whole plan once for contradictions and gaps,
and settle what you find. Then summarize it briefly.

Stop there unless the user asks for more. Ordering the tickets, rewriting them
for an implementer, and publishing them to a tracker aren't part of this skill
yet.

Don't write ADRs or glossary entries along the way: the plan holds its own
decisions. At the end, you may suggest one for a decision that will still matter
after the plan is built.

## The Plan's Files

Orcish can't create or edit tickets yet, so edit the files yourself. A plan is a
folder, named for the plan in a few kebab-case words, inside the folder that
`orc` reported. Each ticket is one markdown file in it, and the file's name
without `.md` is the ticket's id:

```markdown
---
title: 'See the plan as a graph'
blockedBy: [local-tickets, live-updates]
labels: [agreed]
---

We can watch the plan take shape in the browser while we're still discussing it.

## Decisions

- Show plans in the existing work graph, not a separate viewer. Focus and
  styles then work on a plan too.

## Notes

- `live-updates` needs `local-tickets` first.
```

**`blockedBy`** lists the ticket's direct pieces, in the order you agreed on,
and nothing else: a ticket isn't done until its pieces are. While breaking work
down, write any other dependency in the notes of the ticket that has it. Every
id listed needs a file, so write the pieces' files before you link them.

**`labels`** says how far along the ticket is. Each ticket has exactly one of:

- `open`: not worked out yet. Every new ticket starts here.
- `agreed`: its direct pieces are agreed on.
- `parked`: ticket-sized, with nothing left to decide.

The ticket under discussion also has `current`. Move that label, and save, when
you move to another ticket.

After each save, run `orc ticketing print --provider markdown --plan <name>` and
fix anything it reports.

To show the plan, the user runs this in their own terminal. Give it to them with
the plan's name and the absolute path of `planning-styles.json`, which is beside
this `SKILL.md`:

```sh
orc ticketing serve --provider markdown --plan <name> --first blocked \
  --config.ticketing.presentation.styles <path>/planning-styles.json
```

Tell them that reloading the page shows the latest save, and what the outline
colors mean: gray is open, blue is agreed, green is parked, and yellow is the
ticket you're discussing. A dashed outline means the ticket has pieces. A
ticket's pieces are drawn below it, so the goal is at the top.
