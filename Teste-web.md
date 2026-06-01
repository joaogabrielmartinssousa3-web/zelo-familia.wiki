# Modelagem de Teste Web — Tabela de Decisão (Conclusão de Tarefas)

*Componente Visual:* Card de Tarefas (index.html)  
*Mecanismo:* Captura e validação da janela de alerta do navegador (window.alert).

### Tabela de Decisão
| Condição / Ação | Regra 1 (Fluxo Positivo) |
| :--- | :--- |
| *Elemento Interagido* | Botão id=btn-concluir-tarefa clicado |
| *Autorização de Perfil* | Usuário possui nível de acesso necessário |
| *Resultado Esperado (Alerta Nativo)* | Exibição de pop-up contendo "Tarefa concluída" |

### Caso de Teste Estruturado
* *CT01 — Acionar Conclusão Gráfica*
  * *Passos:* Acessar a aplicação, localizar o card de tarefas e clicar no componente de conclusão.
  * *Verificação:* Capturar o alerta do navegador e validar a string de sucesso.