# Modelagem de Teste Web 01 — Tabela de Decisão

## Interface Alvo
Tela de Cadastro de Medicamentos (Zelo-Família Front-end)

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
| :--- | :---: | :---: | :---: | :---: |
| **R1 — Usuário preenchido** | S | N | S | S |
| **R2 — Medicamento preenchido** | S | S | N | S |
| **R3 — Dosagem válida (>0)** | S | S | S | N |
| **Resultado esperado** | Cadastro realizado | Idoso obrigatório | Nome obrigatório | Dosagem inválida |

---

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Validação de Sucesso (Todas as regras válidas)
| Campo | Valor |
| :--- | :--- |
| **Usuário** | Carlos Silva |
| **Medicamento** | Paracetamol |
| **Dosagem** | 15 |

**Resultado esperado:**
Cadastro realizado com sucesso.

### CT02 — Validação da Regra R1 (Usuário não preenchido)
| Campo | Valor |
| :--- | :--- |
| **Usuário* | *(vazio)* |
| **Medicamento** | Paracetamol |
| **Dosagem** | 15 |

**Resultado esperado:**
Usuário obrigatório.

### CT03 — Validação da Regra R2 (Medicamento não preenchido)
| Campo | Valor |
| :--- | :--- |
| **Usuário** | Carlos Silva |
| **Medicamento** | *(vazio)* |
| **Dosagem** | 15 |

**Resultado esperado:**
Nome do medicamento obrigatório.

### CT04 — Validação da Regra R3 (Dosagem zerada ou negativa)
| Campo | Valor |
| :--- | :--- |
| **Usuário** | Carlos Silva |
| **Medicamento** | Paracetamol |
| **Dosagem** | 0 |

**Resultado esperado:**
Dosagem inválida.