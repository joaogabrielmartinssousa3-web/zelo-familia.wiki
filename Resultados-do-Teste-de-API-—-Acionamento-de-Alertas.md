# Resultados do Teste de API — Acionamento de Alertas

## Endpoint Testado

`POST /api/alertas`

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | `http://localhost:8080` |
| Data de execução | Jun 01, 2026 |

## Casos de Teste e Evidências

### CT01 — Requisição Válida

*   **Resultado esperado:** `200 OK` com mensagem "Alerta SOS disparado para familiares"
*   **Resultado obtido:** `200 OK` com mensagem "Alerta SOS disparado para familiares"
*   **Status:** Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "sucesso",
  "mensagem": "Alerta SOS disparado para familiares"
}
```

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 1 | 1 | 0 |

## Conclusão

O teste automatizado para o endpoint `POST /api/alertas` executado via Postman apresentou conformidade com o comportamento esperado da API, confirmando o disparo do alerta SOS para familiares.
