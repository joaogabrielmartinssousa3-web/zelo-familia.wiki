# Modelagem de Teste de API — Particionamento de Equivalência (API 6)

*Endpoint:* POST /api/cuidadores  
*Objetivo:* Validar o mecanismo de cadastro de cuidadores focado na regra de negócio do campo de telefone.

### Partições de Equivalência — Campo Telefone
A API utiliza uma expressão regular (/^\d+$/) que restringe a entrada apenas para caracteres numéricos.

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Telefone Válido | String composta estritamente por números (ex: 61999998888) | Status 201 — Cuidador cadastrado |
| P2 | Telefone com Máscara/Letras | String contendo traços, parênteses ou letras (ex: (61)999-88) | Status 400 — Mensagem de erro de validação |

### Casos de Teste Derivados
* *CT01 — Partição P1: Cadastro Regular*
  * *Payload:* { "telefone": "61999998888" }
  * *Resultado esperado:* Retorno 201 com confirmação.

* *CT02 — Partição P2: Cadastro com Caractere Especial*
  * *Payload:* { "telefone": "6199999-8888" }
  * *Resultado esperado:* Retorno 400 com mensagem de erro.