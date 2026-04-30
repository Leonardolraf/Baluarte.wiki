# F1 — Token JWT não expira após inatividade

## Teste de Expiração de Sessão

### Como vamos fazer — CF: 1.1

**1.1 - CF** — Utilizando o Postman, autenticar um usuário válido, obter o token JWT gerado e aguardar 31 minutos sem realizar nenhuma requisição. Em seguida, tentar usar o mesmo token para acessar um endpoint protegido e verificar se o sistema rejeita o acesso.

### Descrição do teste — DS: 1.2

**1.2 - DS** — Validação da lógica de expiração de sessão por inatividade. O teste verifica se o middleware de autenticação invalida tokens após 30 minutos sem atividade, conforme especificado na RN-001. O resultado esperado é HTTP 401 com mensagem "Sua sessão expirou por inatividade". Este teste controla o **modo de falha F1**.

---

# F2 — Conta não bloqueia após 5 tentativas incorretas

## Teste de Bloqueio por Força Bruta

### Como vamos fazer — CF: 2.1

**2.1 - CF** — Via Postman Runner, disparar sequencialmente 6 requisições POST para o endpoint de login com e-mail válido e senha incorreta. Verificar o código de resposta e o corpo de cada requisição. A partir da 6ª tentativa, o sistema deve bloquear o acesso.

### Descrição do teste — DS: 2.2

**2.2 - DS** — Verificação do mecanismo de limitação de tentativas de autenticação. O teste confirma que o contador de falhas é incrementado corretamente e que após 5 tentativas consecutivas o sistema retorna HTTP 429 e exibe a mensagem de bloqueio temporário de 15 minutos, conforme RN-001. Este teste controla o **modo de falha F2**.

---

# F3 — Colaborador acessa rota restrita de Analista/Administrador

## Teste de Acesso Não Autorizado entre Perfis

### Como vamos fazer — CF: 3.1

**3.1 - CF** — Autenticar um usuário com perfil Colaborador e usar o token gerado para tentar acessar endpoints exclusivos de Analista (ex: POST /api/scans) e de Administrador (ex: GET /api/users). Verificar os códigos de resposta retornados para cada tentativa.

### Descrição do teste — DS: 3.2

**3.2 - DS** — Validação do controle de acesso baseado em perfil (RBAC). O teste confirma que o middleware de autorização bloqueia acessos a rotas fora do escopo do perfil autenticado, retornando HTTP 403 com mensagem "Acesso negado" em todos os casos. Nenhuma informação sobre o recurso deve ser exposta na resposta de erro. Este teste controla o **modo de falha F3**.

---

# F4 — Varredura inicia em ativo com status "Inativo"

## Teste de Restrição de Varredura por Status do Ativo

### Como vamos fazer — CF: 4.1

**4.1 - CF** — Via Postman, identificar o ID de um ativo com status "Inativo" no banco de dados e tentar disparar uma varredura via POST /api/scans com esse ID. Verificar se o sistema bloqueia a operação antes de iniciar qualquer processamento.

### Descrição do teste — DS: 4.2

**4.2 - DS** — Verificação da regra de negócio RN-003, que impede varreduras em ativos não autorizados. O teste confirma que a validação do status do ativo é realizada antes de qualquer processamento de varredura, retornando HTTP 422 com mensagem explicativa. Nenhum job de varredura deve ser enfileirado para ativos inativos. Este teste controla o **modo de falha F4**.

---

# F5 — Duas varreduras simultâneas no mesmo ativo

## Teste de Controle de Concorrência

### Como vamos fazer — CF: 5.1

**5.1 - CF** — Via Postman Runner com execução paralela, disparar duas requisições POST para /api/scans com o mesmo ativo ao mesmo tempo. Verificar qual das duas é aceita e se a outra é corretamente rejeitada com indicação de conflito.

### Descrição do teste — DS: 5.2

**5.2 - DS** — Validação do mecanismo de lock de varredura. O teste verifica se o sistema detecta que já existe uma varredura em andamento para o ativo solicitado e rejeita a segunda requisição com HTTP 409 (Conflict) e mensagem "Já existe uma varredura em andamento para este ativo". Garante conformidade com RN-003. Este teste controla o **modo de falha F5**.

---

# F6 — E-mail de phishing disparado para endereço externo

## Teste de Restrição de Destinatário Externo

### Como vamos fazer — CF: 6.1

**6.1 - CF** — Via Postman, tentar criar uma campanha de phishing com um e-mail externo (ex: destinatario@gmail.com) na lista de alvos. Verificar se o sistema valida o domínio do destinatário antes de aceitar a criação da campanha.

### Descrição do teste — DS: 6.2

**6.2 - DS** — Verificação da restrição de envio de phishing simulado exclusivamente para e-mails internos cadastrados, conforme RN-004 e LGPD Art. 6º. O teste confirma que o sistema rejeita qualquer destinatário não cadastrado na plataforma, retornando HTTP 422 com mensagem "Destinatário não autorizado: apenas e-mails cadastrados internamente são permitidos". Este teste controla o **modo de falha F6**.

---

# F7 — Colaborador não é redirecionado para treinamento correto após clicar no phishing

## Teste de Roteamento Contextual Pós-Clique

### Como vamos fazer — CF: 7.1

**7.1 - CF** — Criar campanhas com templates de tipos distintos (ex: urgência, autoridade, curiosidade). Clicar no link de cada campanha e verificar se a página de treinamento exibida corresponde especificamente ao tipo de ataque simulado.

### Descrição do teste — DS: 7.2

**7.2 - DS** — Validação da lógica de roteamento pós-clique conforme RN-005. O teste verifica se o sistema mapeia corretamente o template da campanha para o módulo de treinamento correspondente, confirmando que o conteúdo exibido é específico ao gatilho usado na simulação (urgência, autoridade, curiosidade etc.). O treinamento genérico de segurança não deve ser exibido no lugar do específico. Este teste controla o **modo de falha F7**.

---

# F8 — Log de auditoria pode ser editado ou excluído

## Teste de Imutabilidade do Log de Auditoria

### Como vamos fazer — CF: 8.1

**8.1 - CF** — Via Postman, com token de Administrador (perfil com maior privilégio), tentar: (1) DELETE /api/audit-logs/:id, (2) PUT /api/audit-logs/:id com corpo alterando campos, e (3) PATCH /api/audit-logs/:id. Verificar os códigos de resposta em cada tentativa.

### Descrição do teste — DS: 8.2

**8.2 - DS** — Verificação do controle de imutabilidade dos registros de auditoria, conforme RNF-002 e RN-008. O teste confirma que nenhuma operação de modificação ou exclusão é aceita sobre a tabela de audit logs, independentemente do perfil do requisitante. Todas as tentativas devem retornar HTTP 405 (Method Not Allowed). Este teste controla o **modo de falha F8**.

---

# F9 — PDF exportado não contém sumário executivo

## Teste de Integridade e Completude do Relatório PDF

### Como vamos fazer — CF: 9.1

**9.1 - CF** — Executar uma varredura em um ativo que produza vulnerabilidades de pelo menos três faixas de severidade diferentes. Em seguida, solicitar a exportação do relatório em PDF via interface ou API e abrir o arquivo gerado para inspecionar sua estrutura.

### Descrição do teste — DS: 9.2

**9.2 - DS** — Validação da integridade estrutural do relatório PDF exportado. O teste verifica se o arquivo contém: (1) identificação do ativo, (2) data da varredura, (3) sumário executivo com contagem de vulnerabilidades por faixa CVSS (Crítico, Alto, Médio, Baixo) e (4) detalhamento de cada achado. A ausência de qualquer uma dessas seções constitui falha. Este teste controla o **modo de falha F9**.

---

# F10 — Score de risco do ativo não recalcula após mudança de status

## Teste de Atualização Dinâmica do Score de Risco

### Como vamos fazer — CF: 10.1

**10.1 - CF** — Via Postman, verificar o score atual de um ativo que possui pelo menos uma vulnerabilidade crítica aberta. Em seguida, alterar o status dessa vulnerabilidade para "Resolvida" via PATCH /api/vulnerabilities/:id. Recarregar o dashboard e comparar o novo score com o anterior.

### Descrição do teste — DS: 10.2

**10.2 - DS** — Verificação do recálculo dinâmico de risco conforme RN-007. O teste confirma que após a mudança de status de uma vulnerabilidade, o score CVSS agregado do ativo é recalculado e o dashboard reflete o novo valor na próxima carga da página. Um ativo que tinha score "Crítico" apenas por conta de uma vulnerabilidade resolvida deve baixar para a faixa correspondente ao restante dos achados. Este teste controla o **modo de falha F10**.
