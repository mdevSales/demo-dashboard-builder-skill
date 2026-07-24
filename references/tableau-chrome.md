# Tableau Cloud Chrome

CSS variables, layout patterns, and structural elements that make an HTML dashboard read as a Tableau publish instead of a generic webpage.

## Color palette (must match Tableau defaults)

```css
:root {
  --tab-blue:   #1f77b4;
  --tab-orange: #ff7f0e;
  --tab-red:    #d62728;
  --tab-green:  #2ca02c;
  --tab-purple: #9467bd;
  --tab-brown:  #8c564b;
  --tab-pink:   #e377c2;
  --tab-gray:   #7f7f7f;
  --tab-olive:  #bcbd22;
  --tab-teal:   #17becf;

  --chrome-dark:        #333333;
  --chrome-mid:         #4a4a4a;
  --chrome-border:      #cccccc;
  --chrome-border-light:#e0e0e0;
  --page-bg:            #f4f4f4;
  --ink:                #333333;
  --ink-muted:          #666666;
  --link:               #0071b5;
}
```

These are the actual Tableau categorical palette values. Do not substitute Material Design or Bootstrap defaults — those read as web, not Tableau.

## Typography

- Load `'Source Sans 3'` from Google Fonts with fallback to Helvetica Neue → Arial
- Base font-size: 13px (Tableau is denser than most web apps)
- Sheet titles: 13px, weight 700
- KPI values: 26px, weight 700, colored
- Chart axis labels: 11px, color `#666`
- Filter labels: 11px uppercase weight 600 muted

## Required structural elements

Every Tableau-styled dashboard needs these in order:

1. **Server nav bar** (dark, 44px tall)
   - Left: logo mark + "Tableau Cloud"
   - Middle: nav links (Home, Explore, Favorites, Recents, Shared with Me, Collections)
   - Right: search input, task/notification/help icons, user avatar

2. **Breadcrumb bar** (white, 30px tall)
   - `Site › Workbooks › [Workbook Name] › [Current View]`
   - Star icon on the right for "favorite"

3. **Workbook header** (white, ~50px)
   - H1 title
   - Meta line: workbook link · last refreshed · owner · data source

4. **Toolbar** (white, ~36px)
   - Left cluster: Undo, Redo (disabled), Revert, Refresh, Pause
   - Divider
   - Middle cluster: View selector, Alert, Subscribe, Edit
   - Right cluster: Comments, Download, Full Screen, Share (blue primary), overflow ⋮

5. **Canvas** (max-width 1400–1500px, centered, white background)
   - `.dashboard-title` with bottom border
   - `.dashboard-subtitle` in uppercase muted

6. **Sheet tabs at the bottom** (like real Tableau)
   - Gray inactive tabs, white active tab
   - Rounded top corners (3px 3px 0 0)
   - Left/right/grid controls on the far right

7. **Status bar** at the very bottom
   - Left: mark count, row×col count, aggregate summary
   - Right: server name, site, "Data Details" link

## Sheet card pattern

Every chart lives inside a `.sheet`:

```html
<div class="sheet">
  <div class="sheet-title">
    <span>Chart Title Here</span>
    <div class="actions"><span>▾</span><span>⋮</span></div>
  </div>
  <div class="sheet-body">
    <div class="chart-wrap"><canvas id="myChart"></canvas></div>
  </div>
</div>
```

- Header background: `#fafafa`
- 1px border in `--chrome-border-light`
- No box-shadow (Tableau is flat)
- Chart wrap heights: 220 (default), 260 (tall), 340 (xtall), 170 (short)

## Filter panel pattern

Right-side vertical panel, 200–210px wide:

```html
<div class="filter-panel">
  <h4>Filters</h4>
  <div class="filter-group">
    <div class="label">Fiscal Year</div>
    <select><option>(All)</option></select>
  </div>
  <div class="filter-group">
    <div class="label">Rating</div>
    <label class="checkbox"><input type="checkbox" checked> Option 1</label>
  </div>
</div>
```

- Background: `#f8f8f8`
- H4: 11px uppercase muted with bottom border
- Group labels: 11px weight 600
- Native `<select>` and `<input>` — do not use custom components, Tableau doesn't

## KPI tile pattern

```html
<div class="kpi-sheet">
  <div class="val green">87%</div>
  <div class="lbl">Compliance Rate</div>
  <div class="delta up">▲ 6.2 pts vs FY25</div>
</div>
```

- Value: 26px weight 700, colored per meaning (green/orange/red/blue/purple)
- Label: 11px muted weight 600
- Delta: 11px, green with ▲ for improvement, red with ▼ for regression, gray for neutral

## Story caption pattern

Yellow-tinted italic box under a chart:

```html
<div class="caption">
  Story: 60% of findings cluster in 4 counties representing 19% of the caseload. Resource reallocation recommended.
</div>
```

- Background: `#fff9e6`
- Left border: 3px `#ffcc00`
- Italic, muted brown text
- **Every chart should have one.** No exceptions. If you can't write the caption, you don't know what the chart says.

## What NOT to do

- No drop shadows (Tableau is flat)
- No rounded corners > 4px (Tableau is squared)
- No emoji in chart labels (Tableau doesn't render them well)
- No gradient fills except on legend swatches
- No animations except brief transitions on hover / filter change
- No dark mode (Tableau default is light)
- No hero images (this isn't marketing)
