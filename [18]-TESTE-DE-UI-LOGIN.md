**Teste de UI — Login** · **Robot Framework + SeleniumLibrary** · Técnica: **Partição de Equivalência**

Primeiro teste automatizado de interface web de **Edson Marcelino** (N2 AT1). Exercita a validação de credenciais no formulário de login do Baluarte. Tem as 3 partes: **Modelagem**, **Implementação** (Robot Framework + SeleniumLibrary) e **Resultados**.

> **Pré-requisito para reproduzir:** o frontend do Baluarte ainda não existe; o teste roda contra um **stub HTML** da tela (`login.html`) servido em `http://localhost:3000`. Stub, suíte e evidências no repositório em `testes/ui/login/`.

---

## 1. Modelagem (Partição de Equivalência)

**Tela sob teste:** Tela de Login — campos E-mail e Senha.
**Técnica:** as entradas (e-mail e senha) são divididas em classes válidas e inválidas, testando um representante de cada.

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Credenciais válidas | E-mail cadastrado + senha correta | Login realizado com sucesso |
| P2 | E-mail ausente | Campo e-mail vazio | E-mail é obrigatório |
| P3 | E-mail mal formatado | E-mail sem `@` | Formato de e-mail inválido |
| P4 | Senha ausente | Campo senha vazio | Senha é obrigatória |
| P5 | Credenciais inválidas | E-mail correto, senha errada | E-mail ou senha inválidos |

### Casos de Teste

| ID | E-mail | Senha | Resultado esperado |
|---|---|---|---|
| CT01 | analista@empresa.com | Senha@123 | Login realizado com sucesso |
| CT02 | *(vazio)* | Senha@123 | E-mail é obrigatório |
| CT03 | analista-empresa.com | Senha@123 | Formato de e-mail inválido |
| CT04 | analista@empresa.com | *(vazio)* | Senha é obrigatória |
| CT05 | analista@empresa.com | SenhaErrada | E-mail ou senha inválidos |

---

## 2. Implementação (Robot Framework + SeleniumLibrary)

Suíte: [`testes/ui/login/login.robot`](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/login/login.robot) · Stub da tela: [`login.html`](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/login/stub/login.html)

**Configuração:** `Library SeleniumLibrary`; navegador Chrome headless; URL `http://localhost:3000/login.html`; elementos por `id` (`email`, `senha`, `btnEntrar`, `mensagem`).

```robot
*** Test Cases ***
CT01 - Deve autenticar com credenciais válidas (CE1)
    Preencher login    analista@empresa.com    Senha@123
    Entrar
    A mensagem exibida deve ser    Login realizado com sucesso

CT02 - Deve exigir e-mail (CE2)
    Preencher login    ${EMPTY}    Senha@123
    Entrar
    A mensagem exibida deve ser    E-mail é obrigatório

# ... CT03 (formato inválido), CT04 (senha obrigatória), CT05 (credenciais inválidas) ...

*** Keywords ***
Preencher login
    [Arguments]    ${vEmail}    ${vSenha}
    Reload Page
    Input Text        id=email    ${vEmail}
    Input Password    id=senha    ${vSenha}

A mensagem exibida deve ser
    [Arguments]    ${esperado}
    Wait Until Element Contains    id=mensagem    ${esperado}    timeout=5s
    Capture Page Screenshot
```

**Execução:**
```
robot --outputdir resultados login.robot
```

---

## 3. Resultados

### Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework 7.4.2 |
| Biblioteca | SeleniumLibrary 6.9.0 (Selenium 4.45) |
| Navegador | Google Chrome (headless) |
| URL | http://localhost:3000/login.html |
| Técnica | Partição de Equivalência |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Credenciais válidas | Login realizado com sucesso | Login realizado com sucesso | **Aprovado** |
| CT02 — E-mail obrigatório | E-mail é obrigatório | E-mail é obrigatório | **Aprovado** |
| CT03 — Formato inválido | Formato de e-mail inválido | Formato de e-mail inválido | **Aprovado** |
| CT04 — Senha obrigatória | Senha é obrigatória | Senha é obrigatória | **Aprovado** |
| CT05 — Credenciais inválidas | E-mail ou senha inválidos | E-mail ou senha inválidos | **Aprovado** |

### Arquivos de evidência (gerados pelo Robot Framework)

| Arquivo | Descrição | Link |
|---|---|---|
| `report.html` | Resumo executivo da execução | [report.html](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/login/resultados/report.html) |
| `log.html` | Log detalhado (com screenshots por caso) | [log.html](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/login/resultados/log.html) |
| `output.xml` | Resultado bruto da execução | [output.xml](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/login/resultados/output.xml) |

> Dica: arquivos `.html` aparecem como código no GitHub. Para ver renderizado, abra via `https://htmlpreview.github.io/?<link-do-arquivo>`.

### Resumo

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

**Conclusão:** todas as classes de equivalência se comportaram conforme o esperado: a classe válida autentica; e-mail ausente, formato inválido, senha ausente e credenciais incorretas são rejeitados com a mensagem específica.
