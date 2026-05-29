## Modelagem de Teste Web — Tabela de Decisão
**Interface:** Aba de Medicamentos (Zelo-Família)

### Tabela de Decisão
| Condição / Regra | CT01 (Sucesso) |
| :--- | :---: |
| R1 — Dosagem preenchida | S |
| R2 — Clicar no botão Salvar | S |
| **Resultado esperado** | **Alerta exibindo "Salvo!"** |

---

### Casos de Teste Derivados da Tabela de Decisão

**CT01 — Validação da Regra R1 e R2**
* **Campo:** Input Dosagem (`id="input-dosagem"`)
* **Valor:** 15
* **Ação:** Clicar no botão Salvar Medicamento (`id="btn-salvar-med"`)
* **Resultado esperado:** O navegador deve exibir um alerta JavaScript com a mensagem exata `"Salvo!"`.