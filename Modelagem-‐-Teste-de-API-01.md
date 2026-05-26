# Modelagem de Teste de API 01 — Particionamento de Equivalência

## Endpoint
`POST /api/medicamentos`

## Partições de Equivalência — Dosagem (ml/mg)

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Dosagem nula ou negativa | Valor menor ou igual a 0 | Dosagem inválida |
| **P2** | Dosagem válida | Valor entre 1 e 50 | Medicamento registrado com sucesso |
| **P3** | Dosagem excessiva | Valor maior que 50 | Dosagem excede o limite de segurança |

---

## Casos de teste

### CT01 — Partição P1: Dosagem nula ou negativa
**Request Body:**
```json
{
  "idUsuário": "Usuário-123",
  "nomeMedicamento": "Paracetamol",
  "horario": "08:00",
  "dosagem": 0
}
```

**Resultado esperado:**
Dosagem inválida

### CT02 — Partição P2: Dosagem válida
**Request Body:**
```json
{
  "idUsuário": "Usuário-123",
  "nomeMedicamento": "Paracetamol",
  "horario": "08:00",
  "dosagem": 15
}
```

**Resultado esperado:**
Medicamento registrado com sucesso

### CT03 — Partição P3: Dosagem excessiva
**Request Body:**
```json
{
  "idUsuário": "Usuário-123",
  "nomeMedicamento": "Paracetamol",
  "horario": "08:00",
  "dosagem": 60
}
```

**Resultado esperado:**
Dosagem excede o limite de segurança