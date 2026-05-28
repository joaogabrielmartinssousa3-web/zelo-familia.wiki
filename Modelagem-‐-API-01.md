# Modelagem de Teste de API — Particionamento de Equivalência

**Endpoint:** `POST /api/usuarios`

**Técnica:** Particionamento de Equivalência.
O objetivo é validar a partição de dados válidos para o cadastro de usuário.

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Idade Válida | Usuário com idade >= 11 anos | Sucesso (201) |

**Caso de Teste Derivado:**
* **CT01 — Partição P1 (Cadastro Válido):**
  * **Input:** `{"nome": "Carlos Silva", "idade": 65}`
  * **Resultado Esperado:** `201 Created` e mensagem "usuário cadastrado".