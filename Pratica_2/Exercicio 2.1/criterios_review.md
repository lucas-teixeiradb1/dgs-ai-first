# Exercício 2.1 — Critérios de Code Review para Testes Gerados por IA

Critérios operacionais derivados dos Testing Standards do `AGENTS.md`.
Cada critério é acompanhado de um checklist binário que o QA aplica linha a linha durante o review —
se qualquer item do checklist for "não", o teste **não passa**.

---

## Critério 1 — Nomenclatura e Hierarquia

Um teste gerado por IA frequentemente usa `test()` com uma string vaga. O padrão do projeto exige hierarquia explícita (`describe`/`it`) com frases que descrevem o comportamento e o cenário em inglês. Quando o teste falha no CI, o nome precisa identificar o contrato quebrado sem exigir que ninguém abra o arquivo.

### Checklist

- [ ] O arquivo usa `describe` para agrupar por módulo **e** `describe` aninhado para o cenário (`when <condition>`)
- [ ] Cada caso de teste usa `it`, não `test`
- [ ] O texto do `it` é uma frase completa em inglês no formato `should <expected behaviour> [when <condition>]`
- [ ] Nenhuma descrição contém palavras genéricas como "works", "test", "check" ou abreviações

### Violação

```typescript
// ❌ — usa test(), descrição vaga, sem hierarquia de contexto
test('query endpoint works', async () => { ... })
```

### Conformidade

```typescript
// ✅ — hierarquia describe/it, frase completa descrevendo contrato e cenário
describe('QueryEndpoint', () => {
  describe('when the question matches indexed documents', () => {
    it('should return 200 with a non-empty answer and at least one citation', async () => { ... })
  })
})
```

> **Regra AGENTS.md:** *Naming Convention* — `describe` → módulo ou `when <condition>`; `it` → `should <expected behaviour> [when <condition>]`

---

## Critério 2 — Estrutura Arrange / Act / Assert (AAA)

A IA tende a colapsar setup, execução e verificação em uma sequência contínua, impossibilitando distinguir onde cada fase começa. A estrutura AAA com comentários e linhas em branco é obrigatória — ela reduz o tempo de diagnóstico quando um teste falha e torna o teste legível por qualquer membro do time.

### Checklist

- [ ] O corpo do `it` tem exatamente três blocos separados por linhas em branco
- [ ] Cada bloco é precedido pelo comentário correspondente: `// Arrange`, `// Act`, `// Assert`
- [ ] Nenhuma linha de `expect` aparece dentro do bloco Arrange ou Act
- [ ] Nenhuma inicialização de variável aparece dentro do bloco Assert

### Violação

```typescript
// ❌ — tudo em duas linhas, sem separação de fases
test('query endpoint works', async () => {
  const result = await handler({ body: '{"question": "test"}' });
  expect(result).toBeDefined();
});
```

### Conformidade

```typescript
// ✅ — três blocos explícitos, separados por linhas em branco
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
})
```

> **Regra AGENTS.md:** *Every test MUST have: AAA structure* — linhas em branco separam as três seções

---

## Critério 3 — Asserções de Contrato Específicas

`expect(result).toBeDefined()` é a asserção mais comum gerada por IA sem contexto: ela passa para `statusCode: 500`, body vazio ou `citations: []`. O teste precisa verificar os campos concretos que compõem o contrato do endpoint — status, conteúdo da resposta e citações — para detectar regressões reais.

### Checklist

- [ ] Não existe `toBeDefined()`, `toBeTruthy()` ou `toBeNull()` como **única** asserção do `it`
- [ ] O status code HTTP é verificado com valor exato (`toBe(200)`, `toBe(400)`)
- [ ] O conteúdo da resposta é verificado por valor ou padrão (`toContain`, `toMatch`, `toBe`)
- [ ] Campos de estrutura (arrays, objetos) são verificados por comprimento e propriedade (`toHaveLength`, `toEqual`, `objectContaining`)

### Violação

```typescript
// ❌ — toBeDefined() passa para qualquer valor não-undefined,
//    incluindo { statusCode: 500, body: '' }
expect(result).toBeDefined();
```

### Conformidade

```typescript
// ✅ — cada campo do contrato é verificado de forma independente
expect(result.statusCode).toBe(200)
expect(body.answer).toContain('5 dias úteis')
expect(body.citations).toHaveLength(1)
expect(body.citations[0].sourceId).toBe('sla-standard-2024')
```

> **Regra AGENTS.md:** *MUST NOT: `expect(x).toBeDefined()` as sole assertion* — verifique o valor concreto ou a forma

---

## Critério 4 — Isolamento de Dependências Externas

Sem orientação, a IA omite completamente o mock de HTTP e deixa o handler chamar Azure AI Search e Azure OpenAI reais. Isso torna o teste lento, flaky, dependente de credenciais de ambiente e capaz de gerar custos. Todo arquivo de teste de integração deve configurar o servidor msw e gerenciar seu ciclo de vida.

### Checklist

- [ ] O arquivo importa `setupServer` de `msw/node` e configura `server` com os handlers de `tests/mocks/handlers.ts`
- [ ] `beforeAll` chama `server.listen({ onUnhandledRequest: 'error' })` — rejeita qualquer chamada HTTP não mapeada
- [ ] `afterEach` chama `server.resetHandlers()` — remove overrides de testes anteriores
- [ ] `afterAll` chama `server.close()` — libera o servidor ao final do arquivo
- [ ] Nenhuma variável de ambiente de produção (`AZURE_SEARCH_KEY`, `AZURE_OPENAI_KEY`) é referenciada diretamente no teste

### Violação

```typescript
// ❌ — sem msw: handler dispara HTTP real para Azure a cada execução
test('query endpoint works', async () => {
  const result = await handler({ body: '{"question": "test"}' });
  expect(result).toBeDefined();
});
```

### Conformidade

```typescript
// ✅ — msw intercepta todo HTTP; ciclo de vida gerenciado
import { setupServer } from 'msw/node'
import { handlers } from '../mocks/handlers'

const server = setupServer(...handlers)

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

describe('QueryEndpoint', () => {
  it('should return 200 ...', async () => { ... })
})
```

> **Regra AGENTS.md:** *MUST NOT: real HTTP calls to Azure AI Search / Azure OpenAI* + *Every test MUST have: Isolated state*

---

## Critério 5 — Dados de Domínio via Fixtures

A IA inventa dados de entrada (`"test"`, `"question"`, lorem ipsum) que não representam nenhum cenário real do domínio NovaTech. Com dados genéricos, não é possível validar que a resposta correta foi produzida. As queries devem vir de `tests/fixtures/queries.ts` e os valores esperados devem refletir documentos reais da base (SLA, frete, políticas de devolução).

### Checklist

- [ ] O input do teste usa uma constante de `tests/fixtures/queries.ts` — não uma string literal inventada
- [ ] Os valores verificados nas asserções (`toContain`, `toBe`) correspondem ao domínio NovaTech (prazos, SLA, fontes reais)
- [ ] Nenhuma string genérica como `"test"`, `"example"` ou `"foo"` aparece como valor de `question`
- [ ] Para cenários de erro ou edge cases, o override do handler msw usa dados realistas (ex: `{ value: [], '@odata.count': 0 }`)

### Violação

```typescript
// ❌ — dado inventado que não representa nenhum caso de uso real
const result = await handler({ body: '{"question": "test"}' });
```

### Conformidade

```typescript
// ✅ — query de domínio real; resposta esperada verificável
import { queries } from '../fixtures/queries'

const event = { body: JSON.stringify({ question: queries.slaStandard }) }
// queries.slaStandard = 'Qual o prazo de entrega para clientes Standard?'

// Assert — valor esperado vem da fixture/domínio, não de um placeholder
expect(body.answer).toContain('5 dias úteis')
expect(body.citations[0].sourceId).toBe('sla-standard-2024')
```

> **Regra AGENTS.md:** *Fixture Pattern* — fixture data must reflect real NovaTech document types; never use lorem ipsum or generic placeholders

---

## Resumo — Checklist consolidado para o review

| # | Critério | Bloqueante se falhar? |
|---|---|---|
| 1 | `describe`/`it` hierárquico com frase `should <behaviour>` em inglês | Sim |
| 2 | Estrutura AAA com comentários e linhas em branco separando as três fases | Sim |
| 3 | Asserções verificando campos concretos do contrato (status, answer, citations) | Sim |
| 4 | msw configurado com `beforeAll`/`afterEach`/`afterAll`; sem HTTP real para Azure | Sim |
| 5 | Dados de entrada vindos de `tests/fixtures/queries.ts`; sem strings genéricas | Sim |

> Um "não" em qualquer item é suficiente para reprovar o PR — os critérios não são sugestões.
