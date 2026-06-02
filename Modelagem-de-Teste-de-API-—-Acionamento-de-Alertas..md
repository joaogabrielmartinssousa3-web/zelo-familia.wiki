# Modelagem de Teste de API — Acionamento de Alertas

## Endpoint

`POST /api/alertas`

## Partições de Equivalência — Requisição Válida

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Requisição válida | Envio de uma requisição POST válida | `status: sucesso`, `mensagem: Alerta SOS disparado para familiares` (HTTP 200) |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Partição P1: Requisição Válida

**Requisição:**
```json
{}
```

**Resultado esperado:**
*   Status HTTP: `200 OK`
*   Corpo da resposta:
    ```json
    {
      "status": "sucesso",
      "mensagem": "Alerta SOS disparado para familiares"
    }
    ```
