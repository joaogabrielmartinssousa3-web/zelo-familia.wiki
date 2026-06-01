# Documentação da API — Cadastro de Cuidadores (API 6)

Endpoint responsável por persistir e associar um novo cuidador profissional aos alertas familiares do sistema.

* *Endpoint:* POST /api/cuidadores
* *Headers:*
  * Content-Type: application/json
* *Corpo da Requisição (Body JSON):*
```json
{
  "telefone": "string"
}