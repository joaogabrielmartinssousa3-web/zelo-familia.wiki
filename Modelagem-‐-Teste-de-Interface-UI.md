# Modelagem de Teste de Interface (UI) — Particionamento de Equivalência

## Tela Alvo
Formulário de Cadastro de Usuário (Interface Zelo-Família)

## Técnica Utilizada
**Particionamento de Equivalência** aplicado aos campos de entrada visual da interface do usuário (Front-end).

## Partições de Equivalência — Campo "Idade" no Formulário

| Índice | Partição (Entrada do Usuário) | Comportamento Esperado da Interface |
| :--- | :--- | :--- |
| **P1** | Valor menor que 12 | O botão de envio deve ser bloqueado e a interface deve exibir um aviso em vermelho. |
| **P2** | Valor igual ou maior que 12 | O botão de envio deve permanecer ativo e permitir o clique. |
| **P3** | Campo deixado em branco | A interface deve destacar a borda do campo em vermelho indicando "Campo obrigatório". |

---

## Casos de Teste de Interface (UI)

### CT01 — Validação Visual de Idade Insuficiente
* **Ação do Usuário:** Preencher os dados, digitar `11` no campo "Idade" e tentar clicar em Salvar.
* **Resultado Esperado:** A interface deve exibir a mensagem de erro "Idade mínima é 12 anos" na cor vermelha logo abaixo do campo e impedir o clique no botão de salvar.

### CT02 — Validação Visual de Idade Correta
* **Ação do Usuário:** Preencher os dados, digitar `65` no campo "Idade" e clicar no botão Salvar.
* **Resultado Esperado:** A interface deve exibir um pop-up (modal) verde de sucesso com a mensagem "Idoso cadastrado com sucesso" e limpar os campos do formulário.

### CT03 — Validação Visual de Campo Obrigatório
* **Ação do Usuário:** Preencher o nome, deixar o campo "Idade" totalmente em branco e clicar em Salvar.
* **Resultado Esperado:** A tela não deve recarregar. A interface deve impedir o envio e focar o cursor no campo vazio, exibindo um alerta de "Campo obrigatório".