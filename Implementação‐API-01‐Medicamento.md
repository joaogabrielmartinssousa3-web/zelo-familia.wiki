## Implementação — Cadastro de Medicamento
**Endpoint:** `POST http://localhost:8080/api/medicamentos`

**Configuração padrão da requisição**
* **Headers:** `Content-Type: application/json`

---

### Caso de Teste — Sucesso (Dosagem Válida)
Este teste valida o comportamento do sistema ao receber os dados corretos para o cadastro de um medicamento.

**Body (Request - JSON):**
```json
{
  "nome": "Dipirona",
  "dosagem_ml": 15
}
```

**Testes (Postman - aba Scripts):**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento registrado");
});
```