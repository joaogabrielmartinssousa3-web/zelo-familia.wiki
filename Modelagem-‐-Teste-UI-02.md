# Modelagem de Teste Web 02 — Tabela de Decisão

## Interface Alvo
Tela de Cadastro de Usuário (Zelo-Família Front-end)

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 |
| :--- | :---: | :---: | :---: |
| **R1 — Nome preenchido** | S | N | S |
| **R2 — Idade >= 12 anos** | S | S | N |
| **Resultado esperado** | Cadastro realizado | Nome obrigatório | Idade mínima insuficiente |

---

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Validação de Sucesso (Todas as regras válidas)
| Campo | Valor |
| :--- | :--- |
| **Nome** | Carlos Silva |
| **Idade** | 65 |

**Resultado esperado:**
Cadastro realizado com sucesso.

### CT02 — Validação da Regra R1 (Nome não preenchido)
| Campo | Valor |
| :--- | :--- |
| **Nome** | *(vazio)* |
| **Idade** | 65 |

**Resultado esperado:**
Nome obrigatório.

### CT03 — Validação da Regra R2 (Idade menor que 12 anos)
| Campo | Valor |
| :--- | :--- |
| **Nome** | Carlos Silva |
| **Idade** | 11 |

**Resultado esperado:**
Idade mínima insuficiente.