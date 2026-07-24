---
name: demo-dashboard-builder
description: Builds a self-contained, Tableau-styled interactive HTML dashboard from user-supplied discovery notes and deploys it to GitHub Pages as a shareable URL. Use whenever someone says "build a demo dashboard", "create a Tableau mock", "make a data story for [customer/use case]", "I need a visual for my demo", or wants to visualize a story around any Salesforce or non-Salesforce use case. Works for any industry — the skill discovers the domain through targeted questions, not templates.
metadata:
  version: "1.0"
  author: mdevSales
  tags: ["demo", "dashboard", "tableau", "storytelling", "github-pages", "presales"]
---

## Purpose

Presales, forward-deployed, and demo engineers often need a compelling dashboard to *anchor a data story* in front of a customer — the kind Tableau would build, but ready in an hour instead of a week. This skill:

1. Runs a short discovery interview to understand the use case
2. Generates plausible, story-shaped mock data (weighted distributions, chronic offenders, cross-source correlations)
3. Produces a Tableau-Cloud-styled HTML dashboard with real chart libraries, filters, cross-filtering, drill-down maps (if geographic), and refresh
4. Publishes it to GitHub Pages as a shareable URL

The output is a self-contained folder (HTML + Chart.js + optional GeoJSON) that runs offline and hosts publicly.

## When to invoke

Invoke this skill when the user asks for any of:
- "Build a dashboard for [customer/use case]"
- "Make a Tableau-style mockup"
- "I need a demo visual"
- "Turn my discovery notes into a dashboard"
- "Create a data story for [industry/vertical]"
- Any request combining "dashboard" + a specific domain that isn't already built

Do NOT invoke for:
- Deploying an existing dashboard (use standard git commands)
- Building a real Tableau workbook (use Tableau desktop / CRM Analytics tools)
- Salesforce report builder tasks

## Steps

### Step 1 — Discovery interview

Ask the user these questions using the `AskUserQuestion` tool, batched into as few prompts as possible. Do NOT skip discovery — the story depends on it.

**Required questions:**

1. **Use case / domain** — one sentence: "What is this dashboard for? Who is the customer, and what business process are we visualizing?" (e.g., "IRS Pub 1075 Safeguard Inspections for NJ OCSS", "Field service technician utilization for a utility", "Grant application throughput for a nonprofit")

2. **Primary audience** — who will look at this dashboard?
   - Executive / C-suite (KPIs + trends, story-first)
   - Program manager / director (operational, drill-downs, workload)
   - Analyst / power user (dense, filterable, exportable)
   - Mixed / roadshow demo

3. **Core entities** — what are the top-level records this dashboard tracks? (e.g., "Inspections and Corrective Action Plans", "Work Orders and Technicians", "Grant Applications and Reviewers"). Ask for 2–4 entity names.

4. **Geographic scope** — is the data geographic?
   - Yes — country level (e.g., all 50 US states)
   - Yes — state/region level (e.g., NJ counties, UK regions)
   - Yes — global
   - No — non-geographic (org units, departments, etc.)

5. **Story arc** — what's the *insight* the dashboard should surface? (e.g., "training gaps drive the most findings", "3 counties are chronic offenders", "one region carries 3× the workload"). If unclear, ask for 2–3 things they'd like a customer to notice.

6. **External data sources** — beyond the primary system (Salesforce, ServiceNow, custom, etc.), what other systems would feed this dashboard in the real world? Ask them to name 3–7. Examples: HR system, LMS/training, SIEM, badge access, external portals, third-party ratings. **This is what makes the story feel real — a single-source dashboard is a report; a blended one is a Tableau story.**

7. **Discovery notes** — ask the user to paste any existing notes, meeting transcripts, requirements docs, or bullet points about the use case. The more, the better. If they have none, note the domain assumptions the skill will make and continue.

### Step 2 — Synthesize the data model

From the answers, produce (silently, in code):

- **Primary entity list** with realistic count (e.g., 21 counties, 250 CAPs, 124 inspections, 6 inspectors)
- **Time dimension** — at least 3 years of history so YoY trends work
- **Weighted distributions** — never uniform. One category should dominate (35–40%), a mid tier (15–25%), a long tail (single digits). This is what makes the story visible.
- **Chronic offenders** — 2–4 "hero" entities that fail repeatedly across cycles. This is the anti-hero pattern that makes a dashboard tell a story instead of showing statistics.
- **Cross-source correlations** — if external sources are named, invent 1–2 numeric relationships that tie them together (e.g., "counties below 70% training have 78% of §5.5 findings"). These become callout boxes on the dashboard.

### Step 3 — Generate the dashboard

Copy the reference implementation as a starting point:

```bash
# The reference implementation lives at:
# https://github.com/mdevSales/nj-ocss-safeguard-dashboard
# Clone it, then edit — this is faster than building from scratch.
git clone https://github.com/mdevSales/nj-ocss-safeguard-dashboard <target-folder>
cd <target-folder>
rm -rf .git
```

Then customize:

1. **Titles, branding, colors** in the `<header>` and `.dashboard-title` sections — swap NJ OCSS for the customer's org.
2. **Data source ribbon** — replace the 8 badges with the sources the user named in step 6.
3. **KPI row** (5 tiles) — pick metrics that anchor the story arc from step 5.
4. **County/entity data array** (`COUNTIES = [...]`) — replace with the user's primary entities, keeping the weighted distribution shape.
5. **Chart definitions** — reuse the 6 chart types (bar, line, doughnut, bubble, funnel, heatmap) but relabel to match domain.
6. **Story callouts** (yellow-tinted `.caption` and blue-tinted highlight bars) — these are the sentences that TELL the story. Write 4–6 of them based on the user's insight arc.
7. **6 tabs** — keep the structure but rename to what makes sense: Executive Overview, [Domain] Heatmap, [Aging/Pipeline/Backlog], [Owner] Performance, [Entity] Deep Dive, Trend Analysis.
8. **Map** — if geography=yes:
   - Country level: keep `us-states.geojson`
   - State level: filter `us-counties-all` for the target state's FIPS code (script provided below)
   - No geography: replace the map card with a matrix/treemap using the primary entity

### Step 4 — Deploy to GitHub Pages

```bash
cd <target-folder>
git init -b main
git add .
git -c user.email="<user email>" -c user.name="<user name>" commit -m "Initial commit: <use case> dashboard"

# Create repo (public, so Pages works on free tier)
gh repo create <repo-slug> --public --source=. --remote=origin --push \
  --description "Mock Tableau-style dashboard for <use case>"

# Enable Pages
gh api -X POST "repos/<owner>/<repo-slug>/pages" \
  -f "source[branch]=main" -f "source[path]=/"

# Wait for Pages to go live (poll)
for i in 1 2 3 4 5 6; do
  sleep 10
  code=$(curl -sL -o /dev/null -w "%{http_code}" "https://<owner>.github.io/<repo-slug>/")
  [ "$code" = "200" ] && break
done
```

Return the URL to the user.

### Step 5 — Deliver

Give the user:
- The **live URL** (https://<owner>.github.io/<repo-slug>/)
- The **repo link** for editing
- **3 talking points** for demoing it — what to click, what story to tell, what the "aha" moment is
- **An offer**: "Say the word and I'll add cross-filtering, working filter panel, and a refresh button — that turns it from a picture into a demo you can drive live." (These are ~1 hour of add-on work; they should be optional so simple demos stay simple.)

## Design principles (must-follow)

1. **Story before pixels.** Never generate a chart just because Chart.js can. Every card must answer a question a customer would ask.

2. **Weighted, not uniform.** Uniform distributions are the tell of fake data. Always skew one category to dominate — that's the "chronic problem" pattern that makes the story visible.

3. **Blend sources.** A single-source dashboard is a report. A dashboard that shows Salesforce next to LMS, HR, SIEM, and badge data is a Tableau story. Always propose external sources even if the user didn't ask.

4. **Callouts are the point.** Every card should carry a plain-English "Story:" or "Insight:" caption. That's the customer takeaway. Charts are the evidence; captions are the argument.

5. **Chronic offenders.** Pick 2–4 entities that fail repeatedly. This is the anti-hero pattern — it's what turns "here are the numbers" into "look at Camden."

6. **Tableau chrome.** Include the dark server nav, breadcrumb trail, workbook header with owner/data source, and the toolbar with Undo/Refresh/Alert/Subscribe/Share buttons. This is what makes it read as Tableau instead of "just a webpage."

7. **Offline-first.** Bundle Chart.js locally (don't rely on CDN — corp Zscaler proxies often block CDNs). GeoJSON goes in the repo. Only fonts.googleapis.com is acceptable as an external dep, and even then a system-font fallback should work.

8. **Real GeoJSON, not hand-drawn SVG.** For maps, use Census Bureau or Natural Earth GeoJSON. Hand-drawn polygons look fake and cost you credibility instantly. See `references/geojson-sources.md` for URLs.

9. **Progressive interactivity.** Ship a static version first (fastest). Offer to add cross-filtering / working filters / refresh as a follow-up. Don't force complexity on someone who just needs a screenshot for a slide.

10. **Don't fake being real.** If the dashboard is illustrative, label it: "Mock dashboard · Data illustrative only" in the footer. Never let a customer walk away thinking they saw live numbers if they didn't.

## Anti-patterns

- ❌ Do NOT copy the demo's data verbatim. Camden County is not going to appear in a hospital-network dashboard. Ask, generate, customize.
- ❌ Do NOT skip discovery. "Build me a dashboard for my customer" without knowing the domain produces generic dashboards that don't sell anything.
- ❌ Do NOT use random data. Use weighted, story-shaped data. See design principle #2.
- ❌ Do NOT default to 20 charts. Six well-chosen cards beat twenty noisy ones. The reference implementation has 5 KPIs + 8–10 cards per tab; that's the ceiling, not the floor.
- ❌ Do NOT put customer PII or real names into the dashboard unless the user explicitly says the data is public/mock.

## Reference files in this skill

- `SKILL.md` — this file
- `references/data-shape-guide.md` — how to shape mock data for each chart type
- `references/tableau-chrome.md` — CSS variables and layout patterns to reproduce Tableau Cloud
- `references/geojson-sources.md` — where to get real GeoJSON for common geographies
- `references/reference-dashboard.md` — link + walkthrough of the NJ OCSS reference implementation

## Reference implementation

The canonical example lives at:
- **Live URL:** https://mdevsales.github.io/nj-ocss-safeguard-dashboard/
- **Source:** https://github.com/mdevSales/nj-ocss-safeguard-dashboard

Read this first if you're new to the skill. It shows:
- Tableau Cloud server chrome (dark nav, breadcrumb, toolbar)
- 6 clickable tabs
- 3-level drill-down map (US → NJ → county → sites)
- Findings density heatmap
- Cross-filter on map click / bar click
- Working filter panel (dropdowns, checkboxes, slider)
- Fake refresh button
- 8 blended external data sources

## Success criteria

A successful dashboard from this skill:
1. Renders on first open with no console errors
2. Tells a specific, defensible story in under 30 seconds of looking at it
3. Has at least one "aha" callout that a customer would repeat back
4. Reads as a Tableau publish, not as a webpage
5. Lives at a permanent shareable URL the user can send in Slack/email
6. Is customized to the user's specific domain — not a rebrand of the reference
