# Build prompt — paste into Muse

> Build me a Job Application Tracker Space.
>
> First check my connected email account(s) for application confirmations,
> next-stage invitations, interviews, offers, rejections and withdrawals
> since **[June 2026 — change this]**, and seed the tracker from what you find.
> Deduplicate: a LinkedIn confirmation plus an employer confirmation for the
> same role is one application. Exclude gig, part-time and retail roles
> **[change this if you want them included]**.
>
> Visualisation: an interactive Sankey flow.
>
> - First column: **Awaiting response** (applied, no reply, within 2 months),
>   **No Answer** (no reply for over 2 months, automatic by age),
>   **Rejected at application**, **Next stage**
> - **Next stage** is one branch for everything after applying: online
>   assessment, recorded video interview, live online interview, face-to-face
>   interview. Do not split the Sankey by type — show the type only in each
>   application's details. Note: online interview = live meeting with an
>   interviewer; video interview = recorded video assessment.
> - Next stage branches: **Assessment centre**, **Awaiting reply**,
>   **Withdrawn**, **Rejected**
> - Assessment centre branches: **Rejected** / **Offer**, then **Accept** / **Decline**
> - Connect the lines between offer, accept and decline even when the counts are zero
> - Clicking a segment lists the matching applications below the chart;
>   clicking again or Clear resets
>
> Colours: rejected red at every stage, offer and accepted green, next stage
> blue, assessment centre violet, withdrawn muted amber, awaiting response a
> calm slate, no answer neutral grey. No huge yellow area. Ribbons aligned,
> no crossings, labels beside bars without overlap, nice in dark mode and on mobile.
>
> Each application shows company, role, date applied and current status, the
> next-stage type where recorded, waiting-since for awaiting reply, and the
> rejection date where found. No chain row like "Application → X → Y".
> History expandable. Add, edit, delete, search and filter.
>
> Status labels: `assessment not done` in bold red, `awaiting reply`,
> `awaiting instructions`.
>
> Under the title show **Data updated at [date, time]**, stamped whenever
> records change. Next to the **Add application** button put an
> **Update status** button that makes you, Muse, check my email for new
> application updates since the last check and update the data yourself,
> applying the same dedupe and exclusion rules.
>
> Also update the tracker silently in my daily compile **[optional — delete
> if you have no daily routine]**, without mentioning it in briefings.
