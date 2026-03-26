# Histórias de Usuário

As histórias de usuário do Baluarte estão organizadas por módulo e ordenadas conforme a prioridade definida no Product Backlog (MoSCoW). O formato adotado é: *Como [persona], eu quero [ação], para que [valor entregue].*

---

## Módulo 1 — Análise de Vulnerabilidades

### US-001 — Cadastrar e Gerenciar Ativos Web
> *Como **Analista de Segurança**, eu quero cadastrar e gerenciar os ativos web (URLs e hosts) da organização, para que eu possa selecionar alvos de varredura de forma organizada e com controle sobre quais sistemas estão expostos à análise.*

**Prioridade:** Must Have | **Estimativa:** Médio (3–5 dias)

---

### US-002 — Executar Varredura Automatizada de Vulnerabilidades
> *Como **Analista de Segurança**, eu quero executar uma varredura automatizada em um ativo web selecionado, para que eu possa identificar vulnerabilidades com base na OWASP Top 10 sem precisar configurar ferramentas externas manualmente.*

**Prioridade:** Must Have | **Estimativa:** Grande (5–10 dias) | **Depende de:** US-001

---

### US-003 — Visualizar Relatório Detalhado de Vulnerabilidades
> *Como **Analista de Segurança**, eu quero visualizar um relatório detalhado das vulnerabilidades encontradas, para que eu possa entender a severidade, o contexto e a evidência de cada achado antes de tomar qualquer decisão de remediação.*

**Prioridade:** Must Have | **Estimativa:** Grande (5–10 dias) | **Depende de:** US-002

---

### US-009 — Visualizar Recomendações de Remediação
> *Como **Analista de Segurança**, eu quero visualizar recomendações claras de correção para cada vulnerabilidade identificada, para que eu possa orientar a equipe de desenvolvimento sem precisar consultar fontes externas.*

**Prioridade:** Should Have | **Estimativa:** Médio (3–5 dias) | **Depende de:** US-003

---

### US-011 — Exportar Relatório em PDF
> *Como **Analista de Segurança**, eu quero exportar o relatório de vulnerabilidades em PDF, para que eu possa compartilhá-lo com gestores e equipes que não têm acesso direto à plataforma.*

**Prioridade:** Should Have | **Estimativa:** Pequeno (1–3 dias) | **Depende de:** US-003

---

## Módulo 2 — Conscientização por Phishing Simulado

### US-004 — Criar e Configurar Campanha de Phishing Simulado
> *Como **Analista de Segurança**, eu quero criar e configurar campanhas de phishing simulado com templates personalizáveis, para que eu possa medir a resiliência dos colaboradores a ataques de engenharia social de forma controlada e ética.*

**Prioridade:** Must Have | **Estimativa:** Grande (5–10 dias) | **Depende de:** US-008

---

### US-005 — Receber Treinamento Contextual Após Clicar em Phishing Simulado
> *Como **Colaborador** que clicou em um link de phishing simulado, eu quero ser redirecionado automaticamente para um módulo de treinamento contextual, para que eu possa aprender a identificar esse tipo de ameaça no futuro e não cometer o mesmo erro.*

**Prioridade:** Must Have | **Estimativa:** Médio (3–5 dias) | **Depende de:** US-004

---

### US-012 — Visualizar Resultados e Métricas da Campanha
> *Como **Analista de Segurança**, eu quero visualizar os resultados detalhados de cada campanha de phishing simulado, para que eu possa mensurar a taxa de resiliência da organização e identificar grupos com maior vulnerabilidade.*

**Prioridade:** Should Have | **Estimativa:** Médio (3–5 dias) | **Depende de:** US-004

---

## Módulo Transversal — Autenticação, Administração e Dashboard

### US-007 — Autenticar-se com Segurança na Plataforma
> *Como **usuário do sistema** (Administrador, Analista ou Colaborador), eu quero me autenticar de forma segura na plataforma, para que apenas pessoas autorizadas acessem as funcionalidades correspondentes ao meu perfil.*

**Prioridade:** Must Have | **Estimativa:** Pequeno (1–3 dias)

---

### US-008 — Gerenciar Usuários e Perfis de Acesso
> *Como **Administrador**, eu quero cadastrar, editar e desativar usuários e atribuir perfis de acesso (Administrador, Analista, Colaborador), para que a plataforma seja utilizada exclusivamente por pessoas autorizadas com os privilégios adequados ao seu papel.*

**Prioridade:** Must Have | **Estimativa:** Médio (3–5 dias) | **Depende de:** US-007

---

### US-006 — Visualizar Dashboard Unificado de Risco
> *Como **Analista de Segurança** ou **Gestor**, eu quero visualizar um dashboard unificado com os indicadores de risco técnico e humano da organização, para que eu possa ter uma visão completa da postura de segurança em um único lugar, sem precisar navegar entre relatórios isolados.*

**Prioridade:** Must Have | **Estimativa:** Grande (5–10 dias) | **Depende de:** US-003, US-004

---

### US-010 — Acompanhar Histórico de Varreduras e Campanhas
> *Como **Analista de Segurança**, eu quero acessar o histórico completo de varreduras e campanhas executadas, para que eu possa acompanhar a evolução da maturidade de segurança da organização ao longo do tempo e comparar resultados entre períodos distintos.*

**Prioridade:** Should Have | **Estimativa:** Médio (3–5 dias) | **Depende de:** US-003, US-004

---

### US-013 — Configurar Alertas e Notificações Automáticas
> *Como **Analista de Segurança**, eu quero configurar alertas automáticos para eventos de risco crítico, para que eu seja notificado proativamente sem precisar verificar o dashboard manualmente o tempo todo.*

**Prioridade:** Could Have | **Estimativa:** Pequeno (1–3 dias) | **Depende de:** US-006

---

### US-014 — Integrar com Sistemas Externos via API REST
> *Como **Administrador**, eu quero que a plataforma ofereça uma API REST para integração com outros sistemas da organização, para que os dados do Baluarte possam alimentar ferramentas de SIEM, ticketing ou BI já existentes.*

**Prioridade:** Could Have | **Estimativa:** Grande (5–10 dias) | **Depende de:** US-007