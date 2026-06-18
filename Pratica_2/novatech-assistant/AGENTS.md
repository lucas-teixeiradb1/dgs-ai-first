# AGENTS.md — NovaTech Assistant

> Constitution do projeto. Todo agente de IA (Copilot, Claude Code) lê este arquivo antes de gerar qualquer artefato.
> As seções abaixo são preenchidas por papéis diferentes nos exercícios do Cenário 2.

## Project Overview
<!-- TODO (Tech Lead — Ex. 2.1) -->

## Tech Stack & Architecture
<!-- TODO (Tech Lead — Ex. 2.1): inclui regras de gerenciamento de contexto da ADR-0002 -->

## Coding Standards (Tech Lead)
<!-- TODO (Tech Lead — Ex. 2.1) -->

## Product Rules & Guardrails (Product Specialist)
<!-- TODO (Product Specialist — Ex. 2.3) -->

## Testing Standards (QA)

### Tooling

| Concern | Tool | Constraint |
|---|---|---|
| Unit & integration tests | **Vitest 2** | Single runner for all test tiers — do not introduce Jest, Mocha, or any other runner |
| External HTTP mocking | **msw (Mock Service Worker)** | Mandatory for every call to Azure AI Search or Azure OpenAI — no exceptions |
| CI execution | **GitHub Actions** (`.github/workflows/ci.yml`) | Test suite runs on every PR; the workflow must pass before merge is allowed |
| Coverage gate | **80% line coverage** | Vitest `--coverage` is enforced in CI; a PR that drops coverage below 80% is blocked |

> The coverage threshold is defined in `vitest.config.ts` (`coverage: { lines: 80 }`) and enforced by the CI workflow — never lower it locally to make a PR pass.

---

### Naming Convention

Test files: `<module>.test.ts` placed in `tests/unit/` (pure logic) or `tests/integration/` (multi-component, mocked HTTP).

```typescript
describe('PromptBuilder', () => {
  describe('when context exceeds budget', () => {
    it('should truncate chunks to fit within the 8 000-token context window', () => { ... })
    it('should always preserve the system prompt regardless of chunk count', () => { ... })
  })
})
```

Rules:
- `describe` → module/class name **or** `when <condition>` for behaviour groups
- `it` → `should <expected behaviour> [when <condition>]` — full English sentence, no abbreviations
- One assertion **intent** per `it` block (multiple `expect` calls are fine when they verify the same logical outcome)

---

### Every test MUST have

1. **AAA structure** — blank lines separate Arrange / Act / Assert:
   ```typescript
   // Arrange
   const chunks = makeChunks(5, { sourceId: 'sla-standard-2024' })
   const query = queries.slaStandard

   // Act
   const prompt = buildPrompt(query, chunks)

   // Assert
   expect(prompt.tokenCount).toBeLessThanOrEqual(12_000)
   expect(prompt.sections).toContain('system')
   ```

2. **Specific assertions** — verify the concrete value or shape, not mere existence:
   ```typescript
   // ✅ correct
   expect(response.citations).toHaveLength(2)
   expect(response.citations[0].sourceId).toBe('sla-standard-2024')

   // ❌ wrong
   expect(response.citations).toBeTruthy()
   ```

3. **Isolated state** — each `it` sets up its own data via `beforeEach` or inline; never rely on state left by a previous test.

---

### Every test MUST NOT have

| Forbidden | Why | Alternative |
|---|---|---|
| Real HTTP calls to Azure AI Search / Azure OpenAI | Flaky, slow, incurs cost | msw handlers in `tests/mocks/handlers.ts` |
| Production `process.env` keys | Leaks secrets, creates environment coupling | `vi.stubEnv()` with fake values |
| `expect(x).toBeTruthy()` or `expect(x).toBeDefined()` as sole assertion | Passes on any non-null value — misses regressions | Assert the concrete value |
| Tests that depend on execution order | Breaks with `--shuffle` or parallel runs | Each `it` must set up its own state |
| `setTimeout` / `sleep` waits | Non-deterministic and slow | Mock timers with `vi.useFakeTimers()` |
| Module-level state mutated without teardown | Pollutes other tests | Restore in `afterEach`; call `vi.restoreAllMocks()` |
| Merging while line coverage is below 80% | CI gate blocks the merge — lowering the threshold locally is not allowed | Write the missing unit or integration test |

---

### Mocking Pattern

#### HTTP — Mock Service Worker (msw)

All outbound HTTP to Azure services is intercepted by msw. Handlers live in `tests/mocks/handlers.ts` and are activated in `vitest.config.ts` via a setup file.

```typescript
// tests/mocks/handlers.ts
import { http, HttpResponse } from 'msw'
import { searchResponse } from '../fixtures/chunks'
import { completionResponse } from '../fixtures/expected-responses'

export const handlers = [
  http.post('https://*.search.windows.net/indexes/*/docs/search', () =>
    HttpResponse.json(searchResponse)
  ),
  http.post(
    'https://*.openai.azure.com/openai/deployments/*/chat/completions',
    () => HttpResponse.json(completionResponse)
  ),
]
```

Individual tests may override a handler for failure scenarios:

```typescript
server.use(
  http.post('https://*.search.windows.net/*/docs/search', () =>
    HttpResponse.json({ error: 'ServiceUnavailable' }, { status: 503 })
  )
)
```

#### Data — Factory Functions

Never construct raw objects inline. Use typed factory functions from `tests/factories/`:

```typescript
// tests/factories/chunk.factory.ts
export function makeChunk(overrides: Partial<Chunk> = {}): Chunk {
  return {
    id: 'chunk-001',
    sourceId: 'sla-standard-2024',
    sourceTitle: 'Tabela de SLA — Clientes Standard',
    content: 'O prazo de entrega para clientes Standard é de 5 dias úteis.',
    tokenCount: 320,
    vigencia: '2024-01-01',
    ...overrides,
  }
}

export function makeChunks(count = 5, overrides: Partial<Chunk> = {}): Chunk[] {
  return Array.from({ length: count }, (_, i) =>
    makeChunk({ id: `chunk-${String(i).padStart(3, '0')}`, ...overrides })
  )
}
```

Internal module dependencies: use `vi.mock()` at the top of the test file and restore with `vi.restoreAllMocks()` in `afterEach`.

---

### Fixture Pattern

Fixtures in `tests/fixtures/` are **curated, named datasets** representing the NovaTech domain. They are not factories — they are stable reference values reused across multiple test files.

**Rule:** Fixture data must reflect real NovaTech document types (SLA tables, freight rules, compliance policies, contradiction pairs per ADR-0003). Never use lorem ipsum or generic placeholders.

#### `tests/fixtures/queries.ts` — Representative RAG queries

```typescript
export const queries = {
  // Happy-path: directly answerable from current indexed docs
  slaStandard: 'Qual o prazo de entrega para clientes Standard?',
  freteRegionalSul: 'Como é calculado o frete para a região Sul?',
  politicaDevolucao: 'Qual a política de devolução para produtos não refrigerados?',

  // Edge cases
  contradictoryPolicy:
    'Qual a política de devolução para produtos refrigerados?', // ADR-0003 scenario
  noAnswer: 'Qual o horário de funcionamento da cafeteria?',   // out-of-scope

  // Context budget stress (ADR-0002: ~8K token budget for chunks)
  multiTopicLong:
    'Explique o processo completo de abertura de reclamação, incluindo SLA de resposta, escalada para supervisor e registro no sistema.',
} as const
```

#### `tests/fixtures/chunks.ts` — Sample retrieved chunks

```typescript
import { makeChunk } from '../factories/chunk.factory'

export const chunks = {
  slaStandard: makeChunk({
    sourceId: 'sla-standard-2024',
    sourceTitle: 'Tabela de SLA — Clientes Standard v2024',
    vigencia: '2024-01-01',
    tokenCount: 320,
  }),
  contradictoryOld: makeChunk({
    sourceId: 'politica-devolucao-2022',
    sourceTitle: 'Política de Devolução v2022',
    vigencia: '2022-03-01',
    tokenCount: 410,
  }),
  contradictoryNew: makeChunk({
    sourceId: 'politica-devolucao-2024',
    sourceTitle: 'Política de Devolução v2024',
    vigencia: '2024-01-01',
    tokenCount: 390,
  }),
  tableChunk: makeChunk({
    sourceId: 'tabela-frete-sul',
    content: '| Região | Prazo | Custo base |\n|---|---|---|\n| Sul | 3d úteis | R$ 18,00 |',
    tokenCount: 95,
  }),
} as const

// Ready-to-use msw response body for Azure AI Search
export const searchResponse = {
  value: [chunks.slaStandard],
  '@odata.count': 1,
}
```

#### `tests/fixtures/expected-responses.ts` — Expected assistant outputs

```typescript
export const expectedResponses = {
  slaStandard: {
    answer: expect.stringContaining('5 dias úteis'),
    citations: [expect.objectContaining({ sourceId: 'sla-standard-2024' })],
    confidence: expect.any(String),
  },
  contradictory: {
    // ADR-0003: model must cite the newer document
    answer: expect.any(String),
    citations: [expect.objectContaining({ sourceId: 'politica-devolucao-2024' })],
  },
  noAnswer: {
    answer: expect.stringMatching(/não encontrei|não há informações/i),
    citations: [],
  },
} as const

// Ready-to-use msw response body for Azure OpenAI chat completions
export const completionResponse = {
  choices: [{
    message: {
      role: 'assistant',
      content: 'O prazo de entrega para clientes Standard é de 5 dias úteis. [sla-standard-2024]',
    },
    finish_reason: 'stop',
  }],
  usage: { prompt_tokens: 1200, completion_tokens: 48, total_tokens: 1248 },
}
```

## Project Management Rules (Delivery Manager)
<!-- TODO (Delivery Manager — Ex. 2.3) -->

## Build & Deploy
<!-- TODO (Tech Lead — Ex. 2.1) -->
