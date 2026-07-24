# Reference Dashboard: NJ OCSS Safeguard Inspections

The canonical example of everything this skill produces. Read this before customizing for a new use case.

- **Live:** https://mdevsales.github.io/nj-ocss-safeguard-dashboard/
- **Source:** https://github.com/mdevSales/nj-ocss-safeguard-dashboard

## Domain

New Jersey Office of Child Support Services (OCSS) runs IRS Publication 1075 Safeguard inspections — audits of how state agencies handle Federal Tax Information (FTI). Each inspection produces findings against sections of Pub 1075 (§4 Recordkeeping, §5 Access Control, §5.5 Training, §7 Reporting, etc.), which become Corrective Action Plans (CAPs).

## Story arc

The dashboard sells three insights, in order:
1. **Training (§5.5) is the chronic weakness** — 35% of all findings, worsening in 4 counties
2. **Camden, Essex, Passaic, and Hudson are chronic offenders** — same finding types across 3 cycles, longest CAP aging
3. **Cross-source correlation is the "aha"** — counties with <70% LMS training completion have 78% of §5.5 findings. Salesforce alone couldn't show this; blending Cornerstone LMS + Splunk + Lenel Badge + Workday makes it obvious.

Every card ties back to one of these three insights via a `.caption` box.

## What patterns to steal

### Tableau chrome
- Dark server nav (44px, `#333`) with logo + nav links + search + avatar
- Breadcrumb `Site › Workbooks › Safeguard-Inspections-FY26 › Executive Overview`
- Header with owner + last-refreshed timestamp + data source count
- Toolbar with Undo, Refresh (functional), Alert, Subscribe, Share (blue)
- Sheet tabs at the bottom (6 tabs, gray inactive + white active)
- Status bar with mark counts, server name, "Data Details" link

### Data model
- 21 NJ counties (real, from Census GeoJSON filtered by FIPS 34)
- 6 inspectors (mock names) assigned to counties by region
- 124 inspections across FY24 → FY26
- 250+ CAPs with age, status, section, owner
- 8 data sources feeding in: Salesforce CSM, Workday HR, Cornerstone LMS, Splunk SIEM, ServiceNow ITSM, Lenel Badge, IRS SIRT, NJ CSE

### Chart mix per tab

| Tab | Charts |
|-----|--------|
| Executive Overview | 5 KPIs, findings-by-category bar, compliance trend line, geographic drill-down, workload doughnut |
| Findings Heatmap | County × Section heatmap, top-N bar, seasonal small-multiples |
| CAP Aging | Aging bucket bar, funnel (open → assigned → in-progress → verified → closed), scatter of days-open vs finding count |
| Inspector Performance | Per-inspector KPIs, throughput bars, quality vs quantity bubble |
| County Deep Dive | Selected county profile, external-source charts (training, incidents, tickets, turnover, badge, case volume), risk composite table |
| Compliance Trend | Multi-year trend, YoY comparison, target line, forecast |

### The map (three-level drill-down)

- **Level 1** — US states colored by "OCSS presence" (only NJ highlighted)
- **Level 2** — NJ counties colored by finding count (6-bucket choropleth)
- **Level 3** — county → site list with per-site risk score

Click = single-click cross-filter. Double-click or Shift+click = drill down. The `renderUS()` / `renderNJ()` / `renderCounty()` functions handle each level; they share a `project()` helper that fits any GeoJSON into the SVG viewBox via equirectangular projection.

### Cross-filtering pattern

- `FILTERS` state object holds all filter values
- `applyFilters()` dispatches to `updateKPIs()`, `updateFindingsChart()`, `updateTrendChart()`, `updateWorkloadChart()`, `updateSeasonChart()`, `updateExternalCharts()`, `updateMap()`, `renderChips()`
- Map click → 220ms delay → sets `FILTERS.county` → applyFilters
- Bar click → sets `FILTERS.section` → applyFilters
- Filter chips render at the top; each has an `x` to clear

### Fake refresh

`Refresh` button:
1. Shows "⟳ Refreshing…" for 600ms
2. Uses a `refreshShift` seed to deterministically nudge every mock value ±5%
3. Flashes KPI tiles amber for 400ms
4. Updates the timestamp in the header

Deterministic so the same click twice gives the same result — makes it demo-safe.

## What NOT to copy

- Don't copy the county names — those are specific to NJ. Replace with the customer's entities.
- Don't copy "IRS Pub 1075 §5.5 Training" callouts — those are domain-specific. Rewrite for the customer's process.
- Don't copy the inspector names. Substitute plausible-sounding names for the customer's org, or use "Owner A", "Owner B", etc.
- Don't copy the exact colors of the KPI tiles — recolor based on what's a "good" vs "bad" metric in the new domain.

## Iteration workflow

1. Clone the reference repo into a new folder
2. `rm -rf .git`
3. Global find-replace: "NJ OCSS" → customer name, "Safeguard Inspections" → new use case
4. Replace the `COUNTIES` array with the new primary entities
5. Rewrite the 5 KPI tiles for the new story
6. Rewrite the 4–6 `.caption` boxes to point at the new insights
7. Adjust the data-source ribbon to the sources the user named
8. If non-geographic, replace the map card with a treemap or matrix
9. Test locally (`python3 -m http.server`) — click every tab, every filter, every map region
10. `git init`, commit, `gh repo create --public --source=. --push`, enable Pages
