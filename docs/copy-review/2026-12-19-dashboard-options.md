# What the client dashboard should show (Dec 19, 2026)

Ben asked for options on what the live dashboard should keep up to date, based on his real client conversations and on market research. Nothing here is on the site yet. Clients are described, not named, because this repo holds the site's source.

## What clients actually asked for (basic-memory, Aug to Oct 2026)

Ranked by how often and how strongly it comes up across Ben's meeting notes:

1. **Dates and delivery status.** The most common ask by far. A leadership partner demanded a firm launch date and scope; a client raised the lack of a timely update after work rolled over sprints; a sponsor gets Friday status reports; another client needed estimates for their own executive update.
2. **Spend, mostly cloud and AI usage.** A client asked for a one-year cloud cost projection and now gets a Friday cost report; another set monthly caps that AI usage overran; a founder fought an unexpected cloud bill; another client cut cloud spend by about a quarter; one client said the rate was too high and prioritizes by "cost and measurable business value".
3. **Quality, defects and security.** Production defects that passed every check, open critical code-scan issues, a security incident the client had to be told about, SOC 2 readiness questions, and Particle41's own rule: don't let clients discover problems first.
4. **Team presence and capacity.** Repeated concern about attendance in one engagement, a client who asked for a capacity report built from Jira time logs, a QA-capacity escalation.
5. **AI clarity.** A client wanted to see what an AI agent was given before trusting it to act; another asked for AI governance policies. Others ask for "more AI" with nothing specific.

Thin in the notes: board-level reporting, and vendor or SaaS spend beyond cloud and AI.

## What the market says

- The most consistent executive ask is **where the money and effort go**, by initiative (board advisors, Insight Partners, Jellyfish, minware).
- Next: **delivery against commitments**, **cost with a trend**, **a risk register with owners**, **security posture** (NACD), **uptime and serious defects**, and **AI measured by return, not activity** (Gartner: 44% of CEOs struggle to show AI returns).
- **Format that works:** one screen, each tile showing target, actual and the gap, colour only when something is off, and a short written "what moved, why it matters, next step" (Umbrex playbook).
- **Avoid:** story points and sprint stats, per-developer measurement (developers read it as surveillance), all-green status that hides problems, and data with no commentary.
- **Gap:** the fractional CTO firms found offer a monthly report, a weekly meeting, or an engineering tool aimed at engineers. None found sells a live dashboard written for a non-technical CEO. Not exhaustive, so don't claim "the only one" on the site.

Sources: Insight Partners (insightpartners.com/?p=6480), Adam Ferrari on engineering visibility (adamferrari.substack.com), minware board metrics, Umbrex fractional CTO playbook, NACD cyber-risk handbook 2026, Gartner CEO survey Oct 2026, Lethain on measuring engineering, DORA guide.

## Options

### Option 1: Four questions (recommended)

One screen, four answers, each with a short weekly note from Ben:

| Tile | Shows | Where it comes from |
|---|---|---|
| **What's shipping, and when** | Each initiative: promised date, current forecast, slipping or on track | Jira |
| **What it costs** | Tech spend against budget, cloud and AI usage with a trend, next renewals | Cloud billing, AI usage, accounting |
| **What's at risk** | Top 5 risks (security, quality, key person, vendor), each with an owner and a date | Code scans, incident log, the assessment |
| **What needs your call** | Open decisions, with options, cost and a deadline | Ben |

Why: it matches the four things clients asked for most, and it matches the About copy word for word ("what's being built, what it costs and what's at risk"). The fourth tile answers the headline ("answers to you") and fits Ben's habit of having clients approve decisions, not screens.

### Option 2: Six-area scorecard

Delivery, cost, quality, security, uptime, team. Target, actual and gap on each. Closer to the market's published models and fuller, but harder for a non-technical CEO to read in a minute, and "team" drifts toward per-developer tracking if not kept aggregate.

### Option 3: Board-ready view

Investment by initiative (growth, keeping customers, maintenance), delivery against commitments, cost, risk, and AI return. Best for CEOs with an active board or lender; heavier to maintain and less tied to what Ben's clients asked for.

## What it would change on the site (only after Ben confirms)

With Option 1, the About line could become:

> You see what's shipping, what it costs, what's at risk and what needs your call on one live dashboard, so you make those calls on facts, not at 11pm on a hunch.

## Questions for Ben before any of this goes on the site

1. Which option, or which tiles?
2. Who keeps it current: pulled automatically from Jira, cloud billing and code scans, or updated by Ben? (The buyer-critic's fear is that it adds work for the client's developers.)
3. What is it built on, and can it be named?
4. Does the client keep it if they stop after the assessment?

## Decision and copy (Dec 19, 2026)

Ben chose the six-area scorecard. A fresh buyer-critic scored hero versions that list the six areas at 5 to 6 ("a vendor's feature list"; "your team" on a dashboard sounds like watching people) against 7 for the plain-language line. So the About hero keeps "what's being built, what it costs and what's at risk" and now says the dashboard "starts with the assessment". The six areas are listed in the assessment step of "How we'll work" (home, About, Wall), with team shown as a whole, never per developer.

Ben: the data is pulled automatically (facts.md). Added "It updates itself, so your developers don't keep it current by hand." Fresh critic on "How we'll work": 7/10. Applied its first fix (plain words before the six-area list; report line first). Open: whether a client keeps the dashboard after stopping at the assessment (the critic's biggest lift), what it connects to, and who owns the plan (subhead says "your team can run", engagement says "I own the plan").

Ben: the dashboard ends if a client stops after the assessment (facts.md). Fresh critic on the section: 7/10 ("assessment step is overloaded"; repeated "the report is yours" reads defensive). Moved the dashboard out of the assessment card into its own short paragraph under the steps, and dropped the repeat. Still open: who runs the plan (subhead vs "I own the plan"), what access the dashboard needs, whether the workshop is in the assessment price, what sets the monthly price, and the "I want you to win... in life" value.

Ben: the team runs the plan, Ben owns it (facts.md). Engagement step now reads "Your team runs the plan. I own it and answer to you." Fresh critic: 7/10. Applied two no-new-fact fixes: price paragraph now leads with the protections and puts the $250K to $400K comparison last; Particle41 introduced as "the engineering firm I founded in 2014". Still open: what sets the monthly price (the critic's last hesitation at the button), what the dashboard connects to, slot length, the "I want you to win" value.

Ben: keep "I want you to win. In business and in life, and that includes your team." despite two critics calling it generic (Dec 19, 2026). Don't suggest cutting it again. The "win.In" the critics saw is a text-extraction artifact (heading and paragraph are separate elements), not a missing space on the page.
