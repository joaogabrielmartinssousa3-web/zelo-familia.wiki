# Documentação da API — Registro de Medicamentos

## Endpoint

`POST /api/medicamentos`

## Descrição

Registra um novo medicamento no sistema, validando a dosagem informada.

## Requisição

### Headers

| Key | Value |
|---|---|
| `Content-Type` | `application/json` |

### Body

```json
{
  "dosagem": "number" // Dosagem do medicamento em ml (entre 1 e 50)
}
```

## Respostas

### `201 Created` — Medicamento registrado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Medicamento registrado"
}
```

### `400 Bad Request` — Dosagem inválida

```json
{
  "status": "erro",
  "mensagem": "Dosagem inválida"
}
```

### `400 Bad Request` — Dosagem excede limite

```json
{
  "status": "erro",
  "mensagem": "Dosagem excede limite"
}
```
