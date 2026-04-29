## 2.1. Varredura Automatizada de Vulnerabilidades Web — RN-003, RN-007

Detecção e classificação de vulnerabilidades em aplicações web com base no OWASP Top 10 2021.

- **Cobertura técnica:** SQLi, XSS, CSRF, Broken Access Control, Security Misconfiguration e demais categorias do OWASP Top 10 2021.
- **Pontuação de risco:** Cada achado é avaliado pelo CVSS v3.1, gerando faixas de severidade: Crítico (≥ 9,0), Alto (7,0–8,9), Médio (4,0–6,9), Baixo (< 4,0).
- **Restrição operacional:** A varredura só pode ser iniciada em ativos com status *Ativo*. Não são permitidas duas varreduras simultâneas no mesmo ativo (RN-003).

---

## 2.2. Relatórios Técnicos com Evidências e Recomendações — RN-007

Geração de relatórios detalhados por varredura, com evidências concretas e orientações de correção.

- **Conteúdo do relatório:** Categoria OWASP, pontuação CVSS, descrição técnica, evidência (request/response ou trecho de código afetado) e link pra referência oficial.
- **Recomendações de correção:** Cada vulnerabilidade vem acompanhada de uma sugestão de correção com exemplo de código seguro, referências ao OWASP Cheat Sheet e NIST.
- **Exportação:** O relatório pode ser exportado em PDF com sumário executivo para apresentação à gestão.

---

## 2.3. Campanhas de Phishing Simulado com Rastreamento Individual — RN-004, RN-005, RN-006

Módulo para criação, disparo e monitoramento de campanhas de engenharia social controladas.

- **Criação de campanhas:** Templates personalizáveis com agendamento de disparo e seleção de destinatários internos.
- **Restrição ética:** Campanhas só podem ser enviadas para e-mails cadastrados internamente na plataforma (RN-004). Endereços externos são bloqueados.
- **Rastreamento:** Acompanhamento em tempo real de e-mails enviados, abertos, links clicados e dados submetidos — com dados individuais visíveis apenas para Administradores e Analistas (RN-006).

---

## 2.4. Treinamento Contextual Pós-Clique — RN-005

Redirecionamento imediato para módulo educacional específico ao tipo de ataque simulado.

- **Especificidade do conteúdo:** O treinamento exibido é determinado pelo template da campanha — uma simulação baseada em urgência gera um módulo sobre como reconhecer urgência artificial.
- **Timing:** O redirecionamento acontece imediatamente após o clique, aproveitando o momento de maior receptividade ao aprendizado.

---

## 2.5. Dashboard Unificado de Risco Técnico e Humano — RN-006, RN-007

Painel consolidado que reúne os indicadores dos dois módulos numa visão única.

- **Indicadores de risco técnico:** Vulnerabilidades abertas por severidade, ativos com maior pontuação CVSS e evolução histórica do risco.
- **Indicadores de risco humano:** Taxa de cliques em campanhas de phishing e progresso nos treinamentos por colaborador.
- **Visão por perfil:** Colaboradores visualizam apenas o próprio histórico. Analistas e Administradores têm acesso à visão consolidada (RN-006).

---

## 2.6. Histórico e Evolução de Varreduras e Campanhas — RN-008

Registro persistente de todas as atividades realizadas na plataforma para acompanhamento da maturidade de segurança.

- **Retenção de dados:** Todo evento relevante é registrado em log imutável com timestamp UTC e identificador do executor (RN-008).
- **Comparação temporal:** O sistema permite comparar indicadores de dois períodos distintos do mesmo ativo para evidenciar evolução.

---

## 2.7. Autenticação Segura e Controle de Acesso por Perfil (RBAC) — RN-001, RN-002

Mecanismo de autenticação com gerenciamento de sessões e restrição de funcionalidades por perfil de usuário.

- **Perfis de usuário:**
  - `Administrador`: Gerencia usuários, ativos e configurações da plataforma.
  - `Analista de Segurança`: Executa varreduras e cria campanhas de phishing.
  - `Colaborador`: Recebe campanhas e acessa o próprio histórico de treinamentos.
- **Regras de sessão:** Autenticação via JWT com expiração de 30 minutos por inatividade e bloqueio de conta após 5 tentativas incorretas (RN-001).
- **Integridade administrativa:** A plataforma garante ao menos um Administrador ativo a qualquer momento (RN-002).

---

## 2.8. Conformidade com a LGPD — RN-004, RN-006

Tratamento de dados pessoais dos colaboradores em conformidade com a Lei Geral de Proteção de Dados.

- **Finalidade explícita:** Dados coletados nas campanhas de phishing têm uso restrito ao módulo de conscientização interna.
- **Acesso controlado:** Resultados individuais são acessíveis apenas por Administradores e Analistas (RN-006).
- **Direito ao esquecimento:** O sistema permite exclusão completa dos dados de um colaborador mediante solicitação, com prazo máximo de 24 horas.

---

## 2.9. Implantação Simplificada via Docker — RNF-009

Empacotamento da plataforma para deploy sem configuração manual de dependências.

- **Execução:** Um único comando (`docker-compose up`) sobe o backend, frontend e banco de dados em qualquer ambiente Linux compatível.
- **Independência:** Nenhuma dependência precisa ser instalada manualmente no host.
