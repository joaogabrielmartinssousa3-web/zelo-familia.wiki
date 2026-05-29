## Modelagem do Teste de Interface — Tabela de Decisão
**Módulo:** Medicamentos (Ação de Salvar)
**Tela:** Zelo-Família - Dashboard Inicial

**Tabela de Decisão - Preenchimento da Dosagem**

| Condição / Regra | CT01 (Sucesso) |
| :--- | :---: |
| Campo de dosagem preenchido com valor numérico? | Sim |
| Clicou no botão "Salvar Medicamento"? | Sim |
| **Resultado Esperado** | **Exibir alerta "Salvo!"** |

---

**Casos de Teste Derivados da Tabela de Decisão**

**CT01 — Salvar Medicamento com Sucesso**
* **Pré-condição:** A tela inicial contendo o card de Medicamentos deve estar carregada.
* **Ação:** O usuário localiza o input com o placeholder "Digite a dosagem (ml)", insere o valor `15` e clica no botão azul `Salvar Medicamento`.
* **Resultado Esperado:** O navegador deve interceptar a ação e exibir um modal de alerta Javascript contendo exatamente a mensagem `"Salvo!"`.