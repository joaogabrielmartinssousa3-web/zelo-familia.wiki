# Modelagem de Teste Web — Alerta de Emergência SOS

## Interface

O teste se concentra na interação com o botão "🚨 Acionar SOS" na interface do `index.html`.

## Tabela de Decisão

| Condição / Regra | CT01 |
|---|---|
| R1 — Botão "Acionar SOS" clicado | S |
| Resultado esperado | Alerta "SOS ENVIADO!" exibido |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Validação do Alerta SOS

**Ação:**
*   Clicar no botão "🚨 Acionar SOS"

**Resultado esperado:**
*   O alerta "SOS ENVIADO!" é exibido no navegador.