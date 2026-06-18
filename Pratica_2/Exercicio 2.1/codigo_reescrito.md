# Exercício 2.1 — Reescrita de Teste: Padrões na Prática

Demonstração de como aplicar os Testing Standards do `AGENTS.md` reescrevendo um teste gerado pelo Copilot sem nenhum contexto de projeto.

---

## ANTES — Teste gerado pelo Copilot sem guidance

```typescript
// Teste gerado pelo Copilot sem guidance
test('query endpoint works', async () => {
  const result = await handler({ body: '{"question": "test"}' });
  expect(result).toBeDefined();
});
```

---

## Problemas identificados

Cada problema abaixo referencia a regra correspondente no `AGENTS.md → Testing Standards`.

1. **`test()` em vez de `describe`/`it`**
   Regra: *Naming Convention* — o padrão do projeto exige `describe` para agrupar por módulo ou cenário e `it` para o comportamento esperado. A API `test()` não cria hierarquia nem contexto.

2. **Descrição vaga: `'query endpoint works'`**
   Regra: *Naming Convention* — `it` deve ser uma frase completa em inglês no formato `should <expected behaviour> [when <condition>]`. "Works" não diz o que é esperado nem qual o cenário testado; se o teste falhar, a mensagem de erro não ajuda a diagnosticar nada.

3. **Sem estrutura Arrange / Act / Assert**
   Regra: *Every test MUST have: AAA structure* — as três fases devem ser separadas por linhas em branco com comentários `// Arrange`, `// Act`, `// Assert`. O teste original mistura tudo em duas linhas.

4. **`expect(result).toBeDefined()` como única asserção**
   Regra: *MUST NOT: `expect(x).toBeDefined()` as sole assertion* — `undefined` é o único valor que faria esse teste falhar. Um `statusCode: 500`, um body vazio, uma resposta com `citations: []` — tudo passaria. A asserção não detecta nenhuma regressão real.

5. **Sem msw — chamadas HTTP reais para Azure**
   Regra: *MUST NOT: real HTTP calls to Azure AI Search / Azure OpenAI* — sem interceptação, o `handler` dispara requisições reais, tornando o teste lento, flaky e dependente de credenciais de ambiente. A regra exige handlers msw em `tests/mocks/handlers.ts`.

6. **Input `'{"question": "test"}'` — dado inventado, fora das fixtures**
   Regra: *Fixture Pattern* — queries devem vir de `tests/fixtures/queries.ts`, que contém perguntas representativas do domínio NovaTech (SLA, frete, políticas). `"test"` não representa nenhum cenário real e não permite validar o comportamento esperado.

7. **Sem `beforeAll` / `afterEach` / `afterAll` — estado não isolado**
   Regra: *Every test MUST have: Isolated state* — sem setup/teardown do servidor msw, cada execução pode vazar estado para outros testes ou, pior, fazer chamadas reais em caso de falha na inicialização.

---

## DEPOIS — Teste reescrito seguindo os Testing Standards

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

---

## O que mudou

| # | Antes | Depois | Por que importa |
|---|---|---|---|
| 1 | `test('query endpoint works', ...)` | `describe('QueryEndpoint')` + `it('should return 200 ...')` | Cria hierarquia legível; a saída do Vitest (`QueryEndpoint > when ... > should ...`) identifica o contexto sem abrir o arquivo |
| 2 | Descrição vaga `'works'` | Frase completa `'should return 200 with a non-empty answer and at least one citation'` | Quando o teste falha no CI, o nome descreve exatamente o contrato quebrado sem precisar ler o código |
| 3 | Tudo em duas linhas | Blocos separados `// Arrange`, `// Act`, `// Assert` com linhas em branco | Qualquer desenvolvedor localiza instantaneamente onde está o setup, a execução e a verificação |
| 4 | `expect(result).toBeDefined()` | `expect(result.statusCode).toBe(200)` + `expect(body.answer).toContain(...)` + `expect(body.citations).toHaveLength(1)` | As asserções verificam o contrato real do endpoint; um `statusCode: 500` ou `citations: []` falham o teste corretamente |
| 5 | Sem mock — HTTP real para Azure | `setupServer(...handlers)` com msw interceptando Azure AI Search e Azure OpenAI | O teste roda offline, é determinístico, não consome créditos Azure e não depende de credenciais no ambiente de CI |
| 6 | `'{"question": "test"}'` inline | `queries.slaStandard` da fixture | A query representa um caso real do domínio NovaTech; a resposta esperada (`'5 dias úteis'`, `sourceId: 'sla-standard-2024'`) é verificável e significativa |
| 7 | Sem lifecycle | `beforeAll` / `afterEach` / `afterAll` gerenciando o servidor msw | Garante isolamento: cada `it` começa com os handlers padrão, handlers de override são removidos após cada teste, e o servidor fecha ao final do arquivo |
