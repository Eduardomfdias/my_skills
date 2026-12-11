---
name: "kpi-proposed"
description: "Produce a KPI proposal report for an industrial/manufacturing client implementing a new ERP or MES — where no KPIs exist yet. Use when conducting functional area interviews, eliciting KPIs from scratch, proposing a KPI portfolio aligned with ERP modules, building a BSC scorecard, or producing a 'proposta de indicadores', 'levantamento de KPIs', 'definição de indicadores' report. Also invoke for sub-tasks: drafting interview questions per area, structuring a KPI backlog from interview notes, identifying data requirements per KPI, writing the management model (scorecard, semáforos, RACI), or producing MoSCoW waves for a greenfield KPI portfolio."
---

# KPI Proposed — Proposta de Indicadores de Desempenho

Methodology for eliciting, proposing, and structuring a KPI portfolio for a client with no existing indicators, in the context of an ERP or MES implementation. The output is a formal management control system built on BSC leve (permanent monitoring panel) + quarterly OKRs (improvement engine), producing a report in European Portuguese (PT-PT) following CITEVE's report standard.

**Critical distinction from `kpi-maturity-review`**: this skill starts from zero — there are no KPIs to audit or score. The work is to discover what matters, propose indicators, and identify what data the new system must capture. The scoring rubric, Manter/Redesenhar decisions, and method verdicts of the maturity skill do not apply here.

---

## 0. Strategic framework — BSC leve + OKR trimestrais

This skill produces more than a KPI backlog. The deliverable is a full management control architecture ready to operate from day one.

### 0.1 Seven-phase implementation plan

| Fase | Questão central | Ferramentas | Duração típica |
|---|---|---|---|
| **0. Arranque e diagnóstico** | Onde estamos? | Carta de projeto, DMA, Diagnóstico CG, Mapa de sistemas, Entrevistas | Semanas 1–3 |
| **1. Análise estratégica** | O que nos rodeia e o que temos? | PESTEL, Porter, Cadeia de Valor, Pareto, SWOT | Semanas 3–6 |
| **2. Formulação estratégica** | Para onde queremos ir? | TOWS, BMC, Missão/Visão/FCS | Semanas 6–8 |
| **3. Objetivos e indicadores** | Como sabemos se estamos a chegar lá? | Mapa Estratégico, Seleção KPI, Fichas, BSC | Semanas 8–11 |
| **4. Prioridades e ação** | O que fazemos primeiro? | Impacto/esforço, OKR, 5W2H | Semanas 11–13 |
| **5. Rotinas de controlo** | Como acompanhamos? | Reunião mensal, semáforos, ciclo MPRA | Semana 13+ |
| **6. Integração digital** | Como automatizamos? | Requisitos ERP/MES, dashboard BI, DMA T1 | Com ERP/MES |

This skill produces the Phase 3–5 report. Phases 0–2 must be complete (or at minimum initiated) before KPI proposals are final. If Phase 0 hasn't happened, mark all targets as provisional and flag them.

### 0.2 Output architecture: BSC leve + OKR trimestrais

| Componente | Função | Cadência | Ligação |
|---|---|---|---|
| **BSC leve** | Painel permanente de monitorização — "como estamos?" | Revisão mensal (60–90 min) | KPIs no vermelho disparam tópicos OKR |
| **OKR trimestrais** | Motor de melhoria — "o que vamos mudar este trimestre?" | Check-in semanal 15 min + retrospetiva trimestral | Resultados-chave (KRs) movem KPIs do BSC |

### 0.3 Four BSC perspectives for ITV PME

| Perspetiva | Questão chave | Foco típico ITV seamless |
|---|---|---|
| **Financeira** | Como criamos valor económico? | Margem bruta, EBITDA, custo de transformação, concentração de clientes |
| **Clientes** | Como nos veem as marcas-cliente? | OTIF, reclamações, lead time de amostras, conversão de amostras |
| **Processos Internos** | Em que processos temos de ser excelentes? | OEE, segundas escolhas, desperdício de fio, lead time de produção |
| **Capacidade Organizacional** | Que competências, sistemas e cultura precisamos? | Polivalência, absentismo, cobertura digital, DMA score |

Note: the fourth perspective is **Capacidade Organizacional** (not "Aprendizagem e Crescimento") — this label is better calibrated for SMEs with no prior management culture and an ongoing ERP/MES implementation.

### 0.4 Seven design principles (never violate)

1. **Estratégia antes de KPIs** — if Phases 1–2 are not complete, mark all proposals as provisional and flag explicitly
2. **Simplicidade primeiro** — start with 8–10 KPIs calculable today; grow to 12–15 with ERP/MES
3. **Usar o que existe** — start with available data, even imperfect; perfect data is never the prerequisite
4. **Um dono por KPI** — R (calculates) and A (validates) named, no shared ownership
5. **Aprender, não culpar** — KPIs for decisions, not performance evaluation; no link to remuneration in year 1
6. **Ritmo e repetição** — value built by consistent monthly measurement, not by sophistication
7. **Baselines antes de metas** — first 2–3 months measurement only; targets after knowing the baseline

---

## 1. What to gather before starting

Minimum viable inputs:
- Org chart (who does what across all areas)
- Notes from interviews with each area (even rough)

**Phase 0 inputs** (from toolkit — DMA + Diagnóstico CG):
- DMA T0 scores (CE/JRC, 6 dimensions, 0–100) — reveals digital baseline per area
- Diagnóstico CG scores (18 questions, 6 areas, 1–5 scale) — reveals management culture baseline
- Mapa de sistemas (what systems exist, what data they hold, quality, overlap, go-live fate)
- Entrevistas notes per area (pain points, what data is tracked informally)

**Phases 1–2 inputs** (required before final KPI proposals):
- SWOT validated by management
- FCS — Fatores Críticos de Sucesso (3–5 items; these anchor the BSC map)
- Strategic themes derived from TOWS (usually 3–4 themes that group the KPIs)

Optional but valuable:
- ERP/MES functional requirements document or RFI (shows which modules are planned)
- Business process diagram or BPMN

**Key principle**: every KPI proposed must connect to a decision someone actually makes. The interview question that unlocks this is always: *"If you had this number available every Monday morning, what would you do differently?"* If no one can answer concretely, the indicator is dropped.

**Desenhar antes de parametrizar**: KPI definitions are the data requirements document for the ERP/MES. Every KPI's "Dados necessários" field tells the ERP/MES configurator what the system must capture. This work must precede go-live configuration, not follow it.

---

## 2. Elicitation methodology

Three complementary approaches — apply in sequence per area:

### 2.1 Pain-to-Indicator — from interview pain points

Start with what went wrong. For each concrete problem the interviewee describes (a surprise delay, a lost order, a stock shortage, a defect found too late), work backwards:
- What would have warned you before it happened?
- What number, if visible a week earlier, would have let you act?

That answer is the leading indicator. Record: the pain point, the missed warning, and the proposed indicator. This ensures every KPI has a real story behind it and is easy to justify to the company.

### 2.2 Decision-First (Parmenter)

For every indicator proposed, apply one mandatory filter: **"What specific decision does this number support?"** — who decides, what they decide, how often. If no one can answer concretely, the indicator is dropped or demoted to a secondary operational panel.

This prevents building a portfolio that informs but never drives action. For SMEs with limited management bandwidth, this filter is especially important: every indicator on the scorecard must earn its place by owning a decision.

### 2.3 GQM (Goal-Question-Metric)

After interviews, use GQM to structure and validate proposals:
1. **Goal**: what does the area want to achieve? (e.g. "cumprir prazos de entrega ao cliente")
2. **Question**: what do we need to know to assess progress? (e.g. "que percentagem de encomendas sai na data prometida?")
3. **Metric**: what do we measure to answer that question? (e.g. "taxa de entregas no prazo = OFs expedidas na data / OFs expedidas total")

GQM ensures the indicator is traceable to an objective. If you can't complete the three levels cleanly, the indicator is probably ambiguous.

### 2.4 BSC as organizing structure

After proposing all indicators via Pain-to-Indicator, Decision-First, and GQM, assign each to one of the four BSC perspectives. This is the organizing structure for the final portfolio — not just a coverage check.

**Balance target per perspective**:
- Each perspective must have at least 2 KPIs in the nucleus BSC leve
- No perspective should exceed 40% of the total portfolio
- For ITV PME, Processos Internos and Clientes typically attract the most proposals — apply Decision-First most rigorously there
- Use the BSC map (mapa estratégico) to show causal chains: Capacidade → Processos → Clientes → Financeira

---

## 3. KPI proposal rules

Every proposed indicator must specify:
- **Perspetiva BSC**: Financeira / Clientes / Processos Internos / Capacidade Organizacional
- **Tipo**: Leading (preditivo, anterior ao outcome) ou Lagging (mede resultado passado)
- **Fórmula proposta**: numerador / denominador, unidade, período
- **Meta inicial**: value + **origin** — benchmark setorial, dados históricos internos, consenso de gestão. Never propose a target without stating its origin. For companies with no history, "consenso de gestão" is valid — state it explicitly and flag for revision after 6 months of data.
- **Dados necessários**: what data points must exist for this KPI to be calculable. System-agnostic: describes what any system must capture, not which module does it.
- **Disponível hoje?**: Sim / Parcial / Não — whether the data already exists in current systems (Access, Excel, paper)
- **MoSCoW + Onda**: Must/Should/Could and wave number. A KPI whose data is not yet available is never Onda 1 regardless of priority.
- **Justificação**: one specific benefit with an explicit causal mechanism ("permitindo X", "evitando Y", "sinalizando quando Z")
- **Responsável (R)**: who collects and calculates
- **Aprovador (A)**: who validates and publishes

**Leading/lagging balance**: do not exceed 70% lagging indicators. For a company starting from zero, leading indicators are especially valuable — they create early warning signals the company never had. Target ≥35% leading across the full portfolio.

**Minimum viable nucleus**: before building the full backlog, identify the 8–12 KPIs that answer the highest-stakes decisions the company faces today. These form the BSC leve núcleo — the scorecard the director reviews monthly. Everything else goes to operational panels or Onda 2+.

**Portfolio size**: for a small company (≤50 people), propose no more than 15–20 indicators total. The nucleus BSC leve has 8–12; the remaining go to operational panels. Better to have 10 indicators reviewed every month than 30 that sit in a report nobody opens.

---

## 4. ITV PME nucleus indicator set (reference)

12 KPIs recommended as starting nucleus for seamless textile SME with no prior management control. Adapt based on interviews, Diagnóstico CG scores, and strategic themes from Phases 1–2.

| Perspetiva | KPI | Tipo | Periodicidade | Calculável sem ERP? |
|---|---|---|---|---|
| Financeira | Margem bruta (%) | Lagging | Mensal | Parcial (requer apuramento custos) |
| Financeira | Custo de transformação por peça (€) | Lagging | Mensal | Não (requer ERP — Onda 2) |
| Financeira | Concentração top 3 clientes (%) | Lagging | Trimestral | Sim (Excel) |
| Financeira | EBITDA (%) | Lagging | Mensal | Sim (contabilidade mensal) |
| Clientes | OTIF (%) | Lagging | Mensal | Sim (registo manual Onda 1) |
| Clientes | Taxa de reclamações/devoluções (%) | Lagging | Mensal | Sim (registo manual) |
| Clientes | Lead time de amostras (dias) | Leading | Mensal | Sim (CRM ou folha de registo) |
| Processos | Taxa de 2.ª escolha (%) | Leading | Semanal | Sim (folha de OF) |
| Processos | OEE dos teares (%) | Leading | Semanal | Não (requer MES — Onda 2) |
| Capacidade | Absentismo (%) | Leading | Mensal | Sim (registo RH) |
| Capacidade | Índice de polivalência (%) | Leading | Semestral | Sim (matriz Excel) |
| Capacidade | Cobertura digital dos processos (%) | Leading | Trimestral | Sim (mede própria implementação) |

**Leading/lagging ratio**: 7 Leading (58%), 5 Lagging (42%) — well above the 30% minimum.

**Onda logic**: KPIs marked "Não" above are Onda 2 regardless of Must priority, because the data infrastructure doesn't exist yet.

---

## 5. Report structure

```
Capa
Controlo do Documento
Índice

1. Sumário Executivo
   1.1 Tabela resumo (N perspetivas, N KPIs propostos, Must/Should/Could, ratio leading/lagging)
   1.2 Recomendações executivas (3–5 bullet points, highest-priority decisions)

2. Âmbito e Metodologia
   2.1 Objetivos do trabalho
   2.2 Metodologia de levantamento (Pain-to-Indicator, Decision-First, GQM)
   2.3 Critérios de proposta de indicadores
   2.4 Enquadramento metodológico e referências (Parmenter, GQM, BSC+OKR, MoSCoW)

3. Caracterização da Situação Atual
   3.1 Sistemas de informação em uso (fontes de dados existentes por área)
   3.2 Diagnóstico CG — síntese por área (scores, áreas críticas, implicações para o BSC)
   3.3 DMA T0 — síntese por dimensão (scores, radar, lacunas prioritárias)
   3.4 Lacunas de informação identificadas (grouped by impact: alta/média/baixa)
   3.5 O que já é monitorizado informalmente

4. Arquitetura de Gestão Proposta
   4.1 BSC leve — racional e mapa estratégico
   4.2 Núcleo BSC leve (8–12 KPIs, tabela com semáforos provisórios)
   4.3 OKR trimestrais — articulação com o BSC
   4.4 Rotinas de controlo propostas (cadência mensal, check-in semanal OKR)

5. Proposta de Indicadores por Perspetiva BSC
   5.1 Plano de implementação consolidado (MoSCoW + ondas, todas as perspetivas)
   5.2 Perspetiva Financeira
   5.3 Perspetiva Clientes
   5.4 Perspetiva Processos Internos
   5.5 Perspetiva Capacidade Organizacional

6. Requisitos de Dados
   [Matrix: KPI | Perspetiva | Dados necessários | Disponível hoje? | Quem regista | Onda]
   This chapter translates the KPI backlog into data requirements.
   It answers: what must the new system capture for each indicator to become operational?

7. Modelo de Gestão
   7.1 Scorecard executivo BSC leve (max 12 KPIs, ≥35% leading)
   7.2 OKR Q1 — exemplos para o 1.º trimestre
   7.3 Modelo de metas e semáforos
   7.4 Cadência de gestão e RACI
   7.5 Ciclo de vida dos indicadores (MPRA — Measure, Perform, Review, Adapt)
   7.6 Governação — quem decide alterações ao BSC e OKRs

8. Roadmap de Implementação
   8.1 Priorização MoSCoW e ondas
   8.2 Automatização e integração com o novo sistema ("desenhar antes de parametrizar")

9. Conclusão

Anexo A — Backlog completo de KPIs propostos
Anexo B — Ficha técnica padrão por KPI
Anexo C — Fontes, premissas e limitações
Anexo D — Glossário de acrónimos
```

---

## 6. Table formats

### Chapter 3.4 — Information gaps table

`Área | Lacuna identificada | Decisão afetada | Impacto (Alto/Médio/Baixo)`

### Chapter 5.1 — Consolidated implementation plan

`KPI | Perspetiva BSC | Prioridade | Onda | Tipo (Leading/Lagging) | Dados disponíveis hoje?`

### Chapter 5.X — Per-perspective proposed indicators

`KPI proposto | Tipo | Prioridade / Onda | Meta inicial (origem) | Dados necessários | Justificação`

- Prioridade / Onda: e.g. "Must / Onda 1"
- Meta inicial: value + origin, e.g. "≥95% (consenso de gestão)" or "≤4 dias (benchmark setorial)"
- Dados necessários: 1–2 lines describing what data must exist, not which system holds it
- Justificação: one specific benefit with causal mechanism

### Chapter 6 — Data requirements matrix

`KPI | Perspetiva | Dados necessários | Disponível hoje? | Quem regista | Onda`

### Chapter 7.1 — Executive scorecard (BSC leve)

`Perspetiva BSC | KPI | Tipo | Periodicidade | Responsável (A) | Meta | Verde | Amarelo | Vermelho`

Max 12 KPIs total (2–4 per BSC perspective). At least 35% leading. KPIs marked "Em desenvolvimento" if data not yet available. This is what the director reviews monthly; everything else goes to an operational panel.

### Chapter 7.2 — OKR Q1 example

`Objetivo | Resultado-chave (KR) | KPI do BSC que move | Meta Q1`

Max 3 objectives per quarter, 3–5 KRs each. Each KR must connect to a named BSC KPI.

### Chapter 7.4 — RACI

`KPI | R (calcula) | A (valida) | C (fornece dados) | I (recebe) | Periodicidade`

### Chapter 8.1 — MoSCoW waves

Wave logic (state explicitly in the report):
- **Onda 1** (0–6 meses): Must + data already available or easy to start collecting manually
- **Onda 2** (6–12 meses): Must (requires new data capture or ERP/MES) + Should (high impact)
- **Onda 3** (12–24 meses): Should (lower impact) + Could

`Ação | Perspetiva | KPI | Prioridade | Onda | Esforço estimado | Dependências de dados`

Effort scale: Baixo (< 1 semana), Médio (1 semana – 1 mês), Alto (> 1 mês ou requer configuração de sistema)

### Annex A — Full KPI backlog

`KPI | Perspetiva BSC | Tipo | Prioridade | Onda | Fórmula proposta | Meta inicial (origem) | Dados necessários | Disponível hoje? | Periodicidade | R | A`

### Annex B — Ficha técnica padrão

```
Designação:
Perspetiva BSC:
Objetivo estratégico associado:
Fórmula:
Unidade:
Tipo (Leading/Lagging):
Periodicidade:
Dados necessários:
Disponível hoje:
Quem regista:
Responsável pelo cálculo (R):
Responsável pela validação (A):
Meta: [valor] ([origem])
Banda verde / amarelo / vermelho:
Frequência de revisão da meta:
Data de criação:
Versão:
```

---

## 7. Document control block

```
Título:      Proposta de Sistema de Controlo de Gestão — [Client Name]
Versão:      [X.Y]
Data:        [DD de mês de AAAA]
Âmbito:      [N] indicadores propostos em BSC leve + OKR trimestrais, [M] perspetivas BSC
Fontes:      Entrevistas às áreas funcionais, RFI ERP, Diagnóstico CG, DMA T0, diagrama de processos
Limitação:   [e.g. "Metas iniciais baseadas em consenso de gestão e sem baseline histórico; a validar após 2–3 meses de medição"]
```

---

## 8. Methodology references (chapter 2.4 standard paragraph)

> A metodologia de levantamento e proposta de indicadores baseia-se em três abordagens complementares: análise Pain-to-Indicator a partir das entrevistas às áreas funcionais, que parte dos problemas concretos para derivar os alertas que os teriam prevenido; abordagem Decision-First (Parmenter, 2015), que filtra cada indicador pela decisão de gestão que suporta; e estruturação GQM (Goal-Question-Metric), que garante a rastreabilidade de cada indicador ao objetivo que serve. O Balanced Scorecard (Kaplan & Norton, 2004) é adotado como painel permanente de monitorização estratégica (BSC leve), organizado nas quatro perspetivas adaptadas para PME ITV; os OKR trimestrais (Doerr, 2018) são o motor de melhoria que articula com o BSC — KPIs no vermelho disparam objetivos OKR, e os resultados-chave (KRs) dos OKRs movem os KPIs do BSC. A priorização das propostas segue a metodologia MoSCoW, com ondas de implementação condicionadas pela disponibilidade dos dados necessários no novo sistema. O princípio "desenhar antes de parametrizar" estabelece que as fichas de KPI constituem o caderno de requisitos de dados para a parametrização ERP/MES — esta definição precede o go-live, não o segue.

---

## 9. Chapter 3 guidance — characterising the current state

This chapter sets the baseline before any KPI is proposed. It answers: what do people know today, and how? It is not a criticism of the current state — it is a factual inventory.

**Diagnóstico CG (§3.2)**: summarise scores by area (A–F, scale 1–5). Areas scoring ≤2 have minimal management culture — propose simpler BSC routines in Onda 1 and flag the need for management coaching before complex reporting. Render as a radar chart if the toolkit provides one.

**DMA T0 (§3.3)**: summarise scores by dimension (6 dimensions, 0–100). Render as a spider/radar chart. Dimensions below 40 indicate areas where ERP/MES data capture is a critical gap. This is the T0 baseline; T1 (at 12 months) measures DIH impact.

**Systems inventory (§3.1)**: for each system (Access, Excel file name, email, physical folder, verbal), document:
- Which processes it supports
- What data it contains
- Who feeds it and how often
- Data quality estimate (1–5)
- What it duplicates
- Planned fate with ERP/MES (migrate / replace / deactivate)

**Information gaps (§3.4)**: group gaps by impact. High-impact gaps are ones where missing information has caused or could cause a customer failure, production stoppage, or unrecovered cost.

---

## 10. Output language and format

All report content is in **European Portuguese (PT-PT)**, CITEVE formal register.

Terminology:
- "portefólio" not "portfolio"
- "indicador" not "métrica" (unless referencing a specific file name)
- "ficha técnica" for KPI data sheets
- "onda" for implementation waves
- "proposta" not "diagnóstico" — this is a proposal document, not an audit
- "BSC leve" not just "BSC" — the qualifier signals proportional design for SME
- "resultados-chave" not "key results" — Portuguese throughout
- "perspetiva" not "área funcional" as the organizing unit of Chapter 5
- "desenhar antes de parametrizar" — use this phrase when connecting KPI data requirements to ERP/MES configuration

Tables are the primary delivery format. Prose introduces and contextualises each section. No bullet lists in the main body — prose only, with tables for structured content.

Figures and tables are numbered in separate sequences.
Document control block at the top of each revision.