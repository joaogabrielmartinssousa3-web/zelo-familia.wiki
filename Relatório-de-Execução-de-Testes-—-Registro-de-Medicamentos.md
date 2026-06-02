# Resultados do Teste de API — Registro de Medicamentos

## Endpoint Testado

`POST /api/medicamentos`

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | `http://localhost:8080` |
| Data de execução | Jun 01, 2026 |

## Casos de Teste e Evidências

### CT01 — Dosagem inválida (0)

*   **Resultado esperado:** `400 Bad Request` com mensagem "Dosagem inválida"
*   **Resultado obtido:** `400 Bad Request` com mensagem "Dosagem inválida"
*   **Status:** Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "erro",
  "mensagem": "Dosagem inválida"
}
```

### CT02 — Dosagem excede limite (51)

*   **Resultado esperado:** `400 Bad Request` com mensagem "Dosagem excede limite"
*   **Resultado obtido:** `400 Bad Request` com mensagem "Dosagem excede limite"
*   **Status:** Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "erro",
  "mensagem": "Dosagem excede limite"
}
```

### CT03 — Dosagem válida (25)

*   **Resultado esperado:** `201 Created` com mensagem "Medicamento registrado"
*   **Resultado obtido:** `201 Created` com mensagem "Medicamento registrado"
*   **Status:** Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "sucesso",
  "mensagem": "Medicamento registrado"
}
```

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 3 | 3 | 0 |

## Conclusão

Os testes automatizados para o endpoint `POST /api/medicamentos` executados via Postman apresentaram conformidade com o comportamento esperado da API, validando corretamente as regras de negócio para a dosagem do medicamento.
