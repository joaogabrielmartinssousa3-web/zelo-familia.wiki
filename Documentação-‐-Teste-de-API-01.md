# Documentação da API — Cadastro de Medicamentos

## Endpoint
`POST /api/medicamentos`

## Descrição
Responsável por registrar a dosagem e o horário dos medicamentos que o idoso deve tomar no sistema Zelo-Família.

## Requisição
### Headers
* `Content-Type: application/json`

### Body
```json
{
  "idUsuário": "string",
  "nomeMedicamento": "string",
  "horario": "string",
  "dosagem": "number"
}