# Put the Plan in Order

So far, the plan says what we want, but not what to do first. `<plan>` and the
commands here are the ones in `SKILL.md`.

## Settle What Was Broken Down

Links have only meant "is a piece of", so start with the tickets that have pieces:
the ones labeled `agreed`. Take the deepest first and the goal last. For each, ask
whether anything is left to build or check once its pieces are done, and propose
one of these:

- **Something is left.** It stays as a capstone, blocked by its pieces. Move the
  decisions and dependencies its pieces need to them, as you would when
  [removing a ticket](#removing-a-ticket). Then cut its description down to what's
  left, such as "take a real plan from start to finish", with what that still
  needs, and park it.
- **Nothing is left, but the outcome is worth tracking.** Its "done when" becomes a
  milestone. That suits a result that people would wait for, as the goal often is.
  A layer in the middle rarely is.
- **Nothing is left, and nobody would track it.** It goes away:
  [remove it](#removing-a-ticket).

A ticket that becomes a milestone is removed the same way, with two more steps
before you cancel it:

1. Label its pieces `milestone:<id>`, with its id. If a piece stayed as a capstone,
   label that one's pieces too, and so on down. Skip any ticket that already has a
   milestone.
2. Once the rest has moved to other tickets, cut it down to the milestone's title
   and "done when". Publishing reads them from there.

## Agree on the Order

Collect the dependencies noted in the tickets, and look for any that nobody
noted. Propose them together as a short list, each with its reason, and say what
could start right away. Check them before you show them:

- **It's a real blocker.** One ticket can't be built, or can't be shown to work,
  without the other. "We'd rather do this first" isn't a blocker.
- **It joins the right tickets.** A note may say that a ticket needs a whole
  capstone when it only needs one of its pieces.
- **There's no cycle.** Two tickets that need each other are split in the wrong
  place. Go back to them.

Once the user agrees, link each ticket to its blockers and change its label from
`parked` to `ordered` in the same `edit`. From here on, a link is a real
dependency: one ticket can't be built until the other is. To turn a link around,
remove it and add its opposite in the same `edit`. Adding the opposite on its own
would make a cycle.

Then run `orc ticketing print <plan>`, and remove any link it warns is redundant.
Tell the user what has changed in the graph: purple is ordered, teal will be
written, and a faded ticket is left for later. A dashed outline now means that
something blocks the ticket, and its blockers are drawn below it.

If a ticket depends on one that's already in the tracker, create a local ticket for
that one, with its title and the label `written`, and save its URL as "Publishing a
Ticket" in `publish-plan.md` describes. If it's done, set that with `edit`.
Publishing then links to it instead of creating it again.

## Find the Earliest Version Worth Using

Propose the smallest set of tickets that would be useful on its own. A ticket in
the set brings along everything that blocks it. For each ticket left for later,
say what an agent or a person would do in the meantime, such as "until one command
copies the plan, the agent creates each ticket itself". If there's no answer that
the user could live with, the ticket belongs in the set.

A stopgap can change what blocks what. Check the links around both tickets again as
if it were in place:

- The ticket that uses the stopgap no longer waits for the later one.
- It may need something that the later one was waiting on.
- The later one may now have to wait for it, to replace the stopgap.

Once the user agrees, note each stopgap in the ticket that uses it, and fix the
links. Then, for each ticket left for later, add its stopgap to its notes and label
it `later` in one `edit`. Run `print` again, and remove any link it warns is
redundant. If nothing can wait, say so and move on.

Next, **read `publish-plan.md`**, which is beside `SKILL.md`, and follow it to write
the tickets and publish them.

## Removing a Ticket

A ticket that goes away is canceled, not deleted, which takes it out of the graph
and keeps a record of it. Nobody will build it, so first move what the remaining
tickets need from it:

- **Decisions** go to the tickets they affect.
- **Dependencies** go to the tickets that do its work now. Whatever still needs
  something it was waiting on waits for that directly, and whatever waited for it
  now waits for the tickets that do the part it needed. Look in other tickets'
  notes too, not only its own.
- **Its pieces** become pieces of the ticket it was a piece of, if there is one.

Until the order is agreed, move dependencies in the tickets' notes. After that,
move them as links.

Then cancel it and take off all its links, in both directions, in one last `edit`.
Links left on it could make a false cycle later. Here, `live-updates` was a piece
of `see-the-plan`, which was a piece of `plan-work`:

```sh
orc ticketing edit <plan> live-updates --add-blocking plan-work
orc ticketing edit <plan> see-the-plan --status canceled --remove-label current \
  --remove-blocked-by live-updates --remove-blocking plan-work
```
