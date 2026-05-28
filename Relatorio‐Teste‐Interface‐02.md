# Relatório de Execução — Teste de Interface 02

**Data de execução:** 28/05/2026
**Status do Teste:** Falha (Execução interrompida)

## Descrição do Cenário
Validação do campo e-mail com formato incorreto.

## Evidência da Falha
O teste não obteve êxito na execução devido à falha de conexão com o servidor local.

**Log de Erro:**
```text
WebDriverException: Message: unknown error: net::ERR_CONNECTION_REFUSED
```

## Conclusão
O script foi implementado seguindo os critérios de modelagem definidos. A falha registrada reflete a indisponibilidade do ambiente local de testes (servidor parado). Os arquivos de log (`log.html`) e report (`report.html`) encontram-se na raiz do repositório.