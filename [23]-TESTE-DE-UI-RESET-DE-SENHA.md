**Teste de UI — Redefinir Senha** · **Robot Framework + SeleniumLibrary** · Técnica: **Tabela de Decisão**

Segundo teste automatizado de interface web de **André Ribamar Martins da Silva** (N2 AT1). Exercita o fluxo de redefinição de senha por token. Tem as 3 partes: **Modelagem**, **Implementação** e **Resultados**.

> **Pré-requisito para reproduzir:** o frontend do Baluarte ainda não existe; o teste roda contra um **stub HTML** da tela (`reset-senha.html`) servido em `http://localhost:3000`. Stub, suíte e evidências no repositório em `testes/ui/reset_senha/`.

---

## 1. Modelagem (Tabela de Decisão)

**Tela sob teste:** Tela de Redefinir Senha — campos Token, Nova senha e Confirmar.
**Técnica:** as condições (token válido, senha com tamanho mínimo, confirmação igual) são combinadas em regras que definem a ação resultante.

### Condições (regras de validação)

- **R1** — Token válido
- **R2** — Nova senha com no mínimo 8 caracteres
- **R3** — Confirmação igual à nova senha

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| R1 — Token válido | S | **N** | S | S |
| R2 — Senha ≥ 8 caracteres | S | S | **N** | S |
| R3 — Confirmação igual | S | S | S | **N** |
| **Resultado esperado** | Senha redefinida | Token inválido | Senha curta | Senhas não conferem |

### Casos de Teste

| ID | Token | Nova senha | Confirmar | Resultado esperado |
|---|---|---|---|---|
| CT01 | TOKEN-VALIDO-123 | NovaSenha1 | NovaSenha1 | Senha redefinida com sucesso |
| CT02 | TOKEN-ERRADO | NovaSenha1 | NovaSenha1 | Token inválido ou expirado |
| CT03 | TOKEN-VALIDO-123 | 123 | 123 | A senha deve ter no mínimo 8 caracteres |
| CT04 | TOKEN-VALIDO-123 | NovaSenha1 | Outra123 | As senhas não conferem |

---

## 2. Implementação (Robot Framework + SeleniumLibrary)

Suíte: [`testes/ui/reset_senha/reset_senha.robot`](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/reset_senha/reset_senha.robot) · Stub da tela: [`reset-senha.html`](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/reset_senha/stub/reset-senha.html)

**Configuração:** `Library SeleniumLibrary`; navegador Chrome headless; URL `http://localhost:3000/reset-senha.html`; elementos por `id` (`token`, `novaSenha`, `confirmarSenha`, `btnRedefinir`, `mensagem`).

```robot
*** Test Cases ***
CT01 - R1..R3 = S deve redefinir a senha
    Preencher    TOKEN-VALIDO-123    NovaSenha1    NovaSenha1
    Redefinir
    A mensagem exibida deve ser    Senha redefinida com sucesso

CT02 - R1 = N token inválido
    Preencher    TOKEN-ERRADO    NovaSenha1    NovaSenha1
    Redefinir
    A mensagem exibida deve ser    Token inválido ou expirado

# ... CT03 (senha curta), CT04 (confirmação divergente) ...

*** Keywords ***
Preencher
    [Arguments]    ${vToken}    ${vNova}    ${vConfirma}
    Reload Page
    Input Text        id=token       ${vToken}
    Input Password    id=novaSenha   ${vNova}
    Input Password    id=confirmarSenha    ${vConfirma}
```

**Execução:**
```
robot --outputdir resultados reset_senha.robot
```

---

## 3. Resultados

### Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework 7.4.2 |
| Biblioteca | SeleniumLibrary 6.9.0 (Selenium 4.45) |
| Navegador | Google Chrome (headless) |
| URL | http://localhost:3000/reset-senha.html |
| Técnica | Tabela de Decisão |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Token válido + senha ok | Senha redefinida com sucesso | (idem) | **Aprovado** |
| CT02 — Token inválido | Token inválido ou expirado | (idem) | **Aprovado** |
| CT03 — Senha curta | A senha deve ter no mínimo 8 caracteres | (idem) | **Aprovado** |
| CT04 — Confirmação divergente | As senhas não conferem | (idem) | **Aprovado** |

### Arquivos de evidência (gerados pelo Robot Framework)

| Arquivo | Descrição | Link |
|---|---|---|
| `report.html` | Resumo executivo da execução | [report.html](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/reset_senha/resultados/report.html) |
| `log.html` | Log detalhado (com screenshots por caso) | [log.html](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/reset_senha/resultados/log.html) |
| `output.xml` | Resultado bruto da execução | [output.xml](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/reset_senha/resultados/output.xml) |

> Dica: arquivos `.html` aparecem como código no GitHub. Para ver renderizado, abra via `https://htmlpreview.github.io/?<link-do-arquivo>`.

### Resumo

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 4 | 4 | 0 |

**Conclusão:** cada combinação da tabela de decisão produz a ação correta: com token válido, senha de tamanho adequado e confirmação igual a senha é redefinida; a violação isolada de qualquer regra bloqueia a operação com a mensagem específica.
