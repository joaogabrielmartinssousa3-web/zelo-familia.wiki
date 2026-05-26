# Relatório de Execução — Teste de Interface UI 02

## Ambiente de Testes
| Item | Valor |
| :--- | :--- |
| **Ferramenta** | Robot Framework |
| **Biblioteca** | SeleniumLibrary |
| **Navegador** | Google Chrome |
| **Ambiente** | Localhost |
| **URL** | http://localhost:8080/cadastro-idosos |
| **Data de execução** | 26/05/2026 |

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :---: |
| **CT01 — Cadastro válido** | Cadastro realizado com sucesso. | Cadastro realizado com sucesso. | ✅ Aprovado |
| **CT02 — Nome obrigatório** | Nome obrigatório. | Nome obrigatório. | ✅ Aprovado |
| **CT03 — Idade mínima insuficiente** | Idade mínima insuficiente. | Cadastro realizado com sucesso. | ❌ Reprovado |

### Evidência de Falha (CT03)
* **Descrição:** Ao inserir a idade "11", o sistema não realizou a validação de limite inferior.
* **Comportamento no navegador:** O botão de salvar permaneceu ativo e, ao clicar, o sistema exibiu indevidamente a mensagem de "Cadastro realizado com sucesso", permitindo o registro de um idoso fora da regra de negócio.

---

## Arquivos de Evidência da Execução
Os arquivos listados abaixo foram gerados automaticamente pelo Robot Framework após a execução completa da suíte de testes e encontram-se armazenados na raiz do repositório:

| Arquivo | Descrição | Link para o Repositório |
| :--- | :--- | :--- |
| `report.html` | Resumo executivo visual da execução dos testes | [Abrir report_usuarios.html](./report_usuarios.html) |
| `log.html` | Log detalhado passo a passo das keywords | [Abrir llog_usuarios.html](./log_usuarios.html) |
| `output.xml` | Resultado bruto estruturado em formato XML | [Abrir output.xml](./output.xml) |

## Comando de Execução Utilizado
```bash
robot Usuários.robot
```

---

## Resumo dos Resultados
| Total de testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 3 | 2 | 1 |

## Conclusão
Os testes automatizados de interface demonstraram que a validação de campos obrigatórios (CT02) funciona corretamente. No entanto, foi identificada uma falha crítica na validação da regra de negócio R2 (CT03). O Front-end não está bloqueando o cadastro de idosos com idade inferior a 12 anos. É necessário o ajuste no script da página HTML para implementar o bloqueio adequado antes da submissão do formulário.