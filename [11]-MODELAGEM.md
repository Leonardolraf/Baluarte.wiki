Esta página reúne todos os casos de teste modelados para o Baluarte, organizados por técnica. Cada caso segue o template definido na página. [[[10. MODELO DE CASO DE TESTE]]](https://github.com/Leonardolraf/Baluarte/wiki/%5B10%5D-MODELO-DE-CASO-DE-TESTE)

## Índice por Técnica

| Técnica | Casos de Teste |
|---|---|
| Partição de Equivalência | CT-01, CT-02, CT-03, CT-04 |
| Análise de Valor de Borda | CT-05, CT-06, CT-07, CT-08 |
| Tabela de Decisão | CT-09, CT-10, CT-11, CT-12 |

---

---

# Partição de Equivalência

---

## CT-01 — Autenticação: Validação de Credenciais de Login

**ID do Caso de Teste:** CT-01
**Teste Referenciado:** T1 — Login com credenciais válidas e redirecionamento por perfil
**Técnica de Teste:** Partição de Equivalência
**Requisito / Modo de Falha:** R1 — Autenticação com controle de sessão JWT
**Pré-condições:** Usuário cadastrado no sistema com perfil Analista. Sistema acessível na página de login.

### Classes de Equivalência

| Classe | E-mail | Senha | Tipo |
|---|---|---|---|
| CE1 | Formato válido + cadastrado | Correta | Válida |
| CE2 | Formato inválido (sem @) | Qualquer | Inválida |
| CE3 | Formato válido + não cadastrado | Qualquer | Inválida |
| CE4 | Vazio | Qualquer | Inválida |
| CE5 | Formato válido + cadastrado | Incorreta | Inválida |
| CE6 | Formato válido + cadastrado | Vazia | Inválida |

### Casos de Teste

| ID | Entrada / Condição | Resultado Esperado | Tipo |
|---|---|---|---|
| CT-01.1 | E-mail: analista@empresa.com / Senha: Senha@123 | HTTP 200, token JWT retornado, redirecionamento ao dashboard de Analista | Válido |
| CT-01.2 | E-mail: analista-empresa.com / Senha: Senha@123 | HTTP 400, mensagem "Formato de e-mail inválido" | Inválido |
| CT-01.3 | E-mail: naoexiste@empresa.com / Senha: Senha@123 | HTTP 401, mensagem "E-mail ou senha inválidos" | Inválido |
| CT-01.4 | E-mail: (vazio) / Senha: Senha@123 | HTTP 400, mensagem "E-mail é obrigatório" | Inválido |
| CT-01.5 | E-mail: analista@empresa.com / Senha: SenhaErrada | HTTP 401, mensagem "E-mail ou senha inválidos" | Inválido |
| CT-01.6 | E-mail: analista@empresa.com / Senha: (vazia) | HTTP 400, mensagem "Senha é obrigatória" | Inválido |

### Critério de Aprovação
CE1 resulta em autenticação bem-sucedida com token JWT e redirecionamento correto; todas as classes inválidas retornam erro sem autenticar o usuário.

---

## CT-02 — Phishing: Validação de Destinatários da Campanha

**ID do Caso de Teste:** CT-02
**Teste Referenciado:** TF6 — Campanha com e-mail externo retorna HTTP 422
**Técnica de Teste:** Partição de Equivalência
**Requisito / Modo de Falha:** F6 — E-mail de phishing disparado para endereço externo
**Pré-condições:** Usuário autenticado com perfil Analista. Campanha em modo de criação.

### Classes de Equivalência

| Classe | Destinatário | Tipo |
|---|---|---|
| CE1 | E-mail cadastrado internamente na plataforma | Válida |
| CE2 | E-mail com domínio externo (gmail, hotmail etc.) | Inválida |
| CE3 | E-mail com formato inválido | Inválida |
| CE4 | Lista mista (internos + externos) | Inválida |
| CE5 | Lista vazia | Inválida |

### Casos de Teste

| ID | Entrada / Condição | Resultado Esperado | Tipo |
|---|---|---|---|
| CT-02.1 | Destinatário: colaborador@empresa.com (cadastrado) | HTTP 201, campanha criada com sucesso | Válido |
| CT-02.2 | Destinatário: colaborador@gmail.com | HTTP 422, "Destinatário não autorizado: apenas e-mails cadastrados internamente são permitidos" | Inválido |
| CT-02.3 | Destinatário: emailinvalido | HTTP 400, "Formato de e-mail inválido" | Inválido |
| CT-02.4 | Lista: [interno@empresa.com, externo@gmail.com] | HTTP 422, listando os e-mails rejeitados | Inválido |
| CT-02.5 | Lista de destinatários vazia | HTTP 400, "A campanha deve ter pelo menos um destinatário" | Inválido |

### Critério de Aprovação
Apenas destinatários com e-mail cadastrado na plataforma são aceitos. Qualquer endereço externo ou inválido bloqueia a criação da campanha.

---

## CT-03 — Controle de Acesso: Perfil Colaborador vs Rotas Restritas

**ID do Caso de Teste:** CT-03
**Teste Referenciado:** TF3 — Colaborador tenta acessar /api/scans e recebe HTTP 403
**Técnica de Teste:** Partição de Equivalência
**Requisito / Modo de Falha:** R2 / F3 — RBAC e acesso não autorizado entre perfis
**Pré-condições:** Três usuários cadastrados: um por perfil (Administrador, Analista, Colaborador). Sistema com rotas protegidas ativas.

### Classes de Equivalência

| Classe | Perfil | Rota acessada | Tipo |
|---|---|---|---|
| CE1 | Administrador | /api/users (exclusiva do Admin) | Válida |
| CE2 | Analista | /api/scans (exclusiva do Analista) | Válida |
| CE3 | Colaborador | /api/scans (restrita) | Inválida |
| CE4 | Colaborador | /api/users (restrita) | Inválida |
| CE5 | Sem autenticação | Qualquer rota protegida | Inválida |

### Casos de Teste

| ID | Entrada / Condição | Resultado Esperado | Tipo |
|---|---|---|---|
| CT-03.1 | Admin acessa GET /api/users | HTTP 200, lista de usuários retornada | Válido |
| CT-03.2 | Analista acessa POST /api/scans | HTTP 201 ou HTTP 200, varredura iniciada | Válido |
| CT-03.3 | Colaborador acessa GET /api/scans | HTTP 403, "Acesso negado" | Inválido |
| CT-03.4 | Colaborador acessa GET /api/users | HTTP 403, "Acesso negado" | Inválido |
| CT-03.5 | Requisição sem token para GET /api/scans | HTTP 401, "Token não fornecido" | Inválido |

### Critério de Aprovação
Cada perfil acessa apenas as rotas autorizadas para ele. Tentativas fora do escopo retornam 403 ou 401 sem expor dados do recurso.

---

## CT-04 — Geração de Relatório: Validação de Status do Ativo para Varredura

**ID do Caso de Teste:** CT-04
**Teste Referenciado:** TF4 — POST /api/scans com ativo inativo retorna HTTP 422
**Técnica de Teste:** Partição de Equivalência
**Requisito / Modo de Falha:** R4 / F4 — Varredura em ativo inativo
**Pré-condições:** Analista autenticado. Ativos cadastrados nos dois estados (Ativo e Inativo).

### Classes de Equivalência

| Classe | Status do ativo | Tipo |
|---|---|---|
| CE1 | Ativo | Válida |
| CE2 | Inativo | Inválida |
| CE3 | ID de ativo inexistente | Inválida |

### Casos de Teste

| ID | Entrada / Condição | Resultado Esperado | Tipo |
|---|---|---|---|
| CT-04.1 | POST /api/scans com ID de ativo Ativo | HTTP 201, varredura enfileirada e progresso exibido | Válido |
| CT-04.2 | POST /api/scans com ID de ativo Inativo | HTTP 422, "Varredura não permitida: ativo está inativo" | Inválido |
| CT-04.3 | POST /api/scans com ID inexistente | HTTP 404, "Ativo não encontrado" | Inválido |

### Critério de Aprovação
Apenas ativos com status "Ativo" permitem o início de varredura. IDs inválidos ou de ativos inativos bloqueam a operação com mensagem específica.

---

---

# Análise de Valor de Borda

---

## CT-05 — Bloqueio de Conta: Limite de Tentativas de Login

**ID do Caso de Teste:** CT-05
**Teste Referenciado:** TF2 — 6ª tentativa de login com senha errada bloqueia conta
**Técnica de Teste:** Análise de Valor de Borda
**Requisito / Modo de Falha:** R1 / F2 — Bloqueio por força bruta
**Pré-condições:** Conta ativa com e-mail válido. Contador de tentativas zerado (sem tentativas recentes).

### Valores de Borda

| Valor | Tentativas | Comportamento esperado |
|---|---|---|
| Abaixo do limite | 4 tentativas incorretas | Acesso negado mas conta não bloqueada |
| Exatamente no limite | 5ª tentativa incorreta | Acesso negado, mas ainda sem bloqueio (ou: bloqueio é aplicado na 5ª) |
| No limite (bloqueio) | 5 tentativas incorretas acumuladas | Conta bloqueada por 15 min |
| Acima do limite | 6ª tentativa | Conta já bloqueada, retorno imediato de HTTP 429 |

### Casos de Teste

| ID | Entrada / Condição | Resultado Esperado | Tipo |
|---|---|---|---|
| CT-05.1 | 4ª tentativa com senha errada | HTTP 401, sem bloqueio, mensagem de erro padrão | Fronteira (abaixo) |
| CT-05.2 | 5ª tentativa com senha errada | HTTP 401 na última tentativa antes do bloqueio (ou já bloqueado) | Fronteira (limite) |
| CT-05.3 | Login correto antes de completar 5 erros (ex: na 3ª) | HTTP 200, autenticação bem-sucedida, contador zerado | Válido |
| CT-05.4 | 6ª tentativa após bloqueio ativo | HTTP 429, "Conta bloqueada por 15 minutos" | Fronteira (acima) |
| CT-05.5 | Tentativa após os 15 min de bloqueio expirarem | HTTP 401 normal (não mais 429), contador resetado | Válido |

### Critério de Aprovação
O bloqueio é ativado exatamente após 5 tentativas incorretas consecutivas. Tentativas posteriores retornam 429 até o desbloqueio automático após 15 minutos.

---

## CT-06 — Senha: Comprimento Mínimo e Máximo

**ID do Caso de Teste:** CT-06
**Teste Referenciado:** T1 — Login com credenciais válidas
**Técnica de Teste:** Análise de Valor de Borda
**Requisito / Modo de Falha:** R1 — Autenticação; RN-001 (política de senhas)
**Pré-condições:** Tela de cadastro ou alteração de senha acessível. Requisito: mínimo 8 caracteres, máximo 128.

### Valores de Borda

| Valor | Comprimento | Tipo |
|---|---|---|
| Abaixo do mínimo | 7 caracteres | Inválido |
| Exatamente no mínimo | 8 caracteres | Válido (fronteira inferior) |
| Um acima do mínimo | 9 caracteres | Válido |
| Um abaixo do máximo | 127 caracteres | Válido |
| Exatamente no máximo | 128 caracteres | Válido (fronteira superior) |
| Acima do máximo | 129 caracteres | Inválido |

### Casos de Teste

| ID | Entrada / Condição | Resultado Esperado | Tipo |
|---|---|---|---|
| CT-06.1 | Senha: "Abc@123" (7 chars) | HTTP 400, "A senha deve ter no mínimo 8 caracteres" | Fronteira (abaixo) |
| CT-06.2 | Senha: "Abc@1234" (8 chars, com maiúscula, minúscula, número e especial) | HTTP 201/200, senha aceita | Fronteira (mínimo) |
| CT-06.3 | Senha: "Abc@12345" (9 chars válida) | HTTP 201/200, senha aceita | Válido |
| CT-06.4 | Senha com 128 chars válidos | HTTP 201/200, senha aceita | Fronteira (máximo) |
| CT-06.5 | Senha com 129 chars | HTTP 400, mensagem de comprimento máximo excedido | Fronteira (acima) |

### Critério de Aprovação
Senhas com 8 a 128 caracteres contendo ao menos maiúscula, minúscula, número e caractere especial são aceitas. Fora dessa faixa, a operação é rejeitada.

---

## CT-07 — CVSS: Fronteiras de Faixas de Severidade

**ID do Caso de Teste:** CT-07
**Teste Referenciado:** T4 — Varredura produz relatório com achados classificados por CVSS
**Técnica de Teste:** Análise de Valor de Borda
**Requisito / Modo de Falha:** R4 / F10 — Varredura e cálculo de score; RN-007
**Pré-condições:** Varredura concluída com vulnerabilidades em múltiplas faixas. Dashboard carregado.

### Valores de Borda (escala CVSS v3.1)

| Score | Faixa esperada |
|---|---|
| 3.9 | Baixo |
| 4.0 | Médio (fronteira inferior) |
| 6.9 | Médio (fronteira superior) |
| 7.0 | Alto (fronteira inferior) |
| 8.9 | Alto (fronteira superior) |
| 9.0 | Crítico (fronteira inferior) |
| 10.0 | Crítico (máximo) |

### Casos de Teste

| ID | Entrada / Condição | Resultado Esperado | Tipo |
|---|---|---|---|
| CT-07.1 | Vulnerabilidade com score 3.9 | Classificada como "Baixo" no relatório | Fronteira |
| CT-07.2 | Vulnerabilidade com score 4.0 | Classificada como "Médio" no relatório | Fronteira (limite inferior Médio) |
| CT-07.3 | Vulnerabilidade com score 6.9 | Classificada como "Médio" no relatório | Fronteira (limite superior Médio) |
| CT-07.4 | Vulnerabilidade com score 7.0 | Classificada como "Alto" no relatório | Fronteira (limite inferior Alto) |
| CT-07.5 | Vulnerabilidade com score 9.0 | Classificada como "Crítico" no relatório | Fronteira (limite inferior Crítico) |
| CT-07.6 | Vulnerabilidade com score 10.0 | Classificada como "Crítico" no relatório | Fronteira (máximo) |

### Critério de Aprovação
Cada score CVSS é classificado na faixa correta conforme RN-007. As fronteiras exatas (4.0, 7.0, 9.0) são classificadas na faixa superior.

---

## CT-08 — Exportação PDF: Varredura sem Vulnerabilidades vs com Vulnerabilidades

**ID do Caso de Teste:** CT-08
**Teste Referenciado:** TF9 — PDF gerado contém sumário executivo
**Técnica de Teste:** Análise de Valor de Borda
**Requisito / Modo de Falha:** R9 / F9 — Exportação de relatório PDF
**Pré-condições:** Analista autenticado. Dois ativos: um com varredura sem achados e outro com achados de múltiplas severidades.

### Valores de Borda

| Condição | Achados | Tipo |
|---|---|---|
| Varredura sem achados (0 vulnerabilidades) | 0 | Fronteira (limite inferior) |
| Varredura com 1 vulnerabilidade | 1 | Fronteira (mínimo com dado) |
| Varredura com múltiplas severidades | N > 1 | Válido |

### Casos de Teste

| ID | Entrada / Condição | Resultado Esperado | Tipo |
|---|---|---|---|
| CT-08.1 | Exportar PDF de varredura com 0 vulnerabilidades | PDF gerado com sumário "Nenhuma vulnerabilidade encontrada" e sem seção de detalhes | Fronteira (zero) |
| CT-08.2 | Exportar PDF de varredura com 1 vulnerabilidade Crítica | PDF com sumário mostrando "Crítico: 1" e detalhe da vulnerabilidade | Fronteira (mínimo) |
| CT-08.3 | Exportar PDF com achados em Crítico, Alto, Médio e Baixo | PDF com sumário discriminando cada faixa e detalhes de todas as vulnerabilidades | Válido |

### Critério de Aprovação
O PDF é gerado corretamente independentemente do número de vulnerabilidades. O sumário reflete com precisão a contagem por faixa CVSS, inclusive para zero achados.

---

---

# Tabela de Decisão

---

## CT-09 — RBAC: Combinações de Perfil × Funcionalidade

**ID do Caso de Teste:** CT-09
**Teste Referenciado:** T2 / TF3 — Controle de acesso por perfil
**Técnica de Teste:** Tabela de Decisão
**Requisito / Modo de Falha:** R2 / F3 — RBAC
**Pré-condições:** Os três perfis de usuário cadastrados e autenticados.

### Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 | Regra 4 | Regra 5 | Regra 6 |
|---|---|---|---|---|---|---|
| **Perfil = Administrador** | S | N | N | N | N | N |
| **Perfil = Analista** | N | S | N | N | N | N |
| **Perfil = Colaborador** | N | N | S | N | N | N |
| **Rota = /api/users** | S | S | S | - | - | - |
| **Rota = /api/scans** | - | - | - | S | S | S |
| → **Acesso permitido** | S | N | N | N | S | N |
| → **HTTP 403 retornado** | N | S | S | S | N | S |

### Casos de Teste

| ID | Perfil | Rota | Resultado Esperado | Tipo |
|---|---|---|---|---|
| CT-09.1 | Administrador | GET /api/users | HTTP 200 — acesso permitido | Válido |
| CT-09.2 | Analista | GET /api/users | HTTP 403 — acesso negado | Inválido |
| CT-09.3 | Colaborador | GET /api/users | HTTP 403 — acesso negado | Inválido |
| CT-09.4 | Colaborador | POST /api/scans | HTTP 403 — acesso negado | Inválido |
| CT-09.5 | Analista | POST /api/scans | HTTP 201 — varredura iniciada | Válido |
| CT-09.6 | Administrador | POST /api/scans | HTTP 403 ou 201 conforme política | Válido/Inválido |

### Critério de Aprovação
Todas as combinações de perfil × rota resultam no comportamento correto conforme a tabela de decisão. Nenhum perfil acessa funcionalidade fora de seu escopo.

---

## CT-10 — Bloqueio do Último Administrador (RN-002)

**ID do Caso de Teste:** CT-10
**Teste Referenciado:** T2 — Controle de acesso e gestão de usuários
**Técnica de Teste:** Tabela de Decisão
**Requisito / Modo de Falha:** R2 — RBAC; RN-002 (continuidade administrativa)
**Pré-condições:** Plataforma com número variável de administradores ativos.

### Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|---|---|---|---|---|
| **Admin ativos = 1** | S | S | N | N |
| **Ação = Desativar o único Admin** | S | N | S | N |
| **Ação = Alterar perfil do único Admin** | N | S | N | S |
| → **Operação bloqueada** | S | S | N | N |
| → **Mensagem de alerta exibida** | S | S | N | N |
| → **Operação permitida** | N | N | S | S |

### Casos de Teste

| ID | Condição | Ação | Resultado Esperado | Tipo |
|---|---|---|---|---|
| CT-10.1 | 1 Admin ativo | Desativar esse Admin | HTTP 422, "A plataforma exige ao menos um Administrador ativo" | Inválido |
| CT-10.2 | 1 Admin ativo | Alterar perfil para Analista | HTTP 422, mensagem de proteção administrativa | Inválido |
| CT-10.3 | 2 Admins ativos | Desativar um deles | HTTP 200, Admin desativado com sucesso | Válido |
| CT-10.4 | 2 Admins ativos | Alterar perfil de um para Analista | HTTP 200, perfil alterado com sucesso | Válido |

### Critério de Aprovação
Com apenas um Admin ativo, desativação e alteração de perfil são bloqueadas. Com dois ou mais, as operações são permitidas normalmente.

---

## CT-11 — Disparo de Campanha: Combinação de Condições

**ID do Caso de Teste:** CT-11
**Teste Referenciado:** T6 / TF6 — Criação e validação de campanha de phishing
**Técnica de Teste:** Tabela de Decisão
**Requisito / Modo de Falha:** R6 / F6 — Campanhas de phishing e restrição de destinatários
**Pré-condições:** Analista autenticado. Lista de colaboradores internos cadastrados.

### Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|---|---|---|---|---|
| **Todos destinatários são internos** | S | S | N | N |
| **Template selecionado** | S | N | S | N |
| **Data de disparo futura** | S | S | S | S |
| → **Campanha criada** | S | N | N | N |
| → **Erro de destinatário externo** | N | N | S | S |
| → **Erro de template ausente** | N | S | N | S |

### Casos de Teste

| ID | Destinatários | Template | Resultado Esperado | Tipo |
|---|---|---|---|---|
| CT-11.1 | Todos internos | Selecionado | HTTP 201, campanha criada com status "Agendada" | Válido |
| CT-11.2 | Todos internos | Não selecionado | HTTP 400, "Template é obrigatório" | Inválido |
| CT-11.3 | Inclui externo | Selecionado | HTTP 422, "Destinatário não autorizado" | Inválido |
| CT-11.4 | Inclui externo | Não selecionado | HTTP 422, listando ambos os erros | Inválido |

### Critério de Aprovação
Campanha só é criada quando todos os destinatários são internos e um template está selecionado. Violação de qualquer condição bloqueia a criação com mensagem específica.

---

## CT-12 — Treinamento Pós-Clique: Mapeamento Template × Módulo

**ID do Caso de Teste:** CT-12
**Teste Referenciado:** T7 / TF7 — Redirecionamento contextual após clique em phishing
**Técnica de Teste:** Tabela de Decisão
**Requisito / Modo de Falha:** R7 / F7 — Roteamento pós-clique; RN-005
**Pré-condições:** Campanhas criadas com templates de três tipos distintos: urgência, autoridade e curiosidade. Links de rastreamento individuais gerados.

### Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|---|---|---|---|---|
| **Template = Urgência** | S | N | N | N |
| **Template = Autoridade** | N | S | N | N |
| **Template = Curiosidade** | N | N | S | N |
| **Template = Indefinido/Null** | N | N | N | S |
| → **Módulo: Reconhecer Urgência** | S | N | N | N |
| → **Módulo: Reconhecer Autoridade** | N | S | N | N |
| → **Módulo: Reconhecer Curiosidade** | N | N | S | N |
| → **Módulo: Treinamento Geral** | N | N | N | S |

### Casos de Teste

| ID | Template da campanha | Resultado Esperado | Tipo |
|---|---|---|---|
| CT-12.1 | Urgência | Após clique, redireciona para módulo "Reconhecer Urgência Artificial" | Válido |
| CT-12.2 | Autoridade | Após clique, redireciona para módulo "Reconhecer Autoridade Falsa" | Válido |
| CT-12.3 | Curiosidade | Após clique, redireciona para módulo "Reconhecer Apelos de Curiosidade" | Válido |
| CT-12.4 | Template nulo/indefinido | Após clique, redireciona para módulo de treinamento geral de segurança | Válido (fallback) |

### Critério de Aprovação
Cada tipo de template mapeia corretamente para o módulo de treinamento correspondente. Nenhum colaborador que clicou em phishing simulado recebe treinamento fora de contexto (exceto caso de fallback documentado).
