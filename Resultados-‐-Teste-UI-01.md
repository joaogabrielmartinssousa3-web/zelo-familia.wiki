# Relatório de Execução — Teste de Interface UI 01

## Ambiente de Testes
| Item | Valor |
| :--- | :--- |
| **Ferramenta** | Robot Framework |
| **Biblioteca** | SeleniumLibrary |
| **Navegador** | Google Chrome |
| **Ambiente** | Localhost |
| **URL** | http://localhost:8080/cadastro-medicamentos |
| **Data de execução** | 26/05/2026 |

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :---: |
| **CT01 — Cadastro válido** | Cadastro realizado com sucesso. | Cadastro realizado com sucesso. | ✅ Aprovado |
| **CT02 — Usuário obrigatório** | Usuário obrigatório. | Usuário obrigatório. | ✅ Aprovado |
| **CT03 — Medicamento obrigatório** | Nome do medicamento obrigatório. | Nome do medicamento obrigatório. | ✅ Aprovado |
| **CT04 — Dosagem inválida** | Dosagem inválida. | Dosagem inválida. | ✅ Aprovado |

---

## Arquivos de Evidência da Execução
Os arquivos listados abaixo foram gerados automaticamente pelo Robot Framework após a execução completa da suíte de testes e encontram-se armazenados na raiz do repositório:

| Arquivo | Descrição | Link para o Repositório |
| :--- | :--- | :--- |
| `report.html` | Resumo executivo visual da execução dos testes | [Abrir report.html](https://github.com/joaogabrielmartinssousa3-web/zelo-familia/blob/main/report.html) |
| `log.html` | Log detalhado passo a passo das keywords | [Abrir log.html](https://github.com/joaogabrielmartinssousa3-web/zelo-familia/blob/main/log.html) |
| `output.xml` | Resultado bruto estruturado em formato XML | [Abrir output.xml](https://github.com/joaogabrielmartinssousa3-web/zelo-familia/blob/main/output_medicamentos.xml) |

## Comando de Execução Utilizado
```bash
robot medicamentos.robot
```

---

## Resumo dos Resultados
| Total de testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 4 | 4 | 0 |

## Conclusão
Os testes automatizados de interface executados com o Robot Framework apresentaram total conformidade com o comportamento esperado para a tela de Cadastro de Medicamentos. O sistema validou corretamente todas as regras de negócio mapeadas na tabela de decisão, não sendo detectada nenhuma divergência entre os resultados esperados e obtidos.