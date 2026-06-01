# Modelagem de Teste Web — Tabela de Decisão (Exclusão de Tarefas)

*Componente Visual:* Card de Tarefas — Botão de Exclusão Crítica (id=btn-excluir-tarefa).  
*Mecanismo:* Validação de comportamento para restrições de segurança do usuário.

### Tabela de Decisão
| Condição / Ação | Regra 2 (Fluxo de Exceção) |
| :--- | :--- |
| *Elemento Interagido* | Botão id=btn-excluir-tarefa clicado |
| *Autorização de Perfil* | Nível de permissão insuficiente |
| *Resultado Esperado (Alerta Nativo)* | Exibição de pop-up contendo "Erro 403: Sem permissão" |

### Caso de Teste Estruturado
* *CT02 — Restrição de Exclusão*
  * *Passos:* Clicar no botão com estilização de alerta para exclusão de tarefas.
  * *Verificação:* Validar se o sistema bloqueia a ação disparando o alerta de erro correspondente.