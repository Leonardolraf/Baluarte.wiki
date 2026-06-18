**Teste de UI — Cadastro de Ativo** · **Robot Framework + SeleniumLibrary** · Técnica: **Partição de Equivalência**

Primeiro teste automatizado de interface web de **André Ribamar Martins da Silva** (N2 AT1). Exercita a validação do formulário de cadastro de ativo. Tem as 3 partes: **Modelagem**, **Implementação** e **Resultados**.

> **Pré-requisito para reproduzir:** o frontend do Baluarte ainda não existe; o teste roda contra um **stub HTML** da tela (`cadastro-ativo.html`) servido em `http://localhost:3000`. Stub, suíte e evidências no repositório em `testes/ui/cadastro_ativo/`.

---

## 1. Modelagem (Partição de Equivalência)

**Tela sob teste:** Tela de Cadastro de Ativo — campos Nome, Tipo e Host.
**Técnica:** os campos do ativo (nome, tipo e host) são divididos em classes válidas e inválidas.

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| CE1 | Dados válidos | Nome + tipo selecionado + host válido novo | Ativo cadastrado com sucesso |
| CE2 | Nome ausente | Campo nome vazio | Nome do ativo é obrigatório |
| CE3 | Tipo ausente | Tipo não selecionado | Tipo é obrigatório |
| CE4 | Host inválido | IP/hostname mal formado | Host inválido |
| CE5 | Host duplicado | Host já cadastrado (192.168.0.10) | Ativo já cadastrado |

### Casos de Teste

| ID | Nome | Tipo | Host | Resultado esperado |
|---|---|---|---|---|
| CT01 | Firewall Borda | Rede | 10.0.0.5 | Ativo cadastrado com sucesso |
| CT02 | *(vazio)* | Rede | 10.0.0.6 | Nome do ativo é obrigatório |
| CT03 | Firewall Borda | *(nenhum)* | 10.0.0.7 | Tipo é obrigatório |
| CT04 | Firewall Borda | Rede | 999.1.1.1 | Host inválido |
| CT05 | Firewall Borda | Rede | 192.168.0.10 | Ativo já cadastrado |

---

## 2. Implementação (Robot Framework + SeleniumLibrary)

Suíte: [`testes/ui/cadastro_ativo/cadastro_ativo.robot`](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/cadastro_ativo/cadastro_ativo.robot) · Stub da tela: [`cadastro-ativo.html`](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/cadastro_ativo/stub/cadastro-ativo.html)

**Configuração:** `Library SeleniumLibrary`; navegador Chrome headless; URL `http://localhost:3000/cadastro-ativo.html`; elementos por `id` (`nome`, `tipo`, `host`, `btnCadastrar`, `mensagem`).

```robot
*** Test Cases ***
CT01 - Deve cadastrar ativo válido (CE1)
    Preencher ativo    Firewall Borda    Rede    10.0.0.5
    Cadastrar
    A mensagem exibida deve ser    Ativo cadastrado com sucesso

CT03 - Deve exigir tipo (CE3)
    Preencher ativo    Firewall Borda    ${EMPTY}    10.0.0.7
    Cadastrar
    A mensagem exibida deve ser    Tipo é obrigatório

# ... CT02 (nome), CT04 (host inválido), CT05 (host duplicado) ...

*** Keywords ***
Preencher ativo
    [Arguments]    ${vNome}    ${vTipo}    ${vHost}
    Reload Page
    Input Text    id=nome    ${vNome}
    IF    '${vTipo}' != ''
        Select From List By Value    id=tipo    ${vTipo}
    END
    Input Text    id=host    ${vHost}
```

**Execução:**
```
robot --outputdir resultados cadastro_ativo.robot
```

---

## 3. Resultados

### Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework 7.4.2 |
| Biblioteca | SeleniumLibrary 6.9.0 (Selenium 4.45) |
| Navegador | Google Chrome (headless) |
| URL | http://localhost:3000/cadastro-ativo.html |
| Técnica | Partição de Equivalência |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Ativo válido | Ativo cadastrado com sucesso | Ativo cadastrado com sucesso | **Aprovado** |
| CT02 — Nome obrigatório | Nome do ativo é obrigatório | Nome do ativo é obrigatório | **Aprovado** |
| CT03 — Tipo obrigatório | Tipo é obrigatório | Tipo é obrigatório | **Aprovado** |
| CT04 — Host inválido | Host inválido | Host inválido | **Aprovado** |
| CT05 — Host duplicado | Ativo já cadastrado | Ativo já cadastrado | **Aprovado** |

### Arquivos de evidência (gerados pelo Robot Framework)

| Arquivo | Descrição | Link |
|---|---|---|
| `report.html` | Resumo executivo da execução | [report.html](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/cadastro_ativo/resultados/report.html) |
| `log.html` | Log detalhado (com screenshots por caso) | [log.html](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/cadastro_ativo/resultados/log.html) |
| `output.xml` | Resultado bruto da execução | [output.xml](https://github.com/Leonardolraf/Baluarte/blob/main/testes/ui/cadastro_ativo/resultados/output.xml) |

> Dica: arquivos `.html` aparecem como código no GitHub. Para ver renderizado, abra via `https://htmlpreview.github.io/?<link-do-arquivo>`.

### Resumo

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

**Conclusão:** a classe válida cadastra o ativo; nome ausente, tipo não selecionado, host mal formado e host duplicado são corretamente bloqueados com a mensagem específica.
