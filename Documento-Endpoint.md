# Documentação da API — Concluir Tarefa (API 5)

Responsável por atualizar o estado de uma tarefa específica dentro do ecossistema Zelo-Família para o status de finalizada.

* *Endpoint:* PUT /api/tarefas/:id/concluir
* *Headers:*
  * Content-Type: application/json
* *Parâmetros de URL:*
  * id (string): O identificador exclusivo da tarefa que sofrerá a alteração.

### Respostas da API

#### 200 — OK (Sucesso)
Retornado quando a requisição é processada com sucesso no servidor.
```json
{
  "status": "sucesso",
  "mensagem": "Tarefa marcada como concluída"
}