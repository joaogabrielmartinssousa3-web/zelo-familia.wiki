# Relatório de Execução — Teste de Interface UI 02 (Usuários)

## Ambiente de Testes
| Item | Valor |
| :--- | :--- |
| **Ferramenta** | Robot Framework |
| **Biblioteca** | SeleniumLibrary |
| **Navegador** | Google Chrome |
| **Ambiente** | Localhost |
| **URL** | http://localhost:8080/cadastro-usuarios |
| **Data de execução** | 26/05/2026 |

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :---: |
| **CT01 — Cadastro válido** | Cadastro realizado com sucesso. | Cadastro realizado com sucesso. | ✅ Aprovado |
| **CT02 — Nome obrigatório** | Nome obrigatório. | Nome obrigatório. | ✅ Aprovado |
| **CT03 — Idade mínima insuficiente** | Idade mínima insuficiente. | Cadastro realizado com sucesso. | ❌ Reprovado |

### Detalhes da Evidência de Falha (CT03)
* **Descrição:** Ao inserir a idade "11", o sistema não realizou a validação de limite inferior.
* **Comportamento observado:** O botão de salvar permaneceu ativo e, ao clicar, a interface exibiu incorretamente a mensagem "Cadastro realizado com sucesso", permitindo o registo de um utilizador fora da regra de negócio.

---

## Arquivos de Evidência da Execução
Os ficheiros listados abaixo foram gerados automaticamente pelo motor do Robot Framework após a execução completa da suíte de testes e encontram-se armazenados na raiz do repositório:

| Arquivo | Descrição | Link para o Repositório |
| :--- | :--- | :--- |
| `report_usuarios.html` | Resumo executivo visual da execução dos testes | [Abrir report_usuarios.html](https://github.com/joaogabrielmartinssousa3-web/zelo-familia/blob/main/report_usuarios.html) |
| `log_usuarios.html` | Log detalhado passo a passo das keywords | [Abrir log_usuarios.html](https://github.com/joaogabrielmartinssousa3-web/zelo-familia/blob/main/log_usuarios.html) |
| `output_usuarios.xml` | Resultado bruto estruturado em formato XML | [Abrir output_usuarios.xml](https://github.com/joaogabrielmartinssousa3-web/zelo-familia/blob/main/output_usuarios.xml) |

---

## Resumo dos Resultados
| Total de testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 3 | 2 | 1 |