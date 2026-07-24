# Data-Shape Guide

How to fabricate mock data that reads as *real* instead of *generated*. Uniform random numbers are the tell of fake data. Weighted distributions with chronic offenders are the tell of a good story.

## The 5 shape rules

1. **One category dominates.** In any categorical breakdown, one category should hold 30–40% of the total. This is what makes the "training is our chronic weakness" pattern visible.
2. **Long tail.** The bottom 2–3 categories should be single digits. Nature is Pareto — data should be too.
3. **Chronic offenders.** 2–4 entities should show the same failure repeatedly across time. Everyone else should be episodic.
4. **YoY improvement in most categories.** All-improving looks fake. All-worsening looks broken. 4-of-6 improving + 2 flat/regressing = credible.
5. **Cross-source correlation.** If you show LMS training completion next to Salesforce findings, the low-completion counties MUST be the high-finding counties. Otherwise blending was pointless.

## By chart type

### Bar chart (Findings by Category)
- 6–8 categories max
- Top category = 35% of total
- Second = 20%
- Third + fourth = 15% each
- Long tail = single digits
- Color the top category red, mid tier orange, bottom green — visual signal reinforces story

### Line chart (Trend)
- 11+ data points for a 3-year quarterly view
- Overall trend: gradual improvement (68 → 87)
- Include 1–2 dips or plateaus — perfectly monotonic looks synthesized
- Add a dashed "Target" line at 90% — creates aspirational framing

### Choropleth (Geographic)
- Color scale: 6 buckets (0, 1, 2–3, 4–5, 6–7, 8+)
- 4 entities in top bucket
- 7–8 in middle bucket
- 9–10 in low bucket
- Concentration: the top-bucket entities should cluster geographically (e.g., all in South Jersey). Random spatial distribution looks fake.

### Heatmap (Entity × Category)
- Rows sorted by row total, descending
- 6 columns
- One column should be visibly darker overall (the dominant category)
- Two rows should be visibly darker overall (chronic offenders)
- The intersection of dark row + dark column should be the darkest cell — "Camden × §5.5 Training" style

### Funnel
- Each stage retains 65–80% of the prior
- One stage should show a bigger drop (the bottleneck) — 50–55% retention
- That bottleneck is where the caption points

### Bubble
- Cluster around a diagonal (positive correlation)
- 1–2 outliers off the diagonal (the interesting stories)
- Bubble size = a third dimension so the scatter carries more info

### KPI tile
- 5 tiles feels right. 3 feels sparse; 7+ feels dense.
- Each tile: big number + label + delta from prior period
- One should be "success green with ▲", one should be "danger red with ▼", rest neutral
- Never all green (looks fake) or all red (looks catastrophic)

## Chronic offender pattern

Pick 2–4 entities. Give them:
- Same finding type appearing in 3+ historical cycles
- Days-open longer than the median
- Multiple open items simultaneously
- One inspector/owner responsible for all of them (uncovers a workload story too)

Everyone else should have episodic issues — appears once, resolves, doesn't recur.

## Cross-source correlation pattern

If external sources are named, invent numeric ties:
- "Counties below 70% training completion (LMS) account for 78% of §5.5 findings (Salesforce)"
- "Sites with badge access anomalies (Lenel) have 4× the physical-security findings"
- "Departments with turnover >20% (Workday) show 2.5× the audit-log gaps (Splunk)"

Write these as sentences before you assign numbers. Then back-solve the numbers to make the sentence true. This is what a Tableau analyst does; the skill should too.

## Never do

- Uniform random data ("Math.random() * 100")
- Round numbers everywhere (73%, 42, 14 — mix precision levels)
- All entities improving at the same rate
- Perfectly correlated cross-source metrics (r=1.0 looks fake; r=0.7 looks real)
- Data that shows the customer's chosen platform winning at everything (loss of credibility)
