# [07] Análise e Controle de Risco de Produto

**S** = Severidade | **O** = Ocorrência | **D** = Detecção
**RPN** = Risk Priority Number (S × O × D)

Escala de 1 a 10 para cada dimensão: quanto maior, pior.

---

## 7.1 Tabela FMEA

| ID | Função | Modo de Falha | Efeito da Falha | Causa | S | O | D | RPN | Ação de Controle |
|---|---|---|---|---|---|---|---|---|---|
| **F1** | Autenticação | Token JWT não expira após inatividade de 30 min | Sessão de usuário permanece ativa indefinidamente; risco de acesso indevido por terceiros em estação compartilhada | Falta de verificação do tempo de inatividade no middleware de sessão | 8 | 5 | 3 | 120 | **Teste de expiração de sessão** via Postman: verificar se requisição com token expirado retorna HTTP 401 |
| **F2** | Autenticação | Conta não bloqueia após 5 tentativas incorretas consecutivas | Ataque de força bruta fica sem limitação; credenciais podem ser descobertas por tentativa e erro | Ausência de contador de tentativas falhas ou lógica de bloqueio temporário no backend | 9 | 4 | 2 | 72 | **Teste de bloqueio por tentativas** via Postman: disparar 6 requisições de login com senha incorreta e verificar se a 6ª retorna HTTP 429 e mensagem de bloqueio |
| **F3** | Controle de Acesso (RBAC) | Colaborador consegue acessar rota restrita de Analista/Administrador | Quebra de isolamento entre perfis; dados de varreduras e campanhas expostos a quem não deveria ver | Validação de perfil ausente ou incorreta no middleware de autorização para determinadas rotas | 9 | 3 | 2 | 54 | **Teste de acesso não autorizado** via Postman: autenticar como Colaborador e tentar GET /api/scans; verificar retorno HTTP 403 |
| **F4** | Varredura de Vulnerabilidades | Varredura inicia em ativo com status "Inativo" | Resultado de varredura vinculado a ativo desativado; dados inconsistentes no histórico; possível sobrecarga em sistema fora de escopo | Falta de validação do status do ativo antes de permitir disparo da varredura | 7 | 4 | 3 | 84 | **Teste de restrição de varredura** via Postman: tentar POST /api/scans com ID de ativo inativo e verificar retorno HTTP 422 com mensagem explicativa |
| **F5** | Varredura de Vulnerabilidades | Duas varreduras simultâneas iniciam no mesmo ativo | Resultados corrompidos ou duplicados; sobrecarga no alvo; violação da RN-003 | Ausência de lock ou verificação de estado "em andamento" antes de aceitar nova requisição de varredura | 7 | 5 | 4 | 140 | **Teste de concorrência** via Postman Runner: disparar dois POSTs simultâneos para o mesmo ativo e verificar se o segundo retorna HTTP 409 com mensagem de conflito |
| **F6** | Campanhas de Phishing | E-mail de phishing disparado para endereço externo à plataforma | Violação da LGPD (Art. 6º — Finalidade); dano reputacional à organização; possível enquadramento em crimes cibernéticos | Validação de domínio/whitelist ausente na camada de serviço antes do disparo | 10 | 3 | 2 | 60 | **Teste de restrição de destinatário** via Postman: tentar criar campanha com e-mail externo (ex: alvo@gmail.com) e verificar HTTP 422 com mensagem de violação de política |
| **F7** | Campanhas de Phishing | Colaborador clicado no link não é redirecionado para treinamento específico ao template | Oportunidade de aprendizado perdida; o colaborador não recebe o conteúdo correto para o tipo de ataque sofrido | Mapeamento incorreto entre template da campanha e módulo de treinamento; erro na lógica de roteamento pós-clique | 8 | 4 | 3 | 96 | **Teste de roteamento pós-clique** via navegador: clicar no link de campanha com template "urgência" e verificar se a página de treinamento exibida é a de reconhecimento de urgência artificial |
| **F8** | Log de Auditoria | Registro de auditoria pode ser editado ou excluído por usuário Administrador | Perda de não-repúdio; evidências de incidente manipuláveis; violação da RN-008 e RNF-002 | Ausência de restrição na camada de persistência ou na API que impede operações de UPDATE/DELETE sobre a tabela de logs | 9 | 2 | 2 | 36 | **Teste de imutabilidade do log** via Postman: tentar DELETE /api/audit-logs/:id com token de Administrador e verificar retorno HTTP 405 (Method Not Allowed) |
| **F9** | Geração de Relatório PDF | PDF exportado não contém sumário executivo com contagem por severidade | Relatório inutilizável para apresentação à gestão; analista precisa compilar dados manualmente | Falha na geração da seção de sumário no template PDF; dados agregados não calculados antes da renderização | 6 | 5 | 4 | 120 | **Teste de integridade do PDF** via download: gerar PDF de varredura com vulnerabilidades de severidades mistas e verificar se o sumário executivo lista corretamente a contagem por faixa (Crítico/Alto/Médio/Baixo) |
| **F10** | Dashboard | Pontuação de risco de ativo não recalcula após mudança de status de vulnerabilidade | Dashboard exibe risco desatualizado; decisões de priorização baseadas em dado incorreto; violação da RN-007 | Ausência de trigger ou evento que dispare o recálculo do score CVSS agregado quando status de vulnerabilidade é alterado | 8 | 5 | 4 | 160 | **Teste de atualização dinâmica do score** via Postman + UI: marcar vulnerabilidade crítica como "Resolvida" e verificar se o card de risco do ativo no dashboard atualiza na próxima carga da página |

---

## 7.2 Matriz FMEA

Representação gráfica Severidade × Ocorrência. Cada célula indica quais modos de falha estão posicionados naquele cruzamento.

| Ocorrência → / Severidade ↓ | **1–2 (Remota)** | **3–4 (Pouca)** | **5–6 (Moderada)** | **7–8 (Alta)** | **9–10 (Crítica)** |
|---|---|---|---|---|---|
| **9–10 (Crítico)** | F8 | F2, F3, F6 | — | — | — |
| **7–8 (Alto)** | — | F7 | F1, F4, F5, F10 | — | — |
| **5–6 (Moderado)** | — | — | F9 | — | — |
| **3–4 (Pequeno)** | — | — | — | — | — |
| **1–2 (Irrelevante)** | — | — | — | — | — |

> **Leitura da matriz:** itens no canto superior direito (alta severidade + alta ocorrência) representam os maiores riscos. F5 (varreduras simultâneas) e F10 (dashboard desatualizado) têm o maior RPN (140 e 160 respectivamente) e devem ser priorizados nas ações de controle.
