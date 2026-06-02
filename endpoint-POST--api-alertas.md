# Documentação da API — Acionamento de Alertas

## Endpoint

`POST /api/alertas`

## Descrição

Aciona um alerta SOS para os familiares cadastrados.

## Requisição

### Headers

| Key | Value |
|---|---|
| `Content-Type` | `application/json` |

### Body

```json
{} // Não requer corpo de requisição específico para esta versão
```

## Respostas

### `200 OK` — Alerta disparado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Alerta SOS disparado para familiares"
}
```
