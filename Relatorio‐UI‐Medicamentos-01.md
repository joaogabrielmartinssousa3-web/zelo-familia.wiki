## Relatório de Execução de Teste UI — Cadastro de Medicamento

**Ambiente de Testes**
| Item | Valor |
| :--- | :--- |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | `http://localhost:3000/index.html` |
| Data de execução | 28/05/2026 |

**Evidências dos Casos de Teste**
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| CT01 — Salvar Medicamento | Alerta exibindo "Salvo!" | Alerta exibindo "Salvo!" | Aprovado |

**Arquivos de Evidência da Execução**
Os arquivos abaixo foram gerados automaticamente pelo Robot Framework e estão na raiz do repositório:
* **report_med_cadastro.html** — Resumo executivo da execução
* **log_med_cadastro.html** — Log detalhado (passo a passo)
* **output_med_cadastro.xml** — Resultado bruto da execução

**Comando de execução utilizado**
`robot med_cadastro.robot`

**Resumo dos Resultados**
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 1 | 1 | 0 |

**Conclusão**
O teste automatizado executado utilizando Robot Framework e SeleniumLibrary apresentou conformidade com o comportamento esperado da tela de aba de Medicamentos. A ação de salvar disparou o alerta no navegador de forma correta, não apresentando divergências.