# Scoring Rubric — 8 Dimensions of KPI Maturity

Score each dimension 1–5. Use the anchors and examples to assign a score; half-scores are not used.

---

## D1 — Alinhamento estratégico

| Score | Anchor |
|-------|--------|
| 1 | No documented link to any objective or strategic priority |
| 2 | Implied link but not formalised; process owner cannot trace it |
| 3 | Linked to a process objective but not to a company-level strategic pillar |
| 4 | Explicit link to both a process objective and a company-level priority result |
| 5 | Contributes to a strategic cascade with documented weight (BSC perspective, OKR tree, etc.) |

**Examples**:
- "Taxa de reclamações de clientes" linked to "Satisfação do cliente" in the objectives map → score 4
- "Volume de faturação GA" with no entry in the objectives map → score 1

---

## D2 — Utilidade para decisão

| Score | Anchor |
|-------|--------|
| 1 | Cannot identify a specific decision this indicator supports |
| 2 | Decision context exists but is too vague ("to monitor performance") |
| 3 | Supports one clear decision in routine management; not used in any structured review |
| 4 | Drives a specific decision in a regular management review (monthly/quarterly) |
| 5 | Actionable at multiple levels (operational, tactical, strategic) with documented response protocols |

**Note**: An indicator that primarily describes past performance without informing a forward-looking choice scores ≤ 2 even if technically well-defined.

---

## D3 — Clareza da definição

| Score | Anchor |
|-------|--------|
| 1 | Formula missing, ambiguous, or contradicted by the calculation observed |
| 2 | Formula exists but has ambiguous terms, undefined scope, or inconsistent units |
| 3 | Formula well-defined and reproducible; units coherent; but not validated against source |
| 4 | Formula validated against source documents; one analyst can reproduce the result independently |
| 5 | Formula in a formal ficha técnica; uniquely named; reproducible in a different system |

**Red flags**: indicators sharing a name with different formulas (score 1 for both); unit inconsistency (d vs. %, days vs. %), or formula that changes meaning depending on interpretation.

---

## D4 — Qualidade da meta

Apply SMART + Anti-gaming criteria (see SKILL.md §2.3). Deduct one point for each failing criterion.

| Score | Anchor |
|-------|--------|
| 1 | No target defined, or target is a round number with no stated origin |
| 2 | Target exists but fails ≥3 SMART criteria or has a documented gaming risk |
| 3 | Target partially grounded; fails 1–2 SMART criteria; no gaming risk identified |
| 4 | SMART-compliant target with stated origin (benchmark or historical); no gaming risk |
| 5 | Validated target, updated periodically, stated origin, time-bound, anti-gaming control in place |

**Anti-gaming patterns to always check**:
- Objective selectable after result is known (GP Preparação/Bobinagem)
- Manual adjustment factor applied without documented policy
- Pre-filled future values without real data
- Target range inverted (lower = better but target set as minimum)

---

## D5 — Qualidade dos dados

Use DAMA sub-dimensions (see SKILL.md §2.2). Each failing sub-dimension reduces score by 0.5–1.

| Score | Anchor |
|-------|--------|
| 1 | Source unofficial, unreconciled, or unavailable; major completeness gaps |
| 2 | Source documented but has significant accuracy or consistency failures |
| 3 | Data generally reliable; 1–2 sub-dimensions with minor failures |
| 4 | All 6 DAMA sub-dimensions pass; source is an official system of record |
| 5 | Automated extraction from validated system; reconciliation audit trail exists |

**Examples**:
- Indicator relying on data from a single operator's manually updated Excel → max score 2 regardless of accuracy
- Indicator with a ×100 factor inconsistently applied in some periods → Exatidão failure → score ≤ 3

---

## D6 — Acionabilidade

| Score | Anchor |
|-------|--------|
| 1 | Outcome fully outside organisational control (macro, regulatory, etc.) |
| 2 | Organisation influences but does not control the outcome; no response protocol |
| 3 | Organisation controls the main lever; response is reactive (wait for alarm) |
| 4 | Response protocol exists; accountable owner defined; corrective timeline documented |
| 5 | Real-time or near-real-time feedback; predictive alert; root-cause decomposition available |

---

## D7 — Adequação da frequência

| Score | Anchor |
|-------|--------|
| 1 | Annual only; process changes are daily or weekly |
| 2 | Quarterly; relevant decisions occur monthly |
| 3 | Monthly; aligned with management review cadence |
| 4 | Weekly or daily; matches operational management rhythm |
| 5 | Frequency dynamically adjusted per decision context; intraday available for operational indicators |

**Note**: A lagging indicator with annual frequency on a fast-changing production process is nearly always a 1 on this dimension.

---

## D8 — Automação

| Score | Anchor |
|-------|--------|
| 1 | Fully manual: one person transcribes from paper or verbal report |
| 2 | Semi-manual: structured Excel but requires manual aggregation or cell editing |
| 3 | Partially automated: source data automatic but final calculation or presentation is manual |
| 4 | Automated extraction and calculation; human validates before publishing |
| 5 | End-to-end automated pipeline; self-refreshing dashboard; audit trail persisted automatically |

---

## Aggregate score interpretation

| Range | Label | Interpretation |
|-------|-------|---------------|
| 80–100 | Avançado | Mature portfolio; focus on maintenance and optimisation |
| 60–79 | Em desenvolvimento | Significant gaps in 2–3 dimensions; structured intervention required |
| 40–59 | Inicial | Foundational weaknesses across multiple dimensions |
| <40 | Embrionário | Systemic redesign required; prioritise data infrastructure and definitions |

---

## Radar chart data format

For each process, produce a table like this (copy into report as figure data):

| Dimensão | Score |
|----------|-------|
| Alinhamento estratégico | X |
| Utilidade para decisão | X |
| Clareza da definição | X |
| Qualidade da meta | X |
| Qualidade dos dados | X |
| Acionabilidade | X |
| Adequação da frequência | X |
| Automação | X |
| **Índice de maturidade** | **(Σ/40)×100** |
