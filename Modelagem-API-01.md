# Modelagem de Teste de API — Particionamento de Equivalência (API 5)

*Endpoint:* PUT /api/tarefas/:id/concluir  
*Objetivo:* Verificar a alteração de status de uma tarefa para concluída através do identificador único (ID).

### Partições de Equivalência — ID da Tarefa
Como o servidor aceita qualquer ID na rota de forma genérica para retornar sucesso, a técnica avalia a integridade do parâmetro.

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | ID Alfanumérico Válido | Envio de um ID em formato válido na URL (ex: 1 ou abc) | Status 200 — Tarefa marcada como concluída |

### Casos de Teste Derivados
* *CT01 — Partição P1: Conclusão com ID Válido*
  * *Método:* PUT
  * *URL:* http://127.0.0.1:5500/api/tarefas/1/concluir
  * *Resultado esperado:* Retorno de sucesso com o status HTTP 200.