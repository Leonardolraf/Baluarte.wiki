**Teste de UI #2 — Criar Campanha de Phishing** · **Robot Framework + SeleniumLibrary** · Técnica: **Partição de Equivalência**

Segundo teste automatizado de interface web de **Leonardo Rodrigues** (N2 AT1). Exercita o formulário de **criação de campanha de phishing** do Baluarte, cuja regra central é só aceitar destinatários **internos**. Tem as 3 partes: **Modelagem**, **Implementação** (Robot Framework + SeleniumLibrary) e **Resultados**.

> **Pré-requisito para reproduzir:** roda contra um **stub HTML** da tela (`campanha.html`) servido em `http://localhost:3000`. Stub, suíte e evidências no repositório em `testes/ui/campanha_phishing/`.

---

## 1. Modelagem (Partição de Equivalência)

**Tela sob teste:** Nova Campanha de Phishing — campos **Nome da campanha**, **Destinatário** e **Template**.
**Técnica:** Partição de Equivalência — o domínio de entrada do destinatário (e os campos obrigatórios) é dividido em classes válidas e inválidas, testando um representante de cada.

### Classes de Equivalência

| Classe | Condição | Tipo |
|---|---|---|
| CE1 | Nome preenchido + destinatário **interno** (`@empresa.com`) + template selecionado | **Válida** |
| CE2 | Destinatário **externo** (gmail, hotmail, …) | Inválida |
| CE3 | Destinatário com **formato inválido** | Inválida |
| CE4 | **Template** não selecionado | Inválida |
| CE5 | **Nome da campanha** vazio | Inválida |

A validação é avaliada em ordem (nome → formato do e-mail → interno/externo → template).

### Casos de Teste

| ID | Classe | Nome | Destinatário | Template | Resultado esperado |
|---|---|---|---|---|---|
| CT01 | CE1 | Phishing Q2 | colaborador@empresa.com | Urgência | Campanha criada com sucesso |
| CT02 | CE2 | Phishing Q2 | colaborador@gmail.com | Urgência | Destinatário não autorizado: apenas e-mails internos |
| CT03 | CE3 | Phishing Q2 | emailinvalido | Urgência | Formato de e-mail inválido |
| CT04 | CE4 | Phishing Q2 | colaborador@empresa.com | *(nenhum)* | Template é obrigatório |
| CT05 | CE5 | *(vazio)* | colaborador@empresa.com | Urgência | Nome da campanha é obrigatório |

---

## 2. Implementação (Robot Framework + SeleniumLibrary)

Suíte: [`testes/ui/campanha_phishing/campanha_phishing.robot`](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/campanha_phishing/campanha_phishing.robot) · Stub da tela: [`campanha.html`](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/campanha_phishing/stub/campanha.html)

**Configuração:** `Library SeleniumLibrary`; Chrome headless; URL `http://localhost:3000/campanha.html`; elementos por `id` (`nomeCampanha`, `destinatario`, `template`, `btnCriar`, `mensagem`).

```robot
*** Settings ***
Library           SeleniumLibrary
Suite Setup       Abrir o navegador na tela de campanha
Suite Teardown    Fechar o navegador

*** Test Cases ***
CT01 - Deve criar campanha com destinatário interno (CE1 válida)
    Preencher campanha    Phishing Q2    colaborador@empresa.com    urgencia
    Solicitar a criação
    A mensagem exibida deve ser    Campanha criada com sucesso

CT02 - Deve bloquear destinatário externo (CE2)
    Preencher campanha    Phishing Q2    colaborador@gmail.com    urgencia
    Solicitar a criação
    A mensagem exibida deve ser    Destinatário não autorizado: apenas e-mails internos

# ... CT03 (formato inválido), CT04 (template obrigatório), CT05 (nome obrigatório) ...

*** Keywords ***
Preencher campanha
    [Arguments]    ${nome}    ${destinatario}    ${template}
    Reload Page
    Input Text    id=nomeCampanha    ${nome}
    Input Text    id=destinatario    ${destinatario}
    IF    '${template}' != ''
        Select From List By Value    id=template    ${template}
    END

A mensagem exibida deve ser
    [Arguments]    ${esperado}
    Wait Until Element Contains    id=mensagem    ${esperado}    timeout=5s
    Capture Page Screenshot
```

**Execução:**
```
robot --outputdir resultados campanha_phishing.robot
```

---

## 3. Resultados

### Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework 7.4.2 |
| Biblioteca | SeleniumLibrary 6.9.0 (Selenium 4.45) |
| Navegador | Google Chrome (headless) |
| URL | http://localhost:3000/campanha.html |
| Técnica | Partição de Equivalência |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Campanha válida | Campanha criada com sucesso | Campanha criada com sucesso | **Aprovado** |
| CT02 — Destinatário externo | Destinatário não autorizado: apenas e-mails internos | Destinatário não autorizado: apenas e-mails internos | **Aprovado** |
| CT03 — Formato inválido | Formato de e-mail inválido | Formato de e-mail inválido | **Aprovado** |
| CT04 — Template obrigatório | Template é obrigatório | Template é obrigatório | **Aprovado** |
| CT05 — Nome obrigatório | Nome da campanha é obrigatório | Nome da campanha é obrigatório | **Aprovado** |

### Arquivos de evidência (gerados pelo Robot Framework)

| Arquivo | Descrição | Link |
|---|---|---|
| `report.html` | Resumo executivo da execução | [report.html](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/campanha_phishing/resultados/report.html) |
| `log.html` | Log detalhado (com screenshots por caso) | [log.html](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/campanha_phishing/resultados/log.html) |
| `output.xml` | Resultado bruto da execução | [output.xml](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/campanha_phishing/resultados/output.xml) |

> Dica: arquivos `.html` aparecem como código no GitHub. Para ver renderizado, abra via `https://htmlpreview.github.io/?<link-do-arquivo>`.

### Resumo

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

**Conclusão:** todas as classes de equivalência se comportaram conforme o esperado. A classe válida cria a campanha; destinatário externo, formato inválido, template ausente e nome ausente são corretamente bloqueados, confirmando a regra de restrição a destinatários internos.
