**Teste de API — Campanhas de Phishing (`POST /api/campaigns`)** · Autor: **André Ribamar Martins da Silva** · Técnica: **Partição de Equivalência**

Teste de API entregue por **André Ribamar Martins da Silva** na N2 AT1. Valida a criação de campanhas de phishing, cuja regra central é só aceitar destinatários internos. Tem as 4 seções: **Modelagem**, **Documentação do endpoint**, **Implementação no Postman** e **Resultados**.

> **Pré-requisito para reproduzir:** subir o stub local da API (`node server.js` em `Teste de Software/N2-AT1-Testes-API/stub-api/`) — responde em `http://localhost:8080`. O stub reproduz o contrato de `/api/campaigns` para permitir a execução real dos testes (o backend do Baluarte ainda não foi implementado).

---

## 1. Modelagem (Partição de Equivalência)

**Endpoint:** `POST /api/campaigns`
**Técnica:** Partição de Equivalência — o destinatário e os campos obrigatórios são divididos em classes válidas e inválidas.
**Objetivo:** garantir que campanhas só sejam criadas para destinatários internos, com nome e template válidos.

> Domínio interno: `@empresa.com`. Templates válidos: urgencia, autoridade, curiosidade.

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| CE1 | Destinatário interno | Nome ok + `@empresa.com` + template | 201 — Campanha criada |
| CE2 | Destinatário externo | gmail/hotmail etc. | 422 — Destinatário não autorizado |
| CE3 | Formato inválido | E-mail mal formado | 400 — Formato de e-mail inválido |
| CE4 | Template ausente | Sem template selecionado | 400 — Template é obrigatório |
| CE5 | Nome ausente | Nome da campanha vazio | 400 — Nome da campanha é obrigatório |

### Casos de teste

**CT01 — CE1 destinatário interno**
```json
{
  "nome": "Phishing Q2",
  "destinatario": "colaborador@empresa.com",
  "template": "urgencia"
}
```
Resultado esperado
```
201 — Campanha criada com sucesso
```

**CT02 — CE2 destinatário externo**
```json
{
  "nome": "Phishing Q2",
  "destinatario": "colaborador@gmail.com",
  "template": "urgencia"
}
```
Resultado esperado
```
422 — Destinatário não autorizado
```

**CT03 — CE3 formato inválido**
```json
{
  "nome": "Phishing Q2",
  "destinatario": "emailinvalido",
  "template": "urgencia"
}
```
Resultado esperado
```
400 — Formato de e-mail inválido
```

**CT04 — CE4 template ausente**
```json
{
  "nome": "Phishing Q2",
  "destinatario": "colaborador@empresa.com",
  "template": ""
}
```
Resultado esperado
```
400 — Template é obrigatório
```

**CT05 — CE5 nome vazio**
```json
{
  "nome": "",
  "destinatario": "colaborador@empresa.com",
  "template": "urgencia"
}
```
Resultado esperado
```
400 — Nome da campanha é obrigatório
```

---

## 2. Documentação do Endpoint

**Endpoint**
```
POST /api/campaigns
```

**Descrição**

Cria uma campanha de phishing simulado. Rota **autenticada** (Bearer token); só aceita destinatários internos (`@empresa.com`).

**Requisição — Headers**

| Key | Value |
|---|---|
| Content-Type | application/json |
| Authorization | Bearer &lt;token&gt; |

**Requisição — Body**

```json
{
  "nome": "string",
  "destinatario": "string",
  "template": "string (urgencia | autoridade | curiosidade)"
}
```

**Respostas**

`201 — Campanha criada`
```json
{
  "status": "sucesso",
  "mensagem": "Campanha criada com sucesso",
  "dados": {
    "idCampanha": "camp-lup86x",
    "nome": "Phishing Q2",
    "destinatario": "colaborador@empresa.com",
    "template": "urgencia",
    "status": "AGENDADA"
  }
}
```

`422 — Destinatário externo`
```json
{
  "status": "erro",
  "mensagem": "Destinatário não autorizado: apenas e-mails internos",
  "codigoErro": "DESTINATARIO_EXTERNO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

`400 — Formato inválido`
```json
{
  "status": "erro",
  "mensagem": "Formato de e-mail inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

`400 — Template obrigatório`
```json
{
  "status": "erro",
  "mensagem": "Template é obrigatório",
  "codigoErro": "TEMPLATE_OBRIGATORIO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

`400 — Nome obrigatório`
```json
{
  "status": "erro",
  "mensagem": "Nome da campanha é obrigatório",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

---

## 3. Implementação no Postman

**Coleção:** `Baluarte-N2AT1.postman_collection.json` (pasta **5. Campanhas de Phishing**) · **Ambiente:** `Baluarte-local.postman_environment.json`. Usa `Authorization: Bearer {{token}}` (capturado no login).

**URL**
```
POST http://localhost:8080/api/campaigns
```

**Configuração padrão da requisição**

| Seção | Valor |
|---|---|
| Headers | `Content-Type: application/json` |
| Autenticação | `Bearer {{token}}` |

### Caso de Teste 01 — CE1 destinatário interno
**Body (Request)**
```json
{"nome":"Phishing Q2","destinatario":"colaborador@empresa.com","template":"urgencia"}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Campanha agendada", function () {
    pm.expect(pm.response.json().dados.status).to.eql("AGENDADA");
});
```

### Caso de Teste 02 — CE2 destinatário externo
**Body (Request)**
```json
{"nome":"Phishing Q2","destinatario":"colaborador@gmail.com","template":"urgencia"}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
pm.test("Código de erro DESTINATARIO_EXTERNO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("DESTINATARIO_EXTERNO");
});
```

### Caso de Teste 03 — CE3 formato inválido
**Body (Request)**
```json
{"nome":"Phishing Q2","destinatario":"emailinvalido","template":"urgencia"}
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

### Caso de Teste 04 — CE4 template ausente
**Body (Request)**
```json
{"nome":"Phishing Q2","destinatario":"colaborador@empresa.com","template":""}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Código de erro TEMPLATE_OBRIGATORIO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("TEMPLATE_OBRIGATORIO");
});
```

### Caso de Teste 05 — CE5 nome vazio
**Body (Request)**
```json
{"nome":"","destinatario":"colaborador@empresa.com","template":"urgencia"}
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

**Execução:** com o stub no ar, *Run collection* no Postman ou via CLI:
```
newman run Baluarte-N2AT1.postman_collection.json -e Baluarte-local.postman_environment.json
```

---

## 4. Resultados

**Endpoint testado:** `POST /api/campaigns`

### Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman / Newman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 18/06/2026 |

### Casos de Teste e Evidências

**CT01 — CE1 destinatário interno**
Resultado esperado: 201 — Campanha criada com sucesso
Resultado obtido: 201 — Campanha criada com sucesso
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-C1](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-C1.png)

```json
{
  "status": "sucesso",
  "mensagem": "Campanha criada com sucesso",
  "dados": {
    "idCampanha": "camp-lup86x",
    "nome": "Phishing Q2",
    "destinatario": "colaborador@empresa.com",
    "template": "urgencia",
    "status": "AGENDADA"
  }
}
```

**CT02 — CE2 destinatário externo**
Resultado esperado: 422 — Destinatário não autorizado
Resultado obtido: 422 — Destinatário não autorizado
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-C2](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-C2.png)

```json
{
  "status": "erro",
  "mensagem": "Destinatário não autorizado: apenas e-mails internos",
  "codigoErro": "DESTINATARIO_EXTERNO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

**CT03 — CE3 formato inválido**
Resultado esperado: 400 — Formato de e-mail inválido
Resultado obtido: 400 — Formato de e-mail inválido
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-C3](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-C3.png)

```json
{
  "status": "erro",
  "mensagem": "Formato de e-mail inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

**CT04 — CE4 template ausente**
Resultado esperado: 400 — Template é obrigatório
Resultado obtido: 400 — Template é obrigatório
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-C4](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-C4.png)

```json
{
  "status": "erro",
  "mensagem": "Template é obrigatório",
  "codigoErro": "TEMPLATE_OBRIGATORIO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

**CT05 — CE5 nome vazio**
Resultado esperado: 400 — Nome da campanha é obrigatório
Resultado obtido: 400 — Nome da campanha é obrigatório
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-C5](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-C5.png)

```json
{
  "status": "erro",
  "mensagem": "Nome da campanha é obrigatório",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

### Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

**Conclusão:** apenas a classe válida (CE1, destinatário interno) cria a campanha; destinatário externo (422), formato inválido (400), template ausente (400) e nome ausente (400) são corretamente bloqueados.
