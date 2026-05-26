# Relatório de Execução de Testes — API de Medicamentos

## Endpoint testado
`POST /api/medicamentos`

## Ambiente de testes
* **Ferramenta:** Postman
* **Ambiente:** Local (localhost)
* **Base URL:** `http://localhost:8080`
* **Data de execução:** 26/05/2026

## Casos de Teste e Evidências

### CT01 — Dosagem nula ou negativa
* **Resultado esperado:** 400 — Dosagem inválida
* **Resultado obtido:** 400 — Dosagem inválida
* **Status:** Aprovado
* **Evidência (Response Body - Postman):**
```json
{
  "status": "erro",
  "mensagem": "Dosagem inválida",
  "codigoErro": "DOSAGEM_NULA_NEGATIVA",
  "timestamp": "2026-05-26T10:15:00Z"
}