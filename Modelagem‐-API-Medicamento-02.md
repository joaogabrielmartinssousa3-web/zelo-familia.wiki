## Modelagem de Teste de API — Particionamento de Equivalência
**Endpoint:** `GET /api/medicamentos/{id}`

**Partições de Equivalência — Campo: Parâmetro de Rota (ID)**

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | ID Inexistente | O ID buscado não consta no banco de dados | Erro: Medicamento não encontrado (404) |
| P2 | ID Válido | O ID buscado consta no banco de dados | Retornar os dados do medicamento (200) |

**Casos de teste derivados**

**CT01 — Partição P1: ID Inexistente**
* **Requisição:** `GET /api/medicamentos/999`
* **Resultado esperado:** 404 Not Found - Medicamento não encontrado

**CT02 — Partição P2: ID Válido**
* **Requisição:** `GET /api/medicamentos/1`
* **Resultado esperado:** 200 OK - Retornar o JSON com os dados do medicamento