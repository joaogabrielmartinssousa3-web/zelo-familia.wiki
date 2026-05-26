# Implementação no Postman — API de Medicamentos

## Endpoint
`POST http://localhost:8080/api/medicamentos`

## Configuração padrão da requisição
### Headers
| Key | Value |
| :--- | :--- |
| **Content-Type** | application/json |

---

## Caso de Teste 01 — Dosagem nula ou negativa (Falha)

### Body (Request JSON)
```json
{
  "idUsuário": "Usuário-123",
  "nomeMedicamento": "Paracetamol",
  "horario": "08:00",
  "dosagem": 0
}
```

### Testes (Postman - Scripts de Validação)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de dosagem nula", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Dosagem inválida");
});
```

---

## Caso de Teste 02 — Dosagem Válida (Sucesso)

### Body (Request JSON)
```json
{
  "idUsuário": "Usuário-123",
  "nomeMedicamento": "Paracetamol",
  "horario": "08:00",
  "dosagem": 15
}
```

### Testes (Postman - Scripts de Validação)
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso no registro", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento registrado com sucesso");
});
```

---

## Caso de Teste 03 — Dosagem Excessiva (Falha)

### Body (Request JSON)
```json
{
  "idUsuário": "Usuário-123",
  "nomeMedicamento": "Paracetamol",
  "horario": "08:00",
  "dosagem": 60
}
```

### Testes (Postman - Scripts de Validação)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de limite de segurança", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Dosagem excede o limite de segurança");
});
```