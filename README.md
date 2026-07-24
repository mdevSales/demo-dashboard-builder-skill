# demo-dashboard-builder-skill

A Claude Code skill that turns discovery notes into a shareable, Tableau-Cloud-styled interactive HTML dashboard — for any customer, any use case, any industry.

## What it does

1. Runs a short discovery interview (use case, audience, entities, geography, story arc, external systems)
2. Synthesizes story-shaped mock data — weighted distributions, chronic offenders, cross-source correlations
3. Generates a Tableau-styled HTML dashboard with real Chart.js visualizations, filters, cross-filtering, drill-down maps, and refresh
4. Publishes to GitHub Pages as a shareable URL

## Install

```bash
git clone https://github.com/mdevSales/demo-dashboard-builder-skill.git ~/.claude/skills/demo-dashboard-builder
```

Or drop it into any Claude Code skills directory. The skill activates when a user asks for a dashboard, Tableau mock, or demo visual.

## Usage

In Claude Code:

```
Build me a demo dashboard for [customer / use case].
```

The skill will interview you, generate the data model, produce the HTML, and deploy to Pages.

## Reference implementation

See the canonical output at:
- **Live:** https://mdevsales.github.io/nj-ocss-safeguard-dashboard/
- **Source:** https://github.com/mdevSales/nj-ocss-safeguard-dashboard

## Files

- `SKILL.md` — the skill definition (5-step process, design principles, anti-patterns)
- `references/data-shape-guide.md` — how to shape mock data for each chart type
- `references/tableau-chrome.md` — CSS variables and layout patterns for Tableau Cloud styling
- `references/geojson-sources.md` — where to get real GeoJSON for common geographies
- `references/reference-dashboard.md` — walkthrough of the NJ OCSS reference implementation

## License

MIT
