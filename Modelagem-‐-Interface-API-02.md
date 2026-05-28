# Modelagem de Teste de Interface — Tabela de Decisão

**Contexto:** Formulário de cadastro de usuário na interface web.

**Técnica:** Tabela de Decisão.
Esta técnica mapeia as combinações de entradas do usuário para determinar a ação esperada do sistema.

## Tabela de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Campos Preenchidos | Sim | Não | Sim |
| Idade >= 11 | Sim | - | Não |
| **Ação Esperada** | **Sucesso** | **Erro: Campo Obrigatório** | **Erro: Idade Inválida** |

## Casos de Teste Derivados

### CT01 — Cadastro com Sucesso (Regra 1)
* **Input:** Nome: "Carlos", Idade: 25.
* **Resultado Esperado:** Usuário redirecionado para página de "Bem-vindo".

### CT02 — Campo Obrigatório (Regra 2)
* **Input:** Nome: "", Idade: 25.
* **Resultado Esperado:** Exibição da mensagem de erro "Campo nome é obrigatório".

### CT03 — Validação de Idade (Regra 3)
* **Input:** Nome: "Carlos", Idade: 5.
* **Resultado Esperado:** Exibição da mensagem de erro "Idade mínima de 11 anos não atingida".