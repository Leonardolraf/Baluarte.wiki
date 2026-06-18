**Teste de UI — Configurações — Alterar Senha** · **Robot Framework + SeleniumLibrary** · Técnica: **Análise de Valor de Borda**

Segundo teste automatizado de interface web de **Edson Marcelino** (N2 AT1). Exercita a regra de comprimento da nova senha na tela de configurações. Tem as 3 partes: **Modelagem**, **Implementação** e **Resultados**.

> **Pré-requisito para reproduzir:** o frontend do Baluarte ainda não existe; o teste roda contra um **stub HTML** da tela (`alterar-senha.html`) servido em `http://localhost:3000`. Stub, suíte e evidências no repositório em `testes/ui/alterar_senha/`.

---

## 1. Modelagem (Análise de Valor de Borda)

**Tela sob teste:** Tela de Configurações / Alterar Senha — campos Senha atual, Nova senha e Confirmar.
**Técnica:** os testes incidem nos limites de comprimento da nova senha (mínimo 8, máximo 64), onde os erros são mais prováveis.

### Valores de Borda (comprimento da nova senha: mínimo 8, máximo 64)

| Valor | Comprimento | Tipo |
|---|---|---|
| Abaixo do mínimo | 7 caracteres | Inválido (fronteira) |
| Exatamente no mínimo | 8 caracteres | Válido (fronteira inferior) |
| Exatamente no máximo | 64 caracteres | Válido (fronteira superior) |
| Acima do máximo | 65 caracteres | Inválido (fronteira) |

### Casos de Teste

| ID | Senha atual | Nova senha | Confirmar | Resultado esperado |
|---|---|---|---|---|
| CT01 | Senha@123 | 7 caracteres | iguais | A nova senha deve ter no mínimo 8 caracteres |
| CT02 | Senha@123 | 8 caracteres | iguais | Senha alterada com sucesso |
| CT03 | Senha@123 | 64 caracteres | iguais | Senha alterada com sucesso |
| CT04 | Senha@123 | 65 caracteres | iguais | A nova senha deve ter no máximo 64 caracteres |
| CT05 | Senha@123 | 8 caracteres | divergente | As senhas não conferem |

---

## 2. Implementação (Robot Framework + SeleniumLibrary)

Suíte: [`testes/ui/alterar_senha/alterar_senha.robot`](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/alterar_senha/alterar_senha.robot) · Stub da tela: [`alterar-senha.html`](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/alterar_senha/stub/alterar-senha.html)

**Configuração:** `Library SeleniumLibrary`; navegador Chrome headless; URL `http://localhost:3000/alterar-senha.html`; elementos por `id` (`senhaAtual`, `novaSenha`, `confirmarSenha`, `btnAlterar`, `mensagem`).

```robot
*** Test Cases ***
CT01 - Fronteira abaixo do mínimo (7 caracteres) deve falhar
    Preencher    Senha@123    Abc@123    Abc@123
    Alterar
    A mensagem exibida deve ser    A nova senha deve ter no mínimo 8 caracteres

CT02 - Fronteira no mínimo (8 caracteres) deve aceitar
    Preencher    Senha@123    Abc@1234    Abc@1234
    Alterar
    A mensagem exibida deve ser    Senha alterada com sucesso

CT03 - Fronteira no máximo (64 caracteres) deve aceitar
    ${s64}=    Evaluate    "Aa1@bcde" * 8
    Preencher    Senha@123    ${s64}    ${s64}
    Alterar
    A mensagem exibida deve ser    Senha alterada com sucesso

CT04 - Fronteira acima do máximo (65 caracteres) deve falhar
    ${s64}=    Evaluate    "Aa1@bcde" * 8
    ${s65}=    Set Variable    ${s64}x
    Preencher    Senha@123    ${s65}    ${s65}
    Alterar
    A mensagem exibida deve ser    A nova senha deve ter no máximo 64 caracteres

# ... CT05 (confirmação divergente) ...
```

**Execução:**
```
robot --outputdir resultados alterar_senha.robot
```

---

## 3. Resultados

### Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework 7.4.2 |
| Biblioteca | SeleniumLibrary 6.9.0 (Selenium 4.45) |
| Navegador | Google Chrome (headless) |
| URL | http://localhost:3000/alterar-senha.html |
| Técnica | Análise de Valor de Borda |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — 7 caracteres | A nova senha deve ter no mínimo 8 caracteres | (idem) | **Aprovado** |
| CT02 — 8 caracteres | Senha alterada com sucesso | (idem) | **Aprovado** |
| CT03 — 64 caracteres | Senha alterada com sucesso | (idem) | **Aprovado** |
| CT04 — 65 caracteres | A nova senha deve ter no máximo 64 caracteres | (idem) | **Aprovado** |
| CT05 — Confirmação divergente | As senhas não conferem | (idem) | **Aprovado** |

### Arquivos de evidência (gerados pelo Robot Framework)

| Arquivo | Descrição | Link |
|---|---|---|
| `report.html` | Resumo executivo da execução | [report.html](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/alterar_senha/resultados/report.html) |
| `log.html` | Log detalhado (com screenshots por caso) | [log.html](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/alterar_senha/resultados/log.html) |
| `output.xml` | Resultado bruto da execução | [output.xml](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/alterar_senha/resultados/output.xml) |

> Dica: arquivos `.html` aparecem como código no GitHub. Para ver renderizado, abra via `https://htmlpreview.github.io/?<link-do-arquivo>`.

### Resumo

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

**Conclusão:** as fronteiras de comprimento são tratadas corretamente: 8 e 64 caracteres são aceitos (fronteiras válidas), 7 e 65 são rejeitados, e a confirmação divergente bloqueia a alteração.
