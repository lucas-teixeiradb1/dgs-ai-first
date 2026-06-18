# Skill: create-integration-test

> Skill do tipo **artifact** — encapsula como gerar testes de integração para o pipeline de RAG do NovaTech Assistant seguindo os Testing Standards definidos no `AGENTS.md`.

---

## Quando usar (frase-ativação)

Esta skill se aplica quando o prompt contiver qualquer variação de:

- *"Crie um teste de integração para `[handler / endpoint / serviço]`"*
- *"Escreva testes para o módulo `[nome]`"*
- *"Adicione cobertura de integração para a função `[nome]`"*
- *"Gere o arquivo `.test.ts` para `[módulo]`"*
- *"Preciso de testes que cubram `[VC ou requisito]`"*

**Não usar** para testes unitários de funções puras (sem I/O externo) — nesses casos, omitir o setup de msw e o servidor.

---

## Dependências (ler antes de executar)

Antes de gerar qualquer artefato, ler as seguintes skills na ordem indicada:

| Ordem | Skill | Por quê |
|---|---|---|
| 1 | `foundation/typescript-conventions.md` | Garante ESM (`import`/`export`), `strict: true`, ausência de `any` |
| 2 | `foundation/project-structure.md` | Define onde criar o arquivo: `tests/integration/<module>.test.ts` |
| 3 | `domain/testing-patterns.md` | Padrões AAA, mocking e fixtures específicos do projeto |

Se as skills acima estiverem vazias, derivar as regras diretamente do `AGENTS.md → Testing Standards`.

---

## Template com placeholders

```typescript
// tests/integration/<MODULE_FILE>.test.ts
import { describe, it, expect, beforeAll, afterAll, afterEach } from 'vitest'
import { http, HttpResponse } from 'msw'
import { setupServer } from 'msw/node'
import { handlers } from '../mocks/handlers'
import { queries } from '../fixtures/queries'
import { <HANDLER_IMPORT> } from '../../src/functions/<MODULE_FILE>/handler'

// msw intercepts all HTTP to Azure AI Search and Azure OpenAI
const server = setupServer(...handlers)

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

describe('<MODULE_NAME>', () => {
  describe('when <SCENARIO>', () => {
    it('should <EXPECTED_BEHAVIOUR> when <CONDITION>', async () => {
      // Arrange
      const event = { body: JSON.stringify({ question: queries.<FIXTURE_QUERY> }) }

      // Act
      const result = await <HANDLER_IMPORT>(event)
      const body = JSON.parse(result.body)

      // Assert
      expect(result.statusCode).toBe(<STATUS_CODE>)
      expect(body.<FIELD>).<MATCHER>(<VALUE>)
    })
  })

  describe('when <FAILURE_SCENARIO>', () => {
    it('should <FALLBACK_BEHAVIOUR>', async () => {
      // Arrange — override handler to simulate failure condition
      server.use(
        http.post('<AZURE_ENDPOINT_PATTERN>', () =>
          HttpResponse.json(<ERROR_BODY>, { status: <ERROR_STATUS> })
        )
      )
      const event = { body: JSON.stringify({ question: queries.<FIXTURE_QUERY> }) }

      // Act
      const result = await <HANDLER_IMPORT>(event)
      const body = JSON.parse(result.body)

      // Assert
      expect(result.statusCode).toBe(<FALLBACK_STATUS_CODE>)
      expect(body.<ERROR_FIELD>).<ERROR_MATCHER>(<ERROR_VALUE>)
    })
  })
})
```

**Mapa de placeholders:**

| Placeholder | O que preencher |
|---|---|
| `<MODULE_FILE>` | Nome do módulo em kebab-case, ex: `query-handler` |
| `<MODULE_NAME>` | Nome PascalCase para o `describe` externo, ex: `QueryEndpoint` |
| `<HANDLER_IMPORT>` | Nome da função exportada em `src/functions/…/handler.ts` |
| `<SCENARIO>` | Condição do cenário em inglês, ex: `the question matches indexed documents` |
| `<EXPECTED_BEHAVIOUR>` | Comportamento esperado em inglês, ex: `return 200 with answer and citations` |
| `<CONDITION>` | Condição adicional se houver, ex: `the document is indexed` (omitir se redundante) |
| `<FIXTURE_QUERY>` | Chave de `tests/fixtures/queries.ts`, ex: `slaStandard`, `noAnswer` |
| `<STATUS_CODE>` | Código HTTP esperado, ex: `200`, `400`, `503` |
| `<FIELD>` | Campo do body a verificar, ex: `answer`, `citations`, `error` |
| `<MATCHER>` | Matcher Vitest, ex: `toContain`, `toHaveLength`, `toBe`, `toMatch` |
| `<VALUE>` | Valor esperado concreto, ex: `'5 dias úteis'`, `1`, `/não encontrei/i` |
| `<AZURE_ENDPOINT_PATTERN>` | Padrão de URL msw, ex: `https://*.search.windows.net/indexes/*/docs/search` |
| `<ERROR_BODY>` | Corpo da resposta de erro do mock, ex: `{ error: 'ServiceUnavailable' }` |
| `<ERROR_STATUS>` | Código HTTP do erro simulado, ex: `503`, `429` |
| `<FAILURE_SCENARIO>` | Descrição do cenário de falha, ex: `Azure AI Search is unavailable` |
| `<FALLBACK_BEHAVIOUR>` | Comportamento esperado na falha, ex: `return 503 with error message` |

---

## Exemplos

### ✅ DO — Teste bem escrito

> Fonte: `Exercicio 2.1/codigo_reescrito.md → DEPOIS`

```typescript
// tests/integration/query-handler.test.ts
import { describe, it, expect, beforeAll, afterAll, afterEach } from 'vitest'
import { http, HttpResponse } from 'msw'
import { setupServer } from 'msw/node'
import { handlers } from '../mocks/handlers'
import { queries } from '../fixtures/queries'
import { handler } from '../../src/functions/query/handler'

// msw server: intercepts all HTTP to Azure AI Search and Azure OpenAI
const server = setupServer(...handlers)

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

describe('QueryEndpoint', () => {
  describe('when the question matches indexed documents', () => {
    it('should return 200 with a non-empty answer and at least one citation', async () => {
      // Arrange
      const event = { body: JSON.stringify({ question: queries.slaStandard }) }

      // Act
      const result = await handler(event)
      const body = JSON.parse(result.body)

      // Assert
      expect(result.statusCode).toBe(200)
      expect(body.answer).toContain('5 dias úteis')
      expect(body.citations).toHaveLength(1)
      expect(body.citations[0].sourceId).toBe('sla-standard-2024')
    })
  })

  describe('when the question is outside the document base', () => {
    it('should return 200 with a "not found" answer and an empty citations list', async () => {
      // Arrange — override default handler to simulate no search results
      server.use(
        http.post('https://*.search.windows.net/indexes/*/docs/search', () =>
          HttpResponse.json({ value: [], '@odata.count': 0 })
        )
      )
      const event = { body: JSON.stringify({ question: queries.noAnswer }) }

      // Act
      const result = await handler(event)
      const body = JSON.parse(result.body)

      // Assert
      expect(result.statusCode).toBe(200)
      expect(body.answer).toMatch(/não encontrei|não há informações/i)
      expect(body.citations).toHaveLength(0)
    })
  })
})
```

**Por que este teste está correto:**
- `describe`/`it` hierárquico com frases completas em inglês
- Servidor msw configurado com lifecycle completo (`beforeAll`/`afterEach`/`afterAll`)
- `onUnhandledRequest: 'error'` captura chamadas Azure não mapeadas — falha explicitamente
- Input de `queries.slaStandard` (fixture de domínio real, não string genérica)
- AAA com linhas em branco separando as três fases
- Asserções verificam `statusCode`, `answer` e `citations` por valor concreto
- Override de handler para o cenário de falha — sem mudar o servidor global

---

### ❌ DON'T — Teste com problemas comuns de IA

> Fonte: `Exercicio 2.1/codigo_reescrito.md → ANTES`

```typescript
// Teste gerado pelo Copilot sem guidance
test('query endpoint works', async () => {
  const result = await handler({ body: '{"question": "test"}' });
  expect(result).toBeDefined();
});
```

**Por que este teste está errado:**

| Problema | Impacto |
|---|---|
| `test()` em vez de `describe`/`it` | Sem hierarquia; falha no CI não identifica contexto |
| `'query endpoint works'` — descrição vaga | Mensagem de falha inútil para diagnóstico |
| Sem msw | Dispara HTTP real para Azure a cada execução; caro, lento, flaky |
| `'{"question": "test"}'` inline | Dado inventado; não valida cenário real do domínio |
| Sem `beforeAll`/`afterEach`/`afterAll` | Estado pode vazar entre testes; sem teardown garante requisições reais |
| `expect(result).toBeDefined()` | Passa para `statusCode: 500`, body vazio ou erro — não detecta regressão |
| Sem estrutura AAA | Impossível distinguir setup, execução e verificação |

---

## Anti-padrões específicos de IA

Os padrões abaixo ocorrem sistematicamente em código gerado por LLMs sem contexto de projeto. Ao revisar ou corrigir código gerado, verificar cada um.

---

### AP-01 · `test()` sem hierarquia

**Sintoma:** `test('faz algo', () => { ... })` na raiz do arquivo.

**Causa:** LLMs treinados em tutoriais básicos usam `test()` como padrão. Sem instrução explícita, não criam `describe`.

**Correção:** Sempre usar `describe('<ModuleName>')` + `describe('when <condition>')` + `it('should ...')`.

```typescript
// ❌ gerado por IA sem contexto
test('handler works', () => { ... })

// ✅ correto
describe('QueryEndpoint', () => {
  describe('when the question matches documents', () => {
    it('should return 200 with citations', () => { ... })
  })
})
```

---

### AP-02 · Asserção de existência como critério de sucesso

**Sintoma:** `expect(result).toBeDefined()`, `expect(result).toBeTruthy()`, `expect(result).not.toBeNull()` como **única** asserção.

**Causa:** LLM não sabe a forma do objeto retornado e opta pela asserção mais segura. Passa em qualquer resposta não-`undefined` — incluindo erros 500.

**Correção:** Verificar campos concretos do contrato: `statusCode`, `body.answer`, `body.citations`.

```typescript
// ❌
expect(result).toBeDefined()

// ✅
expect(result.statusCode).toBe(200)
expect(body.answer).toContain('5 dias úteis')
expect(body.citations).toHaveLength(1)
```

---

### AP-03 · Omissão total do servidor msw

**Sintoma:** O handler é chamado diretamente sem nenhum setup de interceptação HTTP.

**Causa:** LLM não tem visibilidade das dependências externas do handler. Assume que o teste é unitário.

**Correção:** Todo teste de integração de handler que chama Azure AI Search ou Azure OpenAI deve configurar msw com `setupServer(...handlers)`.

```typescript
// ❌ — chama Azure de verdade
const result = await handler(event)

// ✅ — msw intercepta antes de sair para a rede
const server = setupServer(...handlers)
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
```

---

### AP-04 · Dados de entrada inventados ou genéricos

**Sintoma:** `{ question: "test" }`, `{ question: "hello" }`, `{ body: '{"q": "example"}' }`.

**Causa:** LLM não tem acesso às fixtures do projeto e usa placeholders.

**Correção:** Usar sempre constantes de `tests/fixtures/queries.ts` que representam perguntas reais do domínio NovaTech.

```typescript
// ❌
{ body: '{"question": "test"}' }

// ✅
import { queries } from '../fixtures/queries'
{ body: JSON.stringify({ question: queries.slaStandard }) }
// queries.slaStandard = 'Qual o prazo de entrega para clientes Standard?'
```

---

### AP-05 · Ausência de lifecycle hooks

**Sintoma:** Servidor msw criado com `setupServer()` mas sem `beforeAll`/`afterEach`/`afterAll`.

**Causa:** LLM cria o servidor mas esquece de inicializá-lo e derrubá-lo.

**Correção:** Os três hooks são obrigatórios — qualquer ausência invalida o isolamento.

```typescript
// ❌ — servidor criado mas nunca iniciado
const server = setupServer(...handlers)
// (sem beforeAll, sem afterEach, sem afterAll)

// ✅
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())  // remove overrides de each it
afterAll(() => server.close())           // libera o servidor
```

---

### AP-06 · Colisão de fases Arrange / Act / Assert

**Sintoma:** Setup, chamada e asserção em linhas consecutivas sem separação visual ou comentários.

**Causa:** LLM escreve sequência lógica sem aplicar o padrão AAA.

**Correção:** Três blocos separados por linha em branco, cada um com comentário `// Arrange`, `// Act`, `// Assert`.

```typescript
// ❌ — tudo colapsado
const result = await handler({ body: JSON.stringify({ question: queries.slaStandard }) })
expect(JSON.parse(result.body).answer).toContain('5 dias úteis')

// ✅ — fases explícitas
// Arrange
const event = { body: JSON.stringify({ question: queries.slaStandard }) }

// Act
const result = await handler(event)
const body = JSON.parse(result.body)

// Assert
expect(result.statusCode).toBe(200)
expect(body.answer).toContain('5 dias úteis')
```

---

### AP-07 · Comentários que explicam O QUÊ em vez do PORQUÊ

**Sintoma:** `// chama o handler`, `// verifica o resultado`, `// cria o evento`.

**Causa:** LLM adiciona comentários auto-explicativos por padrão.

**Correção:** Comentários só quando a intenção não é óbvia: regras de negócio, workarounds, comportamento que surpreende. Remover comentários redundantes.

```typescript
// ❌ — explica o que o código já diz
// cria o evento com a pergunta
const event = { body: JSON.stringify({ question: queries.slaStandard }) }
// chama o handler e aguarda a resposta
const result = await handler(event)

// ✅ — comentário útil: explica o PORQUÊ do override
// Arrange — override: simulate Azure Search returning empty result set (VC-04 scenario)
server.use(
  http.post('https://*.search.windows.net/indexes/*/docs/search', () =>
    HttpResponse.json({ value: [], '@odata.count': 0 })
  )
)
```

---

### AP-08 · Uso de `process.env` de produção nos testes

**Sintoma:** `process.env.AZURE_SEARCH_KEY`, `process.env.AZURE_OPENAI_ENDPOINT` referenciados diretamente no arquivo de teste.

**Causa:** LLM copia padrão de configuração da aplicação sem perceber que em testes as variáveis de produção não devem ser usadas.

**Correção:** Usar `vi.stubEnv()` com valores falsos, ou garantir que o handler leia variáveis via config injetável que pode ser sobrescrita no teste.

```typescript
// ❌ — depende de credencial real
process.env.AZURE_SEARCH_KEY = 'real-production-key'

// ✅ — stub isolado, sem vazar credencial
import { vi } from 'vitest'
vi.stubEnv('AZURE_SEARCH_KEY', 'fake-test-key-000')
// msw intercepta antes de qualquer chamada real chegar ao Azure
```

---

## Regras de output

Ao gerar o arquivo de teste, seguir estas regras na ordem indicada:

1. **Localização:** criar em `tests/integration/<module-name>.test.ts`
2. **Imports:** somente `vitest`, `msw/node`, `../mocks/handlers`, `../fixtures/queries`, e o handler do módulo
3. **Servidor msw:** sempre com `onUnhandledRequest: 'error'` — qualquer chamada não mapeada deve falhar o teste
4. **Nomenclatura:** `describe` externo = nome PascalCase do módulo; `describe` interno = `when <condição em inglês>`; `it` = `should <comportamento em inglês>`
5. **Mínimo de cenários:** 1 happy path + 1 cenário de falha (handler de erro via `server.use()`)
6. **Asserções:** verificar `statusCode`, pelo menos um campo de `body` por valor concreto, e `citations` quando aplicável
7. **Fixtures:** toda query de entrada vem de `queries.<chave>` — nunca string literal
8. **Sem comentários auto-explicativos:** apenas comentários de intenção não óbvia
