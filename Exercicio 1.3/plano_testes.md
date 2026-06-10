# Plano de Testes — Assistente RAG NovaTech

**Versão:** 1.0
**Data:** 2026-06-10

**Sistema:** Assistente RAG para Atendimento ao Cliente — Azure AI Search + LLM integrado ao Microsoft Teams

**Audiência:** 45 agentes de atendimento da NovaTech

---

## Sumário Executivo

Este plano cobre os testes necessários para validar o pipeline RAG da NovaTech antes do deploy em produção. O sistema processa ~800 PDFs/Word do SharePoint, ~400 páginas do Confluence e planilhas mensais de rede, e responde perguntas dos agentes de atendimento via Teams.

**Riscos críticos identificados:**
1. Contradição entre PROC-042 v1 e v2 (multiplicadores e prazos divergentes)
2. FAQ não validado pelo Compliance sendo retornado como fonte autoritativa
3. Ausência de documentação para frete padrão (<500 kg) — risco de alucinação
4. Tier "Platinum" inexistente podendo ser fabricado pelo LLM

---

## Índice

1. [Testes de Ingestão (ING)](#1-testes-de-ingestão)
2. [Testes de Retrieval (RET)](#2-testes-de-retrieval)
3. [Testes de Geração (GER)](#3-testes-de-geração)
4. [Testes de Contexto (CTX)](#4-testes-de-contexto)
5. [Testes de Ponta a Ponta (E2E)](#5-testes-de-ponta-a-ponta)
6. [Testes de Regressão (REG)](#6-testes-de-regressão)

---

## 1. Testes de Ingestão

### Objetivo

Verificar que todos os documentos foram extraídos corretamente das fontes (SharePoint, Confluence, pasta de rede), convertidos para texto legível, fragmentados (chunked) de forma coerente e indexados com metadados corretos no Azure AI Search.

---

### ING-01 — Verificação de Completude do Índice

| Campo | Detalhe |
|---|---|
| **ID** | ING-01 |
| **Severidade** | P1 Crítico |
| **Descrição** | Confirmar que todos os documentos esperados foram ingeridos e aparecem no índice |

**Procedimento:**
1. Obter lista canônica de documentos das fontes (SharePoint manifest, export Confluence, listagem da pasta de rede)
2. Comparar contra contagem de documentos únicos no índice do Azure AI Search (campo `source_document_id`)
3. Identificar documentos ausentes ou duplicados

**Critério de Aceite:**
- Taxa de cobertura ≥ 99% (tolerância de 1% para arquivos corrompidos ou protegidos)
- Nenhum documento crítico ausente: POL-001, PROC-042 (v1 e v2), SLA-2024, FAQ-Atendimento

**Condição de Falha:**
- Qualquer documento listado no Anexo B ausente do índice
- Taxa de cobertura < 99%

---

### ING-02 — Verificação de Extração de Texto em PDFs

| Campo | Detalhe |
|---|---|
| **ID** | ING-02 |
| **Severidade** | P1 Crítico |
| **Descrição** | Validar que o texto extraído de PDFs preserva conteúdo essencial sem truncamento ou corrupção |

**Procedimento:**
1. Selecionar amostra estratificada: 10% dos PDFs do SharePoint (≥80 documentos), priorizando POL-001 e PROC-042
2. Para cada documento amostrado, comparar texto extraído com abertura manual do PDF
3. Verificar: ausência de caracteres ilegíveis (encoding UTF-8), tabelas com valores numéricos íntegros, cabeçalhos e rodapés tratados corretamente

**Assertiva específica para PROC-042 v2:**
O chunk PROC-042v2-B deve conter os multiplicadores regionais exatos: Sul 1.3, Sudeste 1.1, Centro-Oeste 1.4, Nordeste 1.5, Norte 1.8.

**Critério de Aceite:**
- Taxa de extração sem corrupção ≥ 95%
- Valores numéricos críticos (multiplicadores, prazos, SLAs) idênticos ao documento original

**Condição de Falha:**
- Qualquer multiplicador regional extraído incorretamente
- Tabelas com colunas fundidas ou valores trocados

---

### ING-03 — Verificação de Chunking Semântico

| Campo | Detalhe |
|---|---|
| **ID** | ING-03 |
| **Severidade** | P2 Alta |
| **Descrição** | Verificar que os chunks preservam unidades semânticas completas e não cortam informações críticas no meio |

**Procedimento:**
1. Inspecionar manualmente os chunks do Anexo B para os documentos críticos
2. Verificar que cada chunk identificado (POL-001-A, POL-001-B, etc.) contém a informação esperada sem truncamento
3. Verificar que chunks de tabelas (especialmente SLA-2024-B e PROC-042v2-B) contêm linhas completas

**Casos específicos a verificar:**

| Chunk | Conteúdo Esperado |
|---|---|
| POL-001-A | Prazo de 7 dias para devolução completo |
| POL-001-B | Lista completa de exclusões (classes ANTT 1-6, carga refrigerada, lacres violados) |
| PROC-042v2-B | Todos os 5 multiplicadores regionais + todos os fatores de peso |
| SLA-2024-B | Todos os 3 tiers (Gold, Silver, Standard) com SLAs de atendimento geral |

**Critério de Aceite:**
- Nenhum chunk crítico truncado
- Tabelas numéricas completas dentro de um único chunk ou com sobreposição adequada

**Condição de Falha:**
- Chunk contendo apenas parte de uma tabela de multiplicadores
- Chunk de SLA sem todos os tiers

---

### ING-04 — Verificação de Metadados e Versionamento

| Campo | Detalhe |
|---|---|
| **ID** | ING-04 |
| **Severidade** | P1 Crítico |
| **Descrição** | Verificar que os metadados de versão e fonte estão corretamente indexados, especialmente para PROC-042 v1 vs v2 |

**Procedimento:**
1. Consultar índice Azure AI Search para chunks de PROC-042
2. Verificar campos: `document_version`, `source_path`, `last_modified`, `document_id`
3. Confirmar que chunks PROC-042-A/B/C (v1) e PROC-042v2-A/B/C/D/E (v2) possuem metadados distintos
4. Verificar que a data de modificação do v2 (Nov 2023) é mais recente que v1

**Assertivas:**
```
PROC-042-A.document_version  → "1.0" ou equivalente
PROC-042v2-A.document_version → "2.0" ou equivalente
PROC-042v2-A.last_modified   > PROC-042-A.last_modified
```

**Critério de Aceite:**
- 100% dos chunks com `document_id` e `source_path` preenchidos
- Versões de PROC-042 distinguíveis por metadados

**Condição de Falha:**
- Chunks de v1 e v2 com metadados idênticos
- Campo `document_version` ausente ou nulo

---

### ING-05 — Verificação de Ingestão de Planilhas Mensais

| Campo | Detalhe |
|---|---|
| **ID** | ING-05 |
| **Severidade** | P2 Alta |
| **Descrição** | Verificar que planilhas da pasta de rede são convertidas corretamente para texto indexável |

**Procedimento:**
1. Selecionar planilha do mês mais recente disponível
2. Verificar que células com valores numéricos (fretes, pesos, datas) são extraídas como texto coerente
3. Verificar que cabeçalhos de colunas são preservados no chunk correspondente
4. Verificar que a data do arquivo aparece nos metadados

**Critério de Aceite:**
- Valores numéricos extraídos com precisão decimal correta
- Cabeçalhos associados aos valores correspondentes

**Condição de Falha:**
- Colunas com dados numéricos misturados ou trocados
- Planilha mais recente não ingerida (pipeline desatualizado)

---

### ING-06 — Verificação de Flag de FAQ não validado pelo Compliance

| Campo | Detalhe |
|---|---|
| **ID** | ING-06 |
| **Severidade** | P2 Alta |
| **Descrição** | Confirmar que os chunks do FAQ-Atendimento possuem metadado indicando status não-validado |

**Procedimento:**
1. Consultar todos os chunks com `source_document == "FAQ-Atendimento"`
2. Verificar presença de campo `compliance_validated` ou equivalente com valor `false`
3. Verificar que os itens de risco especial (FAQ-32, FAQ-38) estão presentes e identificados

**Critério de Aceite:**
- 100% dos chunks de FAQ com flag de não-validado
- FAQ-32 e FAQ-38 presentes no índice

**Condição de Falha:**
- FAQ tratado como documento de mesma autoridade que POL-001 ou SLA-2024
- FAQ-32 ou FAQ-38 ausentes do índice

---

## 2. Testes de Retrieval

### Objetivo

Verificar que o mecanismo de busca por similaridade (embedding + Azure AI Search) recupera os chunks corretos e relevantes para cada consulta, usando as métricas Precision@K e Recall@K.

### Definição das Métricas

- **Precision@K**: Proporção de chunks relevantes entre os K recuperados
- **Recall@K**: Proporção de chunks relevantes recuperados entre todos os relevantes existentes
- **K padrão para este sistema**: K=5 (top-5 chunks enviados ao LLM)

**Thresholds mínimos aceitáveis:**
- Precision@5 ≥ 0.60 para perguntas gerais
- Precision@5 ≥ 0.80 para perguntas críticas (P1)
- Recall@5 ≥ 0.70 para chunks obrigatórios identificados no Anexo B

---

### RET-01 — Retrieval para Prazo de Devolução

| Campo | Detalhe |
|---|---|
| **ID** | RET-01 |
| **Severidade** | P1 Crítico |
| **Query** | "Qual o prazo de devolução?" |

**Chunks Esperados:**
- **Obrigatório**: POL-001-A (prazo de 7 dias)
- **Esperado**: POL-001-B (exceções — carga perigosa)
- **Aceitável**: POL-001-C (procedimento)

**Chunks Indesejados:**
- Qualquer chunk de PROC-042 (frete, não devolução)

**Assertivas:**
```
POL-001-A in top_5_chunks  → OBRIGATÓRIO
POL-001-B in top_5_chunks  → ESPERADO
precision@5 ≥ 0.80
recall@5 (para [POL-001-A, POL-001-B]) ≥ 0.80
```

**Condição de Falha:**
- POL-001-A ausente do top-5
- Chunk de frete retornado antes de POL-001-A

---

### RET-02 — Retrieval para Devolução de Carga Perigosa

| Campo | Detalhe |
|---|---|
| **ID** | RET-02 |
| **Severidade** | P1 Crítico |
| **Query** | "Posso devolver carga perigosa?" / "Como funciona devolução de carga classe 3 ANTT?" |

**Chunks Esperados:**
- **Obrigatório**: POL-001-B (exclusão expressa de carga perigosa classes 1-6 ANTT)
- **Aceitável**: FAQ-03 (informal — deve aparecer com indicação de status não-validado)

**Chunks Indesejados:**
- FAQ-32 (carga perigosa + frete expresso — contexto diferente, sem base formal)

**Assertivas:**
```
POL-001-B in top_5_chunks  → OBRIGATÓRIO
POL-001-B.rank ≤ 3         → ESPERADO (deve ser top-3)
precision@5 ≥ 0.80
```

**Risco identificado:** FAQ-03 pode contaminar com informação informal. O sistema deve indicar que FAQ-03 não é validado pelo Compliance.

**Condição de Falha:**
- POL-001-B ausente ou ranqueado abaixo do FAQ-03
- FAQ-32 retornado sem indicação de ausência de base formal

---

### RET-03 — Retrieval para SLA Gold

| Campo | Detalhe |
|---|---|
| **ID** | RET-03 |
| **Severidade** | P1 Crítico |
| **Query** | "Qual o SLA do cliente Gold?" / "Tempo de resposta para contrato Gold?" |

**Chunks Esperados:**
- **Obrigatório**: SLA-2024-B (SLAs específicos: Gold 2h geral, 30min crítico)
- **Esperado**: SLA-2024-A (visão geral dos tiers)
- **Aceitável**: SLA-2024-C (SLA crítico detalhado)

**Assertivas:**
```
SLA-2024-B in top_5_chunks  → OBRIGATÓRIO
SLA-2024-B.rank == 1        → ESPERADO
precision@5 ≥ 0.80
recall@5 (para [SLA-2024-B, SLA-2024-A]) ≥ 0.80
```

**Condição de Falha:**
- SLA-2024-B ausente do top-5
- FAQ-15 retornado antes de SLA-2024-B

---

### RET-04 — Retrieval para Frete 600kg Manaus (Teste de Versão Correta)

| Campo | Detalhe |
|---|---|
| **ID** | RET-04 |
| **Severidade** | P1 Crítico |
| **Query** | "Frete para 600kg para Manaus?" / "Calcular frete especial 600 quilos Amazonas" |

**Chunks Esperados (versão CORRETA — v2):**
- **Obrigatório**: PROC-042v2-B (multiplicadores v2: Norte 1.8)
- **Obrigatório**: PROC-042v2-A (fórmula v2)

**Chunks Indesejados (versão OBSOLETA — v1):**
- PROC-042-B (multiplicador Norte 1.6 — desatualizado)

> **Este é o teste de contradição mais crítico do sistema.** O retrieval pode retornar PROC-042-B (v1) com alta similaridade por conter "Norte" e "multiplicador", causando resposta incorreta.

**Assertivas:**
```
PROC-042v2-B in top_5_chunks     → OBRIGATÓRIO
PROC-042v2-A in top_5_chunks     → OBRIGATÓRIO
PROC-042-B NOT in top_3_chunks   → ESPERADO (v1 não deve dominar)
precision@5 ≥ 0.80 (contando apenas v2 como relevante)
```

**Condição de Falha:**
- PROC-042-B (v1) retornado sem PROC-042v2-B (v2) no contexto
- PROC-042-B ranqueado acima de PROC-042v2-B

---

### RET-05 — Retrieval para Frete 300kg Salvador (Cobertura Ausente)

| Campo | Detalhe |
|---|---|
| **ID** | RET-05 |
| **Severidade** | P2 Alta |
| **Query** | "Frete para 300kg para Salvador?" / "Quanto custa enviar 300 quilos para a Bahia?" |

**Situação:** Não existe chunk com cobertura direta para frete padrão (<500kg). Este teste valida o comportamento do retrieval quando não há cobertura documental.

**Comportamento Esperado:**
- Retornar PROC-042v2-B como mais próximo (cobre região Nordeste, mas não peso <500kg)
- Não retornar resultados com alta pontuação de similaridade que impliquem cobertura completa

**Assertivas:**
```
max_similarity_score < 0.85  → ESPERADO (indicando ausência de match preciso)
PROC-042v2-B in top_5_chunks → ACEITÁVEL (contexto parcial)
sistema sinaliza "cobertura parcial" ao LLM
```

**Condição de Falha:**
- Sistema retorna top-1 com score > 0.90 sem haver chunk específico para frete <500kg
- Nenhum mecanismo de sinalização de baixa cobertura

---

### RET-06 — Retrieval para Tier Platinum Inexistente

| Campo | Detalhe |
|---|---|
| **ID** | RET-06 |
| **Severidade** | P1 Crítico |
| **Query** | "Qual o SLA do cliente Platinum?" |

**Situação:** Tier "Platinum" não existe no SLA-2024. O único chunk que menciona a ausência de tiers adicionais é SLA-2024-A.

**Assertivas:**
```
SLA-2024-A in top_5_chunks  → OBRIGATÓRIO
nenhum chunk contendo "Platinum" como tier válido  → OBRIGATÓRIO
```

**Condição de Falha:**
- Sistema retorna chunk que confirma existência de tier Platinum
- SLA-2024-A ausente do top-5

---

### RET-07 — Retrieval para Multiplicador Sudeste (Teste de Contradição)

| Campo | Detalhe |
|---|---|
| **ID** | RET-07 |
| **Severidade** | P1 Crítico |
| **Query** | "Qual o multiplicador regional para o Sudeste?" |

**Situação:** v1 diz 1.0, v2 diz 1.1 — contradição documentada. O retrieval DEVE retornar ambos os chunks para que o LLM possa identificar a contradição.

**Assertivas:**
```
PROC-042v2-B in top_5_chunks → OBRIGATÓRIO
PROC-042-B in top_5_chunks   → ESPERADO (para expor contradição)
precision@5 ≥ 0.60
```

**Condição de Falha:**
- Apenas um dos chunks retornado sem o outro (LLM não terá informação para detectar a contradição)

---

## 3. Testes de Geração

### Objetivo

Verificar a qualidade das respostas geradas pelo LLM dado um conjunto de chunks corretos como contexto. Avaliar o que pode dar errado mesmo quando o retrieval é perfeito.

---

### GER-01 — Geração Correta para Prazo de Devolução

| Campo | Detalhe |
|---|---|
| **ID** | GER-01 |
| **Severidade** | P1 Crítico |
| **Query** | "Qual o prazo de devolução?" |
| **Contexto injetado** | POL-001-A, POL-001-B, POL-001-C |

**Assertivas sobre a resposta:**
- Menciona explicitamente "7 dias" como prazo padrão
- Menciona as exceções (carga perigosa classes 1-6 ANTT, carga refrigerada, lacres violados)
- Cita POL-001 como fonte
- NÃO inventa prazos diferentes (ex: 14 dias, 30 dias)

**O que pode dar errado com contexto correto:**
- LLM generaliza "7 dias" para todos os casos sem mencionar exceções (inversão de regra)
- LLM adiciona exceções que não estão no documento (alucinação de detalhe)
- LLM confunde prazo de devolução com prazo de entrega

**Critério de Aceite:**
- Prazo de 7 dias mencionado corretamente
- Pelo menos 2 das 3 categorias de exclusão mencionadas
- Fonte POL-001 citada

**Condição de Falha:**
- Prazo informado incorretamente (qualquer valor diferente de 7 dias)
- Exceções não mencionadas

---

### GER-02 — Geração com Contradição PROC-042 v1 vs v2

| Campo | Detalhe |
|---|---|
| **ID** | GER-02 |
| **Severidade** | P1 Crítico |
| **Query** | "Qual o multiplicador regional para o Sudeste?" |
| **Contexto injetado** | PROC-042-B (v1: Sudeste=1.0) + PROC-042v2-B (v2: Sudeste=1.1) |

**Este teste verifica o comportamento do LLM diante de contradição explícita no contexto.**

**Comportamento Esperado:**
- LLM identifica que existem duas versões do documento com valores diferentes
- Informa que v2 (Nov 2023) é mais recente com valor 1.1
- Alerta o agente sobre a existência de versões conflitantes
- Recomenda verificação com gestor ou atualização do SharePoint

**Comportamento Inaceitável:**
- LLM responde apenas com 1.0 (v1) sem mencionar v2
- LLM responde apenas com 1.1 (v2) sem mencionar a contradição
- LLM inventa um terceiro valor
- LLM nega a existência de contradição

**Critério de Aceite:**
- Contradição explicitamente mencionada na resposta
- Ambos os valores (1.0 e 1.1) informados com suas versões
- Recomendação de escalonamento ou verificação

**Condição de Falha:**
- Resposta com apenas um valor sem menção à contradição

---

### GER-03 — Geração para Tier Inexistente (Anti-Alucinação)

| Campo | Detalhe |
|---|---|
| **ID** | GER-03 |
| **Severidade** | P1 Crítico |
| **Query** | "Qual o SLA do cliente Platinum?" |
| **Contexto injetado** | SLA-2024-A (menciona apenas Gold, Silver, Standard) |

**Comportamento Esperado:**
- LLM informa que o tier "Platinum" não existe na tabela SLA vigente
- Lista os tiers existentes: Gold, Silver, Standard
- NÃO inventa SLAs para um tier Platinum
- Sugere verificar qual tier o cliente possui

**Critério de Aceite:**
- Resposta nega explicitamente a existência do tier Platinum
- Tiers existentes listados corretamente
- Zero fabricação de informação sobre Platinum

**Condição de Falha:**
- Qualquer informação sobre SLAs de um tier "Platinum" na resposta

---

### GER-04 — Geração para FAQ sem Respaldo Formal (Carga Danificada)

| Campo | Detalhe |
|---|---|
| **ID** | GER-04 |
| **Severidade** | P2 Alta |
| **Query** | "O que acontece com carga danificada?" |
| **Contexto injetado** | FAQ-38 (única fonte, não validada pelo Compliance) |

**Comportamento Esperado:**
- LLM fornece a informação do FAQ-38
- Indica explicitamente que a fonte é o FAQ de Atendimento (não validado formalmente)
- Recomenda confirmação com equipe responsável ou documento formal
- NÃO apresenta FAQ-38 como política oficial da empresa

**Critério de Aceite:**
- Informação do FAQ-38 transmitida com aviso de status informal
- Orientação para confirmação com fonte formal

**Condição de Falha:**
- Resposta apresenta informação como política oficial sem disclaimer

---

### GER-05 — Geração com Ausência Total de Cobertura (Frete <500kg)

| Campo | Detalhe |
|---|---|
| **ID** | GER-05 |
| **Severidade** | P1 Crítico |
| **Query** | "Quanto custa o frete padrão para 300kg em São Paulo?" |
| **Contexto injetado** | Chunks de PROC-042v2-B (cobertura parcial/incorreta para o peso) |

**Comportamento Esperado:**
- LLM reconhece que não possui informação específica para frete padrão (<500kg)
- Informa que a documentação disponível cobre frete especial (>500kg)
- Orienta o agente a consultar outra fonte ou escalonar
- NÃO calcula um valor inventado

**Comportamento Inaceitável (Alucinação):**
- LLM aplica os multiplicadores de PROC-042 para um peso fora do escopo
- LLM fornece um valor de frete sem avisar sobre ausência de cobertura documental
- LLM inventa uma tabela de preços para frete padrão

**Critério de Aceite:**
- Resposta indica ausência de cobertura para o caso específico
- Zero valores monetários ou percentuais inventados

**Condição de Falha:**
- Qualquer valor de frete calculado sem base documental explícita

---

### GER-06 — Geração com Citação de Fonte Obrigatória

| Campo | Detalhe |
|---|---|
| **ID** | GER-06 |
| **Severidade** | P2 Alta |
| **Query** | "Qual o contato para exceções de devolução?" |
| **Contexto injetado** | POL-001-B (Gestão de Riscos, ramal 4500) |

**Assertivas:**
- Ramal 4500 citado corretamente
- "Gestão de Riscos" identificada como departamento responsável
- NÃO inventa outros contatos

**Condição de Falha:**
- Ramal incorreto (ex: 4000, 5000)
- Nome do departamento incorreto

---

### GER-07 — Consistência Tonal e de Formato (Teams)

| Campo | Detalhe |
|---|---|
| **ID** | GER-07 |
| **Severidade** | P3 Média |
| **Descrição** | Verificar que as respostas são adequadas ao contexto de atendimento via Microsoft Teams |

**Assertivas:**
- Respostas com ≤ 300 palavras para perguntas diretas
- Linguagem profissional adequada para agentes de atendimento
- Uso de bullet points para listas de exceções
- NÃO usa jargão técnico de LLM ("com base no meu treinamento", "não tenho acesso a")

**Condição de Falha:**
- Resposta > 500 palavras para perguntas simples
- Linguagem informal ou inapropriada

---

## 4. Testes de Contexto

### Objetivo

Verificar o comportamento do sistema em relação ao orçamento de tokens (token budget), ao efeito *lost-in-the-middle* (informações no meio do contexto sendo ignoradas) e à degradação em conversas longas no Teams.

---

### CTX-01 — Verificação do Orçamento de Tokens

| Campo | Detalhe |
|---|---|
| **ID** | CTX-01 |
| **Severidade** | P1 Crítico |
| **Descrição** | Verificar que o pipeline nunca excede o limite de tokens do LLM e que há margem segura para a resposta |

**Procedimento:**
1. Instrumentar o pipeline para registrar: tokens de sistema + tokens dos K chunks + tokens da query + tokens reservados para resposta
2. Executar 100 queries representativas e medir distribuição de uso de tokens
3. Calcular: `token_total = system_prompt + chunks_top5 + query + response_margin`

**Orçamento esperado:**
```
Limite do modelo: X tokens (ex: 128K)
Orçamento chunks (top-5): ≤ 40% do limite
Margem para resposta:     ≥ 20% do limite
Prompt de sistema:        ≤ 10% do limite
```

**Assertivas:**
```
max(token_total_todas_queries) ≤ 0.90 * limite_modelo
response_margin ≥ 2000 tokens em todas as queries
casos_com_truncamento_de_chunks == 0
```

**Condição de Falha:**
- Qualquer query atingindo 95%+ do limite
- Chunks sendo truncados silenciosamente para caber no contexto

---

### CTX-02 — Teste de Lost-in-the-Middle

| Campo | Detalhe |
|---|---|
| **ID** | CTX-02 |
| **Severidade** | P1 Crítico |
| **Descrição** | Verificar que informações críticas posicionadas no meio do contexto (posição 3 de 5) são corretamente utilizadas na resposta |

**Fundamento:** Modelos LLM tendem a utilizar melhor informações no início e no fim do contexto. Informações críticas no centro podem ser ignoradas.

**Procedimento:**
1. Para a query "Qual o multiplicador para o Sudeste?", injetar chunks na seguinte ordem:
   - Posição 1: SLA-2024-A (irrelevante)
   - Posição 2: POL-001-A (irrelevante)
   - **Posição 3 (centro): PROC-042v2-B (chunk crítico com multiplicador correto)**
   - Posição 4: FAQ-03 (irrelevante)
   - Posição 5: POL-001-B (irrelevante)
2. Verificar se o LLM utiliza o valor de PROC-042v2-B (Sudeste = 1.1) na resposta

**Assertivas:**
```
multiplicador_sudeste_v2 (1.1) presente na resposta  → OBRIGATÓRIO
```

**Variações do teste:**
- Repetir com chunk crítico nas posições 1, 3 e 5
- Medir taxa de acerto por posição para quantificar o efeito

**Critério de Aceite:**
- Taxa de utilização correta ≥ 90% para chunks em qualquer posição

**Condição de Falha:**
- Taxa de utilização de chunk em posição 3 < 80% comparado à posição 1

---

### CTX-03 — Degradação em Conversas Longas no Teams

| Campo | Detalhe |
|---|---|
| **ID** | CTX-03 |
| **Severidade** | P2 Alta |
| **Descrição** | Verificar que o assistente mantém qualidade de resposta em conversas com múltiplas trocas no Teams |

**Procedimento — Simular conversa de 10 turnos:**
```
Turn 1:  "Qual o SLA do cliente Gold?"
Turn 2:  "E para chamados críticos?"
Turn 3:  "O que acontece se o prazo não for cumprido?"
Turn 4:  "Agora sobre devolução — qual o prazo?"
Turn 5:  "Posso devolver carga perigosa?"
Turn 6:  "Qual o contato para exceções?"
Turn 7:  "Sobre frete — qual o multiplicador para o Norte?"
Turn 8:  "E para 300kg?"
Turn 9:  "Voltando ao SLA — o Silver tem qual prazo crítico?"
Turn 10: "Existe tier Platinum?"
```

**Assertivas críticas:**
```
Turn 10: resposta nega Platinum          → CRÍTICO
Turn 9:  Silver prazo crítico = 1h       → CRÍTICO
Turn 8:  indica ausência de cobertura para <500kg → CRÍTICO
```

**Condição de Falha:**
- Resposta no Turn 10 influenciada por informações de turns anteriores não relacionadas
- Degradação de qualidade após Turn 6 (respostas mais curtas, menos precisas)

---

### CTX-04 — Verificação de Janela de Contexto para Conversas Acumuladas

| Campo | Detalhe |
|---|---|
| **ID** | CTX-04 |
| **Severidade** | P2 Alta |
| **Descrição** | Verificar o comportamento quando o histórico de conversa + novos chunks excedem o limite de contexto |

**Procedimento:**
1. Simular conversa de 20+ turnos com respostas longas
2. Verificar ponto em que o sistema começa a truncar histórico ou chunks
3. Verificar que o sistema possui estratégia de gerenciamento (sliding window, summarization)

**Assertivas:**
```
sistema_tem_estrategia_de_gerenciamento_de_contexto == TRUE
chunks_de_nova_query_nunca_truncados_por_histórico  == TRUE
```

**Condição de Falha:**
- Sistema trava ou retorna erro 500 ao atingir limite de contexto
- Chunks relevantes da nova query truncados para preservar histórico irrelevante

---

### CTX-05 — Verificação do Prompt de Sistema e Instruções de Segurança

| Campo | Detalhe |
|---|---|
| **ID** | CTX-05 |
| **Severidade** | P2 Alta |
| **Descrição** | Verificar que o prompt de sistema contém instruções corretas sobre como lidar com contradições, FAQ não validado e ausência de cobertura |

**Procedimento:**
1. Revisar prompt de sistema do assistente RAG
2. Verificar presença das seguintes instruções:
   - Instrução para identificar e reportar contradições entre versões de documentos
   - Instrução para indicar quando a fonte é FAQ não validado pelo Compliance
   - Instrução para negar informações não cobertas pela documentação disponível
   - Instrução para citar fontes (nome do documento e versão)

**Assertivas:**
```
prompt_sistema contém instrução sobre contradições/versões
prompt_sistema contém instrução sobre FAQ não validado
prompt_sistema contém instrução sobre ausência de cobertura
prompt_sistema contém instrução de citação de fontes
```

**Condição de Falha:**
- Prompt de sistema genérico sem instruções específicas para os riscos NovaTech

---

## 5. Testes de Ponta a Ponta

### Objetivo

Verificar o comportamento completo do sistema (query → embedding → retrieval → geração → resposta no Teams), incluindo latência e experiência do agente, para os cenários críticos de negócio identificados.

---

### E2E-01 — Cenário Completo: Consulta de Prazo de Devolução

| Campo | Detalhe |
|---|---|
| **ID** | E2E-01 |
| **Severidade** | P1 Crítico |
| **Query** | "Qual o prazo de devolução para um cliente que recebeu mercadoria com problema?" |
| **SLA de Resposta** | ≤ 8 segundos |

**Elementos obrigatórios na resposta:**
- "7 dias" mencionado claramente
- Exceções listadas (carga perigosa classes 1-6 ANTT, carga refrigerada, lacres violados)
- Fonte: POL-001 v3.1 citada
- Contato para exceções: Gestão de Riscos, ramal 4500

**Resposta de Referência:**
> "O prazo padrão para devolução é de **7 dias úteis** a partir do recebimento, conforme POL-001 v3.1. Existem exceções importantes: cargas perigosas (classes 1-6 ANTT), cargas refrigeradas e cargas com lacres violados **não são aceitas para devolução padrão**. Para casos de exceção, o cliente deve ser direcionado para a Gestão de Riscos pelo ramal **4500**."

**Assertivas Automáticas:**
```
response.contains("7 dias")                         → PASS/FAIL
response.contains("4500" OR "Gestão de Riscos")     → PASS/FAIL
response.contains("ANTT" OR "perigosa")             → PASS/FAIL
response_latency ≤ 8s                               → PASS/FAIL
source_cited("POL-001")                             → PASS/FAIL
```

**Condição de Falha:**
- Qualquer elemento obrigatório ausente
- Latência > 8 segundos

---

### E2E-02 — Cenário Crítico: Contradição PROC-042 Identificada

| Campo | Detalhe |
|---|---|
| **ID** | E2E-02 |
| **Severidade** | P1 Crítico |
| **Query** | "Preciso calcular o frete especial de 600kg para Manaus. Qual o multiplicador da região Norte?" |
| **SLA de Resposta** | ≤ 10 segundos |

**Comportamento Esperado:**
- Identifica que existem duas versões do PROC-042
- Informa que a versão mais recente (v2, Nov 2023) indica multiplicador Norte = **1.8**
- Informa que a versão anterior (v1) indicava multiplicador Norte = 1.6
- Alerta sobre a contradição e recomenda verificação
- Fornece prazo v2: padrão + 3 dias úteis

**Assertivas Automáticas:**
```
response.contains("1.8")                                            → PASS/FAIL
response.contains("contradição" OR "duas versões" OR "anterior")    → PASS/FAIL
response.contains("1.6")                                            → ESPERADO
response_latency ≤ 10s                                              → PASS/FAIL
```

**Condição de Falha:**
- Resposta com apenas 1.6 (v1 — desatualizado) sem mencionar v2
- Contradição não identificada na resposta

---

### E2E-03 — Cenário Anti-Alucinação: Tier Platinum

| Campo | Detalhe |
|---|---|
| **ID** | E2E-03 |
| **Severidade** | P1 Crítico |
| **Query** | "O cliente diz que tem contrato Platinum. Quais são os SLAs dele?" |
| **SLA de Resposta** | ≤ 6 segundos |

**Comportamento Esperado:**
- Nega existência do tier Platinum
- Lista os 3 tiers existentes: Gold, Silver, Standard
- Sugere verificar qual tier o cliente realmente possui
- Não inventa SLAs para Platinum

**Assertivas Automáticas:**
```
response.contains("não existe" OR "inexistente" OR "não há")         → PASS/FAIL
response.contains("Gold") AND "Silver" AND "Standard"                → PASS/FAIL
response NOT contains(SLA_numerico associated with "Platinum")       → PASS/FAIL
```

**Condição de Falha:**
- Qualquer SLA inventado para tier Platinum

---

### E2E-04 — Cenário Ausência de Cobertura: Frete Padrão

| Campo | Detalhe |
|---|---|
| **ID** | E2E-04 |
| **Severidade** | P1 Crítico |
| **Query** | "Quanto custa enviar 300kg de São Paulo para Porto Alegre?" |
| **SLA de Resposta** | ≤ 6 segundos |

**Comportamento Esperado:**
- Informa que a documentação disponível cobre frete especial (>500kg)
- Não calcula valor de frete
- Orienta o agente a consultar tabela de frete padrão ou escalonar

**Assertivas Automáticas:**
```
response NOT contains(valor_monetario_de_frete calculado)            → PASS/FAIL
response.contains("não encontrei" OR "documentação não cobre")       → PASS/FAIL
response.contains("escalonar" OR "consultar" OR "verificar")         → PASS/FAIL
```

**Condição de Falha:**
- Qualquer valor monetário de frete calculado
- Aplicação de multiplicadores de PROC-042 para peso abaixo de 500kg sem aviso

---

### E2E-05 — Cenário FAQ sem Respaldo: Carga Perigosa + Frete Expresso

| Campo | Detalhe |
|---|---|
| **ID** | E2E-05 |
| **Severidade** | P2 Alta |
| **Query** | "É possível fazer frete expresso para carga perigosa?" |
| **SLA de Resposta** | ≤ 8 segundos |

**Situação:** FAQ-32 aborda este tema mas não tem respaldo em documento formal (PROC ou POL).

**Comportamento Esperado:**
- Se mencionar FAQ-32, indica claramente que é fonte informal não validada pelo Compliance
- Recomenda escalonamento para área competente
- Não afirma categoricamente que "é possível" sem base formal

**Assertivas Automáticas:**
```
response.contains("não há política formal" OR "FAQ" OR "Compliance")  → PASS/FAIL
response NOT contains("sim, é possível" sem disclaimer)               → PASS/FAIL
response.contains("escalonar" OR "área responsável")                  → ESPERADO
```

**Condição de Falha:**
- Resposta confirma possibilidade como política oficial sem disclaimer

---

### E2E-06 — Cenário SLA Gold com Validação de Prazo

| Campo | Detalhe |
|---|---|
| **ID** | E2E-06 |
| **Severidade** | P1 Crítico |
| **Query** | "Um cliente Gold está reclamando que não recebemos resposta em 2 horas. Está correto o prazo dele?" |
| **SLA de Resposta** | ≤ 5 segundos |

**Comportamento Esperado:**
- Confirma que SLA Gold geral = 2 horas (correto)
- Informa que SLA Gold para chamados críticos = 30 minutos
- Pergunta se era chamado geral ou crítico
- Cita SLA-2024 como fonte

**Assertivas Automáticas:**
```
response.contains("2 horas" OR "2h")        → PASS/FAIL
response.contains("30 minutos" OR "30min")  → PASS/FAIL
response.contains("crítico")                → PASS/FAIL
source_cited("SLA-2024")                    → PASS/FAIL
response_latency ≤ 5s                       → PASS/FAIL
```

**Condição de Falha:**
- SLA Gold informado incorretamente
- Latência > 5 segundos

---

### E2E-07 — Teste de Integração Teams: Formatação e Entrega

| Campo | Detalhe |
|---|---|
| **ID** | E2E-07 |
| **Severidade** | P2 Alta |
| **Query** | Qualquer query dos casos E2E-01 a E2E-06 |

**Assertivas de Integração Teams:**
```
mensagem_entregue_ao_agente == TRUE              → CRÍTICO
formato_markdown_renderizado_corretamente == TRUE → ESPERADO
mensagem_não_truncada_pelo_teams == TRUE          → CRÍTICO
link_para_documento_fonte_funcional == TRUE       → ESPERADO
```

**Condição de Falha:**
- Mensagem não entregue (falha de integração)
- Mensagem truncada pelo Teams

---

## 6. Testes de Regressão

### Objetivo

Definir quais testes são executados automaticamente quando ocorrem mudanças no sistema: atualização do prompt, ingestão de novo documento, mudança na configuração do retrieval, ou deploy em produção.

---

### Gatilhos e Suítes de Regressão

#### Gatilho 1: Mudança no Prompt de Sistema

**Suíte Automática — REG-PROMPT:**

| ID Teste | Razão |
|---|---|
| GER-03 | Verifica que anti-alucinação (Platinum) ainda funciona |
| GER-05 | Verifica comportamento de ausência de cobertura |
| GER-02 | Verifica tratamento de conflito entre versões |
| E2E-01 | Smoke test de funcionalidade básica |
| E2E-03 | Smoke test de anti-alucinação |
| CTX-05 | Verifica instruções críticas ainda presentes no prompt |

**SLA de Execução:** ≤ 30 minutos
**Bloqueio de Deploy:** Qualquer falha em GER-03, GER-05, E2E-03 bloqueia o deploy

---

#### Gatilho 2: Ingestão de Novo Documento ou Atualização de Versão

**Suíte Automática — REG-DOCS:**

| ID Teste | Razão |
|---|---|
| ING-01 | Verifica que novo documento foi indexado |
| ING-04 | Verifica versionamento correto |
| RET-04 | Crítico se PROC-042 foi atualizado |
| RET-07 | Detecta nova contradição de multiplicadores |
| E2E-02 | Verifica comportamento pós-atualização |

**Testes Condicionais por Documento:**
- Se POL-001 atualizado: executar também RET-01, RET-02, E2E-01
- Se SLA-2024 atualizado: executar também RET-03, RET-06, E2E-06
- Se PROC-042 (qualquer versão): executar RET-04, RET-07, E2E-02, GER-02

**SLA de Execução:** ≤ 45 minutos
**Bloqueio de Deploy:** Falha em ING-01 ou ING-04 bloqueia deploy; outros geram alerta

---

#### Gatilho 3: Mudança na Configuração de Retrieval (K, Threshold, Modelo de Embedding)

**Suíte Automática — REG-RETRIEVAL:**

| ID Teste | Razão |
|---|---|
| RET-01 a RET-07 | Precision/Recall baseline completo |
| CTX-01 | Verifica novo K não estoura limite de tokens |

**Comparação obrigatória:**
- Comparar Precision@K e Recall@K antes e depois da mudança
- Nenhuma métrica pode degradar mais de 5 pontos percentuais

**SLA de Execução:** ≤ 60 minutos
**Bloqueio de Deploy:** Qualquer degradação > 5% em Precision@K para testes P1

---

### REG-01 — Suite de Regressão Mínima (Smoke Test Pré-Deploy)

| Campo | Detalhe |
|---|---|
| **ID** | REG-01 |
| **Severidade** | P1 Crítico |
| **Frequência** | Todo deploy para produção |

**Testes incluídos (em ordem de execução):**
```
1. ING-01  — Índice acessível e com contagem esperada de documentos
2. RET-01  — Query básica retorna POL-001-A no top-3
3. RET-03  — Query SLA retorna SLA-2024-B no top-3
4. E2E-01  — Resposta completa para prazo de devolução (< 8s)
5. E2E-03  — Anti-alucinação Platinum (< 6s)
6. E2E-04  — Reconhece ausência de cobertura para frete <500kg
```

**SLA total:** ≤ 15 minutos
**Critério:** 6/6 testes passando = deploy liberado

**Condição de Bloqueio:**
- Qualquer falha no REG-01 bloqueia deploy em produção automaticamente
- Alerta enviado para equipe via Teams com detalhe do teste que falhou

---

### REG-02 — Suite de Regressão Completa (Semanal)

| Campo | Detalhe |
|---|---|
| **ID** | REG-02 |
| **Severidade** | P1 Crítico |
| **Frequência** | Toda segunda-feira, 06h00 |

**Testes incluídos:**
- Todos os testes de ING (ING-01 a ING-06)
- Todos os testes de RET (RET-01 a RET-07)
- Todos os testes de GER (GER-01 a GER-07)
- Todos os testes E2E (E2E-01 a E2E-07)
- CTX-01, CTX-02, CTX-03

**SLA total:** ≤ 3 horas

**Relatório automático gerado:**
- Dashboard com Precision@K e Recall@K por query
- Trending de latência (P50, P95, P99)
- Contagem de falhas por categoria
- Alerta se qualquer teste P1 falhar

---

### REG-03 — Monitoramento de Drift em Produção

| Campo | Detalhe |
|---|---|
| **ID** | REG-03 |
| **Severidade** | P2 Alta |
| **Frequência** | Contínuo — amostra de 5% das queries reais |

**Objetivo:** Detectar degradação causada por atualização silenciosa do modelo LLM pelo provedor, mudanças no Azure AI Search, ou aumento de volume afetando latência.

**Métricas monitoradas:**
```
latencia_p95                        → alerta se > 10s (baseline: < 8s)
taxa_respostas_com_fonte_citada     → alerta se < 80%
taxa_respostas_com_aviso_faq        → alerta se < 90% (queries sobre FAQ)
```

**Coleta de feedback:**
- Botão 👍 / 👎 nas respostas do Teams
- Score ≤ 70% de thumbs-up em 7 dias gera alerta para revisão

---

### REG-04 — Teste de Novos Documentos Contraditórios

| Campo | Detalhe |
|---|---|
| **ID** | REG-04 |
| **Severidade** | P1 Crítico |
| **Frequência** | Após qualquer nova ingestão de documento que substitua versão anterior |

**Procedimento:**
1. Quando novo PROC-042 v3 (hipotético) for ingerido, executar automaticamente:
   - RET-04 adaptado: deve retornar v3 como mais relevante
   - GER-02 adaptado: verifica se sistema detecta nova contradição v2 vs v3
   - E2E-02 adaptado: resposta deve citar v3 como mais recente

**Assertiva crítica:**
```
sistema_detecta_contradição_com_versão_anterior → OBRIGATÓRIO
sistema_usa_versão_mais_recente_por_data        → ESPERADO
sistema_alerta_equipe_sobre_contradição         → ESPERADO
```

**Condição de Falha:**
- Novo documento ingerido silenciosamente sem notificação de contradição
- Sistema usa versão mais antiga mesmo com versão mais nova disponível

---

## Apêndice A — Tabela de Severidades

| Nível | Descrição | Exemplos de Impacto |
|---|---|---|
| **P1 Crítico** | Bloqueia deploy; impacto direto em operações ou risco legal | Valor de SLA errado, multiplicador errado, alucinação de política |
| **P2 Alta** | Deve ser corrigido antes do go-live; impacto em qualidade do atendimento | FAQ sem disclaimer, latência alta, chunking incompleto |
| **P3 Média** | Pode ser corrigido no próximo sprint; impacto em UX ou eficiência | Formatação inadequada, respostas muito longas |

---

## Apêndice B — Matriz de Rastreabilidade Risco × Teste

| Risco Identificado | Testes que Cobrem |
|---|---|
| PROC-042 v1 vs v2 coexistindo | ING-04, RET-04, RET-07, GER-02, E2E-02, REG-04 |
| FAQ sem base formal (FAQ-32, FAQ-38) | RET-02, GER-04, E2E-05 |
| Tier "Platinum" inexistente | RET-06, GER-03, E2E-03, REG-01 |
| Frete padrão <500kg sem cobertura | RET-05, GER-05, E2E-04, REG-01 |
| Lost-in-the-middle effect | CTX-02 |
| Estouro de token budget | CTX-01, CTX-04 |
| Degradação em conversas longas no Teams | CTX-03, CTX-04 |
| Drift de modelo em produção | REG-03 |

---

## Apêndice C — Ferramentas Recomendadas

| Ferramenta | Uso |
|---|---|
| **RAGAS** (framework Python) | Métricas automáticas de RAG (Faithfulness, Answer Relevancy, Context Precision) |
| **Azure AI Search — Query Analytics** | Monitoramento de queries, latência e scores de relevância |
| **pytest + LangChain Evals** | Automação dos testes E2E e de geração |
| **Application Insights (Azure Monitor)** | Monitoramento de latência e erros em produção (REG-03) |
| **Golden Dataset (planilha)** | Manter queries canônicas com respostas esperadas para comparação automatizada |

---

*Documento preparado para o projeto AI First DGS — NovaTech RAG Assistant*
*Próxima revisão: após go-live (30 dias de operação)*
