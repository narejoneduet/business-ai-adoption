# Business AI Adoption Solutions
### Framework Engine v10 — Cross-Validation + Adoption Tracker Edition

**Professor Dr Ghous Narejo · Senior Practitioner Framework**  
*The Business School — Executive Education*

---

## 🚀 Live Demo

Open `index.html` in any modern browser — **no server, no build step, no internet required**.

> **Tip for GitHub Pages:** Enable GitHub Pages (Settings → Pages → Branch: `main`, Folder: `/root`) and the app will be live at `https://<your-username>.github.io/<repo-name>/`

---

## 📋 What This App Does

An interactive executive decision-support tool that generates AI adoption strategies, regulatory risk profiles, and 3-month executive education curricula tailored to Pakistan's key industry sectors — in real time.

### Key Features

| Feature | Description |
|---|---|
| **Sector Playbooks** | AI strategy matrix for Banking, Healthcare, Energy & Retail |
| **Tier Engine** | Board / C-Suite / Manager / Business School adaptive content |
| **KPI Dashboard** | Live charts — Adoption Matrix, Risk Radar, Tier Doughnut |
| **Intelligence Tracker** | Multi-source feed: Internet + Literature + Manual injection |
| **🔬 Cross-Validation Engine** | Triangulates every metric against 4 source types (SBP/SECP/NEPRA/PMDC + TAM/UTAUT literature + field outcomes + Pakistan surveys) |
| **📊 Adoption Tracker** | Per-feature progress tracking with UTAUT construct scores and barrier analysis |
| **Video Maker** | Record and export presentation slides as video or PNG |
| **Manual Override** | Adjust PV and Delta values; inject custom intelligence |

---

## 🏗️ Project Structure

```
business-ai-adoption/
│
├── index.html          ← Full application (self-contained, no dependencies)
├── README.md           ← This file
├── CHANGELOG.md        ← Version history
├── LICENSE             ← MIT License
│
├── docs/
│   ├── FRAMEWORK.md    ← Academic framework documentation
│   ├── DATA_SOURCES.md ← All cited sources and cross-references
│   └── CONTRIBUTING.md ← How to update data and contribute
│
└── assets/
    └── (screenshots, logos — add as needed)
```

---

## 📡 Data Architecture

All data is embedded in `index.html` as JavaScript constants. To update:

| Constant | What it controls |
|---|---|
| `SECTORS` | Sector opportunities, challenges, metrics, case studies |
| `TIER_STRATEGIES` | Board / C-Suite / Manager strategy cards (6 per tier per sector) |
| `SEED_FEED` | Pre-loaded intelligence tracker items |
| `CV_DATA` | Cross-validation scores and source citations per sector |
| `ADOPT_DATA` | Adoption tracker: feature status, KPIs, UTAUT scores |
| `CORPORATE_RULES` | The 3 unbreakable advisory rules |

---

## 🔬 Academic Framework

The app's cross-validation and adoption tracking are grounded in:

- **TAM** (Davis, 1989) — Perceived Usefulness & Ease of Use
- **UTAUT** (Venkatesh et al., 2003) — 4-construct adoption model
- **UTAUT-Trust+Privacy** (PMC, 2024) — Developing-country augmentation
- **SEM-ANN Hybrid** (ACM ICDSDI, 2025) — Non-linear adoption detection
- **Pakistan UTAUT Validation** (SAGE, 2024) — 3 public universities, CFA confirmed

Primary regulatory sources: SBP FSR 2024 · SECP Insurance Statistics 2024 · NEPRA State of Industry 2024 · HEC Curriculum Update June 2025 · ECDB Pakistan Market Data 2025

---

## 🛠️ Technology Stack

- **Pure HTML / CSS / JavaScript** — zero framework dependencies
- **Chart.js** (CDN) — data visualisations
- **html2canvas** (CDN) — slide capture for Video Maker
- **Google Fonts** (CDN, optional) — typography
- **No Node.js, no npm, no build pipeline required**

---

## 🌐 Deploying to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set Source: `Deploy from branch`
4. Branch: `main`, Folder: `/ (root)`
5. Click **Save**
6. Your app will be live at:  
   `https://<your-username>.github.io/<repo-name>/`

---

## 🔄 How to Update Data

**To update sector metrics** (e.g. new SBP figures):
```javascript
// In index.html, find SECTORS.banking.metrics and edit:
metrics: ["34% Reduction in NPLs", "PKR 14.2M Monthly OPEX Savings", ...]
```

**To add an intelligence feed item:**
```javascript
// In SEED_FEED array, add:
{ time:"Just now", source:"internet", headline:"Your headline",
  detail:"Your detail", impact:"pos", impactLabel:"Opportunity" }
```

**To update adoption tracker status for a feature:**
```javascript
// In ADOPT_DATA.banking.features, find the feature and update:
{ name:"Feature Name", pct: 75, status:"live", barrier:"..." }
```

---

## 📜 Licence

MIT — free to use, adapt, and distribute with attribution.

---

## 👤 Author

**Professor Dr Ghous Narejo**  
Senior AI Practitioner · Business School Executive Education  
Framework Version 10.0 · Academic Year 2025–26

---

*Data sources: SBP FSR 2024 · SECP Insurance Statistics 2024 · NEPRA State of Industry 2024 · HEC June 2025 · ECDB Pakistan 2025 · Academic journals 2024–25. All financial projections illustrative; validate before investment decisions.*
