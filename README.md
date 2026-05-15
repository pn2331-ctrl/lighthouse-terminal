# LIGHTHOUSE Terminal — Career Intelligence Pipeline

Data pipeline powering the **LIGHTHOUSE Terminal** Power BI dashboard, built for JGM Innovation to help underserved NYC high school students explore realistic career trajectories and understand AI's impact on different occupations.

---

## Live Dashboard

> **Hosted on Wix with Power BI embedded** — [Add your Wix link here]

<!-- To embed the live dashboard, paste your Power BI iframe or Wix embed code below: -->
<!-- <iframe ...></iframe> -->

---

## Dashboard Preview

### AI Impact by Occupation — White Collar Jobs
![White Collar AI Impact](assets/01_white_collar_ai_impact.jpg)

### Task-Level Drill-Through
![Task Level Drill-Through](assets/02_task_level_drillthrough.jpg)

### AI Impact by Occupation — Blue Collar Jobs
![Blue Collar AI Impact](assets/03_blue_collar_ai_impact.jpg)

### AI Impact vs. 2024 Median Annual Wage
![AI Impact vs Wage Scatter](assets/04_ai_impact_vs_wage_scatter.jpg)

### Wage Trajectory: Historical Trends & AI-Adjusted Projections (2015–2030)
![Wage Trajectory](assets/05_wage_trajectory.jpg)

---

## What This Pipeline Does

Three separate analytical pillars feed the dashboard:

| Pillar | Chart | What It Answers |
|--------|-------|-----------------|
| **AI Impact** | Stacked bar — AI Takes Over / AI Assists / Human Only | Which tasks in this occupation is AI automating vs. augmenting? |
| **Wage Trajectory** | Line chart — Historical (2015–2024) + Projected (2025–2030) | How have wages moved, and where might they go? |
| **AI Wage Premium** | Grouped bar | Do augmentation-heavy occupations earn more than automation-heavy ones? |

---

## Repository Structure

```
├── Lighthouse_AI Index.ipynb   # Pillar 3 — AI impact scoring (O*NET + Claude API)
├── Wage Growth.ipynb           # Pillars 1 & 2 — wage history + projections
│
├── lighthouse_ai_scores_clean.csv          # 30 occupations × AI impact scores
├── lighthouse_ai_scores_by_task.csv        # Task-level classifications (682 rows)
├── lighthouse_ai_scores_long.csv           # Melted format for Power BI stacked bar
├── lighthouse_wages_2024.csv               # 2024 BLS OEWS median annual wages
├── lighthouse_eci_growth_rates.csv         # 2012–2024 annual wage growth by ECI group
├── lighthouse_wage_history.csv             # 2015–2024 OEWS wages (7 snapshot years)
├── lighthouse_wage_trajectory.csv          # Historical + 3-scenario projections to 2030
├── lighthouse_bls_projections.csv          # BLS 2024–2034 employment change % by SOC
│
├── national_M{year}_dl.xlsx               # BLS OEWS national data (2015–2024 snapshots)
├── eci-historical-dataset.xlsx            # BLS ECI historical dataset (all series)
└── occupation.xlsx / Occupation Growth.xlsx  # BLS occupational projections 2024–2034
```

---

## Methodology

### Occupation Selection

30 occupations were selected to reflect the realistic career landscape for JGM's student population in the NYC metro area:

- **15 white-collar** roles (knowledge work, office, professional)
- **15 blue-collar** roles (service, trades, healthcare support)

The list spans a deliberate range of expected AI exposure to enable meaningful comparison. 6 occupations were carried over from JGM's prior dashboard for continuity.

**Critical design decision:** Expected AI risk direction was **never disclosed to Claude during scoring.** The expected direction was tracked internally only as a post-hoc sanity check. Claude classified each task purely from its O\*NET description, preventing anchoring bias.

---

### Pillar 3 — AI Impact Scoring (`Lighthouse_AI Index.ipynb`)

#### Data Source: O\*NET Web Services API v2

- Tasks retrieved per occupation using the `/online/occupations/{soc}/summary/tasks` endpoint
- Pagination handled via `while url:` loop (O\*NET returns max 5 tasks per request)
- Average task count: ~22 tasks per occupation; total scored: **682 tasks across 30 occupations**

#### Classification Framework: Anthropic Economic Index

Rather than a single "automation risk" number, each task is classified into one of three mutually exclusive categories derived from [Anthropic's Economic Index](https://www.anthropic.com/economic-index):

| Category | Definition | Economic Implication |
|----------|------------|----------------------|
| **Directive Automation** | AI completes the task independently; human delegates entirely | Potential labor substitution |
| **Augmentation** | AI assists; human remains primary decision-maker and executor | Labor complementarity — worker becomes more productive |
| **Not Applicable** | Current AI cannot meaningfully engage (physical presence, dexterity, real-time judgment) | No near-term AI impact |

Two continuous scores accompany each classification:
- `automation_score` (0–1): Depth of AI independence, meaningful only for Directive tasks
- `augmentation_score` (0–1): Magnitude of productivity lift, meaningful only for Augmentation tasks

#### LLM Configuration

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Model | `claude-sonnet-4-6` | Strong reasoning with structured JSON output |
| `temperature` | `0` | Deterministic outputs — enables valid year-over-year comparison when pipeline is re-run |
| `max_tokens` | `4000` | Accommodates occupations with long task lists |

**Prompt engineering decisions:**
- Explicit `"Use double quotes only"` instruction eliminates JSON parse failures on task descriptions containing apostrophes (identified issue with Elementary School Teacher)
- Raw output sanitized with `.replace('\x00', '')` before `json.loads()` as a defensive measure
- Code fence stripping handles cases where the model wraps output in markdown blocks

---

### Pillar 2 — Wage Trajectory (`Wage Growth.ipynb`)

#### Historical Wages: BLS OEWS Snapshots (2015–2024)

Median annual wages pulled from BLS Occupational Employment and Wage Statistics (OEWS) national data across 7 snapshot years: 2015, 2018, 2020, 2021, 2022, 2023, 2024. Direct file download used after confirming the BLS API v2 series ID format for OEWS did not resolve correctly for individual SOC codes.

#### Historical Growth Rates: BLS Employment Cost Index (2012–2024)

Annual wage growth rates (December, 12-month percent change, current dollars) sourced from the BLS ECI historical dataset. Since ECI reports at broad occupational group level (not individual SOC), each occupation is mapped to its closest ECI group:

| ECI Group | Occupations Mapped |
|-----------|--------------------|
| Management, business, and financial | HR Specialist, Accountant, Operations Manager, Financial Analyst, Project Manager |
| Professional and related | Junior Data Analyst, SFE Analyst, Software Developer, Paralegal, Medical Coder, Social Worker, Graphic Designer, Registered Nurse, Elementary School Teacher |
| Sales and related | Marketing Specialist, Sales Representative, Retail Salesperson |
| Office and administrative support | Bookkeeping Clerk, Customer Service Representative, Administrative Assistant |
| Service | Home Health Aide, Food Service Worker, Security Guard, Childcare Worker |
| Installation, maintenance, and repair | Electrician, Auto Mechanic |
| Construction, extraction, farming | Construction Laborer, Plumber |
| Transportation and material moving | Heavy Truck Driver, Warehouse Worker |

#### Wage Projections (2025–2030): Three-Scenario Model

Projections use a **linear regression baseline** fit to each occupation's 7 historical wage snapshots, then adjusted by two independent multipliers:

**AI Adjustment** (based on `pct_directive_automation`):

| AI Exposure Tier | Optimistic | Baseline | Pessimistic |
|-----------------|-----------|----------|-------------|
| High (≥60% Directive) | 0.97× | 0.92× | 0.85× |
| Medium (40–60%) | 0.99× | 0.95× | 0.90× |
| Low (<40% Directive) | 1.02× | 1.00× | 0.95× |

**Employment Adjustment** (based on BLS 2024–2034 projected employment change %):

| Employment Trend | Optimistic | Baseline | Pessimistic |
|-----------------|-----------|----------|-------------|
| Growing (≥10%) | 1.03× | 1.01× | 0.99× |
| Stable (0–10%) | 1.01× | 1.00× | 0.98× |
| Declining (<0%) | 0.99× | 0.97× | 0.94× |

The 2024 actual OEWS wage anchors all three projected scenarios, ensuring continuity between the historical and forward-looking lines.

#### Known Data Notes

- **Junior Data Analyst** (SOC `15-2051.01`) and **Project Manager** (SOC `11-9199.01`) are detailed-level codes not in BLS Table 1.2 line items. Proxied to "Data Scientists" (+33.5%) and "Project Management Specialists" (+5.6%) respectively based on BLS keyword search.
- **Home Health Aide** wage ($34,900) and employment growth (+17.0%) patched directly from BLS OEWS 2024 after a SOC code format mismatch in the automated merge.

---

## Setup & Reproduction

### Prerequisites

```bash
pip install requests anthropic pandas scikit-learn openpyxl
```

### API Keys Required

```python
# Prompted at runtime via getpass — never hardcoded
ONET_API_KEY      # Register at https://services.onetcenter.org/
ANTHROPIC_KEY     # https://console.anthropic.com/
BLS_API_KEY       # Register at https://data.bls.gov/registrationEngine/
```

### External Data Files Required

Download and place in the same directory as the notebooks:

| File | Source |
|------|--------|
| `national_M{year}_dl.xlsx` (2015, 2018, 2020–2024) | [BLS OEWS National Data](https://www.bls.gov/oes/tables.htm) |
| `eci-historical-dataset.xlsx` | [BLS ECI Historical Dataset](https://www.bls.gov/ncs/ect/data.htm) |
| `occupation.xlsx` / `Occupation Growth.xlsx` | [BLS Employment Projections Table 1.2](https://www.bls.gov/emp/tables/occupational-projections-and-characteristics.htm) |

### Execution Order

1. Run `Lighthouse_AI Index.ipynb` top-to-bottom (generates all `lighthouse_*.csv` files)
2. Run `Wage Growth.ipynb` top-to-bottom (reads those CSVs, generates trajectory data)
3. Load output CSVs into Power BI

---

## Output Files for Power BI

| File | Chart | Key Fields |
|------|-------|-----------|
| `lighthouse_ai_scores_long.csv` | AI Impact stacked bar | `occupation_name`, `impact_type`, `percentage`, `collar_type` |
| `lighthouse_wage_trajectory.csv` | Wage Trajectory line chart | `occupation_name`, `year`, `wage`, `scenario`, `data_type` |
| `lighthouse_ai_scores_clean.csv` | AI Wage Premium (joined) | `occupation_name`, `pct_directive_automation`, `pct_augmentation`, `median_annual_wage_2024` |

---

## Built By

Pipeline architect and analytics developer: **Puyue Niu**  
Supervisor: **Waldo** | Organization: **JGM Innovation** (501(c)(3) nonprofit, New York NY)
