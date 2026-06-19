**Teste de API — Gestão de Ativos (`POST /api/assets`)** · Autor: **Edson Marcelino** · Técnica: **Partição de Equivalência**

Teste de API entregue por **Edson Marcelino** na N2 AT1. Valida o cadastro de ativos a serem monitorados. Tem as 4 seções: **Modelagem**, **Documentação do endpoint**, **Implementação no Postman** e **Resultados**.

> **Pré-requisito para reproduzir:** subir o stub local da API (`node server.js` em `Teste de Software/N2-AT1-Testes-API/stub-api/`) — responde em `http://localhost:8080`. O stub reproduz o contrato de `/api/assets` para permitir a execução real dos testes (o backend do Baluarte ainda não foi implementado).

---

## 1. Modelagem (Partição de Equivalência)

**Endpoint:** `POST /api/assets`
**Técnica:** Partição de Equivalência — os campos do ativo (nome, tipo e host) são divididos em classes válidas e inválidas, testando um representante de cada.
**Objetivo:** garantir que só ativos com dados válidos e host único sejam cadastrados.

> Dados de apoio no stub: já existe um ativo com host `192.168.0.10`. Tipos válidos: Servidor, Aplicacao, Rede, Banco de Dados.

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Dados válidos | Nome + tipo válido + host novo | 201 — Ativo cadastrado |
| P2 | Nome ausente | Campo nome vazio | 400 — Nome do ativo é obrigatório |
| P3 | Tipo inválido | Tipo fora da lista permitida | 400 — Tipo de ativo inválido |
| P4 | Host inválido | IP/hostname mal formado | 400 — Host inválido |
| P5 | Host duplicado | Host já cadastrado | 409 — Ativo já cadastrado |

### Casos de teste

**CT01 — P1 ativo válido**
```json
{
  "nome": "API Gateway",
  "tipo": "Aplicacao",
  "host": "10.0.0.5"
}
```
Resultado esperado
```
201 — Ativo cadastrado com sucesso
```

**CT02 — P2 nome vazio**
```json
{
  "nome": "",
  "tipo": "Servidor",
  "host": "10.0.0.6"
}
```
Resultado esperado
```
400 — Nome do ativo é obrigatório
```

**CT03 — P3 tipo inválido**
```json
{
  "nome": "Roteador",
  "tipo": "Foo",
  "host": "10.0.0.7"
}
```
Resultado esperado
```
400 — Tipo de ativo inválido
```

**CT04 — P4 host inválido**
```json
{
  "nome": "Roteador",
  "tipo": "Rede",
  "host": "999.1.1.1"
}
```
Resultado esperado
```
400 — Host inválido
```

**CT05 — P5 host duplicado**
```json
{
  "nome": "Duplicado",
  "tipo": "Servidor",
  "host": "192.168.0.10"
}
```
Resultado esperado
```
409 — Ativo já cadastrado
```

---

## 2. Documentação do Endpoint

**Endpoint**
```
POST /api/assets
```

**Descrição**

Cadastra um novo ativo (host) a ser monitorado pela plataforma. Rota **autenticada** (Bearer token).

**Requisição — Headers**

| Key | Value |
|---|---|
| Content-Type | application/json |
| Authorization | Bearer &lt;token&gt; |

**Requisição — Body**

```json
{
  "nome": "string",
  "tipo": "string (Servidor | Aplicacao | Rede | Banco de Dados)",
  "host": "string (IP ou hostname)"
}
```

**Respostas**

`201 — Ativo cadastrado`
```json
{
  "status": "sucesso",
  "mensagem": "Ativo cadastrado com sucesso",
  "dados": {
    "id": "ativo-35kmba",
    "nome": "API Gateway",
    "tipo": "Aplicacao",
    "host": "10.0.0.5",
    "status": "Ativo"
  }
}
```

`400 — Nome obrigatório`
```json
{
  "status": "erro",
  "mensagem": "Nome do ativo é obrigatório",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

`400 — Tipo inválido`
```json
{
  "status": "erro",
  "mensagem": "Tipo de ativo inválido",
  "codigoErro": "TIPO_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

`400 — Host inválido`
```json
{
  "status": "erro",
  "mensagem": "Host inválido",
  "codigoErro": "HOST_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

`409 — Ativo duplicado`
```json
{
  "status": "erro",
  "mensagem": "Ativo já cadastrado",
  "codigoErro": "ATIVO_DUPLICADO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

---

## 3. Implementação no Postman

**Coleção:** `Baluarte-N2AT1.postman_collection.json` (pasta **3. Gestão de Ativos**) · **Ambiente:** `Baluarte-local.postman_environment.json`. Usa `Authorization: Bearer {{token}}` (capturado no login). Rode a coleção inteira ou a CT-L1 antes.

**URL**
```
POST http://localhost:8080/api/assets
```

**Configuração padrão da requisição**

| Seção | Valor |
|---|---|
| Headers | `Content-Type: application/json` |
| Autenticação | `Bearer {{token}}` |

### Caso de Teste 01 — P1 ativo válido
**Body (Request)**
```json
{"nome":"API Gateway","tipo":"Aplicacao","host":"10.0.0.5"}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Ativo cadastrado com status Ativo", function () {
    pm.expect(pm.response.json().dados.status).to.eql("Ativo");
});
```

### Caso de Teste 02 — P2 nome vazio
**Body (Request)**
```json
{"nome":"","tipo":"Servidor","host":"10.0.0.6"}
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

### Caso de Teste 03 — P3 tipo inválido
**Body (Request)**
```json
{"nome":"Roteador","tipo":"Foo","host":"10.0.0.7"}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Código de erro TIPO_INVALIDO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("TIPO_INVALIDO");
});
```

### Caso de Teste 04 — P4 host inválido
**Body (Request)**
```json
{"nome":"Roteador","tipo":"Rede","host":"999.1.1.1"}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Código de erro HOST_INVALIDO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("HOST_INVALIDO");
});
```

### Caso de Teste 05 — P5 host duplicado
**Body (Request)**
```json
{"nome":"Duplicado","tipo":"Servidor","host":"192.168.0.10"}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});
pm.test("Código de erro ATIVO_DUPLICADO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("ATIVO_DUPLICADO");
});
```

**Execução:** com o stub no ar, *Run collection* no Postman ou via CLI:
```
newman run Baluarte-N2AT1.postman_collection.json -e Baluarte-local.postman_environment.json
```

---

## 4. Resultados

**Endpoint testado:** `POST /api/assets`

### Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman / Newman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 18/06/2026 |

### Casos de Teste e Evidências

**CT01 — P1 ativo válido**
Resultado esperado: 201 — Ativo cadastrado com sucesso
Resultado obtido: 201 — Ativo cadastrado com sucesso
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-A1](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-A1.png)

```json
{
  "status": "sucesso",
  "mensagem": "Ativo cadastrado com sucesso",
  "dados": {
    "id": "ativo-35kmba",
    "nome": "API Gateway",
    "tipo": "Aplicacao",
    "host": "10.0.0.5",
    "status": "Ativo"
  }
}
```

**CT02 — P2 nome vazio**
Resultado esperado: 400 — Nome do ativo é obrigatório
Resultado obtido: 400 — Nome do ativo é obrigatório
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-A2](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-A2.png)

```json
{
  "status": "erro",
  "mensagem": "Nome do ativo é obrigatório",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

**CT03 — P3 tipo inválido**
Resultado esperado: 400 — Tipo de ativo inválido
Resultado obtido: 400 — Tipo de ativo inválido
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-A3](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-A3.png)

```json
{
  "status": "erro",
  "mensagem": "Tipo de ativo inválido",
  "codigoErro": "TIPO_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

**CT04 — P4 host inválido**
Resultado esperado: 400 — Host inválido
Resultado obtido: 400 — Host inválido
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-A4](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-A4.png)

```json
{
  "status": "erro",
  "mensagem": "Host inválido",
  "codigoErro": "HOST_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

**CT05 — P5 host duplicado**
Resultado esperado: 409 — Ativo já cadastrado
Resultado obtido: 409 — Ativo já cadastrado
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-A5](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-A5.png)

```json
{
  "status": "erro",
  "mensagem": "Ativo já cadastrado",
  "codigoErro": "ATIVO_DUPLICADO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

### Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

**Conclusão:** todas as partições se comportaram conforme o esperado: a partição válida (P1) cadastra o ativo; nome ausente, tipo inválido, host mal formado e host duplicado são rejeitados com o código de erro específico.
