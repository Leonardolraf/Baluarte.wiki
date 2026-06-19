**Teste de API — Gestão de Usuários (`POST /api/users`)** · Autor: **Edson Marcelino** · Técnica: **Tabela de Decisão**

Teste de API entregue por **Edson Marcelino** na N2 AT1. Valida o cadastro de usuários com perfil (RBAC). Tem as 4 seções: **Modelagem**, **Documentação do endpoint**, **Implementação no Postman** e **Resultados**.

> **Pré-requisito para reproduzir:** subir o stub local da API (`node server.js` em `Teste de Software/N2-AT1-Testes-API/stub-api/`) — responde em `http://localhost:8080`. O stub reproduz o contrato de `/api/users` para permitir a execução real dos testes (o backend do Baluarte ainda não foi implementado).

---

## 1. Modelagem (Tabela de Decisão)

**Endpoint:** `POST /api/users`
**Técnica:** Tabela de Decisão — as condições de validação (nome, e-mail, perfil, unicidade) são combinadas em regras que definem a ação resultante.
**Objetivo:** garantir que só usuários com dados completos, perfil válido e e-mail único sejam criados.

> Dados de apoio no stub: já existe usuário com e-mail `analista@empresa.com`. Perfis válidos: Administrador, Analista, Colaborador.

### Condições (regras de validação)

- **R1** — Nome preenchido
- **R2** — E-mail em formato válido
- **R3** — Perfil válido (Administrador / Analista / Colaborador)
- **R4** — E-mail único (não cadastrado)

Avaliadas em ordem (R1 → R2 → R3 → R4); a primeira violada define a resposta.

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|---|---|---|---|---|---|
| R1 — Nome preenchido | S | **N** | S | S | S |
| R2 — E-mail válido | S | S | **N** | S | S |
| R3 — Perfil válido | S | S | S | **N** | S |
| R4 — E-mail único | S | S | S | S | **N** |
| **Resultado esperado** | Usuário criado | Nome obrigatório | Email inválido | Perfil inválido | Email duplicado |

### Casos de teste

**CT01 — R1..R4 = S usuário válido**
```json
{
  "nome": "Maria Souza",
  "email": "maria@empresa.com",
  "perfil": "Analista"
}
```
Resultado esperado
```
201 — Usuário cadastrado com sucesso
```

**CT02 — R1 = N nome vazio**
```json
{
  "nome": "",
  "email": "maria@empresa.com",
  "perfil": "Analista"
}
```
Resultado esperado
```
400 — Nome é obrigatório
```

**CT03 — R2 = N e-mail inválido**
```json
{
  "nome": "Maria",
  "email": "maria-empresa.com",
  "perfil": "Analista"
}
```
Resultado esperado
```
400 — Email inválido
```

**CT04 — R3 = N perfil inválido**
```json
{
  "nome": "Maria",
  "email": "maria@empresa.com",
  "perfil": "Root"
}
```
Resultado esperado
```
400 — Perfil inválido
```

**CT05 — R4 = N e-mail duplicado**
```json
{
  "nome": "Maria",
  "email": "analista@empresa.com",
  "perfil": "Analista"
}
```
Resultado esperado
```
409 — Email já cadastrado
```

---

## 2. Documentação do Endpoint

**Endpoint**
```
POST /api/users
```

**Descrição**

Cadastra um novo usuário com um perfil de acesso (RBAC). Rota **autenticada** (Bearer token).

**Requisição — Headers**

| Key | Value |
|---|---|
| Content-Type | application/json |
| Authorization | Bearer &lt;token&gt; |

**Requisição — Body**

```json
{
  "nome": "string",
  "email": "string",
  "perfil": "string (Administrador | Analista | Colaborador)"
}
```

**Respostas**

`201 — Usuário cadastrado`
```json
{
  "status": "sucesso",
  "mensagem": "Usuário cadastrado com sucesso",
  "dados": {
    "idUsuario": "u-p2mfbn",
    "nome": "Maria Souza",
    "email": "maria@empresa.com",
    "perfil": "Analista"
  }
}
```

`400 — Nome obrigatório`
```json
{
  "status": "erro",
  "mensagem": "Nome é obrigatório",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

`400 — E-mail inválido`
```json
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

`400 — Perfil inválido`
```json
{
  "status": "erro",
  "mensagem": "Perfil inválido",
  "codigoErro": "PERFIL_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

`409 — E-mail duplicado`
```json
{
  "status": "erro",
  "mensagem": "Email já cadastrado",
  "codigoErro": "EMAIL_DUPLICADO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

---

## 3. Implementação no Postman

**Coleção:** `Baluarte-N2AT1.postman_collection.json` (pasta **4. Gestão de Usuários**) · **Ambiente:** `Baluarte-local.postman_environment.json`. Usa `Authorization: Bearer {{token}}` (capturado no login).

**URL**
```
POST http://localhost:8080/api/users
```

**Configuração padrão da requisição**

| Seção | Valor |
|---|---|
| Headers | `Content-Type: application/json` |
| Autenticação | `Bearer {{token}}` |

### Caso de Teste 01 — R1..R4 = S usuário válido
**Body (Request)**
```json
{"nome":"Maria Souza","email":"maria@empresa.com","perfil":"Analista"}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Perfil retornado", function () {
    pm.expect(pm.response.json().dados.perfil).to.eql("Analista");
});
```

### Caso de Teste 02 — R1 = N nome vazio
**Body (Request)**
```json
{"nome":"","email":"maria@empresa.com","perfil":"Analista"}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Código de erro NOME_OBRIGATORIO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("NOME_OBRIGATORIO");
});
```

### Caso de Teste 03 — R2 = N e-mail inválido
**Body (Request)**
```json
{"nome":"Maria","email":"maria-empresa.com","perfil":"Analista"}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Código de erro EMAIL_INVALIDO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("EMAIL_INVALIDO");
});
```

### Caso de Teste 04 — R3 = N perfil inválido
**Body (Request)**
```json
{"nome":"Maria","email":"maria@empresa.com","perfil":"Root"}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Código de erro PERFIL_INVALIDO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("PERFIL_INVALIDO");
});
```

### Caso de Teste 05 — R4 = N e-mail duplicado
**Body (Request)**
```json
{"nome":"Maria","email":"analista@empresa.com","perfil":"Analista"}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});
pm.test("Código de erro EMAIL_DUPLICADO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("EMAIL_DUPLICADO");
});
```

**Execução:** com o stub no ar, *Run collection* no Postman ou via CLI:
```
newman run Baluarte-N2AT1.postman_collection.json -e Baluarte-local.postman_environment.json
```

---

## 4. Resultados

**Endpoint testado:** `POST /api/users`

### Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman / Newman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 18/06/2026 |

### Casos de Teste e Evidências

**CT01 — R1..R4 = S usuário válido**
Resultado esperado: 201 — Usuário cadastrado com sucesso
Resultado obtido: 201 — Usuário cadastrado com sucesso
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-U1](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-U1.png)

```json
{
  "status": "sucesso",
  "mensagem": "Usuário cadastrado com sucesso",
  "dados": {
    "idUsuario": "u-p2mfbn",
    "nome": "Maria Souza",
    "email": "maria@empresa.com",
    "perfil": "Analista"
  }
}
```

**CT02 — R1 = N nome vazio**
Resultado esperado: 400 — Nome é obrigatório
Resultado obtido: 400 — Nome é obrigatório
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-U2](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-U2.png)

```json
{
  "status": "erro",
  "mensagem": "Nome é obrigatório",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

**CT03 — R2 = N e-mail inválido**
Resultado esperado: 400 — Email inválido
Resultado obtido: 400 — Email inválido
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-U3](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-U3.png)

```json
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

**CT04 — R3 = N perfil inválido**
Resultado esperado: 400 — Perfil inválido
Resultado obtido: 400 — Perfil inválido
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-U4](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-U4.png)

```json
{
  "status": "erro",
  "mensagem": "Perfil inválido",
  "codigoErro": "PERFIL_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

**CT05 — R4 = N e-mail duplicado**
Resultado esperado: 409 — Email já cadastrado
Resultado obtido: 409 — Email já cadastrado
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-U5](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-U5.png)

```json
{
  "status": "erro",
  "mensagem": "Email já cadastrado",
  "codigoErro": "EMAIL_DUPLICADO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

### Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

**Conclusão:** cada combinação da tabela de decisão produz a ação correta: com todas as regras satisfeitas o usuário é criado; a violação isolada de qualquer regra (nome, e-mail, perfil, unicidade) bloqueia a criação com a mensagem específica.
