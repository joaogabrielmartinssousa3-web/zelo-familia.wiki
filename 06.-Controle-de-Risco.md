# Controle de Risco

Esta página descreve as ações de controle baseadas em testes de software projetadas para mitigar os riscos de produto identificados na análise FMEA do **Zelo-Família**.

| ID do Teste | Descrição Sucinta do Teste | Referência ao Modo de Falha (FMEA) |
| :--- | :--- | :--- |
| **TF1** | Teste de estresse na conexão WebSocket para garantir que a lista de tarefas atualize em menos de 2 segundos após alteração. | **F1** |
| **TF2** | Teste de entrada com valores de borda (11 e 12 anos) no cadastro para validar a restrição de idade mínima de cuidadores. | **F2** |
| **TF3** | Inspeção de tráfego de rede para assegurar que o Token JWT trafegue apenas via HTTPS e possua a flag `HttpOnly`. | **F3** |
| **TF4** | Teste de injeção de scripts (XSS) e caracteres nulos nos campos de texto para validar a higienização dos dados. | **F4** |
| **TF5** | Simulação de interrupção de rede durante envio de alertas para validar a persistência e reenvio da fila de notificações. | **F5** |
| **TF6** | Teste de concorrência: tentativa de marcação simultânea da mesma tarefa por dois usuários para validar travas de banco. | **F6** |
| **TF7** | Teste de limites (BVA) no campo de nome do idoso para prevenir nomes vazios ou excessivamente longos. | **F7** |
| **TF8** | Verificação de controle de acesso (RBAC): tentar excluir tarefas utilizando um perfil sem nível de administrador. | **F8** |
| **TF9** | Teste de integridade: tentativa de salvar tarefas sem o vínculo obrigatório com o identificador de uma família. | **F9** |
| **TF10** | Teste de agendamento: verificar se tarefas pendentes são movidas para "Atrasadas" automaticamente após a meia-noite. | **F10** |
| **TF11** | Teste de fluxo de segurança: validar se o link de recuperação de conta expira após o primeiro uso ou 30 minutos. | **F11** |
| **TF12** | Teste de carga: carregar o mural com 1000 registros e medir o tempo de resposta e renderização da interface. | **F12** |
| **TF13** | Filtro de arquivos: tentativa de upload de arquivos não suportados (ex: .exe, .txt) no campo de foto de perfil. | **F13** |
| **TF14** | Teste de fuso horário: validar se registros de medicamentos mantêm o horário correto entre diferentes fusos de dispositivos. | **F14** |
| **TF15** | Teste de sessão: verificar se o encerramento do navegador ou inatividade prolongada invalida o token de acesso. | **F15** |
| **TF16** | Validação de saída: gerar relatório mensal em PDF e conferir se as tabelas e dados de saúde estão íntegros. | **F16** |
| **TF17** | Teste de busca temporal: realizar filtros no histórico por períodos específicos e validar a precisão dos dados retornados. | **F17** |
| **TF18** | Teste de máscara de entrada: tentativa de inserir letras ou números negativos no campo de dosagem (ml). | **F18** |
| **TF19** | Auditoria de deleção: verificar se após a exclusão de um perfil, todos os registros sensíveis vinculados são removidos. | **F19** |
| **TF20** | Teste de responsividade: validar se os botões de ação principal estão visíveis e funcionais em telas de 320px. | **F20** |