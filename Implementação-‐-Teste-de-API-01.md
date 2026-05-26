# Implementação no Postman — API de Medicamentos

## Endpoint
`POST http://localhost:8080/api/medicamentos`

## Configuração padrão da requisição
### Headers
| Key | Value |
| :--- | :--- |
| **Content-Type** | application/json |

---

## Caso de Teste 01 — Dosagem nula ou negativa (Falha)

### Body (Request JSON)
```json
{
  "idIdoso": "idoso-123",
  "nomeMedicamento": "Paracetamol",
  "horario": "08:00",
  "dosagem": 0
}