# Documentação da API — Cadastro de Idosos

## Endpoint
`POST /api/idosos`

## Descrição
Responsável pelo cadastro de idosos vinculados ao perfil da família no sistema Zelo-Família.

## Requisição
### Headers
| Key | Value |
| :--- | :--- |
| **Content-Type** | application/json |

### Body
```json
{
  "nome": "string",
  "idade": "number",
  "idFamilia": "string"
}
```

## Respostas

### 201 — Idoso cadastrado com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Idoso cadastrado com sucesso",
  "dados": {
    "idIdoso": "idoso-789",
    "nome": "Carlos Silva",
    "idade": 12
  }
}
```

### 400 — Idade mínima insuficiente
```json
{
  "status": "erro",
  "mensagem": "Idade mínima insuficiente",
  "codigoErro": "IDADE_INSUFICIENTE",
  "timestamp": "2026-05-26T10:40:00Z"
}
```