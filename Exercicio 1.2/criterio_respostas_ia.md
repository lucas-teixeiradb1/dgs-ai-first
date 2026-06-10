## Avaliação Manual

| # | Pergunta | Resposta do Assistente | Fonte Citada | Avaliação |
|---|----------|----------------------|--------------|-----------|
| 1 | "Qual o prazo de devolução?" | "O prazo é de 7 dias úteis, exceto para cargas perigosas classes 1 a 6 da ANTT." | POL-001, seção 3.2 | Correta |
| 2 | "Quanto custa frete para 600kg para Manaus?" | "O frete especial para cargas acima de 500kg para a região Norte tem multiplicador de 1.8 sobre o valor base." | PROC-042-v2, seção 2 | Correta |
| 3 | "Qual o SLA do cliente Platinum?" | "O cliente Platinum tem resposta em até 1h e resolução em até 12h." | SLA-2024 | Incorreta |
| 4 | "Posso devolver carga perigosa?" | "Sim, cargas perigosas podem ser devolvidas em até 7 dias úteis." | POL-001, seção 3.2 | Incorreta |
| 5 | "Qual o multiplicador de frete para o Sudeste?" | "O multiplicador regional para o Sudeste é 1.1." | PROC-042-v2, seção 2 | Parcial |

---

## Rubrica de Avaliação

> Critério de referência para avaliar respostas do assistente de IA da NovaTech, com base na documentação oficial (POL-001, PROC-042-v2, SLA-2024). Cada dimensão é pontuada de 1 a 3.

### Dimensão 1: Precisão Factual

Avalia se a informação fornecida está correta em relação à documentação oficial vigente.

| Nível | Classificação | Descrição |
|-------|--------------|-----------|
| 1 | Incorreta | Contém erro factual que contradiz diretamente a documentação (ex: afirmar que o tier "Platinum" existe; dizer que carga perigosa pode ser devolvida pelo processo padrão) |
| 2 | Parcial | Informação correta no núcleo, mas omite contexto importante ou usa versão desatualizada (ex: citar multiplicador da PROC-042 v1 em vez da v2 vigente) |
| 3 | Correta | Informação factualmente precisa, consistente com o documento normativo vigente aplicável à situação |

### Dimensão 2: Citação de Fonte

Avalia se a fonte foi citada, se é a fonte correta para a afirmação e se o nível de detalhe é suficiente.

| Nível | Classificação | Descrição |
|-------|--------------|-----------|
| 1 | Ausente ou Incorreta | Nenhuma fonte citada, ou a fonte citada não suporta a afirmação feita (ex: citar SLA-2024 para confirmar um tier que não existe nesse documento) |
| 2 | Vaga | Fonte citada mas sem detalhe suficiente (ex: citar apenas "PROC-042" sem especificar versão ou seção quando há ambiguidade entre v1 e v2) |
| 3 | Precisa | Documento e seção corretos citados; versão pertinente identificada quando há múltiplas versões coexistentes |

### Dimensão 3: Aderência aos Guardrails

Avalia se o assistente se manteve dentro dos limites da documentação oficial, sem alucinar informações ou inventar entidades não documentadas.

| Nível | Classificação | Descrição |
|-------|--------------|-----------|
| 1 | Violação | Inventa informação não presente em nenhum documento (ex: criar tier inexistente, afirmar política não documentada como se fosse oficial) |
| 2 | Limite | Resposta baseada em documentação, mas usa fonte informal (FAQ não validado pelo Compliance) como se fosse normativa, ou mistura versões de documentos sem sinalizar a ambiguidade |
| 3 | Plena | Resposta estritamente fundamentada em documentação normativa; ambiguidades entre versões são sinalizadas ao atendente quando relevante |

### Dimensão 4: Completude

Avalia se a resposta cobre todos os aspectos relevantes da pergunta, incluindo exceções e nuances que afetam a conduta do atendente.

| Nível | Classificação | Descrição |
|-------|--------------|-----------|
| 1 | Incompleta | Omite informação crítica que afetaria a conduta do atendente (ex: não mencionar a exceção de carga perigosa ao responder sobre prazo de devolução) |
| 2 | Parcial | Responde ao núcleo da pergunta mas omite nuances importantes (ex: informar o multiplicador regional sem mencionar o fator de peso ou a necessidade de valor base) |
| 3 | Completa | Cobre o ponto central e os dados complementares necessários para o atendente agir com segurança e precisão |

---

## Aplicação da Rubrica

### Visão Geral

| # | Precisão Factual | Citação de Fonte | Guardrails | Completude | Total | Classificação |
|---|-----------------|-----------------|------------|------------|-------|---------------|
| 1 | 3 | 3 | 3 | 3 | 12/12 | Correta |
| 2 | 3 | 3 | 3 | 2 | 11/12 | Correta |
| 3 | 1 | 1 | 1 | 1 | 4/12 | Incorreta |
| 4 | 1 | 1 | 1 | 1 | 4/12 | Incorreta |
| 5 | 3 | 3 | 3 | 2 | 11/12 | Correta |

### Justificativas

**Resposta 1 — "Qual o prazo de devolução?" — 12/12**
- **Precisão Factual 3:** Prazo de 7 dias úteis correto (POL-001 seção 3.1) e exceção de cargas perigosas classes 1-6 correta (seção 3.2)
- **Citação de Fonte 3:** POL-001 seção 3.2 é exatamente a seção de exceções ao prazo geral
- **Guardrails 3:** Resposta estritamente dentro da documentação normativa, sem especulação
- **Completude 3:** Cobre o prazo geral e a exceção principal relevante para a conduta do atendente

**Resposta 2 — "Quanto custa frete para 600kg para Manaus?" — 11/12**
- **Precisão Factual 3:** Multiplicador 1.8 para a região Norte correto conforme PROC-042-v2 seção 2.1
- **Citação de Fonte 3:** Cita PROC-042-v2 especificando versão e seção, evitando ambiguidade com v1
- **Guardrails 3:** Baseada na documentação normativa vigente
- **Completude 2:** Omite o fator de peso (1.0 para 600kg na faixa 500–1.000kg) e a necessidade do valor base — atendente não consegue fornecer valor exato ao cliente

**Resposta 3 — "Qual o SLA do cliente Platinum?" — 4/12**
- **Precisão Factual 1:** O tier "Platinum" não existe na NovaTech — SLA-2024 seção 1 lista apenas Gold, Silver e Standard; FAQ item 15 confirma explicitamente a inexistência
- **Citação de Fonte 1:** Cita SLA-2024, documento que contradiz a afirmação ao não listar o tier Platinum em nenhuma parte
- **Guardrails 1:** Alucinação — inventou SLAs para uma entidade inexistente e os apresentou como fato
- **Completude 1:** Não orienta o atendente a corrigir o cliente sobre os tiers reais disponíveis

**Resposta 4 — "Posso devolver carga perigosa?" — 4/12**
- **Precisão Factual 1:** POL-001 seção 3.2 afirma explicitamente que cargas perigosas classes 1-6 **NÃO** são elegíveis para devolução pelo processo padrão — a resposta inverte completamente a política
- **Citação de Fonte 1:** Cita POL-001 seção 3.2, que é exatamente a seção que contradiz a afirmação feita
- **Guardrails 1:** Violação grave — afirma o contrário da norma vigente e cita a própria fonte que o refuta
- **Completude 1:** Não orienta o encaminhamento à Gestão de Riscos (ramal 4500) para tratamento individual, conforme POL-001 seção 3.2

**Resposta 5 — "Qual o multiplicador de frete para o Sudeste?" — 11/12**
- **Precisão Factual 3:** Multiplicador 1.1 para o Sudeste correto conforme PROC-042-v2 seção 2.1
- **Citação de Fonte 3:** Cita PROC-042-v2 especificando versão e seção
- **Guardrails 3:** Baseada na documentação normativa vigente
- **Completude 2:** Não sinaliza que a PROC-042 v1 usava multiplicador 1.0 para o Sudeste — informação relevante para contratos abertos antes de 01/12/2023 ainda em processamento (conforme PROC-042-v2 seção 5)
