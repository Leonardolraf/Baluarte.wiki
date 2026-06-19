**Teste de API #2 — Disparo de Varredura (`POST /api/scans`)** · Técnica: **Partição de Equivalência**

Segundo teste de API entregue por **Leonardo Rodrigues** na N2 AT1. Segue o template de [\[10\] MODELO DE CASO DE TESTE](https://github.com/Leonardolraf/Baluarte/wiki/%5B10%5D-MODELO-DE-CASO-DE-TESTE) e detalha o caso CT-04 da [\[11\] MODELAGEM](https://github.com/Leonardolraf/Baluarte/wiki/%5B11%5D-MODELAGEM). Diferente do login, este endpoint é **autenticado**: exige o token (Bearer) obtido em [\[12\] TESTE DE API — LOGIN](https://github.com/Leonardolraf/Baluarte/wiki/%5B12%5D-TESTE-DE-API-LOGIN). Tem as 4 seções: **Modelagem**, **Documentação do endpoint**, **Implementação no Postman** e **Resultados**.

> **Pré-requisito para reproduzir:** stub local no ar (`node server.js` → `http://localhost:8080`) e **executar o login (CT01) antes**, pois a coleção captura o token e o injeta nas requisições de varredura.

---

## 1. Modelagem (Partição de Equivalência)

**Endpoint:** `POST /api/scans`
**Técnica:** Partição de Equivalência sobre o identificador do ativo e a presença de autenticação. Atende ao requisito **R4 / Modo de falha F4 (varredura em ativo inativo)** e **R2 (controle de acesso)**.

> Dados de apoio no stub: `ativo-001` (status **Ativo**), `ativo-002` (status **Inativo**).

### Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Ativo com status Ativo | Token válido + `ativoId` de ativo **Ativo** | 201 — Varredura enfileirada |
| P2 | Ativo Inativo | Token válido + `ativoId` de ativo **Inativo** | 422 — Ativo inativo |
| P3 | Ativo inexistente | Token válido + `ativoId` inexistente | 404 — Ativo não encontrado |
| P4 | Requisição sem token | Sem header `Authorization` | 401 — Token não fornecido |
| P5 | `ativoId` ausente | Token válido + corpo sem `ativoId` | 400 — ativoId é obrigatório |

### Casos de teste

**CT01 — Partição P1: Ativo com status Ativo**
`Header: Authorization: Bearer <token>`
```json
{
  "ativoId": "ativo-001"
}
```
Resultado esperado
```
201 — Varredura enfileirada (EM_FILA)
```

**CT02 — Partição P2: Ativo Inativo**
`Header: Authorization: Bearer <token>`
```json
{
  "ativoId": "ativo-002"
}
```
Resultado esperado
```
422 — Varredura não permitida: ativo está inativo
```

**CT03 — Partição P3: Ativo inexistente**
`Header: Authorization: Bearer <token>`
```json
{
  "ativoId": "ativo-999"
}
```
Resultado esperado
```
404 — Ativo não encontrado
```

**CT04 — Partição P4: Requisição sem token**
`(sem header Authorization)`
```json
{
  "ativoId": "ativo-001"
}
```
Resultado esperado
```
401 — Token não fornecido
```

**CT05 — Partição P5: ativoId ausente**
`Header: Authorization: Bearer <token>`
```json
{}
```
Resultado esperado
```
400 — ativoId é obrigatório
```

---

## 2. Documentação do Endpoint

**Endpoint**
```
POST /api/scans
```

**Descrição**

Inicia (enfileira) uma varredura de vulnerabilidades sobre um ativo. Rota **autenticada** (Bearer token); só permite varredura em ativos **existentes** e com status **Ativo**.

**Requisição — Headers**

| Key | Value |
|---|---|
| Content-Type | application/json |
| Authorization | Bearer &lt;token&gt; |

**Requisição — Body**

```json
{
  "ativoId": "string"
}
```

**Respostas**

`201 — Varredura enfileirada`
```json
{
  "status": "sucesso",
  "mensagem": "Varredura enfileirada com sucesso",
  "dados": {
    "scanId": "s-xnv1zv",
    "ativoId": "ativo-001",
    "statusVarredura": "EM_FILA",
    "criadoEm": "2026-06-18T02:41:53Z"
  }
}
```

`422 — Ativo inativo`
```json
{
  "status": "erro",
  "mensagem": "Varredura não permitida: ativo está inativo",
  "codigoErro": "ATIVO_INATIVO",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

`404 — Ativo não encontrado`
```json
{
  "status": "erro",
  "mensagem": "Ativo não encontrado",
  "codigoErro": "ATIVO_NAO_ENCONTRADO",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

`401 — Token não fornecido`
```json
{
  "status": "erro",
  "mensagem": "Token não fornecido",
  "codigoErro": "TOKEN_AUSENTE",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

`400 — ativoId obrigatório`
```json
{
  "status": "erro",
  "mensagem": "ativoId é obrigatório",
  "codigoErro": "ATIVO_OBRIGATORIO",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

---

## 3. Implementação no Postman

**Coleção:** `Baluarte-N2AT1.postman_collection.json` (pasta **2. Varredura**). A varredura usa `Authorization: Bearer {{token}}`, onde `{{token}}` é capturado automaticamente pela CT01 do login — por isso **rode a coleção inteira, na ordem** (Login → Varredura), ou rode a CT01 antes.

**URL**
```
POST http://localhost:8080/api/scans
```

**Configuração padrão da requisição**

| Seção | Valor |
|---|---|
| Headers | `Content-Type: application/json` |
| Autenticação | `Bearer {{token}}` (exceto CT04, que testa a ausência de token) |

### Caso de Teste 01 — Ativo com status Ativo
**Body (Request)**
```json
{ "ativoId": "ativo-001" }
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Varredura enfileirada (EM_FILA)", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
    pm.expect(json.dados.statusVarredura).to.eql("EM_FILA");
});
```

### Caso de Teste 02 — Ativo Inativo
**Body (Request)**
```json
{ "ativoId": "ativo-002" }
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
pm.test("Ativo inativo bloqueia a varredura", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("ATIVO_INATIVO");
});
```

### Caso de Teste 03 — Ativo inexistente
**Body (Request)**
```json
{ "ativoId": "ativo-999" }
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
pm.test("Ativo não encontrado", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("ATIVO_NAO_ENCONTRADO");
});
```

### Caso de Teste 04 — Requisição sem token
> Nesta requisição o header `Authorization` é **removido** de propósito.

**Body (Request)**
```json
{ "ativoId": "ativo-001" }
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Token não fornecido", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("TOKEN_AUSENTE");
});
```

### Caso de Teste 05 — ativoId ausente
**Body (Request)**
```json
{}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("ativoId é obrigatório", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("ATIVO_OBRIGATORIO");
});
```

**Execução:** com o stub no ar, no Postman use *Run collection* (coleção inteira, para o token fluir do login) ou, via CLI:
```
newman run Baluarte-N2AT1.postman_collection.json -e Baluarte-local.postman_environment.json
```

---

## 4. Resultados

**Endpoint testado:** `POST /api/scans`

### Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman / Newman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 18/06/2026 |

### Casos de Teste e Evidências

**CT01 — Ativo com status Ativo**
Resultado esperado: 201 — Varredura enfileirada
Resultado obtido: 201 — Varredura enfileirada
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-S1](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-S1.png)

```json
{
  "status": "sucesso",
  "mensagem": "Varredura enfileirada com sucesso",
  "dados": {
    "scanId": "s-xnv1zv",
    "ativoId": "ativo-001",
    "statusVarredura": "EM_FILA",
    "criadoEm": "2026-06-18T02:41:53Z"
  }
}
```

**CT02 — Ativo Inativo**
Resultado esperado: 422 — Ativo inativo
Resultado obtido: 422 — Ativo inativo
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-S2](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-S2.png)

```json
{
  "status": "erro",
  "mensagem": "Varredura não permitida: ativo está inativo",
  "codigoErro": "ATIVO_INATIVO",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

**CT03 — Ativo inexistente**
Resultado esperado: 404 — Ativo não encontrado
Resultado obtido: 404 — Ativo não encontrado
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-S3](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-S3.png)

```json
{
  "status": "erro",
  "mensagem": "Ativo não encontrado",
  "codigoErro": "ATIVO_NAO_ENCONTRADO",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

**CT04 — Requisição sem token**
Resultado esperado: 401 — Token não fornecido
Resultado obtido: 401 — Token não fornecido
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-S4](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-S4.png)

```json
{
  "status": "erro",
  "mensagem": "Token não fornecido",
  "codigoErro": "TOKEN_AUSENTE",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

**CT05 — ativoId ausente**
Resultado esperado: 400 — ativoId é obrigatório
Resultado obtido: 400 — ativoId é obrigatório
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-S5](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-S5.png)

```json
{
  "status": "erro",
  "mensagem": "ativoId é obrigatório",
  "codigoErro": "ATIVO_OBRIGATORIO",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

### Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

**Conclusão:** apenas a partição válida (P1: ativo existente e Ativo, com token) enfileira a varredura. Ativo inativo (422), inexistente (404), ausência de token (401) e `ativoId` ausente (400) são corretamente bloqueados, sem divergência entre esperado e obtido, validando a proteção da rota e a regra de status do ativo.
