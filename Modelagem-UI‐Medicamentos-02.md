## Modelagem de Teste Web — Tabela de Decisão
**Interface:** Aba de Medicamentos (Zelo-Família - Validação de Layout)

### Tabela de Decisão
| Condição / Regra | CT01 (Carregamento Correto) |
| :--- | :---: |
| R1 — Input de dosagem (`input-dosagem`) está visível? | S |
| R2 — Placeholder do input é exatamente "Digite a dosagem (ml)"? | S |
| R3 — Botão de Salvar (`btn-salvar-med`) está visível? | S |
| **Resultado esperado** | **Elementos estruturais validados com sucesso** |

---

### Casos de Teste Derivados da Tabela de Decisão

**CT01 — Validação Visual e Estrutural da Tela**
* **Pré-condição:** O navegador deve carregar a tela principal (`index.html`).
* **Ações e Validações:**
  1. Verificar se o campo de input de dosagem está renderizado e visível.
  2. Extrair o atributo `placeholder` do campo de input e comparar se o texto corresponde à instrução esperada.
  3. Verificar se o botão de ação principal (Salvar) está renderizado e visível.
* **Resultado esperado:** A interface deve carregar sem quebras estruturais, exibindo todos os elementos de interação necessários para o usuário registrar o medicamento.