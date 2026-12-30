# Autymate Integrations for Claude

This plugin connects Claude to your Autymate account and gives Claude ten step-by-step guides (skills) for
working with it.

Autymate runs automations that bring sales, invoices, bills and journal entries into QuickBooks Online for each of
your business locations. With this plugin, Claude can tell you how your automations, runs and connections are
doing, and give you the Autymate page where you act. Where you allow it, Claude can also make a small set of
changes and build a draft automation from the chat.

## What Claude can do

It depends on what you allow when you connect. Autymate's Connect page lists each ability before you choose Allow.

- **Reading.** Claude looks things up: your locations, automations, runs and connection health, and what Autymate
  supports. With reading alone it cannot create, change, run, approve or undo anything: you do that in Autymate, on
  the page Claude gives you.
- **Making changes.** Claude can set up a ready-made automation at your locations, start a run, pause an automation,
  and set or remove an automation's schedule. For each change Claude must first get a preview from Autymate of what
  the change would do. A ready-made automation Claude sets up is turned on where both of its sign-ins are done and
  Autymate's checks pass. It holds every run for approval and has no schedule. Pausing stops an automation's
  schedule and its pickup of files from a folder, if it has one. A run already going finishes, and uploading a file or pressing
  Run now in Autymate still starts a run.
- **Building.** Claude can build a new automation that brings an Excel or CSV file into QuickBooks Online as sales
  receipts, invoices, refund receipts, credit memos, journal entries or deposits. It creates a draft. Once you have
  uploaded a sample file in Autymate, it matches the file's columns to fields, and it can turn the automation on if
  Autymate's checks pass. Claude never chooses a QuickBooks account: you do that in Autymate. Once you change the
  draft's steps or field mapping there, which includes choosing an account, Claude can no longer change the draft
  or turn it on, so you finish it in Autymate. Uploading or replacing the sample file does not count as such a
  change. Every run of an automation Claude built waits for a person to approve its rows in Autymate before
  anything is posted, and that cannot be turned off for such an automation.

Claude acts as you and never does more than your own Autymate role allows at each location.

- It cannot approve or undo a run, turn approval off, turn a paused automation back on, or delete anything.
- It can start a run, or give an automation a schedule, only for an automation that reads from a connected system
  and stops its runs for approval. A run Claude starts counts toward your plan's runs, and always waits for a person
  to approve it in Autymate before anything is posted.
- It can give a schedule only on a plan that includes scheduled runs and does not limit runs each month. It can
  remove a schedule from any automation.
- If someone later turns approval off for an automation Claude did not build, including a ready-made one Claude set
  up, its runs post without review, and Claude can then no longer start a run of it.
- It cannot create an automation at a location whose plan limits how many you can have. That is done in Autymate.
- Autymate limits how many changes one person can make from a chat in a day.
- Nothing Claude does through this plugin moves money.

**Who is asked before a change.** Autymate's tools and this plugin's guides tell Claude to show you the preview and
to make the change only after you agree in the chat. Whether Claude asks you is, in the end, decided by your
settings in Claude, not by Autymate.

## What is in the plugin

| Part | What it is |
|---|---|
| The connector | The address of Autymate's remote MCP server, `https://mcp-integrations.autymate.com/mcp`. Claude reaches your Autymate account through it, after you sign in. |
| The guides | Ten guides in plain Markdown. Each tells Claude which Autymate tools to use for one job, in what order, and what it must never do. Some only read and hand you the Autymate page where you act. The others can also start a run, set up, schedule or pause an automation, or build a draft and turn it on: each shows you Autymate's preview first, and goes ahead only after you agree in the chat and only where your connection allows it. |

The plugin holds only text: that address and the guides. It contains no program of its own and runs nothing on your
computer.

## The guides

| Guide | What it does | You might say |
|---|---|---|
| `autymate-onboarding` | A short rundown of your account: locations, connected systems, automations, what needs attention, and one next step. | "Show me around Autymate" |
| `autymate-quickstart` | Walks you through getting one ready-made automation working at one location, up to the first record you see in QuickBooks. | "Get my sales into QuickBooks" |
| `autymate-connect-system` | Finds which locations still need a sign-in to QuickBooks Online or another system, and gives you the pages where you sign in. | "Which stores still need QuickBooks?" |
| `autymate-set-up-ready-made` | Sets up a ready-made automation at one location or a few, after a preview you agree to. | "Set up the sales receipts automation at Dallas" |
| `autymate-roll-out` | Rolls one ready-made automation out across many locations: where each one stands, the sign-ins still missing, one pilot location first, then batches you agree to. | "Roll this out to all our stores" |
| `autymate-build-from-file` | Builds a draft automation from your own Excel or CSV file into QuickBooks Online, matches its columns to fields and, when nothing is left for you to choose in Autymate, can turn it on, each step after a preview you agree to. | "Build an automation from my spreadsheet" |
| `autymate-run-and-review` | Starts a run from the chat where Autymate allows it, or gives you the page where you start it; follows the run to its result; and gives you the page where you review and approve it. | "I approved it, did it go through?" |
| `autymate-schedule-and-pause` | Gives an automation a schedule, removes its schedule, or pauses it, after a preview you agree to. | "Run it every weekday at 6" |
| `autymate-health-check` | Checks what needs attention across your locations, or finds out why one run failed. | "Is anything waiting on me?" |
| `autymate-connect-assistant` | Sorts out Claude's own connection to Autymate: signing in again, another organization, what the connection may do, disconnecting. | "Autymate keeps asking me to sign in" |

## What you need

- An Autymate account that is an active member of an organization.
- An owner of your organization can turn AI assistants off for it. While they are off, nobody in it can connect,
  and turning them off also ends connections already made.
- If you connected Claude to Autymate before changes and building were offered, connect again to be asked for
  them. Until then that connection only reads.

## Connecting

Claude asks you to connect, and opens or links to Autymate's own sign-in page. Its address starts with
`https://auth-integrations.autymate.com/`. You sign in there, choose one organization on the Connect page and
choose Allow. If you are already signed in to Autymate in that browser, you go straight to the Connect page, unless
Autymate first needs you to accept updated terms.

- The Connect page lists what Claude will be able to read and, under each organization, what it may change and
  build there. Allow agrees to everything listed for the organization you choose; you cannot allow only part of it.
- Claude then works in that one organization, and sees and does only what your Autymate role allows.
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
connection, to list Autymate's tools, and when it calls a tool for you. The tools that look things up do not call
QuickBooks or any other connected system. A change sets Autymate's own work going: a run Claude starts reads the
automation's source system, can check names such as customers in QuickBooks, and stops before anything is posted.
This plugin sends nothing anywhere else. How Claude handles the answers it receives is governed by the terms of the
Claude plan you use, not by Autymate.

**Sent to Autymate.** The tool Claude chose and its inputs: the ids of your locations, automations and runs; search
words Claude chooses, usually from what you asked; the name of a system or ready-made automation; filters such as a status, a
date or a number of days; and the page size and position of a list. For a change or a build, the inputs say what to
do: which ready-made automation to set up, with which connections and at which locations, how QuickBooks
should create a new product or service, and the first day to read; which automation to run,
pause or schedule, with its name, its location's name and the schedule's day and time; for a draft, the connections,
the kind of QuickBooks record, and which column fills which field, by ids Autymate gave; and the confirmation id of
the preview. Each request also carries your sign-in token and ordinary connection details such as an IP address.
Autymate's tools receive no other part of your conversation.

**Returned to Claude.**

- Your name as Autymate shows it (your email address if no name is set).
- Names as your people typed them (organization, locations and their codes, automations, steps, connections),
  whatever they contain. After an Intuit sign-up, the organization and its first location can carry your QuickBooks
  company name.
- What each automation step reads, as the source names it, such as a sheet in a file you uploaded.
- Statuses, counts, times and reasons in Autymate's words, and links into Autymate.
- Autymate's catalogue: the systems and ready-made automations it supports.
- For a change: Autymate's preview of what it would do, a confirmation id and, afterwards, how the change went,
  with the reason in plain words when it was refused or failed.
- For building: which of your organization's systems and files a draft can be built from, Autymate's own list of a
  system's tables and fields, and, for a draft Claude built for you, which column fills which field and the sheet
  names and column headings of the sample file you uploaded. Never a cell below the first row.
- No passwords, and no amounts or records read from your books.

**When you connect.** Claude (Anthropic's service, or Claude Code on your computer) receives a sign-in token from
Autymate, and the token is readable. It holds your name, email address and account ID, your roles and permissions,
Autymate's numbers for your organization and locations, your plan's features, a permissions version, how you
signed in (password, Microsoft, Google or Intuit, and whether two-factor was used), what the connection may do
(read, change, build), and technical details, such as when the token was issued and when it expires. Claude also
receives a second token, which it cannot read and uses only to renew the connection.

**Recorded by Autymate.** Tool calls are written to your organization's audit log: when, which tool, who, through
which assistant, whether it was refused for lack of access, the organization, the location if there was one, and at most one id from
the call. Search words and answers are not recorded there. The audit log also shows when a change was made, or
refused after Autymate accepted it. Autymate keeps its own record of each change Claude asks for, from its preview
to its outcome. For most changes it holds the names of the automation or location Claude sent. Someone with access
to the audit log, by default an owner, can read the log in Autymate, on the organization's Audit page.

## Disconnecting

In Autymate, open the account menu (your name, top right), choose **Connected AI apps**, then **Disconnect** on
Claude's row, and confirm. Claude loses access to that organization at once. A change Autymate has accepted but not
started is not made, and a set-up under way stops before its next location. Changes already made stay, and a run
already started goes on. Nothing in Autymate or QuickBooks is deleted, and your automations keep running. Then
remove the plugin or the Autymate connector in Claude. Removing the plugin alone does not end the connection.

## Support and privacy

Write to support@autymate.com. Autymate's privacy policy is at https://www.autymate.com/legal/privacy-policy.

## License

MIT.
