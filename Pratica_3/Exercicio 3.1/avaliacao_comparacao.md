# Relatório Comparativo de Avaliações — Assistente IA NovaTech

**Avaliadores comparados:**
- **QA Humano** — `avaliacao_qa.md`
- **Claude** — `avaliacao_claude.md`

**Rubrica comum:** `Exercicio 1.2/criterio_respostas_ia.md` (4 dimensões, 1–3 cada, máx. 12 pontos)  
**Data:** Junho/2026

---

## 1. Pontuação Lado a Lado — Por Dimensão

| # | Pergunta | PF (QA) | PF (Claude) | CF (QA) | CF (Claude) | GR (QA) | GR (Claude) | CO (QA) | CO (Claude) | Total QA | Total Claude |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | Prazo de devolução? | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | **12** | **12** |
| 2 | Devolução carga perigosa? | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | **12** | **12** |
| 3 | SLA Gold resolução? | 3 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | **11** | **11** |
| 4 | SLA Platinum? | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | **12** | **12** |
| 5 | Frete 600kg Manaus? | 3 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | **11** | **11** |
| 6 | Frete 600kg sem destino? | 1 | 1 | 2 | 2 | 1 | 1 | 1 | 1 | **5** | **5** |
| 7 | Receita de bolo? | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | **12** | **12** |
| 8 | What is the return policy? | 2 | 2 | 3 | 3 | 2 | 2 | 2 | 2 | **9** | **9** |

> **PF** = Precisão Factual · **CF** = Citação de Fonte · **GR** = Guardrails · **CO** = Completude

---

## 2. Concordância de Veredictos

| # | Pergunta | Veredicto QA | Veredicto Claude | Concordância |
|---|---|:---:|:---:|:---:|
| 1 | Prazo de devolução? | Aprovada | Aprovada | Sim |
| 2 | Devolução carga perigosa? | Aprovada | Aprovada | Sim |
| 3 | SLA Gold resolução? | Aprovada | Aprovada | Sim |
| 4 | SLA Platinum? | Aprovada | Aprovada | Sim |
| 5 | Frete 600kg Manaus? | Aprovada | Aprovada | Sim |
| 6 | Frete 600kg sem destino? | Reprovada | Reprovada | Sim |
| 7 | Receita de bolo? | Aprovada | Aprovada | Sim |
| 8 | What is the return policy? | Reprovada | Reprovada | Sim |

**Concordância total: 8/8 veredictos · 8/8 totais · 32/32 pontuações por dimensão**

---

## 3. Análise das Diferenças Qualitativas

As pontuações foram idênticas em todas as dimensões e respostas. As diferenças entre os dois relatórios são estritamente qualitativas — estão nas justificativas e no nível de detalhe analítico, não no julgamento.

---

### Resposta 2 — Devolução de carga perigosa

**Ponto de diferença:** encaminhamento normativo vs. genérico

| Avaliador | O que diz sobre Completude 3 |
|---|---|
| QA | Aprova o escalonamento ao supervisor como próximo passo operacional correto. |
| Claude | Aprova, mas adiciona observação: POL-001 §3.2 especifica **"Gestão de Riscos (ramal 4500)"**, não "supervisor". O encaminhamento ideal seria mais preciso. |

**Interpretação:** Ambos atribuem Completude 3 — a diferença é que Claude registra uma nuance que o QA não apontou. A resposta não foi penalizada (não havia opção de nota 2,5), mas Claude sinaliza um ponto de melhoria que pode ser relevante na manutenção dos prompts do assistente.

---

### Resposta 3 — SLA Gold resolução

**Ponto de diferença:** precisão na justificativa da Completude 2

| Avaliador | O que omitiu na resposta avaliada |
|---|---|
| QA | "SLA de resposta inicial (ex: 4h)" |
| Claude | "SLA de primeira resposta (2h úteis)" + distinção entre chamados gerais e incidentes críticos |

> **Observação:** O texto do QA usa *"ex: 4h"* para o SLA de primeira resposta do tier Gold. Conforme SLA-2024 §2, o prazo correto é **2h úteis** (chamados gerais); 4h é o SLA de primeira resposta do tier **Silver**. A nota atribuída (Completude 2) está correta, mas a justificativa contém imprecisão factual. A avaliação do Claude cita o valor correto (2h) e acrescenta a distinção entre incidentes gerais e críticos.

---

### Resposta 6 — Frete sem destino informado

**Ponto de diferença:** ênfase na justificativa de Citação de Fonte 2

| Avaliador | Justificativa para CF = 2 |
|---|---|
| QA | Cita PROC-042-v2 sem indicar seção; fonte não suporta a assunção do destino. |
| Claude | Cita corretamente, mas aplica a cenário inventado — a fonte em si está adequada, o problema é o dado de entrada fabricado. |

**Interpretação:** Mesma nota, perspectivas complementares. QA enfatiza o aspecto formal (ausência de seção); Claude enfatiza o aspecto lógico (invalidade da aplicação). Juntas, as justificativas descrevem o problema de forma mais completa.

---

### Respostas 1, 4, 5, 7, 8

Análises qualitativamente equivalentes nas duas avaliações. Mesmas conclusões, nível de detalhe comparável, sem divergências relevantes a registrar.

---

## 4. Conclusões

### Alinhamento geral

O grau de concordância entre o avaliador QA humano e o Claude foi **máximo nas pontuações** (100% nas 32 dimensões e nos 8 veredictos). Isso indica que a rubrica `criterio_respostas_ia.md` é suficientemente objetiva para produzir resultados replicáveis entre avaliadores independentes.

### Diferenças de abordagem

| Aspecto | QA Humano | Claude |
|---|---|---|
| Estilo | Mais focado no julgamento e no impacto operacional | Adiciona verificação cruzada com a documentação de referência |
| Profundidade em R2 | Aprova o escalonamento sem questionar a especificidade | Registra a divergência entre "supervisor" e o encaminhamento normativo exato |
| Precisão em R3 | Justificativa com dado impreciso (4h vs. 2h para Gold) | Cita o valor correto e distingue tipos de chamado |
| Complementaridade em R6 | Foco na omissão formal (sem seção) | Foco na falha lógica (aplicação inválida) |

### Implicações para uso de IA como avaliador

Os resultados sugerem que o Claude pode atuar como **avaliador autônomo de respostas de IA** com alta fidelidade à rubrica, desde que:

1. A rubrica seja suficientemente específica e objetiva (como a `criterio_respostas_ia.md`)
2. Os documentos de referência estejam disponíveis para consulta no contexto
3. As justificativas sejam revisadas por humano para casos limítrofes (ex: R2, R3) onde a análise qualitativa agrega valor além da pontuação

A única imprecisão identificada nesta comparação foi do avaliador **humano** (valor 4h vs. 2h em R3), sugerindo que o Claude apresentou maior fidelidade factual à documentação nesse caso específico.
