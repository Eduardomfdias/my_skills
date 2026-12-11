# Methodological Frameworks Reference

Use this file to: cite a framework, apply its criteria, explain it to a client, or calibrate scores against external benchmarks.

---

## Parmenter (2015) — KPI Typology

| Type | Acronym | Nature | Typical question |
|------|---------|--------|-----------------|
| Key Result Indicator | KRI | Outcome summary; lagging | "How did we do overall?" |
| Performance Indicator | PI | Process monitoring; mixed | "What are we doing?" |
| Key Performance Indicator | KPI | Critical driver; leading | "What do we need to do more of?" |
| Result Indicator | RI | Outcome detail; lagging | "What did we produce?" |

**In practice**: most client "KPIs" are actually KRIs or RIs. This is the most common finding in a maturity review — document it explicitly when the portfolio has <20% true KPIs (leading, actionable, tied to one responsible owner, with fast feedback).

**The 10/80/10 rule** (Parmenter): ~10 KRIs, ~80 PIs/RIs, ~10 KPIs. Use this as a reference when the portfolio has 30+ indicators with all labelled "KPI".

---

## Balanced Scorecard — Kaplan & Norton

Four perspectives for classifying indicators in the executive scorecard:

| Perspective | Core question | Typical indicators |
|-------------|--------------|-------------------|
| Financeira | How do shareholders see us? | EBITDA, faturação, margem, ROI |
| Clientes | How do customers see us? | Satisfação, reclamações, prazo de entrega, qualidade entregue |
| Processos Internos | What must we excel at? | OEE, taxa de defeitos, tempo de ciclo, fornecedor de matéria-prima |
| Aprendizagem e Crescimento | Can we continue to improve? | Polivalência, absentismo, investimento em formação, inovação |

When building the executive scorecard (chapter 6.1), select indicators that cover all four perspectives. A scorecard where all indicators are Financeira is a KRI list, not a BSC.

---

## ISO 22400 — KPIs for Manufacturing Operations Management

Relevant for any industrial/production client. Use for benchmark values and formula standardisation.

| ISO 22400 indicator | Canonical formula | Typical target range |
|--------------------|------------------|---------------------|
| Overall Equipment Effectiveness (OEE) | Disponibilidade × Desempenho × Qualidade | 60–85% (world-class: >85%) |
| Availability | Planned time − downtime / Planned time | >90% world-class |
| Performance | Actual output / Theoretical output (at actual speed) | >95% world-class |
| Quality rate | Good units / Total units produced | >99% in fine spinning |
| Setup time ratio | Setup time / (Setup + Run time) | <5% for high-volume spinning |
| Mean time between failures (MTBF) | Total run time / Number of failures | Context-dependent |
| Mean time to repair (MTTR) | Total downtime / Number of repairs | Context-dependent |

**Textile-specific context**: for a spinning factory, OEE below 60% is common if the efficiency coefficient embeds a production standard below true capacity. Verify whether the "rendimento" in client reports is OEE-compatible or a discounted variant.

**How to use**: when a client indicator is a structural equivalent of an ISO 22400 indicator, cite the ISO definition as the benchmark. This adds credibility and allows future benchmarking against industry data.

---

## DAMA-DMBOK — Data Quality Dimensions

Six dimensions for evaluating data quality (D5 — Qualidade dos dados):

| Dimension | Definition | Failure examples |
|-----------|-----------|-----------------|
| Completude | All expected values present | Missing results for certain weeks, blank production sections |
| Exatidão | Values match the real-world state they represent | Productivity calculated on incorrect standard times; ×100 factor inconsistently applied |
| Consistência | No contradictory values across sources or periods | Same KPI with different values in different worksheets |
| Atualidade | Data available when needed for the decision | Monthly closing 3 weeks after month-end |
| Validade | Values conform to defined domain and business rules | Negative inventory levels; percentages >100 with no valid explanation |
| Unicidade | No unintended duplicates or conflations | Same machine counted in two sections; worker counted twice after team transfer |

**Scoring guidance**: each sub-dimension failure reduces D5 score by approximately 0.5–1 point depending on severity and frequency.

---

## Kerr (1975) — "On the Folly of Rewarding A, While Hoping for B"

The anti-gaming criterion: an indicator creates a perverse incentive when it can be improved by actions that do not contribute to the underlying objective.

**Pattern library for industrial KPIs**:

| Pattern | Description | Example |
|---------|-------------|---------|
| Objective switching | Objective can be chosen after result is known | GP: Preparação objective selectable in output sheet after period ends |
| Discounted baseline | Target set against an artificially reduced capacity, making it easy to "achieve" | 80% efficiency coefficient embedding a productivity discount |
| Post-hoc adjustment | Manual factor applied without documented policy | Adjustment factor pre-filled for future months with no data |
| Denominator manipulation | Denominator excludes unfavourable periods or cases | Quality rate excluding rework or returned items |
| Leading metric hijacking | Organisation improves the metric proxy without improving the underlying outcome | Cleaning hours on KPI; machines cleaned but not fully operational |

**How to cite**: "Este indicador apresenta risco de incentivo perverso (Kerr, 1975): [describe the specific mechanism]."

---

## MoSCoW — Prioritisation

| Level | Meaning for KPI implementation |
|-------|-------------------------------|
| Must have | Critical gap; absence prevents basic management decisions; implement in Wave 1 |
| Should have | Important but not blocking; significant improvement; Wave 1 or 2 |
| Could have | Valuable but optional; Wave 2 or 3 |
| Won't have (this cycle) | Out of scope for current implementation horizon; document for future |

Assignment criteria (apply in order):
1. Does absence of this indicator create a blind spot in a critical decision? → Must
2. Does this indicator significantly improve an existing weak signal? → Should
3. Does this indicator add depth or context without changing decisions? → Could

---

## APQC Process Classification Framework — KPI Lifecycle

Five stages for managing an individual KPI:

| Stage | Actions |
|-------|---------|
| 1. Define | Agree formula, owner, source, target, periodicity |
| 2. Collect | Establish data feed; test for DAMA completeness and accuracy |
| 3. Report | Format, frequency, audience, escalation trigger |
| 4. Analyse | Trend, root cause, benchmark comparison |
| 5. Act | Decision protocol; corrective action ownership; close-loop confirmation |

Use this lifecycle when assessing whether an indicator is truly operational (all 5 stages active) vs. nominal (stages 1–3 done, 4–5 absent). An indicator at stage 3 only contributes nothing to management decisions.

---

## Performance Prism — Stakeholder Satisfaction & Contribution

Use when the client wants to extend beyond BSC to cover non-shareholder stakeholders (employees, suppliers, regulators, communities):

Five facets: Stakeholder Satisfaction → Strategies → Processes → Capabilities → Stakeholder Contribution

For manufacturing clients: relevant primarily for the Processos and Capabilities facets. Useful when the review identifies gaps in supplier quality indicators (supply chain visibility) or workforce capability indicators (polivalência, formação).
