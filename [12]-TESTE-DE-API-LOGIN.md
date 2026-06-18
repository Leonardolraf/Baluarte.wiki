**Teste de API #1 — Autenticação (`POST /api/login`)** · Técnica: **Partição de Equivalência**

Este é um dos dois testes de API entregues por **Leonardo Rodrigues** na N2 AT1. Segue o template de [\[10\] MODELO DE CASO DE TESTE](https://github.com/Leonardolraf/Baluarte/wiki/%5B10%5D-MODELO-DE-CASO-DE-TESTE) e detalha o caso CT-01 da [\[11\] MODELAGEM](https://github.com/Leonardolraf/Baluarte/wiki/%5B11%5D-MODELAGEM) no nível de execução de API. A página tem as 4 seções pedidas: **Modelagem**, **Documentação do endpoint**, **Implementação no Postman** e **Resultados**.

> **Pré-requisito para reproduzir:** subir o stub local da API (`node server.js`, em `Teste de Software/N2-AT1-Testes-API/stub-api/`) — ele responde em `http://localhost:8080`. O stub existe porque o backend do Baluarte ainda não foi implementado; ele reproduz fielmente o contrato de `/api/login` para permitir a execução real dos testes.

---

## 1. Modelagem (Partição de Equivalência)

**Endpoint sob teste:** `POST /api/login`
**Técnica:** Partição de Equivalência — as entradas (e-mail e senha) são divididas em classes válidas e inválidas; testa-se um representante de cada classe.
**Objetivo:** validar a autenticação e o tratamento de credenciais conforme o requisito **R1 — Autenticação com controle de sessão (JWT)**.

### Classes de Equivalência

| Classe | E-mail | Senha | Tipo |
|---|---|---|---|
| CE1 | Formato válido + cadastrado | Correta | **Válida** |
| CE2 | Formato inválido (sem `@`) | Qualquer | Inválida |
| CE3 | Formato válido + não cadastrado | Qualquer | Inválida |
| CE4 | Vazio | Qualquer | Inválida |
| CE5 | Formato válido + cadastrado | Incorreta | Inválida |
| CE6 | Formato válido + cadastrado | Vazia | Inválida |

### Casos de Teste

| ID | Classe | Entrada (email / senha) | Resultado Esperado | Tipo |
|---|---|---|---|---|
| CT-L1 | CE1 | `analista@empresa.com` / `Senha@123` | HTTP 200, `status: sucesso`, token e perfil retornados | Válido |
| CT-L2 | CE2 | `analista-empresa.com` / `Senha@123` | HTTP 400, `EMAIL_INVALIDO` | Inválido |
| CT-L3 | CE3 | `naoexiste@empresa.com` / `Senha@123` | HTTP 401, `CREDENCIAIS_INVALIDAS` | Inválido |
| CT-L4 | CE4 | `` (vazio) / `Senha@123` | HTTP 400, `EMAIL_OBRIGATORIO` | Inválido |
| CT-L5 | CE5 | `analista@empresa.com` / `SenhaErrada` | HTTP 401, `CREDENCIAIS_INVALIDAS` | Inválido |
| CT-L6 | CE6 | `analista@empresa.com` / `` (vazia) | HTTP 400, `SENHA_OBRIGATORIA` | Inválido |

**Critério de aprovação:** CE1 autentica com sucesso (token + perfil); todas as classes inválidas retornam erro com o código correspondente, **sem** autenticar.

---

## 2. Documentação do Endpoint

**Método e rota**

```
POST /api/login
```

**Headers**

| Key | Value |
|---|---|
| Content-Type | application/json |

**Body (Request)**

```json
{
  "email": "string",
  "senha": "string"
}
```

**Respostas**

`200 — Autenticado com sucesso`
```json
{
  "status": "sucesso",
  "mensagem": "Autenticado com sucesso",
  "dados": {
    "token": "stub-token-analista-001",
    "idUsuario": "u-001",
    "email": "analista@empresa.com",
    "perfil": "Analista"
  }
}
```

`400 — E-mail/senha ausente ou e-mail mal formatado`
```json
{
  "status": "erro",
  "mensagem": "Formato de e-mail inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-18T02:41:52Z"
}
```
> Códigos `400` possíveis: `EMAIL_OBRIGATORIO`, `SENHA_OBRIGATORIA`, `EMAIL_INVALIDO`.

`401 — Credenciais inválidas`
```json
{
  "status": "erro",
  "mensagem": "E-mail ou senha inválidos",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-06-18T02:41:52Z"
}
```
> A mesma resposta é usada para e-mail não cadastrado e senha incorreta, para não revelar qual dos dois falhou.

---

## 3. Implementação no Postman

**Coleção:** `Baluarte-N2AT1.postman_collection.json` · **Ambiente:** `Baluarte-local.postman_environment.json` (variável `baseUrl = http://localhost:8080`). Importe os dois no Postman (ou rode via `newman`).

**Configuração padrão da requisição**

`POST {{baseUrl}}/api/login`

| Seção | Valor |
|---|---|
| Headers | `Content-Type: application/json` |
| Autenticação | Não aplicável (o login é quem gera o token) |

Cada caso de teste é uma requisição com o seu **Body (Request)** e um script em **Tests** (aba *Tests* do Postman) que valida status e corpo.

### CT-L1 — CE1 credenciais válidas
**Body (Request)**
```json
{ "email": "analista@empresa.com", "senha": "Senha@123" }
```
**Tests (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Retorna token e perfil do usuário", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
    pm.expect(json.dados).to.have.property("token");
    pm.expect(json.dados.perfil).to.eql("Analista");
});
// Captura o token para reutilizar no Teste de API #2 (Varredura)
var dados = pm.response.json().dados;
if (dados && dados.token) { pm.collectionVariables.set("token", dados.token); }
```

### CT-L2 — CE2 e-mail com formato inválido
**Body (Request)**
```json
{ "email": "analista-empresa.com", "senha": "Senha@123" }
```
**Tests (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de formato de e-mail inválido", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("EMAIL_INVALIDO");
    pm.expect(json.mensagem).to.eql("Formato de e-mail inválido");
});
```

### CT-L3 — CE3 e-mail não cadastrado
**Body (Request)**
```json
{ "email": "naoexiste@empresa.com", "senha": "Senha@123" }
```
**Tests (Postman - Tests)**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Credenciais inválidas", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("CREDENCIAIS_INVALIDAS");
});
```

### CT-L4 — CE4 e-mail vazio
**Body (Request)**
```json
{ "email": "", "senha": "Senha@123" }
```
**Tests (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("E-mail é obrigatório", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("EMAIL_OBRIGATORIO");
});
```

### CT-L5 — CE5 senha incorreta
**Body (Request)**
```json
{ "email": "analista@empresa.com", "senha": "SenhaErrada" }
```
**Tests (Postman - Tests)**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Credenciais inválidas", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("CREDENCIAIS_INVALIDAS");
});
```

### CT-L6 — CE6 senha vazia
**Body (Request)**
```json
{ "email": "analista@empresa.com", "senha": "" }
```
**Tests (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Senha é obrigatória", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("SENHA_OBRIGATORIA");
});
```

**Como executar:** com o stub no ar, no Postman use *Run collection* (pasta **1. Login**) ou, via CLI:
```
newman run Baluarte-N2AT1.postman_collection.json -e Baluarte-local.postman_environment.json
```

---

## 4. Resultados

Execução real da coleção contra `http://localhost:8080` (Newman). **6 requisições · 12 asserções · 0 falhas.**

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT-L1 | 200 — autenticado | 200 — autenticado | ✅ Aprovado |
| CT-L2 | 400 — `EMAIL_INVALIDO` | 400 — `EMAIL_INVALIDO` | ✅ Aprovado |
| CT-L3 | 401 — `CREDENCIAIS_INVALIDAS` | 401 — `CREDENCIAIS_INVALIDAS` | ✅ Aprovado |
| CT-L4 | 400 — `EMAIL_OBRIGATORIO` | 400 — `EMAIL_OBRIGATORIO` | ✅ Aprovado |
| CT-L5 | 401 — `CREDENCIAIS_INVALIDAS` | 401 — `CREDENCIAIS_INVALIDAS` | ✅ Aprovado |
| CT-L6 | 400 — `SENHA_OBRIGATORIA` | 400 — `SENHA_OBRIGATORIA` | ✅ Aprovado |

### Evidências (Response Body — Postman)

**CT-L1 — 200**
```json
{
  "status": "sucesso",
  "mensagem": "Autenticado com sucesso",
  "dados": {
    "token": "stub-token-analista-001",
    "idUsuario": "u-001",
    "email": "analista@empresa.com",
    "perfil": "Analista"
  }
}
```

**CT-L2 — 400**
```json
{
  "status": "erro",
  "mensagem": "Formato de e-mail inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-18T02:41:52Z"
}
```

**CT-L3 — 401**
```json
{
  "status": "erro",
  "mensagem": "E-mail ou senha inválidos",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-06-18T02:41:52Z"
}
```

**CT-L4 — 400**
```json
{
  "status": "erro",
  "mensagem": "E-mail é obrigatório",
  "codigoErro": "EMAIL_OBRIGATORIO",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

**CT-L5 — 401**
```json
{
  "status": "erro",
  "mensagem": "E-mail ou senha inválidos",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

**CT-L6 — 400**
```json
{
  "status": "erro",
  "mensagem": "Senha é obrigatória",
  "codigoErro": "SENHA_OBRIGATORIA",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

**Conclusão:** todas as 6 classes de equivalência se comportaram conforme o esperado. A classe válida (CE1) autentica e devolve token + perfil; as 5 classes inválidas são rejeitadas com o código de erro específico, sem conceder acesso.
