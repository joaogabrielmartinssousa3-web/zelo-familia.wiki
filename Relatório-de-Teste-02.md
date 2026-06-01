# Relatório de Execução de Testes — API de Cadastro de Cuidadores

* *Endpoint Testado:* POST /api/cuidadores
* *Ambiente:* Localhost | Ferramenta: Postman

### Casos de Teste e Evidências

#### CT01 — Envio de Telefone Sem Formatação
* *Resultado esperado/obtido:* 201 — Cuidador cadastrado
* *Status:* Aprovado ✅
* *Evidência:*
```json
{ "status": "sucesso", "mensagem": "Cuidador cadastrado" }