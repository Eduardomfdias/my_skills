# Management Model Reference

Use this file when writing chapter 6 (Modelo de Gestão) or chapter 7 (Roadmap), or when advising on governance, review cadence, or automation.

---

## 6.1 Executive scorecard — design principles

The scorecard is not a list of all KPIs. It is a curated set of ≤12 indicators selected so that:
- Every BSC perspective has at least one indicator
- At least 30% of indicators are leading (predictive)
- Every indicator has a named Aprovador (the person who presents it in the management review)
- No indicator appears without a target and a traffic-light rule

**Selection criteria** (apply in order, take highest-scoring indicators per perspective):
1. D1 score ≥ 4 (explicit strategic link)
2. D2 score ≥ 4 (drives a specific decision in a regular review)
3. D6 score ≥ 3 (organisation can act on it)
4. Prefer leading over lagging when choosing between two indicators of equal maturity

**Correcting a lagging-heavy portfolio**: if the existing portfolio has >70% lagging indicators, the scorecard must explicitly introduce leading indicators even if they are not yet fully operational. Mark them as "Em desenvolvimento" with a target implementation wave.

**Scorecard table format**:

| Perspetiva BSC | KPI | Tipo | Periodicidade | Responsável (A) | Meta | Verde | Amarelo | Vermelho |
|----------------|-----|------|--------------|-----------------|------|-------|---------|---------|
| Financeira | … | Lagging | Mensal | … | … | ≥X | X−Y | <Y |

---

## 6.2 Traffic light (semáforos) — design guide

**Standard three-band definition**:
- Verde: result meets or exceeds target (≥ meta for "higher is better", ≤ meta for "lower is better")
- Amarelo: result within tolerance band of target (typically ±5–10% depending on process variance)
- Vermelho: result outside tolerance band

**Tolerance band sources** (prefer in this order):
1. Historical variance (standard deviation of the last 12–24 months): band = target ± 1σ
2. Industry benchmark range (ISO 22400 typical operating range)
3. Management consensus (acceptable short-term deviation before intervention)

**Common errors to correct**:
- Point targets without tolerance bands: any result not exactly on target is "red" — not useful
- Inverted bands: for indicators where lower is better (cost, defects, absentismo), the green/red direction must be explicitly stated
- Same band applied to all indicators: process variance differs; one size does not fit all

---

## 6.3 Management cadence and governance

### Review pyramid

| Level | Frequency | Indicators | Audience | Format |
|-------|-----------|-----------|---------|--------|
| Operacional | Diário / Semanal | Production, quality, availability | Section supervisor | Shift board / daily huddle |
| Tático | Mensal | Process KPIs (all sections) | Process owners + middle management | Monthly review meeting |
| Estratégico | Trimestral / Semestral | Executive scorecard KPIs | Top management + board | Formal steering |
| Revisão anual | Anual | Full portfolio + targets | Management + CITEVE (if applicable) | Strategic review |

### RACI design guide

**R — Responsible (Responsável pelo cálculo)**: the person who collects data and produces the indicator value. Usually operational (section supervisor, analyst).

**A — Accountable (Aprovador)**: the person who validates and publishes the result. Must be in a position to accept accountability for the number. Typically process owner or department head.

**C — Consulted (Consultado)**: provides input data. Examples: ERP system administrator, IT, logistics team.

**I — Informed (Informado)**: receives the result. May not need to act, but needs to know.

**One R per KPI, one A per KPI**: multiple R or A creates ambiguity. If two people are responsible, assign the primary R and make the second a C.

**RACI table format**:

| KPI | R | A | C | I | Periodicidade |
|-----|---|---|---|---|--------------|
| … | [name / role] | [name / role] | [name / role] | [name / role] | … |

---

## 6.4 KPI lifecycle governance (APQC-based)

### Lifecycle stages

Each indicator should be at one of these stages:
1. **Definido**: formula, owner, source, target documented; not yet collecting
2. **Em recolha**: data collection started; quality not yet validated
3. **Operacional**: all DAMA sub-dimensions pass; included in review cadence
4. **Em revisão**: target or formula under reassessment (annual cycle)
5. **Despromovido / Arquivado**: removed from active scorecard; retained for historical reference

### Target review cycle

Targets must be reviewed at a defined frequency:
- Operational indicators: annually (aligned with budget cycle)
- Strategic KPIs: annually + ad hoc when market conditions change materially
- New indicators: quarterly for the first year (baseline establishment period)

**Document the review**: each target update should record the old value, new value, and justification (benchmark change, performance data, strategic shift).

---

## 7.1 MoSCoW waves — implementation planning

### Wave definition

| Wave | Horizon | Priority | Effort | Dependency |
|------|---------|----------|--------|------------|
| Onda 1 | 0–6 months | Must | Low to medium | None; or only internal data |
| Onda 2 | 6–12 months | Must (high effort) + Should | Medium to high | May require IT integration or new data source |
| Onda 3 | 12–24 months | Should (lower impact) + Could | High | May require new infrastructure or third-party data |

### Assignment rules

A "Must" indicator goes to Onda 1 unless it has a high-effort dependency that cannot be resolved in 6 months, in which case it goes to Onda 2 with the dependency documented.

State the wave assignment logic explicitly in the report: "Os indicadores Must com esforço de implementação baixo ou médio integram a Onda 1, independentemente do processo a que pertencem. Os Must com dependências de integração de dados transitam para a Onda 2."

### Intervention plan table (chapter 4.1)

| Ação | Processo | KPI | Prioridade | Onda | Esforço estimado | Dependências |
|------|---------|-----|-----------|------|-----------------|--------------|

Effort scale: Baixo (< 1 semana analista), Médio (1 semana – 1 mês), Alto (> 1 mês ou integração IT)

---

## 7.2 Automation roadmap

### Automation maturity levels (D8 anchors)

| Level | Description | Path to next level |
|-------|-------------|-------------------|
| 1 | Manual transcription from paper/verbal | Structured Excel template with defined input fields |
| 2 | Structured Excel, manual aggregation | Excel with auto-aggregation formulas; defined source sheet |
| 3 | Partial automation; final step manual | Script or connector to source system; automated refresh |
| 4 | Automated calculation, human validates | Scheduled refresh + automated alert on anomaly |
| 5 | End-to-end pipeline, self-refreshing | Dashboard with live source connection + anomaly detection |

### Automation roadmap table

| Indicador / família | Estado atual (D8) | Estado alvo | Fonte proposta | Tipo de integração | Onda |
|--------------------|------------------|------------|----------------|-------------------|------|

Integration types:
- **Manual template**: redesign of the manual input form to reduce transcription errors
- **Excel connector**: Power Query or similar to pull from a source file
- **ERP extraction**: direct query or export from production MES/ERP
- **API/webhook**: real-time or near-real-time feed from machine or sensor

---

## Common governance failure modes

Document these when found; they should appear in chapter 5 (Conclusões Transversais):

| Failure mode | Symptom | Consequence |
|-------------|---------|------------|
| Indicator without owner | No A defined in RACI; result not presented in any review | Indicator exists on paper only |
| Target without review cycle | Same target for 5+ years; no basis for the value | Gaming risk; target no longer demanding or realistic |
| Review cadence mismatch | Monthly KPI in a quarterly review | Indicator is always stale by the time it is discussed |
| Missing response protocol | Indicator goes red; no documented action | KPIs inform but do not drive decisions |
| All lagging, no leading | Portfolio only measures past outcomes | No early warning; organisation is always reactive |
