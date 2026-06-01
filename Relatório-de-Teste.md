# Relatório de Execução de Testes — API de Conclusão de Tarefa

* *Endpoint Testado:* PUT /api/tarefas/:id/concluir
* *Ambiente:* Local (localhost)
* *Base URL:*  http://127.0.0.1:5500
* *Ferramenta de Execução:* Postman Collection Runner

### Casos de Teste e Evidências

#### CT01 — Alteração de Status com Dados Válidos
* *Resultado Esperado:* 200 — Sucesso
* *Resultado Obtido:* 200 — Sucesso
* *Status:* Aprovado ✅
* *Evidência (Response Body):*
```json
{
  "status": "sucesso",
  "mensagem": "Tarefa marcada como concluída"
}