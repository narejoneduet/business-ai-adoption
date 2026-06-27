# Contributing & Updating the App

## How to Update Data (No Coding Required)

All data lives inside `index.html` as JavaScript constants. Open the file in any text editor (VS Code recommended) and find the relevant section.

---

## 1. Updating Sector Metrics

Find `const SECTORS = {` and locate your sector:

```javascript
banking: {
  metrics: [
    "34% Reduction in NPLs",          // ← Edit these
    "PKR 14.2M Monthly OPEX Savings",
    ...
  ],
  analytics: {
    pv: 45.8,                          // PKR Millions — edit this number
    adoptionDelta: 28,                 // % — edit this number
    riskType: "Systemic Credit Risk",  // Text label
    pnlLine: "OPEX & Risk Provisions"  // Text label
  }
}
```

---

## 2. Adding a New Intelligence Feed Item

Find `const SEED_FEED = [` and add an entry at the top:

```javascript
{
  time: "Just now",
  source: "internet",          // "internet" | "literature" | "manual"
  headline: "Your headline here",
  detail: "Supporting detail text",
  impact: "pos",               // "pos" | "neg" | "neu"
  impactLabel: "Opportunity"   // Short label shown in the badge
},
```

---

## 3. Updating Cross-Validation Scores

Find `const CV_DATA = {` and locate your sector:

```javascript
banking: {
  overallScore: 87,            // ← Update when new sources available
  dimensions: [
    {
      name: "Regulatory Alignment",
      score: 94,               // ← Update score 0–100
      sources: "SBP FSR 2024...", // ← Update source text
      verdict: "confirmed"     // "confirmed" | "partial" | "gap"
    },
    ...
  ]
}
```

---

## 4. Updating Adoption Tracker

Find `const ADOPT_DATA = {` and locate your sector:

```javascript
banking: {
  stage: "Early Adoption",     // Stage label
  stagePct: 38,                // Overall adoption % — update this

  features: [
    {
      name: "Real-Time Intelligence Tracker",
      tier: "All Tiers",
      pct: 72,                 // ← Update adoption %
      status: "live",          // "live" | "pilot" | "planned" | "blocked"
      barrier: "Description of current barrier"
    },
    ...
  ],

  utaut: [
    {
      name: "Performance Expectancy",
      score: "4.1/5",          // ← Update score
      desc: "Description...",
      src: "Source citation"
    },
    ...
  ]
}
```

---

## 5. Adding a New Sector

1. Add an entry to `const SECTORS = {}` following the existing structure
2. Add matching entries to `TIER_STRATEGIES.board`, `.csuite`, `.middle`
3. Add an entry to `CV_DATA`
4. Add an entry to `ADOPT_DATA`
5. Add institution data to your sector's `institutions` object

---

## Version Control Workflow (Git)

```bash
# Clone the repo
git clone https://github.com/<your-username>/business-ai-adoption.git
cd business-ai-adoption

# Create a branch for your update
git checkout -b update/sbp-q2-2025-data

# Make your changes to index.html and docs/

# Commit with a clear message
git add .
git commit -m "data: update SBP Q2 2025 banking metrics and CV scores"

# Push and open a Pull Request
git push origin update/sbp-q2-2025-data
```

---

## Commit Message Convention

| Prefix | When to use |
|---|---|
| `data:` | Updating sector data, metrics, or sources |
| `feat:` | Adding a new feature or component |
| `fix:` | Fixing a bug |
| `style:` | CSS / visual changes only |
| `docs:` | README, CHANGELOG, or docs folder updates |
| `chore:` | Maintenance (version bump, file rename) |

---

## Data Quality Standards

Before submitting data updates, verify:

- [ ] Source is a primary regulatory document (SBP, SECP, NEPRA, PMDC, HEC) OR a peer-reviewed journal
- [ ] Add the source to `docs/DATA_SOURCES.md`
- [ ] Update `CHANGELOG.md` with a brief entry
- [ ] CV score updated if new validation evidence changes confidence level
- [ ] No figures cited without a named source

---

*Questions? Raise a GitHub Issue with the label `data-quality`.*
