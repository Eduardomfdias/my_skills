# Operational Indicator Families — Production KPI Analysis

Use this file when analysing indicators from operational production workbooks (e.g., Produção_FDG.xlsm or equivalent).

**Core principle**: the analysis is always conceptual. Never reference cell addresses, sheet names, formula syntax, or file implementation details in the report. Translate findings to the question "does this indicator enable the right management decision?"

---

## Standard production indicator families

Structure the operational analysis into families, not by Excel file or sheet. Each family has a defined purpose, typical leading/lagging classification, and known design risks.

---

### Family 1 — Produção Quantitativa (Output Volume)

**Purpose**: measure actual output volume against target or capacity.

**Typical indicators**:
- Produção realizada (kg, unidades)
- Produção convertida (normalised, e.g., kg at reference yarn count Nm)
- Taxa de realização do plano de produção (actual/plan %)

**Type**: Lagging (all measure past output)

**Design risks**:
- Single reference title for normalisation (e.g., single Nm value for entire section): distorts when actual yarn count spread is wide. Correct approach: weighted Nm average based on actual mix.
- Efficiency coefficient embedded in the target: reported "rendimento" compares actual against a discounted target, not true capacity. This makes 88% reported rendimento correspond to 70% true utilisation.
- Fixed-value targets (Preparação type): may reflect a historical artifact rather than a capacity-derived formula. Requires client confirmation.

**ISO 22400 link**: OEE Performance component.

---

### Family 2 — Rendimento / Eficiência (Productivity Rate)

**Purpose**: measure productive output per unit of input (time, spindles, labour).

**Typical indicators**:
- Rendimento por posto / por secção (%)
- Produção por horas diretas (kg/h)
- Produção por fuso (g/fuso/h)

**Type**: Leading (when measured at shift/daily level) or Lagging (when monthly)

**Design risks**:
- Efficiency coefficient: if the target already incorporates a discount factor (e.g., 80% of nominal capacity), the indicator does not measure true utilisation. Document the coefficient and its origin.
- Manual adjustment factors without documented policy: pre-filled values for future periods indicate a copy/default rather than real calculation.
- Standard times: if standards date from >5 years ago and machines or processes have changed, productivity targets are unreliable benchmarks.

---

### Family 3 — Qualidade (Quality Indicators)

**Purpose**: measure conformance to specification and defect/rework rates.

**Typical indicators**:
- Taxa de defeitos (%)
- Taxa de retrabalho (%)
- Índice de fio grosso / fio fino (thick/thin yarn defects)
- Reclamações de cliente por produção (ppm)

**Type**: Lagging (all measure past quality outcomes)

**Design risks**:
- Denominator definition: is total production the denominator, or only inspected production? If not all production is inspected, the indicator underestimates the defect rate.
- Classification consistency: same defect classified differently across shifts or sections produces inconsistent trends.
- Absence of a leading quality indicator: all quality indicators measuring past outcome with no in-process signal (e.g., machine parameter drift before defects appear) is a portfolio gap.

**ISO 22400 link**: OEE Quality component.

---

### Family 4 — Disponibilidade / OEE (Availability and Overall Equipment Effectiveness)

**Purpose**: measure productive use of machine capacity.

**Typical indicators**:
- Disponibilidade dos equipamentos (%)
- OEE por secção ou por equipamento
- Tempo de paragem não planeada (h ou %)
- Taxa de avarias (número ou %)

**Type**: Lagging at daily/weekly level; Leading at real-time level

**Design risks**:
- Planned downtime exclusion: if planned stops (cleaning, changeovers) are excluded from the availability denominator, the indicator flatters actual availability.
- Granularity: if OEE is only calculated monthly per section rather than per machine, it is too aggregated to drive corrective action.
- Missing MTBF/MTTR: availability without failure frequency and repair time data cannot support maintenance planning decisions.

**ISO 22400 link**: OEE Availability component; MTBF; MTTR.

---

### Family 5 — Equipas / Recursos Humanos (Team and Workforce Indicators)

**Purpose**: measure workforce deployment, polyvalence, and team operational efficiency.

**Typical indicators**:
- Taxa de polivalência (polyvalence rate)
- Absentismo (%)
- Horas diretas / horas totais (direct labour ratio)
- Número de mudanças de partida (setup changes)

**Type**: Mixed (absentismo = lagging; polivalência trend = leading for flexibility)

**Design risks**:
- ×100 factor consistency: ensure percentage calculations are consistently scaled.
- Scope of "equipa" definition: if the workforce denominator changes (temporary workers in/out), the trend is not comparable across periods.
- Mudanças de partida as a context variable: setup change count affects productivity targets; it is a context variable, not a performance indicator by itself. Should not appear in an executive scorecard.

---

### Family 6 — Guarnição / Manutenção (Maintenance and Cleaning)

**Purpose**: measure maintenance compliance and cleaning coverage.

**Typical indicators**:
- Taxa de cumprimento do plano de guarnição (%)
- Cobertura de limpeza por secção (%)
- Limpezas realizadas vs. previstas

**Type**: Leading (compliance with maintenance plan predicts future availability)

**Design risks**:
- Compliance vs. effectiveness: 100% cleaning plan compliance does not necessarily mean machines are operational. The indicator measures activity, not outcome. Needs a paired outcome indicator (avarias após guarnição, tempo até próxima avaria).
- Scope: if the plan itself is set below what is technically required, compliance with the plan is a misleading signal.

---

## Indicator verdict assignment guide

When assigning a method verdict to an operational indicator, use this decision flow:

1. **Is it measuring what it claims to measure?** If the formula/method does not produce the answer the indicator name implies → **Inadequado**
2. **Is the method correct but the parameters are wrong?** (wrong reference Nm, outdated standard times, wrong efficiency coefficient) → **Adequado, mal parametrizado**
3. **Is the method correct and parametrised but missing scope?** (does not cover all relevant machines, sections, or periods) → **Adequado, incompleto**
4. **Is it a context variable, not a performance indicator?** (input count, denominator used elsewhere, adjustment factor) → **Não é KPI**
5. **Is the method correct with a minor non-critical caveat?** → **Aceitável**
6. **Is the method correct and well-parametrised?** → **Adequado**

---

## Cross-section analysis checklist

When analysing a multi-section production system (e.g., Preparação → CAF → Bobinagem → Retorção), always check:

- Are targets derived consistently across sections (same formula type, or intentional difference with documented reason)?
- Is sequential dependency captured? (output of Preparação = input to CAF; does a production shortfall in Preparação propagate to CAF targets?)
- Are efficiency coefficients the same across sections? If different, is the difference explained?
- Is there a leading indicator from upstream section that predicts downstream constraints?
- Are lagging quality indicators from a downstream section traceable to an upstream cause?
