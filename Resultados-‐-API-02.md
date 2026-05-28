# Relatório de Execução — Interface do Usuário

**Ferramenta:** Navegador Web / Ferramentas de Desenvolvedor
**Status:** ⚠️ Executado com Falhas (Conforme esperado para validação)

## Tabela de Resultados

| Caso de Teste | Descrição | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- | :---: |
| CT01 | Cadastro com sucesso | Redirecionamento | Redirecionamento | ✅ Aprovado |
| CT02 | Campo obrigatório | Mensagem de erro | Mensagem de erro | ✅ Aprovado |
| CT03 | Validação de idade | Mensagem de erro | Sucesso (Falha de Validação) | ❌ Falha |

## Evidência da Falha (CT03)

**Descrição:** O sistema permitiu o cadastro de um usuário com idade inferior a 11 anos, contrariando a regra de negócio.

**Console Log/Captura:**
```text
[INFO] Cadastro enviado: {"nome": "Carlos", "idade": 5}
[INFO] Servidor retornou: 201 Created
[ERROR] Falha de interface: Sistema não bloqueou idade < 11.
```

---
*Nota: A falha registrada no CT03 indica que a validação de interface não está bloqueando corretamente o input, permitindo requisições inválidas para a API.*