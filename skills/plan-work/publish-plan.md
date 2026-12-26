# Write and Publish the Tickets

`<plan>` and the commands for changing it are the ones in `SKILL.md`.

## Write the Tickets

The tickets are still planning notes, written for whoever continues the plan.
Rewrite them for whoever builds them.

Look through your available skills for one that writes tickets:

- If there's one, use it.
- If there are several, ask which to use.
- If there's none, offer the style in `write-good-tickets.md`, which is beside
  `SKILL.md`. If the user says no, ask how they'd like their tickets written.

Rewrite every ticket labeled `ordered`, blockers first, including those left for
later. Show the user the first one in full, and adjust to what they say before you
write the rest. For each ticket:

- **Keep the decisions an implementer needs**, and the reason where it would stop
  someone from undoing one. Drop the rest of the planning notes.
- **Make it stand on its own.** Its reader won't have the plan, so don't mention
  the plan, its labels, or a local id. Say what another ticket does if you must
  refer to it. Leave dependencies to the blocking links.
- **Retire the stopgap.** If the ticket replaces what someone was doing in the
  meantime, removing that is part of the ticket, as an acceptance criterion.
- **Settle what comes up.** Writing acceptance criteria often raises a question
  that would change what gets built. Ask it, as you did while going deeper, before
  you finish that ticket. If the answer changes other tickets or their order,
  update those too, even ones already written. `order-plan.md` says how to change
  the order or remove a ticket.

Save the new title and description, and change the label from `ordered` to `written`,
in one `edit`.

## Publish the Tickets

Every ticket gets published, including those left for later. Canceled ones don't.

Agree on where they go: the GitHub repository, or the Linear team and project. If
other tickets there have labels, propose which of those to use, and add them to the
local tickets.

Then show the user exactly what you'd create: each milestone, and each ticket in
publishing order with its title, blockers, milestone, and labels. Offer the full
text of any of them. **Send nothing to the tracker until they approve that list.**
Approval covers only what you showed, so ask again if it changes, or if you're
picking up a plan from an earlier conversation.

1. Create each milestone that the tracker doesn't have yet (see
   [Creating a Milestone](#creating-a-milestone)).
2. Publish the tickets one at a time, blockers first (see
   [Publishing a Ticket](#publishing-a-ticket)). Skip any that already has a URL.

If something fails, stop and say what was published and what wasn't.

- If the error says that the ticket was created, save its URL first. Then finish
  what the error lists with `orc ticketing edit <tracker> <new id>`, not another
  `create`.
- If you can't tell whether a ticket was created, or you're continuing after
  publishing stopped partway, search the tracker for the next ticket's title
  before you create it. If it's there, save its URL.
- When you continue, also compare each published ticket's blockers in the tracker
  with its local ones, and add any link that's missing.

### Creating a Milestone

Use the title and "done when" of the local ticket that became the milestone. Orcish
can't create one, so use the tracker's own tools:

- In GitHub, run `gh api repos/<owner>/<repo>/milestones` with `-f title='<title>'`
  and `-f description='<done when>'`.
- In Linear, a milestone belongs to a project. Create it there with whatever Linear
  tool you have, or ask the user to add it in the app.

### Publishing a Ticket

`<tracker>` is where the tickets go, spelled out each time so that nothing lands
somewhere else. It's one of:

```sh
--provider github --source.github.scope.owner <owner> --source.github.scope.repo <repo>
--provider linear --source.linear.scope.team <team key>
```

Creating tickets takes a `GITHUB_TOKEN` or `LINEAR_API_KEY` that can write, or a
token in the user's orcish config.

Send the local ticket's title and description as they are:

```sh
ticket=$(orc ticketing show <plan> <id>)
jq -r .description <<<"$ticket" | orc ticketing create <tracker> \
  --title "$(jq -r .title <<<"$ticket")" --body-file - \
  --milestone '<title>' --label <label> --blocked-by <url>
```

- **Links**: `show` lists the local ticket's `blockers` and the tickets it's
  `blocking`, each with a `ticketUrl` once it's published. Give `--blocked-by`
  each blocker's URL, and `--blocking` the URL of any published ticket it blocks.
  Local ids mean nothing to the tracker.
- **Labels**: leave out the planning ones: `written`, `current`, `later`, and
  `milestone:<id>`. `create` fails on a label the tracker doesn't have.
- **Milestone**: for a ticket labeled `milestone:<id>`, the title of local ticket
  `<id>`.
- **Project**: if you agreed on a Linear project, give every ticket
  `--project '<name>'`, with or without a milestone. Orcish can't add it later.

`create` prints the new ticket's id. Get its URL:

```sh
orc ticketing show <tracker> <new id> | jq -r .ticketUrl
```

Save it right away, before you create another ticket. No command sets it, so edit
the file: `<id>.md`, in the folder named for the plan, in the plans folder that
the first command you ran reported. Add one line to its frontmatter, between the
`---` lines, and change nothing else:

```yaml
url: https://github.com/my-org/my-repo/issues/42
```

`orc ticketing show <plan> <id>` should then give it as `ticketUrl`.

## Finish

Give the user the published tickets' URLs, those in the earliest useful version
first, and say what can start now. From here on, the tracker has the real tickets,
and the local plan is only a record.

You may suggest an ADR or a glossary entry for a decision that will still matter
after the plan is built.
