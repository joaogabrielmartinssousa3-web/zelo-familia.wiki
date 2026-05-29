## Relatório de Execução de Testes — API de Consulta de Medicamento
**Endpoint testado:** `GET /api/medicamentos/{id}`

**Ambiente de testes**
* **Ferramenta:** Postman
* **Ambiente:** Local (localhost)
* **Base URL:** `http://localhost:8080`

---

### Casos de Teste e Evidências

**CT01 — Busca por ID Inexistente**
* **Requisição:** `GET /api/medicamentos/999`
* **Resultado esperado:** 404 — Medicamento não encontrado
* **Resultado obtido:** 404 — Medicamento não encontrado
* **Status:** Aprovado
**Evidência (Response Body - Postman):**
```json
{
  "status": "erro",
  "mensagem": "Medicamento não encontrado"
}
```

**CT02 — Busca por ID Válido**
* **Requisição:** `GET /api/medicamentos/1`
* **Resultado esperado:** 200 — Retornar os dados do medicamento
* **Resultado obtido:** 200 — Dados retornados com sucesso
* **Status:** Aprovado
**Evidência (Response Body - Postman):**
```json
{
  "status": "sucesso",
  "dados": {
    "id": 1,
    "nome": "Dipirona",
    "dosagem": 15
  }
}
```

---

### Resumo dos resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 2 | 2 | 0 |

**Conclusão:** Os testes executados apresentaram total conformidade com o comportamento esperado do endpoint de consulta. O sistema tratou corretamente tanto a busca por um recurso existente quanto a validação de um recurso não encontrado na base de dados.