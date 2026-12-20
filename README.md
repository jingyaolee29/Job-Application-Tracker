# Job Application Tracker for Muse

A small project: building a Space in [Muse](https://muse.ai), and the
final product of many iterations and boundary conditions set up along the way —
what counts as an application, how duplicates merge, when silence becomes
"No Answer", which roles are excluded, how each stage branches, and exactly
how the agent may update the data from email.

It visualises your job applications as an interactive Sankey flow and keeps
itself updated from your email. **This repo contains no application-level personal data** (the visualisation below shows demo screenshot with fictional counts) — you
build your own copy with your own Muse, from your own inbox.

## Introduction

Job hunting generates hundreds of emails and very little clarity: confirmations,
assessment invitations, interview invites, rejections, silence. This tracker
turns that inbox noise into one picture — how many applications you have sent,
how many are still awaiting a response, how many went silent, how many were
rejected at each stage, and how many progressed towards an offer.

Your Muse reads your application emails, deduplicates them, classifies each
application by stage, and draws the whole funnel as an interactive Sankey
diagram. Click a segment to see exactly which applications sit inside it.
When new email arrives, the **Update status** button (or a daily compile)
refreshes the data, and the header shows when it was last updated.

![Sankey visualisation of job applications by stage, names redacted](docs/visualisation.svg)

*Demo visualisation with fictional counts. It is a redrawn approximation of the live Space, not a direct screenshot, so ribbons and text may look less polished than the real thing — the live version is interactive and sharper.*

## What it does

- Counts every application since a date you choose, deduplicated across
  confirmation emails (LinkedIn + employer confirmations for the same role count once)
- Sankey branches: **Awaiting response** (applied within 2 months),
  **No Answer** (no reply over 2 months), **Rejected at application**, and
  **Next stage** — one branch for online assessments, recorded video interviews,
  live online interviews and face-to-face interviews, with the exact type in each
  application's details
- Next stage branches to **Assessment centre**, **Awaiting reply**, **Withdrawn**
  and **Rejected**; assessment centre branches to **Rejected / Offer**, then
  **Accept / Decline**
- Click any segment to list the matching applications underneath
- Status labels: `assessment not done` (bold red), `awaiting reply` with
  waiting-since date, `awaiting instructions`
- Rejection dates recorded where found
- Header shows **Data updated at [date, time]**
- **Update status** button: your Muse checks your inboxes for new confirmations,
  next-stage invitations, interviews, offers, rejections and withdrawals, then
  updates the tracker. **Add application** stays manual.

## Set it up with your Muse

1. Connect the email account(s) your applications go to.
2. Paste the prompt in [`PROMPT.md`](PROMPT.md) into Muse, adjusting the start
   date and exclusions (the original excludes gig, part-time and retail roles).
3. Muse scans your email, builds the Space, and seeds it with your applications.
4. Correct anything it got wrong in chat — statuses, dates, duplicates.
5. Optionally ask Muse to update it silently in a daily compile, and use the
   **Update status** button whenever you want a fresh email check.

## Files

- `PROMPT.md` — the exact build prompt, with the tracker rules
- `index.html` — static demo page with sample data only, showing the layout
- `data/applications.example.json` — the data shape, with fictional examples

## Privacy

Your application data lives in your own Muse Space and your own email.
Nothing here phones home; this repo is just the template.

## Using it with other AI assistants

The rules in `PROMPT.md` are assistant-agnostic. Muse gives the full
experience because it combines connected email, a persistent interactive
Space, scheduled updates and an agent-triggered **Update status** button.
Other assistants can reproduce most of it if they have the right access:

| Capability needed | Why | If unavailable |
|---|---|---|
| Email read access (Gmail/Outlook connector, MCP server, or exported mailbox) | Find confirmations, invitations, rejections, offers | Export/search your inbox yourself and paste or upload the results |
| Persistent storage (app database, files, or a spreadsheet) | Keep applications and stage history between sessions | Keep `data/applications.json` (see the example file) in a repo or Drive and re-upload it each session |
| Code execution / artifact or canvas rendering | Draw the Sankey flow and clickable lists | Ask for a static chart image or an HTML file you open locally |
| Scheduled/background tasks | Daily silent updates | Re-run the update prompt manually when you want a refresh |
| Agent actions from a button | **Update status** triggering an email check | Type "update my tracker from email" in chat instead |

### Claude

Connect Gmail/Google Drive if available in your plan, or upload an exported
list of application emails. Paste `PROMPT.md` and ask for an artifact with
the Sankey flow; store the data as JSON in the artifact or a Drive file.
Without email access, Claude can still build and maintain the tracker from
data you paste in.

### Gemini

With Google Workspace connected, Gemini can search Gmail and keep the data in
Google Sheets/Drive. Paste `PROMPT.md`, ask it to search your mail for
application confirmations and outcomes, write them to a sheet, and generate
the chart. Scheduled refresh depends on your Gemini plan/features.

### ChatGPT and others

Use connectors/apps for Gmail or Outlook where available, otherwise upload
exported emails or a CSV. Ask for a canvas/HTML tracker, and keep the JSON
data file somewhere you can re-upload so the tracker survives between chats.

### Privacy note for every assistant

Only connect the mailbox your applications actually go to, grant read-only
access where possible, and never paste passwords or verification codes into
chat. Your application data should stay in your own account/storage — this
repo is only the template.
