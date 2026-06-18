**Teste de UI #1 — Cadastro de Usuário** · **Robot Framework + SeleniumLibrary** · Técnica: **Tabela de Decisão**

Primeiro teste automatizado de interface web de **Leonardo Rodrigues** (N2 AT1). Exercita o formulário de **Cadastro de Usuário** (Gestão de Usuários) do Baluarte. Tem as 3 partes pedidas: **Modelagem**, **Implementação** (Robot Framework + SeleniumLibrary) e **Resultados**.

> **Pré-requisito para reproduzir:** o frontend do Baluarte ainda não existe; por isso o teste roda contra um **stub HTML** da tela (`cadastro-usuario.html`) servido em `http://localhost:3000`, que reproduz as validações do formulário. Stub, suíte e evidências estão no repositório em `testes/ui/cadastro_usuario/`.

---

## 1. Modelagem (Tabela de Decisão)

**Tela sob teste:** Cadastro de Usuário — campos **Nome**, **E-mail**, **Perfil**, **Senha**, **Confirmar Senha**.
**Técnica:** Tabela de Decisão — combina as condições de validação e a ação resultante.

### Condições (regras de validação)

- **R1** — Nome preenchido
- **R2** — E-mail em formato válido
- **R3** — Senha com no mínimo 8 caracteres
- **R4** — Confirmação igual à senha

A validação é avaliada **em ordem** (R1 → R2 → R3 → R4); a primeira condição violada define a mensagem.

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|---|---|---|---|---|---|
| R1 — Nome preenchido | S | **N** | S | S | S |
| R2 — E-mail válido | S | S | **N** | S | S |
| R3 — Senha ≥ 8 caracteres | S | S | S | **N** | S |
| R4 — Confirmação igual à senha | S | S | S | S | **N** |
| **Resultado esperado** | Cadastro realizado com sucesso | Nome obrigatório | Email inválido | Senha inválida | Senhas diferentes |

### Casos de Teste

| ID | Nome | E-mail | Senha | Confirmar | Resultado esperado |
|---|---|---|---|---|---|
| CT01 | João Silva | joao@email.com | 12345678 | 12345678 | Cadastro realizado com sucesso |
| CT02 | *(vazio)* | joao@email.com | 12345678 | 12345678 | Nome obrigatório |
| CT03 | João Silva | joaoemail.com | 12345678 | 12345678 | Email inválido |
| CT04 | João Silva | joao@email.com | 123 | 123 | Senha inválida |
| CT05 | João Silva | joao@email.com | 12345678 | 87654321 | Senhas diferentes |

---

## 2. Implementação (Robot Framework + SeleniumLibrary)

Suíte: [`testes/ui/cadastro_usuario/cadastro_usuario.robot`](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/cadastro_usuario/cadastro_usuario.robot) · Stub da tela: [`cadastro-usuario.html`](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/cadastro_usuario/stub/cadastro-usuario.html)

**Configuração:** `Library SeleniumLibrary`; navegador Chrome headless; URL `http://localhost:3000/cadastro-usuario.html`; elementos por `id` (`nome`, `email`, `senha`, `confirmarSenha`, `btnCadastrar`, `mensagem`).

```robot
*** Settings ***
Library           SeleniumLibrary
Suite Setup       Abrir o navegador na tela de cadastro
Suite Teardown    Fechar o navegador

*** Test Cases ***
CT01 - Deve cadastrar com dados válidos (R1..R4 = S)
    Preencher cadastro    João Silva    joao@email.com    12345678    12345678
    Solicitar o cadastro
    A mensagem exibida deve ser    Cadastro realizado com sucesso

CT02 - Deve exigir nome (R1 = N)
    Preencher cadastro    ${EMPTY}    joao@email.com    12345678    12345678
    Solicitar o cadastro
    A mensagem exibida deve ser    Nome obrigatório

# ... CT03 (email inválido), CT04 (senha curta), CT05 (senhas diferentes) ...

*** Keywords ***
Preencher cadastro
    [Arguments]    ${nome}    ${email}    ${senha}    ${confirmar}
    Reload Page
    Input Text        id=nome             ${nome}
    Input Text        id=email            ${email}
    Input Password    id=senha            ${senha}
    Input Password    id=confirmarSenha   ${confirmar}

A mensagem exibida deve ser
    [Arguments]    ${esperado}
    Wait Until Element Contains    id=mensagem    ${esperado}    timeout=5s
    Capture Page Screenshot
```

**Execução:**
```
robot --outputdir resultados cadastro_usuario.robot
```

---

## 3. Resultados

### Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework 7.4.2 |
| Biblioteca | SeleniumLibrary 6.9.0 (Selenium 4.45) |
| Navegador | Google Chrome (headless) |
| URL | http://localhost:3000/cadastro-usuario.html |
| Técnica | Tabela de Decisão |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Cadastro válido | Cadastro realizado com sucesso | Cadastro realizado com sucesso | **Aprovado** |
| CT02 — Nome obrigatório | Nome obrigatório | Nome obrigatório | **Aprovado** |
| CT03 — E-mail inválido | Email inválido | Email inválido | **Aprovado** |
| CT04 — Senha inválida | Senha inválida | Senha inválida | **Aprovado** |
| CT05 — Senhas diferentes | Senhas diferentes | Senhas diferentes | **Aprovado** |

### Arquivos de evidência (gerados pelo Robot Framework)

| Arquivo | Descrição | Link |
|---|---|---|
| `report.html` | Resumo executivo da execução | [report.html](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/cadastro_usuario/resultados/report.html) |
| `log.html` | Log detalhado (com screenshots por caso) | [log.html](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/cadastro_usuario/resultados/log.html) |
| `output.xml` | Resultado bruto da execução | [output.xml](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/cadastro_usuario/resultados/output.xml) |

> Dica: arquivos `.html` aparecem como código no GitHub. Para ver renderizado, abra via `https://htmlpreview.github.io/?<link-do-arquivo>`.

### Resumo

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

**Conclusão:** todas as regras da tabela de decisão foram exercitadas. A combinação totalmente válida realiza o cadastro; cada violação isolada (nome, e-mail, senha curta, confirmação divergente) produz a mensagem específica, sem divergência entre o esperado e o obtido.
