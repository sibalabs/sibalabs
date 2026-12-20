<div align="center">

<img src="assets/banner.png" alt="Siba Labs: AI tools for small teams" width="100%">

### Founder-led AI builds with a human in charge

**[See the work and the demos](https://sibalabs.vercel.app)**

</div>

<br>

I build AI tools for small teams that lose hours every week to stock sheets, repeat questions and reports. Every build is fixed scope, delivered in weekly milestones, and nothing goes live without your approval.

## Three builds, running

<table>
<tr>
<td width="33%" valign="top">
<a href="https://sibalabs.vercel.app/use-cases/siba-assistant"><img src="assets/card-assistant.png" alt="Siba Assistant"></a>
<br><b>Siba Assistant</b><br>
Answers only from your own documents, quotes the passage it used, and shows each person only what their role allows. Every question is logged.
</td>
<td width="33%" valign="top">
<a href="https://sibalabs.vercel.app/use-cases/hermes"><img src="assets/card-hermes.png" alt="Hermes"></a>
<br><b>Hermes</b><br>
Finds the stock that is not moving, sets safe discounts with a margin floor, researches the market and drafts the sale email. You approve before anything goes out.
</td>
<td width="33%" valign="top">
<a href="https://sibalabs.vercel.app/use-cases/siba-hq-agent-command-center"><img src="assets/card-hq.png" alt="SIBA HQ"></a>
<br><b>SIBA HQ</b><br>
A command center where a team of AI agents does the research and drafting, and you make the calls.
</td>
</tr>
</table>

<sub>All demos run on invented data. The products are private; the building blocks behind them are open source below.</sub>

## Open-source building blocks

| Repo | What it does | What it powers |
|---|---|---|
| [citation-guard](https://github.com/sibalabs/citation-guard) | Don't show an AI answer unless it can prove where it came from. | Siba Assistant |
| [role-scoped-data](https://github.com/sibalabs/role-scoped-data) | Filter by role in the database, not in the chat, and log every access. | Siba Assistant, role-based access |
| [approval-gate](https://github.com/sibalabs/approval-gate) | Agents propose. People decide. Only then does anything run. | Hermes, SIBA HQ, YardCraft |
| [pricing-rules](https://github.com/sibalabs/pricing-rules) | Suggest discounts for slow-moving stock, never below your margin floor. | Hermes |
| [supabase-launch-checklist](https://github.com/sibalabs/supabase-launch-checklist) | Ten things to check before you launch an app built on Supabase. | Security audits |

## A reference build

**[tutorlane-reference](https://github.com/sibalabs/tutorlane-reference)**: a multi-center tutoring platform built the way an independent technical review recommends. Every finding in the [sample review](https://github.com/sibalabs/tutorlane-reference/blob/main/docs/sample-technical-review.pdf) is fixed, and every fix has a test: 67 database access checks run on every pull request. Next.js 16 and Supabase.

## What working with me looks like

1. **You send a message** about the process that eats your week.
2. **A fixed-scope proposal:** a clear price, a clear timeline, three tiers.
3. **Weekly milestones:** working pieces along the way, and your approval before anything goes live.
4. **You own it:** full source code, your own accounts and keys, and fixes if something breaks.

## Stack

`Python` · `FastAPI` · `Next.js` · `Supabase (Postgres, pgvector)` · `OpenAI` · `CrewAI`

<br>

<div align="center">

**Got a process that eats your week?**
**[See the demos and get in touch](https://sibalabs.vercel.app)**

</div>
