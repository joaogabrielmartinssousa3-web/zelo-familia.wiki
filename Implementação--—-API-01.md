# Implementação no Postman — API 01

Esta página descreve a configuração e os scripts de teste utilizados para validar o endpoint de cadastro de usuários.

## Configuração da Requisição

* **Método:** `POST`
* **URL:** `http://localhost:8080/api/usuarios`
* **Headers:** `Content-Type: application/json`

## Body (Request)

```json
{
  "nome": "Carlos Silva",
  "idade": 65
}
```

## Scripts de Teste (Tests)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("usuário cadastrado");
});
```

## Referência
O arquivo da collection (`Zelo-Familia - Usuarios.postman_collection.json`) encontra-se disponível na raiz do repositório para importação.