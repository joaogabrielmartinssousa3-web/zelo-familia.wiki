## Documentação da API — Consulta de Medicamento
**Endpoint:** `GET /api/medicamentos/{id}`

**Descrição:** Responsável por realizar a busca e retornar os dados de um medicamento específico cadastrado no sistema Zelo-Família, utilizando o seu ID.

**Parâmetros de Rota**
* `id` (obrigatório): Identificador único do medicamento no banco de dados.

**Requisição**
* **Método:** `GET`
* **Headers:** Não exige Content-Type (body vazio).

**Respostas Esperadas**

**200 — Medicamento retornado com sucesso**
```json
{
  "status": "sucesso",
  "dados": {
    "id": 1,
    "nome": "Dipirona",
    "dosagem": 15
  }
}
```

**404 — Erro (Medicamento não encontrado)**
```json
{
  "status": "erro",
  "mensagem": "Medicamento não encontrado"
}
```