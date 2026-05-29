## Relatório de Execução de Testes — API de Medicamentos
**Endpoint testado:** `POST /api/medicamentos`

**Ambiente de testes**
* **Ferramenta:** Postman
* **Ambiente:** Local (localhost)
* **Base URL:** `http://localhost:8080`
* **Data de execução:** 28/05/2026

---

### Casos de Teste e Evidências

**Caso de Teste — Sucesso (Dosagem Válida)**
* **Resultado esperado:** 201 — Medicamento registrado
* **Resultado obtido:** 201 — Medicamento registrado
* **Status:** Aprovado

**Evidência (Response Body - Postman):**
```json
{
  "status": "sucesso",
  "mensagem": "Medicamento registrado"
}
```

---

### Resumo dos resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 1 | 1 | 0 |

**Conclusão:** 
O teste executado apresentou total conformidade com o comportamento esperado do endpoint, registrando o medicamento corretamente e retornando o status HTTP 201 (Created) validado via scripts do Postman.