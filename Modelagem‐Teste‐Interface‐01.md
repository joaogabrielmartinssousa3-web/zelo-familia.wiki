# Modelagem de Teste de Interface — Cadastro (Teste 01)

**Técnica:** Tabela de Decisão.
Esta técnica foi utilizada para mapear as entradas do formulário de cadastro e garantir a cobertura dos requisitos funcionais básicos.

## Tabela de Decisão

| Condição | Regra 1 (Sucesso) | Regra 2 (Nome Obrigatório) |
| :--- | :---: | :---: |
| Nome preenchido | Sim | Não |
| E-mail preenchido | Sim | Sim |
| **Ação Esperada** | **Cadastro realizado** | **Mensagem de erro: Nome obrigatório** |

## Casos de Teste Derivados

* **CT01 — Cadastro com Sucesso:**
    * **Entrada:** Nome: "João Silva", E-mail: "joao@email.com".
    * **Resultado Esperado:** Mensagem "Cadastro realizado com sucesso".
* **CT02 — Validação de Nome:**
    * **Entrada:** Nome: "", E-mail: "joao@email.com".
    * **Resultado Esperado:** Mensagem "Nome obrigatório".

---
*Nota: Esta modelagem serviu de base para a implementação do script `cadastro.robot` localizado na raiz do repositório.*