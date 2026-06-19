**Teste de API — Classificação CVSS (`GET /api/findings/classificacao`)** · Autor: **André Ribamar Martins da Silva** · Técnica: **Análise de Valor de Borda**

Teste de API entregue por **André Ribamar Martins da Silva** na N2 AT1. Valida a classificação de severidade de uma vulnerabilidade conforme a faixa CVSS v3.1. Tem as 4 seções: **Modelagem**, **Documentação do endpoint**, **Implementação no Postman** e **Resultados**.

> **Pré-requisito para reproduzir:** subir o stub local da API (`node server.js` em `Teste de Software/N2-AT1-Testes-API/stub-api/`) — responde em `http://localhost:8080`. O stub reproduz o contrato de `/api/findings/classificacao` para permitir a execução real dos testes (o backend do Baluarte ainda não foi implementado).

---

## 1. Modelagem (Análise de Valor de Borda)

**Endpoint:** `GET /api/findings/classificacao`
**Técnica:** Análise de Valor de Borda — os testes incidem exatamente nas fronteiras das faixas CVSS (3.9/4.0, 6.9/7.0, 8.9/9.0, 10.0) e fora do intervalo válido, onde os erros são mais prováveis.
**Objetivo:** garantir que cada score seja classificado na faixa correta, com as fronteiras exatas caindo na faixa superior.

> Faixas CVSS v3.1: Baixo 0.0–3.9 · Médio 4.0–6.9 · Alto 7.0–8.9 · Crítico 9.0–10.0.

| Índice | Valor (CVSS) | Descrição | Resultado Esperado |
|---|---|---|---|
| B1 | 3.9 | Fronteira superior de Baixo | Baixo |
| B2 | 4.0 | Fronteira inferior de Médio | Médio |
| B3 | 6.9 | Fronteira superior de Médio | Médio |
| B4 | 7.0 | Fronteira inferior de Alto | Alto |
| B5 | 8.9 | Fronteira superior de Alto | Alto |
| B6 | 9.0 | Fronteira inferior de Crítico | Crítico |
| B7 | 10.0 | Máximo | Crítico |
| B8 | 10.1 | Acima do máximo | 400 — CVSS inválido |
| B9 | -0.1 | Abaixo do mínimo | 400 — CVSS inválido |

### Casos de teste

**CT01 — B1 cvss=3.9 (fronteira de Baixo)**
```
GET /api/findings/classificacao?cvss=3.9
```
Resultado esperado
```
200 — Baixo
```

**CT02 — B2 cvss=4.0 (fronteira de Médio)**
```
GET /api/findings/classificacao?cvss=4.0
```
Resultado esperado
```
200 — Médio
```

**CT03 — B3 cvss=6.9 (fronteira de Médio)**
```
GET /api/findings/classificacao?cvss=6.9
```
Resultado esperado
```
200 — Médio
```

**CT04 — B4 cvss=7.0 (fronteira de Alto)**
```
GET /api/findings/classificacao?cvss=7.0
```
Resultado esperado
```
200 — Alto
```

**CT05 — B5 cvss=8.9 (fronteira de Alto)**
```
GET /api/findings/classificacao?cvss=8.9
```
Resultado esperado
```
200 — Alto
```

**CT06 — B6 cvss=9.0 (fronteira de Crítico)**
```
GET /api/findings/classificacao?cvss=9.0
```
Resultado esperado
```
200 — Crítico
```

**CT07 — B7 cvss=10.0 (máximo)**
```
GET /api/findings/classificacao?cvss=10.0
```
Resultado esperado
```
200 — Crítico
```

**CT08 — B8 cvss=10.1 (acima do máximo)**
```
GET /api/findings/classificacao?cvss=10.1
```
Resultado esperado
```
400 — CVSS inválido
```

**CT09 — B9 cvss=-0.1 (abaixo do mínimo)**
```
GET /api/findings/classificacao?cvss=-0.1
```
Resultado esperado
```
400 — CVSS inválido
```

---

## 2. Documentação do Endpoint

**Endpoint**
```
GET /api/findings/classificacao
```

**Descrição**

Recebe um score CVSS (0.0–10.0) e retorna a faixa de severidade correspondente. Rota de consulta (sem corpo).

**Requisição — Headers**

| Key | Value |
|---|---|
| Content-Type | application/json |

**Requisição — Parâmetros (query string)**

| Parâmetro | Tipo | Descrição |
|---|---|---|
| `cvss` | number (0.0–10.0) | Score CVSS a classificar |

**Respostas**

`200 — Classificação`
```json
{
  "status": "sucesso",
  "dados": {
    "cvss": 9,
    "faixa": "Crítico"
  }
}
```

`400 — CVSS inválido`
```json
{
  "status": "erro",
  "mensagem": "CVSS deve estar entre 0.0 e 10.0",
  "codigoErro": "CVSS_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

---

## 3. Implementação no Postman

**Coleção:** `Baluarte-N2AT1.postman_collection.json` (pasta **6. Classificação CVSS**) · **Ambiente:** `Baluarte-local.postman_environment.json`. Endpoint público (sem token).

**URL**
```
GET http://localhost:8080/api/findings/classificacao
```

**Configuração padrão da requisição**

| Seção | Valor |
|---|---|
| Headers | `Content-Type: application/json` |
| Autenticação | Não aplicável (endpoint público) |

### Caso de Teste 01 — B1 cvss=3.9 (fronteira de Baixo)
**Requisição**
```
GET {{baseUrl}}/api/findings/classificacao?cvss=3.9
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Faixa Baixo", function () {
    pm.expect(pm.response.json().dados.faixa).to.eql("Baixo");
});
```

### Caso de Teste 02 — B2 cvss=4.0 (fronteira de Médio)
**Requisição**
```
GET {{baseUrl}}/api/findings/classificacao?cvss=4.0
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Faixa Médio", function () {
    pm.expect(pm.response.json().dados.faixa).to.eql("Médio");
});
```

### Caso de Teste 03 — B3 cvss=6.9 (fronteira de Médio)
**Requisição**
```
GET {{baseUrl}}/api/findings/classificacao?cvss=6.9
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Faixa Médio", function () {
    pm.expect(pm.response.json().dados.faixa).to.eql("Médio");
});
```

### Caso de Teste 04 — B4 cvss=7.0 (fronteira de Alto)
**Requisição**
```
GET {{baseUrl}}/api/findings/classificacao?cvss=7.0
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Faixa Alto", function () {
    pm.expect(pm.response.json().dados.faixa).to.eql("Alto");
});
```

### Caso de Teste 05 — B5 cvss=8.9 (fronteira de Alto)
**Requisição**
```
GET {{baseUrl}}/api/findings/classificacao?cvss=8.9
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Faixa Alto", function () {
    pm.expect(pm.response.json().dados.faixa).to.eql("Alto");
});
```

### Caso de Teste 06 — B6 cvss=9.0 (fronteira de Crítico)
**Requisição**
```
GET {{baseUrl}}/api/findings/classificacao?cvss=9.0
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Faixa Crítico", function () {
    pm.expect(pm.response.json().dados.faixa).to.eql("Crítico");
});
```

### Caso de Teste 07 — B7 cvss=10.0 (máximo)
**Requisição**
```
GET {{baseUrl}}/api/findings/classificacao?cvss=10.0
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Faixa Crítico", function () {
    pm.expect(pm.response.json().dados.faixa).to.eql("Crítico");
});
```

### Caso de Teste 08 — B8 cvss=10.1 (acima do máximo)
**Requisição**
```
GET {{baseUrl}}/api/findings/classificacao?cvss=10.1
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Código de erro CVSS_INVALIDO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("CVSS_INVALIDO");
});
```

### Caso de Teste 09 — B9 cvss=-0.1 (abaixo do mínimo)
**Requisição**
```
GET {{baseUrl}}/api/findings/classificacao?cvss=-0.1
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Código de erro CVSS_INVALIDO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("CVSS_INVALIDO");
});
```

**Execução:** com o stub no ar, *Run collection* no Postman ou via CLI:
```
newman run Baluarte-N2AT1.postman_collection.json -e Baluarte-local.postman_environment.json
```

---

## 4. Resultados

**Endpoint testado:** `GET /api/findings/classificacao`

### Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman / Newman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 18/06/2026 |

### Casos de Teste e Evidências

**CT01 — B1 cvss=3.9 (fronteira de Baixo)**
Resultado esperado: 200 — Baixo
Resultado obtido: 200 — Baixo
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-F1](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-F1.png)

```json
{
  "status": "sucesso",
  "dados": {
    "cvss": 3.9,
    "faixa": "Baixo"
  }
}
```

**CT02 — B2 cvss=4.0 (fronteira de Médio)**
Resultado esperado: 200 — Médio
Resultado obtido: 200 — Médio
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-F2](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-F2.png)

```json
{
  "status": "sucesso",
  "dados": {
    "cvss": 4,
    "faixa": "Médio"
  }
}
```

**CT03 — B3 cvss=6.9 (fronteira de Médio)**
Resultado esperado: 200 — Médio
Resultado obtido: 200 — Médio
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-F3](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-F3.png)

```json
{
  "status": "sucesso",
  "dados": {
    "cvss": 6.9,
    "faixa": "Médio"
  }
}
```

**CT04 — B4 cvss=7.0 (fronteira de Alto)**
Resultado esperado: 200 — Alto
Resultado obtido: 200 — Alto
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-F4](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-F4.png)

```json
{
  "status": "sucesso",
  "dados": {
    "cvss": 7,
    "faixa": "Alto"
  }
}
```

**CT05 — B5 cvss=8.9 (fronteira de Alto)**
Resultado esperado: 200 — Alto
Resultado obtido: 200 — Alto
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-F5](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-F5.png)

```json
{
  "status": "sucesso",
  "dados": {
    "cvss": 8.9,
    "faixa": "Alto"
  }
}
```

**CT06 — B6 cvss=9.0 (fronteira de Crítico)**
Resultado esperado: 200 — Crítico
Resultado obtido: 200 — Crítico
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-F6](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-F6.png)

```json
{
  "status": "sucesso",
  "dados": {
    "cvss": 9,
    "faixa": "Crítico"
  }
}
```

**CT07 — B7 cvss=10.0 (máximo)**
Resultado esperado: 200 — Crítico
Resultado obtido: 200 — Crítico
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-F7](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-F7.png)

```json
{
  "status": "sucesso",
  "dados": {
    "cvss": 10,
    "faixa": "Crítico"
  }
}
```

**CT08 — B8 cvss=10.1 (acima do máximo)**
Resultado esperado: 400 — CVSS inválido
Resultado obtido: 400 — CVSS inválido
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-F8](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-F8.png)

```json
{
  "status": "erro",
  "mensagem": "CVSS deve estar entre 0.0 e 10.0",
  "codigoErro": "CVSS_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

**CT09 — B9 cvss=-0.1 (abaixo do mínimo)**
Resultado esperado: 400 — CVSS inválido
Resultado obtido: 400 — CVSS inválido
Status: **Aprovado**
Evidência (Response Body - Postman)

![Print do Postman — CT-F9](https://raw.githubusercontent.com/wiki/Leonardolraf/Baluarte/CT-F9.png)

```json
{
  "status": "erro",
  "mensagem": "CVSS deve estar entre 0.0 e 10.0",
  "codigoErro": "CVSS_INVALIDO",
  "timestamp": "2026-06-18T03:45:49Z"
}
```

### Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 9 | 9 | 0 |

**Conclusão:** cada fronteira é classificada na faixa correta — as fronteiras exatas (4.0, 7.0, 9.0) caem na faixa superior — e valores fora de 0.0–10.0 são rejeitados com 400.
