# Implementação no Postman — Acionamento de Alertas

## Endpoint

`POST http://localhost:8080/api/alertas`

## Configuração Padrão da Requisição

### Headers

| Key | Value |
|---|---|
| `Content-Type` | `application/json` |

### Autenticação

Não aplicável para este endpoint.

## Casos de Teste

### CT01 — Requisição Válida

**Body (Request):**
```json
{}
```

**Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso para alerta SOS disparado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Alerta SOS disparado para familiares");
});
```
