# Implementação do Teste no Postman — Concluir Tarefa

### Configuração da Requisição
* *Método:* PUT
* *URL:* http://localhost:8080/api/tarefas/1/concluir
* *Headers:*
  * Key: Content-Type | Value: application/json
* *Autenticação:* Não aplicável nesta etapa do projeto.

### Scripts de Validação (Aba Tests do Postman)

```javascript
pm.test("Status code deve ser 200 OK", function () {
    pm.response.to.have.status(200);
});

pm.test("Validar estrutura da mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
    pm.expect(json.mensagem).to.eql("Tarefa marcada como concluída");
});