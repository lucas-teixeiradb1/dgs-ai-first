```
  Outcomes:
  - Atendente recebe resposta relevante em < 30s
  - Toda resposta cita ao menos uma fonte
  - Quando confiança é baixa, resposta inclui aviso
  - Cargas perigosas nunca recebem informação de devolução
  
  Verification Criteria:
  - VC-01: Resposta em < 30s para 95% das queries
  - VC-02: 100% das respostas incluem campo source_document
  - VC-03: Queries sobre carga perigosa + devolução retornam negativa explícita
  - VC-04: Queries sem match retornam mensagem padrão de "não encontrado"
  ```