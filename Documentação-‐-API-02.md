# Documentação da API — Cadastro de Usuário (API 02)

**Endpoint:** `POST /api/usuarios`

**Descrição:** Responsável pelo cadastro de novos usuários, com validação de regra de idade.

### Requisição

**Headers:**
- `Content-Type: application/json`

**Body:**

```json
{
  "nome": "string",
  "idade": integer
}
```

### Respostas

**201 — Sucesso**

```json
{
  "status": "sucesso",
  "mensagem": "usuário cadastrado"
}
```

**400 — Erro de Validação**

```json
{
  "status": "erro",
  "mensagem": "Idade insuficiente"
}
```