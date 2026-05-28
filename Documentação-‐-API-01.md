# Documentação da API — Cadastro de Usuário

**Endpoint:** `POST /api/usuarios`

**Descrição:** Responsável pelo cadastro de novos usuários no sistema.

### Requisição

**Headers:**
- `Content-Type: application/json`

**Body:**

```json
{
  "nome": "string",
  "idade": 0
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