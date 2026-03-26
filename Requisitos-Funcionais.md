# Requisitos Funcionais

Tabela de requisitos funcionais do Baluarte, ordenados por prioridade (Must Have → Should Have → Could Have). A classificação de cada requisito, sua origem e critérios de aceitação em Gherkin estão detalhados abaixo.

---

## Tabela de Requisitos

| ID    | Descrição                                                                                                                                                     | Classificação | Prioridade  | Referência        |
|-------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|-------------|-------------------|
| RF-01 | O sistema deve permitir o cadastro, edição e desativação de ativos web (URL e nome), validando o formato da URL antes de persistir o registro.               | Funcional     | Must Have   | US-001            |
| RF-02 | O sistema deve executar varredura automatizada de vulnerabilidades em um ativo selecionado, cobrindo as categorias do OWASP Top 10 2021, com barra de progresso em tempo real. | Funcional | Must Have | US-002, RN-003    |
| RF-03 | O sistema deve gerar relatório detalhado de vulnerabilidades, exibindo ID, categoria OWASP, pontuação CVSS, severidade, evidência técnica e status de cada achado. | Funcional  | Must Have   | US-003, RN-007    |
| RF-04 | O sistema deve autenticar usuários por e-mail e senha, aplicando bloqueio temporário de 15 minutos após 5 tentativas incorretas consecutivas, e expirar sessões inativas após 30 minutos. | Funcional | Must Have | US-007, RN-001 |
| RF-05 | O sistema deve permitir ao Administrador cadastrar, editar, alterar perfil e desativar usuários, aplicando as permissões RBAC imediatamente após cada alteração. | Funcional   | Must Have   | US-008, RN-002    |
| RF-06 | O sistema deve permitir a criação e o agendamento de campanhas de phishing simulado, com disparo exclusivo para e-mails internos cadastrados e rastreamento individual por link único. | Funcional | Must Have | US-004, RN-004  |
| RF-07 | O sistema deve redirecionar automaticamente o colaborador que clicar no link de phishing simulado para o módulo de treinamento correspondente ao template da campanha. | Funcional | Must Have | US-005, RN-005  |
| RF-08 | O sistema deve exibir um dashboard unificado com total de vulnerabilidades abertas por severidade, taxa de resiliência a phishing, ativos com maior risco e campanhas ativas. | Funcional | Must Have | US-006, RN-007  |
| RF-09 | O sistema deve exibir recomendações de remediação para cada vulnerabilidade, com descrição em linguagem acessível, exemplos de código seguro quando aplicável, e referências à OWASP/NIST. | Funcional | Should Have | US-009         |
| RF-10 | O sistema deve exibir resultados detalhados de campanhas encerradas, incluindo taxas de envio, abertura, clique, submissão e reporte, com filtro por departamento.   | Funcional     | Should Have | US-012, RN-006    |
| RF-11 | O sistema deve listar o histórico de varreduras e campanhas com filtro por período e permitir comparação gráfica entre dois registros do mesmo ativo.             | Funcional     | Should Have | US-010            |
| RF-12 | O sistema deve gerar e disponibilizar para download um relatório de vulnerabilidades em PDF, contendo capa, sumário executivo, lista de achados e recomendações.  | Funcional     | Should Have | US-011            |
| RF-13 | O sistema deve registrar em log de auditoria imutável todas as ações relevantes (login, varreduras, campanhas, alterações de status e gestão de usuários), com data/hora UTC e identificador do usuário. | Funcional | Must Have | RN-008 |
| RF-14 | O sistema deve bloquear o disparo de campanhas para endereços externos à organização e exibir mensagem de validação quando a tentativa for detectada.            | Funcional     | Must Have   | US-004, RN-004    |
| RF-15 | O sistema deve recalcular automaticamente a pontuação de risco do ativo sempre que o status de uma vulnerabilidade for alterado, refletindo o novo valor no dashboard. | Funcional | Must Have | US-009, RN-007  |

---

## Critérios de Aceitação (Gherkin)

### RF-01 — Cadastro e Gestão de Ativos Web
```gherkin
Dado que o Analista está autenticado e acessa a tela de Ativos
Quando preenche uma URL válida e um nome para o ativo e confirma o cadastro
Então o ativo é salvo com status "Ativo" e aparece na listagem imediatamente

Dado que o Analista tenta cadastrar uma URL com formato inválido
Quando confirma o cadastro
Então o sistema exibe mensagem de validação descritiva e não persiste o registro

Dado que um ativo existe na listagem
Quando o Analista clica em "Desativar" e confirma a ação
Então o ativo deixa de aparecer como opção de varredura, mas permanece no histórico
```

---

### RF-02 — Varredura Automatizada de Vulnerabilidades
```gherkin
Dado que o Analista selecionou um ativo com status "Ativo"
Quando clica em "Iniciar Varredura"
Então o sistema inicia a varredura e exibe barra de progresso em tempo real

Dado que a varredura foi concluída
Quando o Analista acessa o relatório gerado
Então os achados estão classificados pelas categorias do OWASP Top 10 2021 e pontuados por CVSS

Dado que um ativo já possui uma varredura em andamento
Quando o Analista tenta iniciar uma nova varredura no mesmo ativo
Então o sistema bloqueia a ação e exibe mensagem informativa sobre a varredura em curso
```

---

### RF-03 — Relatório Detalhado de Vulnerabilidades
```gherkin
Dado que uma varredura foi concluída
Quando o Analista acessa o relatório
Então cada vulnerabilidade exibe: ID, categoria OWASP, pontuação CVSS, severidade, evidência técnica (request/response ou trecho de código) e status

Dado que o relatório está sendo visualizado
Quando o Analista aplica o filtro de severidade "Crítica"
Então apenas vulnerabilidades com severidade crítica são exibidas na listagem

Dado que o relatório contém mais de 100 vulnerabilidades
Quando a página carrega
Então a interface utiliza paginação e o carregamento ocorre em até 3 segundos
```

---

### RF-04 — Autenticação Segura
```gherkin
Dado que o usuário acessa a tela de login
Quando informa e-mail e senha corretos
Então é autenticado e redirecionado para o dashboard correspondente ao seu perfil

Dado que o usuário informa senha incorreta 5 vezes consecutivas
Quando tenta uma nova tentativa de login
Então a conta é bloqueada por 15 minutos e o usuário é notificado por e-mail

Dado que o usuário está autenticado e permanece inativo por 30 minutos
Quando tenta realizar qualquer ação
Então a sessão é expirada e o sistema solicita nova autenticação
```

---

### RF-05 — Gerenciamento de Usuários e Perfis (RBAC)
```gherkin
Dado que o Administrador acessa "Gestão de Usuários"
Quando cadastra um novo usuário informando nome, e-mail e perfil
Então o usuário recebe e-mail de convite para definir sua senha

Dado que o Administrador altera o perfil de um usuário de Analista para Colaborador
Quando confirma a alteração
Então as permissões são atualizadas imediatamente, sem necessidade de novo login

Dado que há apenas um usuário com perfil Administrador ativo
Quando o Administrador tenta desativar ou excluir esse usuário
Então o sistema bloqueia a ação e exibe mensagem explicando a restrição
```

---

### RF-06 — Criar e Configurar Campanha de Phishing Simulado
```gherkin
Dado que o Analista preenche todos os campos obrigatórios da campanha (nome, datas, template e destinatários)
Quando salva a campanha
Então ela é criada com status "Agendada"

Dado que a campanha está agendada e a data de início chegou
Quando o sistema processa o disparo
Então cada destinatário recebe um e-mail de phishing simulado com link de rastreamento único

Dado que o Analista tenta salvar uma campanha sem selecionar destinatários
Quando tenta confirmar
Então o sistema bloqueia o salvamento e exibe mensagem de validação
```

---

### RF-07 — Treinamento Contextual Pós-Clique
```gherkin
Dado que o Colaborador recebeu um e-mail de phishing simulado
Quando clica no link contido no e-mail
Então é imediatamente redirecionado para a tela de revelação do phishing e apresentado ao módulo de treinamento correspondente ao template utilizado

Dado que o Colaborador conclui o módulo de treinamento
Quando finaliza o conteúdo
Então o sistema registra a conclusão e atualiza o indicador de conscientização do colaborador no dashboard

Dado que o Colaborador reporta o e-mail como suspeito antes de clicar
Quando o sistema detecta o reporte
Então o colaborador recebe feedback positivo e o evento é registrado como "Resiliência demonstrada"
```

---

### RF-08 — Dashboard Unificado de Risco
```gherkin
Dado que o usuário está autenticado
Quando acessa o Dashboard
Então visualiza: total de vulnerabilidades abertas por severidade, taxa geral de resiliência a phishing, ativos com maior pontuação de risco e campanhas ativas

Dado que o dashboard está carregado
Quando o usuário clica em um indicador de risco
Então é redirecionado para a seção correspondente (relatório ou resultados de campanha) com filtros pré-aplicados

Dado que o usuário possui perfil Gestor
Quando acessa o Dashboard
Então visualiza apenas o sumário executivo, sem acesso às configurações técnicas da plataforma
```

---

### RF-09 — Recomendações de Remediação
```gherkin
Dado que o Analista está visualizando uma vulnerabilidade no relatório
Quando clica em "Ver Remediação"
Então o sistema exibe descrição da solução em linguagem acessível, exemplos de código seguro quando aplicável e referências à OWASP Cheat Sheet e ao NIST

Dado que o Analista marca uma vulnerabilidade como "Em remediação"
Quando confirma a ação
Então o status da vulnerabilidade é atualizado no relatório e refletido no dashboard
```

---

### RF-10 — Resultados e Métricas de Campanha
```gherkin
Dado que uma campanha foi encerrada
Quando o Analista acessa os resultados
Então visualiza: total de e-mails enviados, taxa de abertura, taxa de cliques, taxa de submissão e taxa de reporte de suspeita

Dado que os resultados são visualizados
Quando o Analista aplica o filtro por departamento
Então as métricas são segmentadas por grupo organizacional correspondente
```

---

### RF-11 — Histórico de Varreduras e Campanhas
```gherkin
Dado que o Analista acessa a seção "Histórico"
Quando a página carrega
Então exibe listagem paginada de todas as varreduras e campanhas com data, ativo/campanha, status e pontuação de risco

Dado que o Analista seleciona dois registros do mesmo ativo
Quando clica em "Comparar"
Então o sistema exibe gráfico de evolução dos indicadores de segurança entre as duas varreduras selecionadas
```

---

### RF-12 — Exportação de Relatório em PDF
```gherkin
Dado que o Analista está visualizando um relatório de vulnerabilidades
Quando clica em "Exportar PDF"
Então o sistema gera e disponibiliza para download um PDF em até 10 segundos, contendo capa, sumário executivo, lista de vulnerabilidades classificadas por severidade e recomendações de remediação
```

---

### RF-13 — Log de Auditoria
```gherkin
Dado que qualquer usuário realiza uma ação relevante na plataforma (login, varredura, campanha, alteração de status ou gestão de usuários)
Quando a ação é executada
Então o sistema registra automaticamente em log de auditoria: data/hora UTC, identificador do usuário e descrição da ação

Dado que um Administrador tenta editar um registro de log existente
Quando tenta confirmar a alteração
Então o sistema bloqueia a operação e o registro permanece inalterado
```

---

### RF-14 — Restrição de Destinatários Externos
```gherkin
Dado que o Analista tenta incluir um endereço de e-mail externo à organização na lista de destinatários de uma campanha
Quando tenta salvar a campanha
Então o sistema bloqueia o salvamento e exibe mensagem explicando que apenas e-mails internos cadastrados são permitidos
```

---

### RF-15 — Recálculo Automático de Pontuação de Risco
```gherkin
Dado que o Analista altera o status de uma vulnerabilidade de "Aberta" para "Resolvida"
Quando confirma a alteração
Então o sistema recalcula automaticamente a pontuação de risco do ativo afetado e o novo valor é refletido no dashboard ao recarregar a página
```