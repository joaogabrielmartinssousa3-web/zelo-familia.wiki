# Modelagem de Teste de Interface (UI) — Tabela de Decisão

## Tela Alvo
Formulário de Cadastro de Usuários (Interface Zelo-Família)

## Técnica Utilizada
**Tabela de Decisão** aplicada aos campos de entrada visual da interface do usuário (Front-end).

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 |
| :--- | :---: | :---: | :---: |
| **R1 — Nome preenchido** | S | N | S |
| **R2 — Idade >= 12 anos** | S | S | N |
| **Resultado esperado** | Cadastro realizado | Nome obrigatório | Idade mínima insuficiente |

---

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Validação Visual de Cadastro Válido
* **Ação do Usuário:** Preencher o nome com "Carlos Silva", digitar `65` no campo "Idade" e clicar em Salvar.
* **Resultado Esperado:** A interface deve processar as informações, exibir uma mensagem verde de "Cadastro realizado com sucesso." e limpar os campos do formulário.

### CT02 — Validação Visual de Nome Obrigatório
* **Ação do Usuário:** Deixar o campo "Nome" totalmente em branco, digitar `65` no campo "Idade" e clicar em Salvar.
* **Resultado Esperado:** A interface deve impedir o envio e exibir o alerta visual "Nome obrigatório." logo abaixo do campo.

### CT03 — Validação Visual de Idade Mínima Insuficiente
* **Ação do Usuário:** Preencher o nome com "Carlos Silva", digitar `11` no campo "Idade" e clicar em Salvar.
* **Resultado Esperado:** A interface deve bloquear a ação e exibir a mensagem de erro "Idade mínima insuficiente." na cor vermelha.