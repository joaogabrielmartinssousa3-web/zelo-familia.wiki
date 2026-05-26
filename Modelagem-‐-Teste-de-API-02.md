# Modelagem de Teste de API 02 — Análise de Valor de Borda (BVA)

## Endpoint
`POST /api/Usuário`

## Análise de Valor de Borda — Idade Limite (Mínimo: 12 anos)

| Índice | Valor Testado | Tipo de Limite | Resultado Esperado |
| :--- | :---: | :--- | :--- |
| **B1** | 11 | Limite Inferior - 1 (Inválido) | Idade mínima insuficiente |
| **B2** | 12 | Limite Inferior (Válido) | Idoso cadastrado com sucesso |

---

## Casos de teste

### CT01 — Borda B1: Idade mínima insuficiente (11 anos)
**Request Body:**
```json
{
  "nome": "Carlos Silva",
  "idade": 11,
  "idFamilia": "fam-456"
}
```

**Resultado esperado:**
Idade mínima insuficiente

### CT02 — Borda B2: Idade válida no limite (12 anos)
**Request Body:**
```json
{
  "nome": "Carlos Silva",
  "idade": 12,
  "idFamilia": "fam-456"
}
```

**Resultado esperado:**
Usuário cadastrado com sucesso