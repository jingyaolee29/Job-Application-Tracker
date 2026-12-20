# Job Application Tracker for Muse

A reusable job-application tracker Space for [Muse](https://muse.ai).
It visualises your applications as an interactive Sankey flow and keeps itself
updated from your email. **This repo contains no personal data** — you build
your own copy with your own Muse, from your own inbox.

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
