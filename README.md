# Autymate Integrations for Claude

This plugin connects Claude to your Autymate account and gives Claude six step-by-step guides (skills) for
answering questions about it.

Autymate runs automations that bring sales, invoices, bills and journal entries into QuickBooks Online for each of
your business locations. With this plugin, Claude can tell you how your automations, runs and connections are
doing, and give you the Autymate page where you act.

**It only reads.** Through this plugin Claude cannot create, change, run, approve, post or undo anything: a person
does those in Autymate. It moves no money.

## What is in the plugin

| Part | What it is |
|---|---|
| `.mcp.json` | The address of Autymate's remote MCP server, `https://mcp-integrations.autymate.com/mcp`. Claude reaches your Autymate account through it, after you sign in. |
| `skills/` | Six guides in plain Markdown. Each tells Claude which Autymate tools to use for one job, in what order, and what it must never do. |

There are no scripts, hooks, commands, agents or local servers. The plugin contains no program of its own.

## The guides

| Guide | What it does | You might say |
|---|---|---|
| `autymate-onboarding` | A short rundown of your account: locations, connected systems, automations, what needs attention, and one next step. | "Show me around Autymate" |
| `autymate-quickstart` | Walks you through getting one ready-made automation working at one location, up to the first record you see in QuickBooks. | "Get my sales into QuickBooks" |
| `autymate-connect-system` | Finds which locations still need a sign-in to QuickBooks Online or another system, and gives you the pages where you sign in. | "Which stores still need QuickBooks?" |
| `autymate-run-and-review` | Follows a run to its result and gives you the page where you review and approve it. | "I approved it, did it go through?" |
| `autymate-health-check` | Checks what needs attention across your locations, or finds out why one run failed. | "Is anything waiting on me?" |
| `autymate-connect-assistant` | Sorts out Claude's own connection to Autymate: signing in again, another organization, disconnecting. | "Autymate keeps asking me to sign in" |

## What you need

- An Autymate account that is an active member of an organization.
- An owner of your organization can turn AI assistants off for it. While they are off, nobody in it can connect,
  and turning them off also ends connections already made.

## Installing

In Claude Code, type:

```
/plugin install autymate --marketplace Autymate/Autymate-MCP
```

That form needs Claude Code 2.1.275 or later. From a shell, the same install is:

```
claude plugin install autymate --marketplace Autymate/Autymate-MCP
```

which needs Claude Code 2.1.292 or later.

## Connecting

Claude asks you to connect, and opens or links to Autymate's own sign-in page. Its address starts with
`https://auth-integrations.autymate.com/`. You sign in there, choose one organization on the Connect page and
choose Allow. If you are already signed in to Autymate in that browser, you go straight to the Connect page, unless
Autymate first needs you to accept updated terms.

- Claude then works in that one organization and sees only what your Autymate role allows.
- A connection lasts at most 14 days. After that you connect again.
- Your password is typed only on Autymate's sign-in page, or on Microsoft's, Google's or Intuit's if you sign in
  with them, never in the chat.
- If your organization requires two-factor authentication and you have not set it up, the sign-in takes you
  through it.
- Autymate sends you an email each time you connect an assistant.
- Signing in to QuickBooks or another system is separate. You start it in Autymate and finish it on Autymate's
  page, on that system's own sign-in page or, for QuickBooks Desktop, in the Autymate Desktop app. It is never done in the chat.

## What the plugin sends and receives

Claude contacts Autymate's servers (the sign-in server and the MCP server) when you connect, to renew that
connection, to list Autymate's tools, and when it calls a tool to answer you. Autymate's tools do not call
QuickBooks or any other connected system, and this plugin sends nothing anywhere else. How Claude handles the
answers it receives is governed by the terms of the Claude plan you use, not by Autymate.

**Sent to Autymate.** The tool Claude chose and its inputs: the ids of your locations, automations and runs; search
words Claude chooses, usually from what you asked; the name of a system or ready-made automation; filters such as a status, a
date or a number of days; and the page size and position of a list. Each request also carries your sign-in token
and ordinary connection details such as an IP address. Autymate's tools receive no other part of your
conversation.

**Returned to Claude.**

- Your name as Autymate shows it (your email address if no name is set).
- Names as your people typed them (organization, locations and their codes, automations, steps, connections),
  whatever they contain. After an Intuit sign-up, the organization and its first location can carry your QuickBooks
  company name.
- What each automation step reads, as the source names it, such as a sheet in a file you uploaded.
- Statuses, counts, times and reasons in Autymate's words, and links into Autymate.
- Autymate's catalogue: the systems and ready-made automations it supports.
- No passwords, and no amounts or records read from your books.

**When you connect.** Claude (Anthropic's service, or Claude Code on your computer) receives a sign-in token from
Autymate, and the token is readable. It holds your name, email address and account ID, your roles and permissions,
Autymate's numbers for your organization and locations, your plan's features, a permissions version, how you
signed in (password, Microsoft, Google or Intuit, and whether two-factor was used), and technical details, such as
when the token was issued and when it expires. Claude also receives a second token, which it cannot read and uses
only to renew the connection.

**Recorded by Autymate.** Tool calls are written to your organization's audit log: when, which tool, who, through
which assistant, whether it was refused for lack of access, the organization, the location if there was one, and at most one id from
the call. Search words and answers are not recorded there. Someone with access to the audit log, by default an
owner, can read it in Autymate under Setup > Organization > Audit.

## Disconnecting

In Autymate, open the account menu (your name, top right), choose **Connected AI apps**, then **Disconnect** on
Claude's row, and confirm. Claude loses access to that organization at once. Nothing in Autymate or QuickBooks is
deleted, and your automations keep running. Then remove the plugin or the Autymate connector in Claude. Removing
the plugin alone does not end the connection.

## Support and privacy

Write to support@autymate.com. Autymate's privacy policy is at https://www.autymate.com/legal/privacy-policy.

## License

MIT. See [LICENSE](LICENSE).
