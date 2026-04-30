Esta página define o template e as instruções para criação de casos de teste do projeto Baluarte. Todos os casos de teste individuais documentados na página de Modelagem devem seguir esta estrutura.

---

## Template de Caso de Teste

```
**ID do Caso de Teste:** CT-[número]
**Teste Referenciado:** T[x] ou TF[x] — [nome do teste na rastreabilidade]
**Técnica de Teste:** [Partição de Equivalência | Análise de Valor de Borda | Tabela de Decisão]
**Requisito / Modo de Falha:** R[x] ou F[x] — [descrição resumida]
**Pré-condições:** [o que precisa estar configurado/ativo antes de executar]

---

### Classes de Equivalência / Valores de Borda / Regras de Decisão

[Descrever as partições, valores de fronteira ou combinações de condições analisadas]

---

### Casos de Teste

| ID | Entrada / Condição | Resultado Esperado | Tipo |
|---|---|---|---|
| CT-[n].1 | [descrição da entrada] | [saída/comportamento esperado] | Válido / Inválido / Fronteira |
| CT-[n].2 | [descrição da entrada] | [saída/comportamento esperado] | Válido / Inválido / Fronteira |

---

### Critério de Aprovação

[Descrever em uma frase o que define que o teste passou]
```

---

## Instruções de Preenchimento

**ID do Caso de Teste:** Use o prefixo `CT-` seguido de um número sequencial (ex: CT-01, CT-02...).

**Técnica de Teste:** indicar qual das três técnicas de caixa preta foi aplicada:
- **Partição de Equivalência** — divide as entradas em classes válidas e inválidas, testando um representante de cada classe
- **Análise de Valor de Borda** — testa os valores exatamente nos limites (fronteiras) das partições, onde erros são mais prováveis
- **Tabela de Decisão** — mapeia combinações de condições e as ações resultantes, usada quando múltiplos fatores influenciam o comportamento

**Tipo de caso:** marcar como "Válido" (entrada dentro do domínio aceitável), "Inválido" (fora do domínio) ou "Fronteira" (exatamente no limite).

**Pré-condições:** descrever o estado do sistema necessário antes da execução (ex: usuário autenticado, ativo cadastrado com status X, campanha em estado Y).

---

## Legenda de Técnicas

| Técnica | Quando usar |
|---|---|
| Partição de Equivalência | Campos com múltiplos valores de entrada (senha, e-mail, URL, campos numéricos com range) |
| Análise de Valor de Borda | Campos numéricos ou com limite de comprimento (tentativas de login, pontuação CVSS, tamanho de campos) |
| Tabela de Decisão | Funcionalidades com comportamento dependente de combinação de condições (RBAC, regras de negócio com múltiplas variáveis) |
