## Modelagem de Teste de API — Particionamento de Equivalência
**Endpoint:** `POST /api/medicamentos`

**Partições de Equivalência — Campo: Dosagem_ml**

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Dosagem inválida | Valor negativo ou zero | Erro: Dosagem inválida (400) |
| P2 | Dosagem válida | Valor maior que zero | Medicamento registrado (201) |

**Casos de teste derivados**

**CT01 — Partição P1: Dosagem inválida**
```json
{
  "nome": "Dipirona",
  "dosagem_ml": 0
}
```
**Resultado esperado:**
400 Bad Request - Dosagem inválida

**CT02 — Partição P2: Dosagem válida**
```json
{
  "nome": "Dipirona",
  "dosagem_ml": 15
}
```
**Resultado esperado:**
201 Created - Medicamento registrado