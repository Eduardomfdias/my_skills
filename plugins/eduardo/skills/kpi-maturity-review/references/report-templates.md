# Report Templates and Section Language

All content in European Portuguese (PT-PT). CITEVE formal register.

---

## Document control block (top of report)

```
Título:      Revisão do Plano de KPIs — [Client Name]
Versão:      [X.Y]
Data:        [DD de mês de AAAA]
Âmbito:      [N] indicadores de gestão ([M] processos) + [P] indicadores operacionais de produção
Fontes:      Fichas de Métrica Índice ([processes]), mapa de objetivos, [other sources]
Limitação:   [Primary limitation — e.g., "Dados operacionais sem validação histórica longa"]
```

---

## Chapter 1 — Sumário Executivo

Opens with a summary table, then a process maturity heatmap (table), then two charts (portfolio by decision type; maturity by process), then narrative (≤4 paragraphs).

### Summary table template
```
| Indicadores de gestão analisados | [N] |
| Indicadores a manter              | [N] ([X]%) |
| Indicadores a redesenhar/substituir (alta prioridade) | [N] ([X]%) |
| Novos KPIs propostos (backlog)    | [N] (Must: N, Should: N, Could: N) |
| Índice de maturidade do portefólio | [XX]/100 |
| Indicadores operacionais avaliados | [N] |
| Indicadores operacionais adequados | [N] ([X]%) |
```

### Chapter 1.2 — Decisões prioritárias

Bulleted table (not prose): list each Redesenhar/Substituir decision as one line:
`[Process] — [KPI name]: [one-line reason]`

---

## Chapter 2 — Âmbito e Metodologia

### 2.3 Enquadramento metodológico

Standard paragraph (adapt as needed):
> A metodologia baseia-se em princípios de boas práticas reconhecidos, nomeadamente Parmenter (2015) para a distinção entre KRIs, PIs e KPIs, e o Balanced Scorecard (Kaplan & Norton) para o alinhamento estratégico. A avaliação de qualidade dos dados segue as seis dimensões do DAMA-DMBOK. Para indicadores de produção, recorreu-se à ISO 22400 como referência de benchmarks setoriais. O risco de incentivos perversos é avaliado segundo Kerr (1975). A priorização das intervenções segue a metodologia MoSCoW, com ondas de implementação definidas com base numa matriz de impacto vs. esforço de correção.

---

## Chapter 3 — Diagnóstico do Portefólio

### 3.1 Distribuição do estado atual

Table: one row per process, columns: Processo | Nº KPIs | Manter | Refinar | Redesenhar | Substituir | Harmonizar | Outros | Índice de maturidade

### 3.2 Principais riscos de controlo

Table: Risco | Processos afetados | Indicadores | Severidade (Alta / Média / Baixa)

Mandatory risks to assess:
- Portefólio com dominância lagging (state ratio)
- Metas sem origem documentada
- Dados sem fonte oficial ou reconciliação
- Indicadores com risco de gaming (Kerr)
- Duplicação ou inconsistência de nomes entre processos
- Frequência desalinhada com ritmo de decisão

---

## Chapter 4 — Revisão por Processo

### Process section header template

```markdown
### 4.X [Sigla] — [Nome completo do processo]

[One-sentence description of process scope]

**Índice de maturidade: [XX]/100** | [N] indicadores | Alta prioridade: [N] (Redesenhar: N, Substituir: N)
```

### Diagnostic table (management KPIs)

Four columns: **KPI atual | Decisão | Problema principal | Recomendação**

- KPI atual: exact name as in source document
- Decisão: Manter / Refinar / Redesenhar / Substituir / Harmonizar / Despromover
- Problema principal: ≤2 lines, conceptual framing only (no cell refs, no formula syntax)
- Recomendação: specific action with a concrete benefit ("…permitindo X", "…evitando Y")

### Proposed indicators table

Four columns: **KPI proposto | Prioridade / Onda | Meta inicial | Justificação**

- Prioridade / Onda: e.g., "Must / Onda 1"
- Meta inicial: value + origin in parentheses, e.g., "≥92% (referência ISO 22400 para fiação)"
- Justificação: one specific benefit with causal mechanism

---

## Chapter 4.N.M — Operational indicator families

### Indicator verdict table

Five columns: **Indicador | Tipo | Veredicto | Problema | Decisão**

- Tipo: Leading / Lagging
- Veredicto: Adequado / Aceitável / Adequado, incompleto / Adequado, mal parametrizado / Não é KPI / Inadequado
- Problema: ≤2 lines, conceptual only
- Decisão: from decision taxonomy (same as management KPIs)

---

## Chapter 5 — Conclusões Transversais

Minimum 3 patterns. Each pattern block:

```markdown
**[Pattern name]**

[One paragraph explaining the pattern with specific data: how many indicators, which processes, what the effect is]

*Indicadores afetados:* [comma-separated list]
```

Every pattern must cite a number. Acceptable forms:
- "X em Y indicadores analisados (Z%)"
- "Presente em [N] dos [M] processos"
- "Representa X% do portefólio de indicadores lagging"

---

## Chapter 6 — Modelo de Gestão

### 6.1 Scorecard executivo

Table: **Perspetiva BSC | KPI | Tipo | Periodicidade | Responsável | Meta**

Perspectives: Financeira / Clientes / Processos Internos / Aprendizagem e Crescimento

Select ≤2 Must KPIs per perspective. If portfolio is too lagging, leading indicators must appear in Processos Internos or Aprendizagem rows.

### 6.2 Modelo de metas e semáforos

Standard three-band traffic light:
```
Verde:     [≥ meta]
Amarelo:   [meta − tolerância ≤ result < meta]
Vermelho:  [< meta − tolerância]
```
Tolerance bands should reference historical variance or industry benchmark when available.

### 6.3 Cadência de gestão e RACI

RACI table: **KPI | Responsável (R) | Aprovador (A) | Consultado (C) | Informado (I) | Periodicidade**

- R = collects and calculates
- A = validates and publishes
- C = provides input data
- I = receives the result

---

## Chapter 7 — Roadmap de Implementação

### 7.1 MoSCoW + Waves

Wave assignment logic (state this in the chapter):
- Wave 1: Must + high impact / low effort quadrant of the impact×effort matrix
- Wave 2: Must (high effort) + Should (high impact)
- Wave 3: Should (lower impact) + Could

Table: **Ação | Processo | Prioridade | Onda | Esforço estimado | Dependências**

### 7.2 Automatização

Table per section: **Indicador | Fonte atual | Fonte proposta | Tipo de integração | Onda**

---

## Annexes

### Annex A — Backlog completo de novos KPIs

Extended table with all new proposals including: KPI | Processo | Tipo (Leading/Lagging) | Prioridade | Onda | Fórmula proposta | Meta inicial (origem) | Fonte de dados | Periodicidade | Dependências

### Annex B — Ficha técnica padrão

Template for one KPI data sheet:
```
Designação:
Processo:
Objetivo estratégico associado:
Fórmula:
Unidade:
Tipo (Leading/Lagging):
Periodicidade:
Fonte de dados:
Responsável pelo cálculo (R):
Responsável pela validação (A):
Meta: [valor] ([origem])
Banda verde / amarelo / vermelho:
Frequência de revisão da meta:
Data de criação:
Versão:
```

### Annex C — Fontes, premissas e limitações

Table: **Fonte | Tipo | Período coberto | Limitações conhecidas**

### Annex D — Glossário de acrónimos

Alphabetical table: **Acrónimo | Significado**
Always include: KPI, KRI, PI, BSC, RACI, MoSCoW, OEE (if applicable), ISO 22400 (if cited)
