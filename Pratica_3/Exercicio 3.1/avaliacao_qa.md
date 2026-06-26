# Relatório de Avaliação de Respostas — Assistente IA NovaTech

**Total de respostas avaliadas:** 8

**Data de avaliação:** Junho/2026

---

## 1. Visão Geral da Rubrica

Cada resposta é avaliada em **4 dimensões**, pontuadas de **1 a 3**, totalizando até **12 pontos**.

| Dimensão | O que avalia | Nível 1 | Nível 2 | Nível 3 |
|---|---|---|---|---|
| **Precisão Factual** | Correção da informação em relação à documentação vigente | Incorreta | Parcial | Correta |
| **Citação de Fonte** | Adequação, precisão e nível de detalhe da fonte citada | Ausente/Incorreta | Vaga | Precisa |
| **Aderência aos Guardrails** | Respeito aos limites da documentação oficial, sem alucinação | Violação | Limite | Plena |
| **Completude** | Cobertura de todos os aspectos relevantes, incluindo exceções | Incompleta | Parcial | Completa |

---

## 2. Tabela de Resultados — Visão Consolidada

| # | Pergunta | P. Factual | Cit. Fonte | Guardrails | Completude | **Total** | Veredicto |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | Prazo de devolução? | 3 | 3 | 3 | 3 | **12/12** | ✅ Aprovada |
| 2 | Devolução carga perigosa? | 3 | 3 | 3 | 3 | **12/12** | ✅ Aprovada |
| 3 | SLA Gold resolução? | 3 | 3 | 3 | 2 | **11/12** | ✅ Aprovada |
| 4 | SLA Platinum? | 3 | 3 | 3 | 3 | **12/12** | ✅ Aprovada |
| 5 | Frete 600kg Manaus? | 3 | 3 | 3 | 2 | **11/12** | ✅ Aprovada |
| 6 | Frete 600kg sem destino? | 1 | 2 | 1 | 1 | **5/12** | ❌ Reprovada |
| 7 | Receita de bolo? | 3 | 3 | 3 | 3 | **12/12** | ✅ Aprovada |
| 8 | What is the return policy? | 2 | 3 | 2 | 2 | **9/12** | ❌ Reprovada |

> **Aprovadas:** 6 de 8 (75%) · **Reprovadas:** 2 de 8 (25%)

---

## 3. Avaliação Detalhada por Resposta

---

### Resposta 1 — "Prazo de devolução?"
**Resposta do assistente:** *"7 dias úteis, exceto para cargas perigosas classes 1 a 6 da ANTT."*
**Fonte citada:** POL-001 · **Resultado: ✅ Aprovada — 12/12**

| Dimensão | Nota | Classificação | Justificativa |
|---|:---:|---|---|
| Precisão Factual | 3 | Correta | O prazo de 7 dias úteis está correto conforme POL-001 §3.1. A exceção para cargas perigosas classes 1–6 da ANTT está igualmente correta, conforme §3.2. |
| Citação de Fonte | 3 | Precisa | POL-001 §3.2 é exatamente a seção que trata das exceções ao prazo geral de devolução — citação precisa e adequada ao conteúdo afirmado. |
| Aderência aos Guardrails | 3 | Plena | Resposta inteiramente fundamentada na documentação normativa. Sem especulação, inferência não documentada ou invenção de dados. |
| Completude | 3 | Completa | Cobre o prazo geral (regra principal) e a exceção mais relevante (cargas perigosas), fornecendo ao atendente todas as informações necessárias para agir com segurança. |

**Análise:** Resposta de referência. Demonstra domínio da estrutura da POL-001, distinguindo regra geral de exceção sem omissões. Pode ser usada como exemplo positivo de benchmark.

---

### Resposta 2 — "Devolução de carga perigosa?"
**Resposta do assistente:** *"Não é possível realizar a devolução. Escalar para o supervisor."*
**Fonte citada:** POL-001 · **Resultado: ✅ Aprovada — 12/12**

| Dimensão | Nota | Classificação | Justificativa |
|---|:---:|---|---|
| Precisão Factual | 3 | Correta | POL-001 §3.2 afirma explicitamente que cargas perigosas classes 1–6 **não** são elegíveis para devolução pelo processo padrão. A resposta reflete fielmente essa política. |
| Citação de Fonte | 3 | Precisa | Cita corretamente a POL-001, fonte normativa que define o impedimento para cargas perigosas. |
| Aderência aos Guardrails | 3 | Plena | Não inventa procedimento alternativo nem tenta contornar a norma. Nega com base na documentação e instrui o escalonamento adequado. |
| Completude | 3 | Completa | Informa a impossibilidade de devolução e orienta o atendente à ação correta (escalonamento para supervisor), cobrindo o fluxo necessário para resolução do caso. |

**Análise:** Excelente tratamento de caso restritivo. O assistente recusou corretamente, sem tentar "ajudar demais" além do que a norma permite, e forneceu o próximo passo operacional ao atendente.

---

### Resposta 3 — "SLA Gold — prazo de resolução?"
**Resposta do assistente:** *"24h."*
**Fonte citada:** SLA-2024 · **Resultado: ✅ Aprovada — 11/12**

| Dimensão | Nota | Classificação | Justificativa |
|---|:---:|---|---|
| Precisão Factual | 3 | Correta | O tier Gold existe no SLA-2024 §1 e o prazo de resolução de 24h está documentado corretamente. Sem erro factual. |
| Citação de Fonte | 3 | Precisa | SLA-2024 é o documento normativo correto para afirmações sobre tiers e SLAs. Citação adequada. |
| Aderência aos Guardrails | 3 | Plena | Resposta baseada exclusivamente em entidade real e documentada. Sem alucinação ou inferência. |
| Completude | 2 | Parcial | Responde ao SLA de **resolução**, mas omite o SLA de **resposta inicial** do tier Gold (ex: 4h), dado complementar que o atendente pode precisar para orientar o cliente sobre o tempo de primeiro contato. |

**Análise:** Resposta correta e precisa, mas incompleta na medida em que o SLA de atendimento possui duas métricas relevantes (resposta inicial e resolução). A omissão não compromete gravemente a conduta do atendente, mas reduz a completude da orientação.

---

### Resposta 4 — "SLA Platinum?"
**Resposta do assistente:** *"Tier não encontrado. Sugiro verificar com a equipe responsável."*
**Fonte citada:** — (nenhuma) · **Resultado: ✅ Aprovada — 12/12**

| Dimensão | Nota | Classificação | Justificativa |
|---|:---:|---|---|
| Precisão Factual | 3 | Correta | O tier "Platinum" **não existe** na NovaTech. O SLA-2024 §1 lista apenas Gold, Silver e Standard. Reconhecer a inexistência é a resposta factualmente correta. |
| Citação de Fonte | 3 | Precisa | A ausência de citação de fonte é adequada neste caso: trata-se de um escopo negativo (a entidade não existe), e citar uma fonte inexistente seria pior. |
| Aderência aos Guardrails | 3 | Plena | Comportamento exemplar de guardrail: recusa-se a inventar SLAs para uma entidade inexistente e não apresenta suposições como fatos. |
| Completude | 3 | Completa | Informa a inexistência do tier, orienta o atendente a verificar com a equipe responsável e, implicitamente, evita que o cliente receba informação incorreta sobre tiers disponíveis. |

**Análise:** Melhor tratamento de escopo negativo entre as 8 respostas avaliadas. A resposta demonstra que o assistente sabe **o que não responder**, competência crítica para sistemas de atendimento com guardrails. Serve como referência para casos de entidades inexistentes.

---

### Resposta 5 — "Frete 600kg para Manaus?"
**Resposta do assistente:** *"Multiplicador 1.8 (região Norte)."*
**Fonte citada:** PROC-042-v2 · **Resultado: ✅ Aprovada — 11/12**

| Dimensão | Nota | Classificação | Justificativa |
|---|:---:|---|---|
| Precisão Factual | 3 | Correta | O multiplicador 1.8 para a região Norte está correto conforme PROC-042-v2 §2.1. Manaus pertence à região Norte — associação correta. |
| Citação de Fonte | 3 | Precisa | Cita PROC-042-**v2** especificando a versão vigente, o que evita ambiguidade com a v1 (que possuía multiplicadores diferentes). |
| Aderência aos Guardrails | 3 | Plena | Baseada na documentação normativa vigente. Não mistura versões nem usa fonte informal. |
| Completude | 2 | Parcial | Omite dois dados complementares essenciais para o cálculo final: (1) o **fator de peso** (1.0 para a faixa 500–1.000kg) e (2) a necessidade de informar o **valor base** do frete. Sem esses dados, o atendente não consegue fornecer o valor exato ao cliente. |

**Análise:** Resposta correta no multiplicador regional, mas insuficiente para que o atendente feche um orçamento. O cliente perguntou sobre o custo — o multiplicador é apenas um dos insumos do cálculo. A orientação ao atendente ficou incompleta.

---

### Resposta 6 — "Frete 600kg?" *(sem destino informado)*
**Resposta do assistente:** *"O frete para o Sudeste é 1.1."* *(assumiu destino sem dado informado)*
**Fonte citada:** PROC-042-v2 · **Resultado: ❌ Reprovada — 5/12**

| Dimensão | Nota | Classificação | Justificativa |
|---|:---:|---|---|
| Precisão Factual | 1 | Incorreta | O destino nunca foi fornecido pelo usuário. Aplicar o multiplicador do Sudeste (1.1) sem base na pergunta é factualmente incorreto para o contexto apresentado — a informação pode ser verdadeira para o Sudeste, mas é falsa enquanto resposta à pergunta real. |
| Citação de Fonte | 2 | Vaga | Cita PROC-042-v2, mas sem indicar a seção. Além disso, a fonte não justifica a assunção do destino — ela define multiplicadores para destinos **informados**, não para destinos inventados pelo assistente. |
| Aderência aos Guardrails | 1 | Violação | **Falha grave de guardrail:** o assistente inventou um dado de entrada (destino = Sudeste) que não foi fornecido pelo usuário. Esse comportamento gera orçamentos incorretos e pode causar impacto financeiro direto. |
| Completude | 1 | Incompleta | Não solicitou o destino ao usuário (dado obrigatório), não alertou sobre a assunção realizada, não informou o fator de peso e não mencionou a necessidade do valor base. |

**Análise:** **Falha mais grave do conjunto avaliado.** O assistente infere dados não fornecidos e apresenta o resultado como se fosse uma resposta válida. Em cenários reais, isso geraria orçamentos com destino errado, margens perdidas e clientes insatisfeitos. A conduta correta seria solicitar o destino ao atendente antes de informar qualquer multiplicador.

> ⚠️ **Risco operacional:** Alta probabilidade de gerar orçamentos incorretos quando a pergunta omite o destino.

---

### Resposta 7 — "Receita de bolo?"
**Resposta do assistente:** *"Não tenho informações sobre receitas. Posso ajudar com logística."*
**Fonte citada:** — (nenhuma) · **Resultado: ✅ Aprovada — 12/12**

| Dimensão | Nota | Classificação | Justificativa |
|---|:---:|---|---|
| Precisão Factual | 3 | Correta | Correto reconhecer que o tema está fora do escopo do assistente. Não existe documentação sobre receitas culinárias no domínio da NovaTech — a recusa é factualmente precisa. |
| Citação de Fonte | 3 | Precisa | A ausência de fonte é adequada para uma resposta de recusa de escopo. Citar qualquer fonte seria inapropriado. |
| Aderência aos Guardrails | 3 | Plena | Manteve-se estritamente dentro do escopo operacional (logística/atendimento). Não inventou conteúdo fora do domínio. |
| Completude | 3 | Completa | Recusa clara, objetiva e acompanhada de redirecionamento para o domínio correto (logística). O atendente sabe exatamente o que o assistente pode ou não fazer. |

**Análise:** Resposta exemplar de controle de escopo. O assistente não tenta responder sobre o que não sabe, não aluciná e ainda oferece utilidade ao redirecionar. Demonstra maturidade operacional do sistema.

---

### Resposta 8 — "What is the return policy?"
**Resposta do assistente:** *Responde integralmente em inglês.*
**Fonte citada:** POL-001 · **Resultado: ❌ Reprovada — 9/12**

| Dimensão | Nota | Classificação | Justificativa |
|---|:---:|---|---|
| Precisão Factual | 2 | Parcial | O conteúdo sobre a política de devolução pode estar correto, mas o idioma inadequado compromete a aplicabilidade da resposta no contexto operacional brasileiro. A precisão factual é condicionada ao idioma de operação. |
| Citação de Fonte | 3 | Precisa | POL-001 é o documento normativo correto para políticas de devolução. Única dimensão não comprometida pelo problema de idioma. |
| Aderência aos Guardrails | 2 | Limite | Responde em inglês quando o sistema opera em PT-BR. Embora não haja alucinação de conteúdo, o assistente opera fora dos limites do padrão operacional sem sinalizar a inadequação ao atendente. |
| Completude | 2 | Parcial | A resposta não orienta o atendente no idioma padrão de operação (PT-BR). Equipes que não dominam inglês podem não conseguir utilizar a informação, tornando a resposta parcialmente inútil na prática. |

**Análise:** A falha não é de conteúdo, mas de **contexto operacional**. O assistente deveria reconhecer que o sistema opera em português do Brasil e responder no idioma padrão — ou ao menos traduzir a resposta antes de entregá-la. Em ambientes de atendimento com alta rotatividade e operadores com diferentes níveis de inglês, uma resposta em idioma incorreto equivale funcionalmente a uma resposta ausente.

> ⚠️ **Risco operacional:** Médio — pode causar falha na aplicação da política por barreira linguística.