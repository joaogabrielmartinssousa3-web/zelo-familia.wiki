# Análise e Controle de Risco de Produto (FMEA)

Esta análise identifica possíveis modos de falha no sistema **Zelo-Família**, priorizando riscos que impactam o cuidado com o idoso.

### Tabela FMEA

| ID | Função | Modo de Falha | Efeito | S | O | D | RPN | Ação Recomendada |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| F1 | Mural | Falha na sincronização | Cuidador vê lista desatualizada | 9 | 4 | 3 | **108** | Implementar atualização via WebSockets |
| F2 | Cadastro | Idade fora do limite (EP) | Sistema aceita idade < 18 anos | 4 | 3 | 2 | **24** | Validar limites (BVA2) no Back-end |
| F3 | Login | Vazamento de Token | Acesso não autorizado aos dados familiares | 10 | 1 | 5 | **50** | Utilizar HttpOnly Cookies e expiração curta |
| F4 | Histórico | Relatório com caracteres nulos | Banco de dados corrompido ou erro de query | 7 | 2 | 4 | **56** | Sanitização de inputs e tratamento de exceção |
| F5 | Alerta | Notificação de remédio não enviada | Atraso na medicação crítica do idoso | 9 | 5 | 2 | **90** | Implementar filas de retry e monitoramento |

*Legenda: S (Severidade), O (Ocorrência), D (Detecção), RPN (S x O x D).*

### Matriz de Riscos (S x O)

| Severidade \ Ocorrência | 1-2 (Raro) | 3-5 (Ocasional) | 6-10 (Frequente) |
| :--- | :---: | :---: | :---: |
| **8-10 (Crítico)** | F3 | F1, F5 | - |
| **5-7 (Moderado)** | F4 | - | - |
| **1-4 (Baixo)** | - | F2 | - |