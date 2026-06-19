**Teste de API #1 — Autenticação (`POST /api/login`)** · Técnica: **Partição de Equivalência**

Este é um dos dois testes de API entregues por **Leonardo Rodrigues** na N2 AT1. Segue o template de [\[10\] MODELO DE CASO DE TESTE](https://github.com/Leonardolraf/Baluarte/wiki/%5B10%5D-MODELO-DE-CASO-DE-TESTE) e detalha o caso CT-01 da [\[11\] MODELAGEM](https://github.com/Leonardolraf/Baluarte/wiki/%5B11%5D-MODELAGEM) no nível de execução de API. A página tem as 4 seções pedidas: **Modelagem**, **Documentação do endpoint**, **Implementação no Postman** e **Resultados**.

> **Pré-requisito para reproduzir:** subir o stub local da API (`node server.js`, em `Teste de Software/N2-AT1-Testes-API/stub-api/`) — ele responde em `http://localhost:8080`. O stub existe porque o backend do Baluarte ainda não foi implementado; ele reproduz fielmente o contrato de `/api/login` para permitir a execução real dos testes.

---

## 1. Modelagem (Partição de Equivalência)

**Endpoint:** `POST /api/login`
**Técnica:** Partição de Equivalência — as entradas (e-mail e senha) são divididas em classes válidas e inválidas; testa-se um representante de cada classe. Atende ao requisito **R1 — Autenticação com controle de sessão (JWT)**.

### Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Credenciais válidas | E-mail cadastrado + senha correta | 200 — Autenticado com sucesso |
| P2 | E-mail mal formatado | E-mail sem `@` | 400 — Formato de e-mail inválido |
| P3 | E-mail não cadastrado | Formato válido, usuário inexistente | 401 — E-mail ou senha inválidos |
| P4 | E-mail ausente | Campo e-mail vazio | 400 — E-mail é obrigatório |
| P5 | Senha incorreta | Usuário existe, senha errada | 401 — E-mail ou senha inválidos |
| P6 | Senha ausente | Campo senha vazio | 400 — Senha é obrigatória |

### Casos de teste

**CT01 — Partição P1: Credenciais válidas**
```json
{
  "email": "analista@empresa.com",
  "senha": "Senha@123"
}
```
Resultado esperado
```
200 — Autenticado com sucesso (retorna token e perfil)
```

**CT02 — Partição P2: E-mail mal formatado**
```json
{
  "email": "analista-empresa.com",
  "senha": "Senha@123"
}
```
Resultado esperado
```
400 — Formato de e-mail inválido
```

**CT03 — Partição P3: E-mail não cadastrado**
```json
{
  "email": "naoexiste@empresa.com",
  "senha": "Senha@123"
}
```
Resultado esperado
```
401 — E-mail ou senha inválidos
```

**CT04 — Partição P4: E-mail ausente**
```json
{
  "email": "",
  "senha": "Senha@123"
}
```
Resultado esperado
```
400 — E-mail é obrigatório
```

**CT05 — Partição P5: Senha incorreta**
```json
{
  "email": "analista@empresa.com",
  "senha": "SenhaErrada"
}
```
Resultado esperado
```
401 — E-mail ou senha inválidos
```

**CT06 — Partição P6: Senha ausente**
```json
{
  "email": "analista@empresa.com",
  "senha": ""
}
```
Resultado esperado
```
400 — Senha é obrigatória
```

---

## 2. Documentação do Endpoint

**Endpoint**
```
POST /api/login
```

**Descrição**

Autentica um usuário a partir de e-mail e senha. Em caso de sucesso, retorna um token de sessão e o perfil do usuário; caso contrário, retorna o erro correspondente.

**Requisição — Headers**

| Key | Value |
|---|---|
| Content-Type | application/json |

**Requisição — Body**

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

`400 — E-mail mal formatado`
```json
{
  "status": "erro",
  "mensagem": "Formato de e-mail inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-18T02:41:52Z"
}
```

`400 — E-mail obrigatório`
```json
{
  "status": "erro",
  "mensagem": "E-mail é obrigatório",
  "codigoErro": "EMAIL_OBRIGATORIO",
  "timestamp": "2026-06-18T02:41:52Z"
}
```

`400 — Senha obrigatória`
```json
{
  "status": "erro",
  "mensagem": "Senha é obrigatória",
  "codigoErro": "SENHA_OBRIGATORIA",
  "timestamp": "2026-06-18T02:41:52Z"
}
```

`401 — Credenciais inválidas`
```json
{
  "status": "erro",
  "mensagem": "E-mail ou senha inválidos",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-06-18T02:41:52Z"
}
```
> A mesma resposta `401` é usada para e-mail não cadastrado e senha incorreta, para não revelar qual dos dois falhou.

---

## 3. Implementação no Postman

**Coleção:** `Baluarte-N2AT1.postman_collection.json` · **Ambiente:** `Baluarte-local.postman_environment.json` (variável `baseUrl = http://localhost:8080`). Importe os dois no Postman (ou rode via `newman`).

**URL**
```
POST http://localhost:8080/api/login
```

**Configuração padrão da requisição**

| Seção | Valor |
|---|---|
| Headers | `Content-Type: application/json` |
| Autenticação | Não aplicável (o login é quem gera o token) |

Cada caso de teste é uma requisição com o seu **Body (Request)** e um script em **Tests** (aba *Tests* do Postman) que valida status e corpo.

### Caso de Teste 01 — Credenciais válidas
**Body (Request)**
```json
{ "email": "analista@empresa.com", "senha": "Senha@123" }
```
**Testes (Postman - Tests)**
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

### Caso de Teste 02 — E-mail mal formatado
**Body (Request)**
```json
{ "email": "analista-empresa.com", "senha": "Senha@123" }
```
**Testes (Postman - Tests)**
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

### Caso de Teste 03 — E-mail não cadastrado
**Body (Request)**
```json
{ "email": "naoexiste@empresa.com", "senha": "Senha@123" }
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Credenciais inválidas", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("CREDENCIAIS_INVALIDAS");
});
```

### Caso de Teste 04 — E-mail ausente
**Body (Request)**
```json
{ "email": "", "senha": "Senha@123" }
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("E-mail é obrigatório", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("EMAIL_OBRIGATORIO");
});
```

### Caso de Teste 05 — Senha incorreta
**Body (Request)**
```json
{ "email": "analista@empresa.com", "senha": "SenhaErrada" }
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Credenciais inválidas", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("CREDENCIAIS_INVALIDAS");
});
```

### Caso de Teste 06 — Senha ausente
**Body (Request)**
```json
{ "email": "analista@empresa.com", "senha": "" }
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Senha é obrigatória", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("SENHA_OBRIGATORIA");
});
```

**Execução:** com o stub no ar, no Postman use *Run collection* (pasta **1. Login**) ou, via CLI:
```
newman run Baluarte-N2AT1.postman_collection.json -e Baluarte-local.postman_environment.json
```

---

## 4. Resultados

**Endpoint testado:** `POST /api/login`

### Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman / Newman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 18/06/2026 |

### Casos de Teste e Evidências

**CT01 — Credenciais válidas**
Resultado esperado: 200 — Autenticado com sucesso
Resultado obtido: 200 — Autenticado com sucesso
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-L1](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-L1.png)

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

**CT02 — E-mail mal formatado**
Resultado esperado: 400 — Formato de e-mail inválido
Resultado obtido: 400 — Formato de e-mail inválido
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-L2](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-L2.png)

```json
{
  "status": "erro",
  "mensagem": "Formato de e-mail inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-18T02:41:52Z"
}
```

**CT03 — E-mail não cadastrado**
Resultado esperado: 401 — E-mail ou senha inválidos
Resultado obtido: 401 — E-mail ou senha inválidos
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-L3](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-L3.png)

```json
{
  "status": "erro",
  "mensagem": "E-mail ou senha inválidos",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-06-18T02:41:52Z"
}
```

**CT04 — E-mail ausente**
Resultado esperado: 400 — E-mail é obrigatório
Resultado obtido: 400 — E-mail é obrigatório
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-L4](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-L4.png)

```json
{
  "status": "erro",
  "mensagem": "E-mail é obrigatório",
  "codigoErro": "EMAIL_OBRIGATORIO",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

**CT05 — Senha incorreta**
Resultado esperado: 401 — E-mail ou senha inválidos
Resultado obtido: 401 — E-mail ou senha inválidos
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-L5](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-L5.png)

```json
{
  "status": "erro",
  "mensagem": "E-mail ou senha inválidos",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

**CT06 — Senha ausente**
Resultado esperado: 400 — Senha é obrigatória
Resultado obtido: 400 — Senha é obrigatória
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-L6](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-L6.png)

```json
{
  "status": "erro",
  "mensagem": "Senha é obrigatória",
  "codigoErro": "SENHA_OBRIGATORIA",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

### Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 6 | 6 | 0 |

**Conclusão:** todas as 6 partições de equivalência se comportaram conforme o esperado, sem divergência entre o resultado esperado e o obtido. A partição válida (P1) autentica e devolve token + perfil; as 5 partições inválidas são rejeitadas com o código de erro específico, sem conceder acesso.
