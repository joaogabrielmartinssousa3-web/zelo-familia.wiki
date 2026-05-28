# Documentação da API — Cadastro de Usuário

**Endpoint:** `POST /api/usuarios`

**Descrição:** Responsável pelo cadastro de novos usuários no sistema.

**Requisição:**
* **Headers:** `Content-Type: application/json`
* **Body:**
```json
{
  "nome": "string",
  "idade": integer
}
{ 
  "status": "sucesso", 
  "mensagem": "usuário cadastrado" 
}
{ 
  "status": "erro", 
  "mensagem": "Idade insuficiente" 
}