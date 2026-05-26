# Relatório de Execução de Testes — Interface de Usuário (UI)

## Ambiente de Execução
* **Módulo testado:** Formulário de Cadastro de Usuário (Zelo-Família Front-end)
* **Navegador:** Google Chrome (Versão 125.0)
* **Resolução da tela:** 1920x1080
* **Data da execução:** 26/05/2026

---

## Casos de Teste e Evidências

### CT01 — Validação Visual de Idade Insuficiente
* **Ação:** Inserir "11" no campo Idade e tentar salvar.
* **Resultado Esperado:** Bloqueio do botão e exibição de aviso "Idade mínima é 12 anos" em vermelho.
* **Resultado Obtido:** O botão foi desativado corretamente e o aviso foi exibido.
* **Status:** ✅ Aprovado

### CT02 — Validação Visual de Idade Correta
* **Ação:** Inserir "65" no campo Idade e clicar em salvar.
* **Resultado Esperado:** Formulário limpo e pop-up verde de "Idoso cadastrado com sucesso".
* **Resultado Obtido:** O pop-up verde foi renderizado perfeitamente na tela.
* **Status:** ✅ Aprovado

### CT03 — Validação Visual de Campo Obrigatório
* **Ação:** Deixar o campo Idade em branco e clicar em salvar.
* **Resultado Esperado:** Foco no campo vazio e alerta visual de "Campo obrigatório".
* **Resultado Obtido:** A interface **falhou** em validar o campo. O formulário não exibiu nenhum alerta visual, permitiu o clique no botão e disparou uma requisição em branco para a API, resultando em um erro de console.
* **Status:** ❌ Reprovado
* **Evidência da Falha:** * *Log do Console do Navegador:* `POST /api/Usuários net::ERR_BAD_REQUEST 400`
  * *Comportamento visual:* A tela congelou sem dar feedback ao usuário de que o campo estava faltando.

---

## Resumo dos Resultados

| Total de testes (UI) | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 3 | 2 | 1 |

## Conclusão
A interface responde bem às validações de limites de idade, mas apresenta uma falha crítica de usabilidade ao não validar campos vazios (CT03) antes de enviar a requisição ao servidor. É necessária a correção no código Front-end para adicionar o atributo `required` ou validação via JavaScript no campo "Idade".