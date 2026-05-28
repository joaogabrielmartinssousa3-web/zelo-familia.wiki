# Modelagem de Teste de Interface — Validação (Teste 02)

**Técnica:** Particionamento de Equivalência.
Esta técnica foca em validar o comportamento do campo de e-mail ao receber um formato inválido.

## Particionamento de Equivalência

| Classe de Equivalência | Entrada | Resultado Esperado |
| :--- | :--- | :--- |
| Válida | joao@email.com | Cadastro prossegue |
| Inválida | joaoemail.com | Exibir mensagem "Email inválido" |

## Caso de Teste Derivado
* **CT02 — Validação de E-mail Inválido:**
    * **Entrada:** Nome: "João Silva", E-mail: "joaoemail.com".
    * **Resultado Esperado:** O sistema deve exibir a mensagem "Email inválido" na interface, impedindo o envio do cadastro.