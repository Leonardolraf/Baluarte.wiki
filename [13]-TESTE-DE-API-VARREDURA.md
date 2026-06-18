**Teste de API #2 — Disparo de Varredura (`POST /api/scans`)** · Técnica: **Partição de Equivalência**

Segundo teste de API entregue por **Leonardo Rodrigues** na N2 AT1. Segue o template de [\[10\] MODELO DE CASO DE TESTE](https://github.com/Leonardolraf/Baluarte/wiki/%5B10%5D-MODELO-DE-CASO-DE-TESTE) e detalha o caso CT-04 da [\[11\] MODELAGEM](https://github.com/Leonardolraf/Baluarte/wiki/%5B11%5D-MODELAGEM). Diferente do login, este endpoint é **autenticado**: exige o token (Bearer) obtido em [\[12\] TESTE DE API — LOGIN](https://github.com/Leonardolraf/Baluarte/wiki/%5B12%5D-TESTE-DE-API-LOGIN). Tem as 4 seções: **Modelagem**, **Documentação do endpoint**, **Implementação no Postman** e **Resultados**.

> **Pré-requisito para reproduzir:** stub local no ar (`node server.js` → `http://localhost:8080`) e **executar o login (CT-L1) antes**, pois a coleção captura o token e o injeta nas requisições de varredura.

---

## 1. Modelagem (Partição de Equivalência)

**Endpoint sob teste:** `POST /api/scans`
**Técnica:** Partição de Equivalência sobre o identificador do ativo e a presença de autenticação.
**Objetivo:** validar que a varredura só inicia para ativos existentes e **com status "Ativo"**, e que a rota é protegida — requisito **R4 / Modo de falha F4 (varredura em ativo inativo)** e **R2 (controle de acesso)**.

### Classes de Equivalência

| Classe | Condição | Tipo |
|---|---|---|
| CE1 | Token válido + `ativoId` de ativo com status **Ativo** | **Válida** |
| CE2 | Token válido + `ativoId` de ativo **Inativo** | Inválida |
| CE3 | Token válido + `ativoId` **inexistente** | Inválida |
| CE4 | **Sem token** (requisição não autenticada) | Inválida |
| CE5 | Token válido + `ativoId` **ausente** no corpo | Inválida |

> Dados de apoio no stub: `ativo-001` (status **Ativo**), `ativo-002` (status **Inativo**).

### Casos de Teste

| ID | Classe | Entrada | Resultado Esperado | Tipo |
|---|---|---|---|---|
| CT-S1 | CE1 | Bearer válido + `{ "ativoId": "ativo-001" }` | HTTP 201, varredura enfileirada (`EM_FILA`) | Válido |
| CT-S2 | CE2 | Bearer válido + `{ "ativoId": "ativo-002" }` | HTTP 422, `ATIVO_INATIVO` | Inválido |
| CT-S3 | CE3 | Bearer válido + `{ "ativoId": "ativo-999" }` | HTTP 404, `ATIVO_NAO_ENCONTRADO` | Inválido |
| CT-S4 | CE4 | Sem header `Authorization` + `{ "ativoId": "ativo-001" }` | HTTP 401, `TOKEN_AUSENTE` | Inválido |
| CT-S5 | CE5 | Bearer válido + `{}` | HTTP 400, `ATIVO_OBRIGATORIO` | Inválido |

**Critério de aprovação:** apenas a CE1 enfileira a varredura. Ativo inativo, inexistente, ausência de token ou de `ativoId` bloqueiam a operação com o código de erro específico.

---

## 2. Documentação do Endpoint

**Método e rota**

```
POST /api/scans
```

**Headers**

| Key | Value |
|---|---|
| Content-Type | application/json |
| Authorization | Bearer &lt;token&gt; |

**Body (Request)**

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

`404 — Ativo não encontrado` · `400 — ativoId ausente` (`ATIVO_OBRIGATORIO`) · `401 — Token não fornecido` (`TOKEN_AUSENTE`) / token inválido (`TOKEN_INVALIDO`).

---

## 3. Implementação no Postman

**Coleção:** `Baluarte-N2AT1.postman_collection.json` (pasta **2. Varredura**). A varredura usa `Authorization: Bearer {{token}}`, onde `{{token}}` é capturado automaticamente pela CT-L1 do login — por isso **rode a coleção inteira, na ordem** (Login → Varredura), ou rode a CT-L1 antes.

**Configuração padrão da requisição**

`POST {{baseUrl}}/api/scans`

| Seção | Valor |
|---|---|
| Headers | `Content-Type: application/json` |
| Autenticação | `Bearer {{token}}` (exceto CT-S4, que testa a ausência de token) |

### CT-S1 — CE1 ativo Ativo
**Body (Request)**
```json
{ "ativoId": "ativo-001" }
```
**Tests (Postman - Tests)**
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

### CT-S2 — CE2 ativo Inativo
**Body (Request)**
```json
{ "ativoId": "ativo-002" }
```
**Tests (Postman - Tests)**
```javascript
pm.test("Status code deve ser 422", function () {
    pm.response.to.have.status(422);
});
pm.test("Ativo inativo bloqueia a varredura", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("ATIVO_INATIVO");
});
```

### CT-S3 — CE3 ativo inexistente
**Body (Request)**
```json
{ "ativoId": "ativo-999" }
```
**Tests (Postman - Tests)**
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
pm.test("Ativo não encontrado", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("ATIVO_NAO_ENCONTRADO");
});
```

### CT-S4 — CE4 requisição sem token
> Nesta requisição o header `Authorization` é **removido** de propósito.

**Body (Request)**
```json
{ "ativoId": "ativo-001" }
```
**Tests (Postman - Tests)**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Token não fornecido", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("TOKEN_AUSENTE");
});
```

### CT-S5 — CE5 ativoId ausente
**Body (Request)**
```json
{}
```
**Tests (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("ativoId é obrigatório", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("ATIVO_OBRIGATORIO");
});
```

**Como executar:** com o stub no ar, no Postman use *Run collection* (coleção inteira, para o token fluir do login) ou, via CLI:
```
newman run Baluarte-N2AT1.postman_collection.json -e Baluarte-local.postman_environment.json
```

---

## 4. Resultados

Execução real contra `http://localhost:8080` (Newman). **5 requisições · 10 asserções · 0 falhas.**

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| CT-S1 | 201 — `EM_FILA` | 201 — `EM_FILA` | ✅ Aprovado |
| CT-S2 | 422 — `ATIVO_INATIVO` | 422 — `ATIVO_INATIVO` | ✅ Aprovado |
| CT-S3 | 404 — `ATIVO_NAO_ENCONTRADO` | 404 — `ATIVO_NAO_ENCONTRADO` | ✅ Aprovado |
| CT-S4 | 401 — `TOKEN_AUSENTE` | 401 — `TOKEN_AUSENTE` | ✅ Aprovado |
| CT-S5 | 400 — `ATIVO_OBRIGATORIO` | 400 — `ATIVO_OBRIGATORIO` | ✅ Aprovado |

### Evidências (Response Body — Postman)

**CT-S1 — 201**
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

**CT-S2 — 422**
```json
{
  "status": "erro",
  "mensagem": "Varredura não permitida: ativo está inativo",
  "codigoErro": "ATIVO_INATIVO",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

**CT-S3 — 404**
```json
{
  "status": "erro",
  "mensagem": "Ativo não encontrado",
  "codigoErro": "ATIVO_NAO_ENCONTRADO",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

**CT-S4 — 401**
```json
{
  "status": "erro",
  "mensagem": "Token não fornecido",
  "codigoErro": "TOKEN_AUSENTE",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

**CT-S5 — 400**
```json
{
  "status": "erro",
  "mensagem": "ativoId é obrigatório",
  "codigoErro": "ATIVO_OBRIGATORIO",
  "timestamp": "2026-06-18T02:41:53Z"
}
```

**Conclusão:** apenas a CE1 (ativo existente e Ativo, com token válido) enfileira a varredura. Ativo inativo (422), inexistente (404), ausência de token (401) e `ativoId` ausente (400) são corretamente bloqueados, validando a proteção da rota e a regra de status do ativo.
