# Modelagem de Teste de API — Registro de Medicamentos

## Endpoint

`POST /api/medicamentos`

## Partições de Equivalência — Dosagem

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Dosagem inválida (<= 0) | Dosagem menor ou igual a zero | `status: erro`, `mensagem: Dosagem inválida` (HTTP 400) |
| P2 | Dosagem excede limite (> 50) | Dosagem maior que 50 | `status: erro`, `mensagem: Dosagem excede limite` (HTTP 400) |
| P3 | Dosagem válida (0 < dosagem <= 50) | Dosagem entre 1 e 50 | `status: sucesso`, `mensagem: Medicamento registrado` (HTTP 201) |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Partição P1: Dosagem inválida

**Requisição:**
```json
{
  "dosagem": 0
}
```

**Resultado esperado:**
*   Status HTTP: `400 Bad Request`
*   Corpo da resposta:
    ```json
    {
      "status": "erro",
      "mensagem": "Dosagem inválida"
    }
    ```

### CT02 — Partição P2: Dosagem excede limite

**Requisição:**
```json
{
  "dosagem": 51
}
```

**Resultado esperado:**
*   Status HTTP: `400 Bad Request`
*   Corpo da resposta:
    ```json
    {
      "status": "erro",
      "mensagem": "Dosagem excede limite"
    }
    ```

### CT03 — Partição P3: Dosagem válida

**Requisição:**
```json
{
  "dosagem": 25
}
```

**Resultado esperado:**
*   Status HTTP: `201 Created`
*   Corpo da resposta:
    ```json
    {
      "status": "sucesso",
      "mensagem": "Medicamento registrado"
    }
    ```
