---
name: kpi-maturity-review
description: "Produce a full KPI maturity review report for an industrial/manufacturing client — diagnostic scoring, per-process analysis, operational indicator assessment, management model, and implementation roadmap. Use this skill whenever asked to review or audit a KPI portfolio, produce a \"revisão de KPIs\", \"maturidade de indicadores\" or \"diagnóstico de indicadores\" report, assess existing indicators against a scorecard or objectives map, propose a KPI management model, or score individual indicators. Also invoke for sub-tasks: scoring an indicator on any of the 8 dimensions, deciding Manter/Refinar/Redesenhar/Substituir, writing a process section table, building a new KPI backlog with MoSCoW prioritisation, or proposing a scorecard or RACI for a client.\n"
---

# KPI Maturity Review

Structured methodology for auditing, diagnosing and redesigning KPI portfolios for industrial clients. Produces a formal report in European Portuguese (PT-PT) following CITEVE's report standard.

## Reference files — load on demand

| File | Load when |
|------|-----------|
| `references/scoring-rubric.md` | Scoring any indicator on the 8 dimensions |
| `references/report-templates.md` | Drafting any section, table, or document block |
| `references/frameworks.md` | Citing or applying methodology (Parmenter, BSC, ISO 22400, DAMA, etc.) |
| `references/indicator-families.md` | Analysing operational production indicators |
| `references/management-model.md` | Writing the management model (scorecard, semáforos, RACI, lifecycle) or roadmap |

---

## 1. Inputs and source materials

Establish before starting what is available. The minimum viable set:
- Objectives map / KPI results table (mapa de objetivos)
- Metric definition files per process (fichas de métricas / Métrica Índice .docx per process)
- Any operational Excel workbooks (production, team tracking, etc.)

Optional but valuable:
- Prior CITEVE audit report (verify against source files — the audit report may contain errors)
- Org chart (for RACI population)
- IT/asset inventory (for transversal governance indicators)
- Industry benchmarks (ISO 22400, APQC, sector data)

**Critical principle**: Always distinguish the source of each finding:
- "Verificado no ficheiro GMP" vs. "Transcrito do mapa de objetivos" vs. "Relatório de auditoria CITEVE (pág. X)"
- Never reference Excel cell addresses, formula syntax, or file implementation in the report body
- The analysis is conceptual and functional — the question is always "does this indicator enable the right decision?" not "is the formula syntactically correct?"

---

## 2. Diagnostic methodology

### 2.1 Eight-dimension maturity scoring

Score each indicator 1–5 on eight dimensions. Load `references/scoring-rubric.md` for anchor definitions with examples.

| # | Dimension | Core question |
|---|-----------|---------------|
| 1 | Alinhamento estratégico | Explicit link to an objective, risk, or priority result? |
| 2 | Utilidade para decisão | Is there a concrete decision this indicator supports? |
| 3 | Clareza da definição | Formula unambiguous, reproducible, coherent units? |
| 4 | Qualidade da meta | Target realistic, demanding, temporally coherent, free of perverse incentives? |
| 5 | Qualidade dos dados | Source official, complete, valid, reconciled, traceable? |
| 6 | Acionabilidade | Can the organisation identify causes and act under its control? |
| 7 | Adequação da frequência | Periodicity compatible with decision speed and process change rate? |
| 8 | Automação | Degree of independence from manual collection or individual spreadsheets? |

Aggregation: (Σ scores / 40) × 100 → maturity index 0–100.
- Process maturity = average of its indicators
- Portfolio maturity = average across all processes
- Always produce a **radar chart data table** per process (8 dimension scores, not only the aggregate)

### 2.2 DAMA data quality sub-dimensions

When scoring dimension 5 (Qualidade dos dados), evaluate against DAMA-DMBOK sub-criteria:

| Sub-criterion | Question |
|---------------|----------|
| Completude | Are all expected values present? No missing results or blank periods? |
| Exatidão | Do values reflect operational reality? No transcription or rounding distortions? |
| Consistência | Consistent across periods and sources? No conflicting values for the same fact? |
| Atualidade | Is data current enough for the decision moment? |
| Validade | Values conform to defined rules, ranges, and units? |
| Unicidade | No unintended duplicates, conflations of different populations, or double-counting? |

State which sub-criteria fail when scoring this dimension below 3.

### 2.3 SMART + Anti-gaming meta-criteria for targets

When scoring dimension 4 (Qualidade da meta), apply explicitly:

| Criterion | Check |
|-----------|-------|
| Specific | Target value is unambiguous |
| Measurable | Calculable from the defined formula without additional assumptions |
| Achievable | Grounded in historical data or a validated benchmark — state which |
| Relevant | Target drives the intended behaviour, not a proxy |
| Time-bound | Valid period defined before measurement starts |
| **Anti-gaming** (Kerr) | Target cannot be improved by selecting it after the result is known, or by reclassifying inputs |

The Anti-gaming criterion is the most common failure in production KPIs (conditional objective switching) and financial KPIs (forecast adjusted post-close). Flag it prominently.

### 2.4 Decision taxonomy (existing indicators)

| Decision | Meaning |
|----------|---------|
| **Manter** | No material change needed |
| **Refinar** | Correct method, needs parameter/scope/aggregation adjustment |
| **Redesenhar** | Structural change to calculation logic required |
| **Substituir** | Does not answer the question it claims to; replace with a different indicator |
| **Harmonizar** | Align with definition used in another process or source |
| **Despromover** | Demote from executive scorecard to process-level panel |
| **Acrescentar** | Add new indicator (for operational sets where data is already collected) |

High-priority count per process = Redesenhar + Substituir.

### 2.5 Operational indicator verdicts (for indicators from production/operational files)

For indicators analysed directly from operational workbooks, assign a **method verdict** separately from the decision. The verdict (is the calculation method right?) and the decision (what to do?) answer different questions.

| Verdict | Colour | Meaning |
|---------|--------|---------|
| Adequado | Dark blue | Method correct and well-parametrised |
| Aceitável | Medium blue | Correct method, minor non-critical caveat |
| Adequado, incompleto | Light blue | Right method, does not cover everything needed |
| Adequado, mal parametrizado | Very light blue | Right method, reference values or constants are off |
| Não é KPI | Grey | Context/input variable, not a performance indicator |
| Inadequado | Orange | Method does not answer the question the indicator claims to answer |

### 2.6 Leading/lagging portfolio balance

Classify each indicator as **leading** (predictive, actionable before the outcome) or **lagging** (measures past outcome). Report the split for the full portfolio and per process.

A portfolio with >70% lagging indicators is structurally reactive — flag this as a transversal risk in chapter 3 with the actual count, not only as narrative. The executive scorecard should explicitly correct this imbalance.

### 2.7 Risk prioritisation matrix

For each high-priority finding (Redesenhar, Substituir, or critical data failure), position it in a 2×2 matrix:
- X-axis: Business impact if not corrected (Baixo / Alto)
- Y-axis: Correction effort (Baixo / Alto)

This matrix is the formal justification for wave assignment in the MoSCoW roadmap. Quick-wins (high impact, low effort) go to Wave 1 regardless of which process they belong to. State this logic explicitly in chapter 4.1.

---

## 3. New KPI proposals

Every proposed new indicator must specify:
- **Type**: Leading or Lagging
- **MoSCoW + Wave**: Must/Should/Could and wave number
- **Initial target**: value + **origin** (benchmark sectorial, historical internal data, CITEVE reference, management consensus — always state which)
- **Justification**: one specific benefit with an explicit causal mechanism ("permitindo X", "evitando Y", "mostrando se Z")
- **Dependency**: source that must exist, owner that must be designated, baseline that must be validated before implementation

Never propose an initial target without stating where it comes from.

---

## 4. Report structure

Load `references/report-templates.md` for exact table column structures, section language, and document control block. The report follows a funnel:

```
Capa
Controlo do Documento
Índice + Índice de Tabelas + Índice de Figuras

1. Sumário Executivo          — numbers first (summary table + two charts), then narrative
   1.1 Recomendações executivas
   1.2 Decisões prioritárias

2. Âmbito e Metodologia       — evaluation criteria + framework references
   2.1 Critérios de avaliação
   2.2 Princípios de desenho
   2.3 Enquadramento metodológico e referências

3. Diagnóstico do Portefólio  — portfolio-level data with charts
   3.1 Distribuição do estado atual
   3.2 Principais riscos de controlo

4. Revisão por Processo       — per-process tables + operational indicator families
   4.1 Plano de intervenção
   4.2–4.N [one section per management process]
       Tabela de diagnóstico dos KPIs atuais
       Indicadores adicionais prioritários
   4.N+1 Indicadores operacionais de produção (if applicable)
       4.N+1.1 Família 1 — [name]
       ...

5. Conclusões Transversais    — ≥3 patterns, each with supporting data
6. Modelo de Gestão           — scorecard, semáforos, RACI, lifecycle
   6.1 Scorecard executivo
   6.2 Modelo de metas e semáforos
   6.3 Cadência de gestão e governança
7. Roadmap de Implementação
   7.1 Priorização MoSCoW e ondas
   7.2 Automatização

8. Conclusão

Anexo A — Backlog completo de novos KPIs
Anexo B — Ficha técnica padrão
Anexo C — Fontes, premissas e limitações
Anexo D — Glossário de acrónimos
```

**Chapters 1, 3, and 7** reference the same action plan at three levels of detail:
- Executive decisions (ch. 1.2)
- Consolidated process view with MoSCoW (ch. 4.1)
- Operational calendar with phases (ch. 7.1)

**Chapter 5** must have data behind each pattern. Do not state a cross-cutting issue without a count or percentage. Minimum required: portfolio leading/lagging ratio, number of misaligned periodic/annual targets, number of indicators with data quality failures.

**Chapter 4 tables** use these four columns for management KPIs:
`KPI atual | Decisão | Problema principal | Recomendação`

**Proposed indicators tables** use:
`KPI proposto | Prioridade / onda | Meta inicial | Justificação`

---

## 5. Output language and format

All report content is in **European Portuguese (PT-PT)**, CITEVE formal register.

Terminology:
- "portefólio" not "portfolio"
- "indicador" not "métrica" (unless referencing source file names)
- "ficha técnica" for KPI data sheets
- "onda" for implementation waves
- "veredicto" for method verdict (operational indicators only)
- "decisão" for the action recommendation

Tables are the primary delivery format for diagnostic content. Prose accompanies and contextualises charts and figures; it does not replace tables.

Figures and tables are numbered in separate sequences. Each chart must have an accompanying data table.

Document control block at top of each revision: título, versão, data, âmbito (number and type of KPIs covered), fontes principais, limitação principal.
