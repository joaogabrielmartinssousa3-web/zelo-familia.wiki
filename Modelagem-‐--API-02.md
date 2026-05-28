# Modelagem de Teste de API — API 02

**Endpoint:** `POST /api/usuarios`

**Técnica:** Particionamento de Equivalência.
O objetivo desta modelagem é validar o comportamento do sistema quando uma regra de negócio é violada (idade inválida).

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Idade Inválida | Usuário com idade < 11 anos | Erro (400) |

## Casos de Teste Derivados

### CT02 — Partição P1 (Idade Insuficiente)
* **Objetivo:** Validar a restrição de idade mínima para cadastro.
* **Input:** 
```json
{
  "nome": "João Silva",
  "idade": 10
}
```
* **Resultado Esperado:** `400 Bad Request` e mensagem "Idade insuficiente".