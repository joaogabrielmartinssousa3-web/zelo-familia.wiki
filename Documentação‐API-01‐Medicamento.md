## Documentação da API — Cadastro de Medicamento
**Endpoint:** `POST /api/medicamentos`

**Descrição:** 
Responsável pelo registro de novos medicamentos para os idosos no sistema Zelo-Família.

**Requisição**
* **Headers:** 
  `Content-Type: application/json`
* **Body:**
```json
{
  "nome": "string",
  "dosagem_ml": "number"
}
```

**Respostas Esperadas**

**201 — Registrado com sucesso**
```json
{
  "status": "sucesso",
  "mensagem": "Medicamento registrado"
}
```

**400 — Erro de validação (Dosagem inválida)**
```json
{
  "status": "erro",
  "mensagem": "Dosagem inválida"
}
```