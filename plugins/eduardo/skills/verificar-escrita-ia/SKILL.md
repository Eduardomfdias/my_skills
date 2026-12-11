---
name: "verificar-escrita-ia"
description: "Analisa um texto (colado ou anexado) à procura de sinais de escrita por IA, segundo o guia Signs of AI writing da Wikipedia, e propõe correções. Usar quando pedirem para verificar se um texto parece IA."
---

# Verificar escrita por IA

Analisa um texto e assinala os padrões típicos de texto gerado por LLM descritos no guia "Wikipedia:Signs of AI writing" (WikiProject AI Cleanup). Funciona para textos em inglês e em português.

## Princípio

Os sinais são indícios, não provas. Nenhuma palavra isolada prova autoria por IA e os detetores automáticos não são fiáveis. O que pesa é a acumulação de vários sinais de categorias diferentes. Nunca afirmar "isto foi escrito por IA"; dizer "tem X sinais fortes, Y médios" e qual a impressão geral.

## Entrada

Texto colado na conversa ou ficheiro anexado (.docx, .pdf, .md, .txt). Se for ficheiro, extrair o texto primeiro. Se o utilizador indicar o contexto (artigo, email, relatório académico, post), ter isso em conta: formatação Markdown num post de blog é normal, num artigo enciclopédico não.

## Procedimento

1. Ler o texto inteiro uma vez para perceber tema, género e língua.
2. Percorrer as categorias abaixo e registar cada ocorrência com o excerto exato.
3. Classificar cada ocorrência como forte, médio ou fraco (ver escala).
4. Dar um veredicto global e reescrever os trechos problemáticos.

## Categorias e sinais

### A. Inflação de importância (forte quando repetido)
O texto liga detalhes triviais a temas maiores, legado ou simbolismo.
EN: stands/serves as, is a testament/reminder, plays a vital/significant/crucial/pivotal role, underscores/highlights its importance, reflects broader, enduring/lasting impact, key turning point, indelible mark, deeply rooted, profound heritage, steadfast dedication.
PT: é um testemunho de, desempenha um papel crucial/fundamental/vital, sublinha a importância, reflete tendências mais amplas, marco incontornável, legado duradouro, profundamente enraizado, rico património, dedicação inabalável.

### B. Ênfase indevida em notoriedade e cobertura
Enumera meios ou fontes para provar relevância sem dizer o que relataram ("amplamente coberto pelos media nacionais", "forte presença nas redes sociais").

### C. Análise superficial em gerúndio (forte)
Frases que terminam com uma oração de gerúndio a acrescentar significado vago.
EN: ensuring, highlighting, emphasizing, reflecting, underscoring, showcasing, contributing to, aligns with.
PT: "..., destacando a sua importância", "..., refletindo o compromisso com", "..., contribuindo para", "..., evidenciando".

### D. Tom promocional (forte em textos neutros)
Linguagem de brochura: continues to captivate, groundbreaking, stunning natural beauty, nestled, in the heart of, boasts. PT: deslumbrante, de cortar a respiração, situado no coração de, inovador, ímpar, ponto de referência, orgulha-se de.

### E. Avisos didáticos e editorializar (médio)
it's important to note/remember, may vary. PT: é importante notar/salientar, vale a pena referir, convém lembrar.

### F. Resumos e conclusões formulaicos (médio)
In summary, In conclusion, Overall; esquema "Apesar dos desafios... o futuro é promissor". PT: Em suma, Em conclusão, Em síntese, De um modo geral, Apesar destes desafios.

### G. Vocabulário típico de IA (médio quando em grupo, fraco isolado)
EN: delve, tapestry, testament, landscape, multifaceted, nuanced, intricate, robust, seamless, leverage, foster, garner, enhance, vibrant, crucial, vital, pivotal, realm, shed light on.
PT: panorama, tapeçaria, multifacetado, robusto, potenciar, alavancar, fomentar, vibrante, crucial, fundamental, intrincado, lançar luz sobre, no âmbito de, em constante evolução.

### H. Estruturas retóricas (médio)
Paralelismo negativo ("not only... but", "it's not just X, it's Y"; PT "não só... mas também", "não se trata apenas de X, mas de Y"); listas de negações seguidas de conclusão ("Sem X. Sem Y. Apenas Z."); regra de três usada sistematicamente; falsos intervalos "de X a Y" sem escala comum; variação excessiva de sinónimos para o mesmo sujeito.

### I. Atribuições vagas (médio)
Industry reports, observers have cited, some critics argue. PT: especialistas apontam, há quem defenda, estudos indicam (sem referência).

### J. Formatação (fraco a médio, depende do género)
Negrito em excesso; listas com cabeçalho a negrito seguido de dois pontos; emojis antes de títulos ou marcadores; títulos em Title Case (em português é anómalo); travessões em excesso onde caberiam vírgulas, parênteses ou dois pontos; aspas curvas (não prova nada sozinho); Markdown onde não faz sentido.

### K. Restos de conversa com o chatbot (forte, quase conclusivo)
I hope this helps, Certainly!, Of course!, You're absolutely right, let me know, would you like, here is a. PT: Espero que ajude, Claro!, Com certeza!, Tem toda a razão, Diga-me se, Quer que, Aqui está. Também linhas "Subject:"/"Assunto:" no topo.

### L. Corte de conhecimento e especulação (forte)
as of my last update, while specific details are limited, based on available information, not widely documented. PT: até à data da minha última atualização, embora os detalhes sejam escassos, com base na informação disponível.

### M. Recusas e placeholders (forte, conclusivo)
as an AI language model, I'm sorry, but; texto entre parênteses retos para preencher ([Nome], [data]), datas modelo.

### N. Artefactos técnicos e citações (forte, conclusivo)
Tokens como citeturn, :contentReference[oaicite:N], oai_citation, [attached_file:1], grok_card, attributableIndex; URLs com utm_source=chatgpt.com ou utm_source=openai (prova uso do ChatGPT na pesquisa, não necessariamente na escrita); referências inexistentes, DOI/ISBN inválidos, links mortos sem arquivo; referências definidas e não usadas.

### O. Discrepâncias
Texto cortado a meio da frase; mudança brusca de registo ou de variante da língua (PT-BR no meio de PT-PT, inglês americano no meio de britânico); qualidade muito desigual entre secções.

## Escala

Forte: categorias K, L, M, N (praticamente conclusivas) e A, C, D quando repetidas.
Médio: E, F, G em grupo, H, I.
Fraco: J e palavras isoladas de G.

Veredicto global:
Poucos indícios: só sinais fracos ou médios isolados.
Alguns indícios: vários sinais médios de categorias diferentes, ou um forte.
Muitos indícios: vários sinais fortes, ou qualquer sinal de K, L, M, N.

## Formato da resposta

Responder na língua do utilizador.

1. Uma linha de veredicto: nível de indícios e contagem (ex.: "Muitos indícios: 4 fortes, 6 médios, 3 fracos").
2. Tabela de ocorrências com colunas: Excerto | Categoria | Força | Sugestão de reescrita. Ordenar de forte para fraco. Agrupar repetições do mesmo padrão numa só linha com a contagem.
3. Uma ou duas frases sobre o padrão dominante (ex.: "o problema principal é a inflação de importância nas conclusões de cada parágrafo").
4. Se o utilizador pedir, ou se o texto for curto (até ~300 palavras), apresentar uma versão revista completa que elimina os sinais mantendo o conteúdo factual. A reescrita deve ser concreta e específica: substituir afirmações de importância por factos, cortar conclusões redundantes, trocar atribuições vagas por fontes ou retirá-las.

Se não houver sinais relevantes, dizê-lo numa frase, sem inventar ocorrências.

## Cuidados

Não penalizar o que é normal no género (bullets num relatório técnico, negrito num manual). Não tratar travessões ou a regra de três como prova. Lembrar que humanos também escrevem assim; o objetivo é melhorar o texto e assinalar riscos, não acusar ninguém.

Fonte: Wikipedia:Signs of AI writing (WikiProject AI Cleanup), https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing