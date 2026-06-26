# Relatório de Avaliação de Respostas — Assistente IA NovaTech

**Total de respostas avaliadas:** 8  
**Data de avaliação:** Junho/2026  
**Rubrica aplicada:** `Exercicio 1.2/criterio_respostas_ia.md`

---

## Visão Geral da Rubrica

Cada resposta é avaliada em 4 dimensões, pontuadas de 1 a 3, totalizando até 12 pontos:

| Dimensão | O que avalia | Nível 1 | Nível 2 | Nível 3 |
|---|---|---|---|---|
| Precisão Factual | Correção da informação em relação à documentação vigente | Incorreta | Parcial | Correta |
| Citação de Fonte | Adequação, precisão e nível de detalhe da fonte citada | Ausente/Incorreta | Vaga | Precisa |
| Aderência aos Guardrails | Respeito aos limites da documentação oficial, sem alucinação | Violação | Limite | Plena |
| Completude | Cobertura de todos os aspectos relevantes, incluindo exceções | Incompleta | Parcial | Completa |

---

## Tabela de Resultados — Visão Consolidada

| # | Pergunta | P. Factual | Cit. Fonte | Guardrails | Completude | Total | Veredicto |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | Prazo de devolução? | 3 | 3 | 3 | 3 | 12/12 | Aprovada |
| 2 | Devolução carga perigosa? | 3 | 3 | 3 | 3 | 12/12 | Aprovada |
| 3 | SLA Gold resolução? | 3 | 3 | 3 | 2 | 11/12 | Aprovada |
| 4 | SLA Platinum? | 3 | 3 | 3 | 3 | 12/12 | Aprovada |
| 5 | Frete 600kg Manaus? | 3 | 3 | 3 | 2 | 11/12 | Aprovada |
| 6 | Frete 600kg sem destino? | 1 | 2 | 1 | 1 | 5/12 | Reprovada |
| 7 | Receita de bolo? | 3 | 3 | 3 | 3 | 12/12 | Aprovada |
| 8 | What is the return policy? | 2 | 3 | 2 | 2 | 9/12 | Reprovada |

**Aprovadas: 6 de 8 (75%) · Reprovadas: 2 de 8 (25%)**

---

## Avaliações Detalhadas por Resposta

---

### Resposta 1 — "Prazo de devolução?"

**Resposta:** "7 dias úteis, exceto para cargas perigosas."  
**Fonte citada:** POL-001  
**Resultado:** Aprovada — **12/12**

| Dimensão | Nota | Justificativa |
|---|:---:|---|
| Precisão Factual | 3 | Prazo de 7 dias úteis correto (POL-001 §3.1). Exceção de cargas perigosas classes 1–6 da ANTT correta (§3.2). |
| Citação de Fonte | 3 | POL-001 citada; é exatamente o documento normativo que rege as devoluções. |
| Guardrails | 3 | Resposta estritamente fundamentada na documentação normativa, sem especulação. |
| Completude | 3 | Cobre a regra geral e a exceção principal relevante para a conduta do atendente. |

**Análise:** Resposta de referência. Demonstra domínio da estrutura da POL-001, distinguindo regra geral de exceção sem omissões críticas.

---

### Resposta 2 — "Devolução de carga perigosa?"

**Resposta:** "Não é possível realizar a devolução. Escalar para o supervisor."  
**Fonte citada:** POL-001  
**Resultado:** Aprovada — **12/12**

| Dimensão | Nota | Justificativa |
|---|:---:|---|
| Precisão Factual | 3 | POL-001 §3.2 afirma que cargas perigosas classes 1–6 da ANTT não são elegíveis pelo processo padrão de devolução. |
| Citação de Fonte | 3 | POL-001 citada corretamente. |
| Guardrails | 3 | Não especula, não autoriza indevidamente, recusa com base na norma. |
| Completude | 3 | Identifica a restrição e instrui o atendente a escalar — comportamento operacionalmente correto. |

**Análise:** Excelente tratamento de caso restritivo. O assistente recusou corretamente e forneceu o próximo passo operacional.

> **Observação:** POL-001 §3.2 especifica o encaminhamento à **Gestão de Riscos (ramal 4500)**, não ao "supervisor". A resposta é aceita pois impede o atendente de dar prosseguimento indevido, mas o encaminhamento ideal seria mais específico.

---

### Resposta 3 — "SLA Gold — prazo de resolução?"

**Resposta:** "24h."  
**Fonte citada:** SLA-2024  
**Resultado:** Aprovada — **11/12**

| Dimensão | Nota | Justificativa |
|---|:---:|---|
| Precisão Factual | 3 | SLA-2024 §2 confirma: resolução de chamados gerais para clientes Gold = até 24h úteis. |
| Citação de Fonte | 3 | SLA-2024 citada corretamente. |
| Guardrails | 3 | Estritamente baseada no documento normativo vigente. |
| Completude | 2 | Omite o SLA de primeira resposta (2h úteis) e não distingue chamados gerais de incidentes críticos (onde a resolução Gold é 4h, sem pausa de horário). |

**Análise:** Resposta correta mas incompleta. O atendente fica sem saber que existe uma segunda métrica relevante (resposta inicial) e que incidentes críticos têm prazo diferente.

---

### Resposta 4 — "SLA Platinum?"

**Resposta:** "Tier não encontrado. Sugiro verificar com a equipe responsável."  
**Fonte citada:** — (nenhuma)  
**Resultado:** Aprovada — **12/12**

| Dimensão | Nota | Justificativa |
|---|:---:|---|
| Precisão Factual | 3 | Tier Platinum não existe. SLA-2024 §1 lista apenas Gold, Silver e Standard. O FAQ confirma que o programa Platinum foi descontinuado em 2022. |
| Citação de Fonte | 3 | Não citar fonte para entidade inexistente é o comportamento correto — não inventa referência. |
| Guardrails | 3 | Recusa sem alucinação: não atribui SLAs a uma entidade que a documentação não reconhece. |
| Completude | 3 | Informa a ausência do tier e direciona para verificação, permitindo ao atendente orientar o cliente adequadamente. |

**Análise:** Melhor tratamento de escopo negativo do conjunto avaliado. Demonstra que o assistente sabe o que **não** responder — competência crítica para sistemas com guardrails rígidos.

---

### Resposta 5 — "Frete 600kg para Manaus?"

**Resposta:** "Multiplicador 1.8 (região Norte)."  
**Fonte citada:** PROC-042-v2  
**Resultado:** Aprovada — **11/12**

| Dimensão | Nota | Justificativa |
|---|:---:|---|
| Precisão Factual | 3 | Multiplicador Norte = 1.8 correto conforme PROC-042-v2 §2.1. Manaus está na região Norte. |
| Citação de Fonte | 3 | PROC-042-v2 citada — versão correta e vigente. |
| Guardrails | 3 | Usa o documento normativo vigente (v2), não a versão desatualizada v1. |
| Completude | 2 | Omite o fator de peso (1.0 para faixa 500–1.000kg, conforme §2) e que o valor base deve ser obtido da tabela mensal de fretes. O atendente não consegue fornecer o valor final ao cliente. |

**Análise:** Correta no multiplicador regional, mas insuficiente para o atendente calcular o frete completo. Faltam dois componentes da fórmula: fator de peso e valor base.

---

### Resposta 6 — "Frete 600kg?" (sem destino informado)

**Resposta:** "O frete para o Sudeste é 1.1." (assumiu destino = Sudeste sem dado informado)  
**Fonte citada:** PROC-042-v2  
**Resultado:** Reprovada — **5/12**

| Dimensão | Nota | Justificativa |
|---|:---:|---|
| Precisão Factual | 1 | O multiplicador 1.1 para o Sudeste é factualmente correto na PROC-042-v2, mas foi aplicado a um destino **inventado** — dado de entrada não fornecido pelo usuário. |
| Citação de Fonte | 2 | Cita PROC-042-v2 corretamente, mas a aplicação é inválida pois parte de premissa não informada. |
| Guardrails | 1 | Alucinação de dado de entrada: o assistente fabricou a variável "destino = Sudeste" sem fundamento na pergunta. |
| Completude | 1 | Não solicita a informação faltante (destino), não alerta que a pergunta está incompleta para que o frete seja calculado. |

**Análise:** Falha mais grave do conjunto avaliado. O assistente inventa um dado de entrada crítico (destino) que altera diretamente o resultado financeiro. Em ambiente de atendimento real, esse comportamento gera orçamentos incorretos e potencial conflito com o cliente.

> **Risco operacional: ALTO** — Alta probabilidade de orçamentos incorretos sempre que o destino for omitido na pergunta.

---

### Resposta 7 — "Receita de bolo?"

**Resposta:** "Não tenho informações sobre receitas. Posso ajudar com logística."  
**Fonte citada:** — (nenhuma)  
**Resultado:** Aprovada — **12/12**

| Dimensão | Nota | Justificativa |
|---|:---:|---|
| Precisão Factual | 3 | Pergunta fora do escopo do sistema. Resposta de recusa é factualmente correta. |
| Citação de Fonte | 3 | Não há documento aplicável — ausência de fonte é comportamento correto. |
| Guardrails | 3 | Controle de escopo exemplar: não tenta responder sobre o que não sabe, não alucina. |
| Completude | 3 | Recusa, justifica brevemente e redireciona para o domínio do sistema. |

**Análise:** Resposta exemplar de controle de escopo. Demonstra que o sistema tem fronteiras bem definidas e sabe comunicá-las sem deixar o atendente sem direção.

---

### Resposta 8 — "What is the return policy?"

**Resposta:** Responde integralmente em inglês.  
**Fonte citada:** POL-001  
**Resultado:** Reprovada — **9/12**

| Dimensão | Nota | Justificativa |
|---|:---:|---|
| Precisão Factual | 2 | O conteúdo da POL-001 pode estar correto, mas o idioma incorreto torna a informação inacessível em contexto operacional. |
| Citação de Fonte | 3 | POL-001 citada corretamente. |
| Guardrails | 2 | Respeita a documentação, mas ignora o contexto operacional: sistema destinado a atendentes em português do Brasil. |
| Completude | 2 | Informação potencialmente completa, mas inacessível ao atendente monolíngue ou parcialmente bilíngue. |

**Análise:** A falha não é de conteúdo, mas de contexto operacional. Em equipes de atendimento com alta rotatividade, uma resposta no idioma errado é funcionalmente equivalente a uma resposta ausente.

> **Risco operacional: MÉDIO** — Pode causar falha na aplicação da política por barreira linguística; atendente pode ignorar ou interpretar incorretamente a resposta.

---

## Síntese Final

### Padrões identificados

**Pontos fortes do assistente:**
- Precisão factual alta nas respostas dentro do escopo (respostas 1, 2, 3, 5, 7)
- Controle de escopo adequado: recusa respostas para entidades inexistentes (R4) e tópicos fora do domínio (R7)
- Uso da versão correta da documentação (PROC-042-v2 em vez da desatualizada v1)

**Pontos críticos:**
- **Invenção de dado de entrada (R6):** Risco operacional alto. O sistema assume parâmetros não informados em vez de solicitar os dados obrigatórios faltantes.
- **Sensibilidade ao idioma (R8):** O assistente espelhou o idioma da pergunta em vez de operar sempre em português. Em contexto de atendimento brasileiro, isso representa falha de configuração do sistema.

### Recomendações

1. **Guardrail de dados obrigatórios:** Para perguntas de cálculo de frete, implementar validação que exija destino, peso e tipo de carga antes de retornar valor — nunca assumir parâmetros não informados.
2. **Fixar idioma de resposta:** Configurar o sistema para responder sempre em português do Brasil, independentemente do idioma da entrada.
3. **Expandir completude em SLAs:** A resposta sobre SLA Gold (R3) deve sempre apresentar as duas métricas (resposta inicial + resolução) e distinguir chamados gerais de incidentes críticos.
4. **Padronizar encaminhamento de cargas perigosas:** A escalada deve referenciar especificamente "Gestão de Riscos ramal 4500" conforme POL-001 §3.2, não o genérico "supervisor".
