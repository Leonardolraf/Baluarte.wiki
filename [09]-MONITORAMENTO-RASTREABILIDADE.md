Este documento apresenta a Matriz de Rastreabilidade do Baluarte, conectando os testes de aceite e os testes de controle de falha aos seus respectivos requisitos e modos de falha identificados no FMEA.

## 9.1 Legenda de Estados

- **P:** Pendente
- **C:** Em construção
- **I:** Implementado
- **A:** Aprovado
- **R:** Reprovado
- **-:** Não se aplica

---

## 9.2 Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T1** | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T2** | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T3** | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T4** | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T5** | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T6** | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T7** | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T8** | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - |
| **T9** | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| **T10** | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - |
| **TF1** | P | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| **TF2** | P | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - |
| **TF3** | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - |
| **TF4** | - | - | P | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| **TF5** | - | - | P | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| **TF6** | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | P | - | - | - | - |
| **TF7** | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | P | - | - | - |
| **TF8** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - |
| **TF9** | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | P | - |
| **TF10** | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P |

---

## 9.3 Mapeamento de Índices

### 9.3.1 Requisitos (RF)

- **R1:** Autenticação com controle de sessão JWT (RF01)
- **R2:** Controle de acesso por perfil — RBAC (RF02)
- **R3:** Cadastro e gerenciamento de ativos web (RF04)
- **R4:** Varredura automatizada de vulnerabilidades — OWASP Top 10 (RF05)
- **R5:** Dashboard unificado de risco técnico e humano (RF09)
- **R6:** Criação e disparo de campanhas de phishing simulado (RF07)
- **R7:** Redirecionamento para treinamento contextual pós-clique (RF08)
- **R8:** Métricas e resultados de campanhas de phishing (RF11)
- **R9:** Exportação de relatório de vulnerabilidades em PDF (RF13)
- **R10:** Recomendações de remediação por vulnerabilidade (RF10)

### 9.3.2 Modos de Falha (FMEA)

- **F1:** Token JWT não expira após inatividade de 30 min
- **F2:** Conta não bloqueia após 5 tentativas incorretas consecutivas
- **F3:** Colaborador acessa rota restrita de Analista/Administrador
- **F4:** Varredura inicia em ativo com status "Inativo"
- **F5:** Duas varreduras simultâneas iniciam no mesmo ativo
- **F6:** E-mail de phishing disparado para endereço externo à plataforma
- **F7:** Colaborador não é redirecionado para treinamento específico ao template
- **F8:** Log de auditoria pode ser editado ou excluído por Administrador
- **F9:** PDF exportado não contém sumário executivo com contagem por severidade
- **F10:** Score de risco do ativo não recalcula após mudança de status de vulnerabilidade

### 9.3.3 Identificação dos Testes

**T(x) — Testes de Aceite** (validam fluxos funcionais esperados):

- **T1** — Login com credenciais válidas e redirecionamento correto por perfil
- **T2** — Acesso bloqueado a rota restrita com retorno HTTP 403 para Colaborador
- **T3** — Cadastro de ativo web com URL válida e listagem com status "Ativo"
- **T4** — Execução de varredura e disponibilização do relatório em até 60 segundos
- **T5** — Dashboard exibe cards de severidade e taxa de resiliência ao carregar
- **T6** — Criação de campanha com destinatários internos e agendamento de disparo
- **T7** — Clique em link de phishing redireciona para módulo de treinamento
- **T8** — Resultados da campanha exibem contagem correta de cliques e aberturas
- **T9** — Exportação de PDF contém identificação do ativo, data e lista de vulnerabilidades
- **T10** — Recomendação de correção exibe exemplo de código e links de referência

**TF(x) — Testes de Controle de Falha** (validam tratamento de erros e limites do sistema):

- **TF1** — Requisição com token expirado retorna HTTP 401
- **TF2** — 6ª tentativa de login com senha errada retorna HTTP 429 e bloqueia conta
- **TF3** — Colaborador autenticado tenta acessar /api/scans e recebe HTTP 403
- **TF4** — POST /api/scans com ativo inativo retorna HTTP 422 com mensagem explicativa
- **TF5** — Dois POSTs simultâneos para o mesmo ativo resultam em HTTP 409 no segundo
- **TF6** — Campanha com e-mail externo retorna HTTP 422 com mensagem de política
- **TF7** — Clique em campanha "autoridade" exibe treinamento de autoridade (não genérico)
- **TF8** — DELETE /api/audit-logs/:id com token de Admin retorna HTTP 405
- **TF9** — PDF gerado após varredura com achados de múltiplas severidades contém sumário executivo
- **TF10** — Score do ativo no dashboard muda após marcar vulnerabilidade crítica como "Resolvida"
