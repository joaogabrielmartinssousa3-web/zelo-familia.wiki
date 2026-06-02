# Implementação no Postman — Registro de Medicamentos

## Endpoint

`POST http://localhost:8080/api/medicamentos`

## Configuração Padrão da Requisição

### Headers

| Key | Value |
|---|---|
| `Content-Type` | `application/json` |

### Autenticação

Não aplicável para este endpoint.

## Casos de Teste

### CT01 — Dosagem inválida (0)

**Body (Request):**
```json
{
  "dosagem": 0
}
```

**Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro para dosagem inválida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Dosagem inválida");
});
```

### CT02 — Dosagem excede limite (51)

**Body (Request):**
```json
{
  "dosagem": 51
}
```

**Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro para dosagem excede limite", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Dosagem excede limite");
});
```

### CT03 — Dosagem válida (25)

**Body (Request):**
```json
{
  "dosagem": 25
}
```

**Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso para medicamento registrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento registrado");
});
```
