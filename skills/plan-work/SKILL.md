---
"name": "plan-work"
"description": "Use when the user wants to plan a goal, feature, or project too big for one ticket, break work down into tickets, think through a big idea before building it, or continue a plan started earlier. Also use to put a plan's tickets in order, write them up, or publish them to GitHub or Linear."
"created": "2026-04-27"
---

# plan-work

Work out a plan with the user: start from a goal, and break it into pieces one
layer at a time until every piece is roughly a ticket. Then put the tickets in
order, write them for whoever builds them, and publish them to a tracker. You
propose, ask, and record; the user decides, and can stop after any step.

The user follows along in a graph of the plan, and another agent may have to
pick it up without this conversation. So the plan's tickets are the record:
save each thing as it's agreed, not at the end. They hold the plan's decisions
too, so don't write ADRs or glossary entries along the way.

## Before You Start

Run `orc ticketing print --provider markdown`. Naming no plan, it fails, and
its error says which folder plans live in and which plans are there. If
instead:

- `orc` isn't found, stop. Point the user to
  https://github.com/mlms13/orcish#running-orc-locally to set it up.
- `markdown` isn't a known provider, or `orc ticketing create --help` doesn't
  list `--milestone`, stop. Their orcish is too old to keep a plan and publish
  it, and needs updating.

Don't plan without it, or keep the plan somewhere else instead.

If one of those plans is already for this goal, continue it. Read all of its
tickets first: `orc ticketing print --provider markdown --plan <name>` lists
them, and `orc ticketing show --provider markdown --plan <name> <id>` prints one
with its description. Don't reopen what its tickets say was decided. If one is
labeled `current`, that's where the conversation stopped. To find the step you're
on, ignore canceled tickets and take the first of these that fits:

- Some are `open`: [go deeper](#go-deeper-one-ticket-at-a-time).
- Some are `agreed`: read `order-plan.md`, and start at "Settle What Was Broken
  Down".
- Some are `parked`: read `order-plan.md`, and start at "Agree on the Order".
- Some are `ordered`, and every `written` one has a URL: read `order-plan.md`, and
  start at "Find the Earliest Version Worth Using". Confirm any `later` labels
  already there.
- Some are `ordered`: read `publish-plan.md`, and start at "Write the Tickets".
- All are `written`: read `publish-plan.md`, and start at "Publish the Tickets",
  even if some already are.

Those files are beside this `SKILL.md`. Each covers a later part of the work, so
read one when you reach it, not before.

## Agree on the Goal

Learn enough from the code, docs, and existing tickets to understand the
request. Then restate it as a "done when": a sentence or two on what will be
true for the people who use the result. Agree on that before anything else.

Also tell the user that they don't need to hold ideas back to keep the plan
small. Once everything is broken down, a later pass looks for the earliest
version worth using.

Save the goal as the plan's first ticket, then give the user the command that
shows the plan (see [The Plan's Tickets](#the-plans-tickets)).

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
again before you continue. Update its tickets to match, keeping any decisions
that still hold.

## Check the Whole Plan

When no ticket is open, read the whole plan once for contradictions and gaps,
and settle what you find. Then summarize it briefly, and say what comes next:
putting it in order, then writing and publishing the tickets.

If the user wants to go on, **read `order-plan.md`**, which is beside this
`SKILL.md`, and follow it. Don't order, rewrite, or publish tickets without it.

## The Plan's Tickets

Make every change with `orc ticketing create` and `orc ticketing edit`, never by
editing the plan's files. The one exception is a published ticket's `url`, which
`publish-plan.md` covers. The commands refuse a change that would break the plan,
such as a link to a ticket that doesn't exist or a cycle, and say why: fix what
they report and run the command again.

Name the plan in a few kebab-case words. Every command takes
`--provider markdown --plan <name>`, written `<plan>` below. Creating the plan's
first ticket starts the plan.

`create` prints the new ticket's id, made from its title. Use that id for the
ticket from then on. Give the description on stdin:

```sh
orc ticketing create <plan> --title 'See the plan as a graph' \
  --label open --label current --body-file - <<'EOF'
We can watch the plan take shape in the browser while we're still discussing it.

## Decisions

- Show plans in the existing work graph, not a separate viewer. Focus and
  styles then work on a plan too.

## Notes

- `live-updates` needs `local-tickets` first.
EOF
```

`orc ticketing edit <plan> <id>` changes a ticket. It takes `--title`,
`--status`, `--body-file -`, which replaces the whole description, and the
`--add-` and `--remove-` forms of `--label`, `--blocked-by`, and `--blocking`,
one label or link each, repeated for more. The changes in one `edit` are saved
together or not at all. Before you replace a description, read the current one
with `orc ticketing show <plan> <id>`.

**Blocking links** join a ticket to its direct pieces, and nothing else, until the
plan is put in order: a ticket isn't done until its pieces are. Create the pieces
in the order you agreed on, each with `--blocking <id>` naming the ticket it's a
piece of. Write any other dependency in the notes of the ticket that has it.

**Labels** say how far along a ticket is. While breaking work down, each ticket has
exactly one of:

- `open`: not worked out yet. Every new ticket starts here.
- `agreed`: its direct pieces are agreed on.
- `parked`: ticket-sized, with nothing left to decide.

Change it with `--remove-label open --add-label agreed`, say. The ticket under
discussion also has `current`. Move that label when you move to another ticket.

To show the plan, the user runs this in their own terminal. Give it to them with
the plan's name and the absolute path of `planning-styles.json`, which is beside
this `SKILL.md`:

```sh
orc dashboard --provider markdown --plan <name> --first blocked \
  --config.ticketing.presentation.styles <path>/planning-styles.json
```

Tell them that the page keeps up with each change on its own, and what the
outline colors mean: gray is open, blue is agreed, green is parked, and yellow is the
ticket you're discussing. A dashed outline means the ticket has pieces. A
ticket's pieces are drawn below it, so the goal is at the top.
