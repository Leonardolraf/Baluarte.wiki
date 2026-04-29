Este documento define as personas do sistema e as necessidades mapeadas de cada perfil de usuário, com rastreabilidade para as Regras de Negócio (RN) e os Objetivos Específicos.

## 4.1 Personas

| ID | Perfil | Descrição |
| --- | --- | --- |
| **P01** | **Administrador** | Responsável pela gestão da plataforma: cadastra usuários, gerencia ativos, configura permissões e acompanha o log de auditoria. Tem visão completa de todos os módulos e indicadores. |
| **P02** | **Analista de Segurança** | Usuário técnico que opera as varreduras de vulnerabilidades e as campanhas de phishing simulado. Interpreta os relatórios, aplica filtros e orienta o time de desenvolvimento nas correções. |
| **P03** | **Colaborador** | Funcionário da organização que é alvo das campanhas educacionais. Acessa apenas o próprio histórico de treinamentos e o sumário personalizado no dashboard. |

---

## 4.2 Backlog de Histórias de Usuário

| ID | Título | Como [perfil], eu quero [ação], para que [valor/objetivo]. |
| --- | --- | --- |
| **US-001** | Gestão de Ativos | Como **Analista**, quero cadastrar e gerenciar as URLs e hosts da organização para ter um lugar organizado de onde escolher os alvos de varredura. |
| **US-002** | Execução de Varredura | Como **Analista**, quero rodar uma varredura automática num ativo cadastrado para identificar vulnerabilidades do OWASP Top 10 sem precisar configurar ferramentas externas. |
| **US-003** | Relatório de Vulnerabilidades | Como **Analista**, quero ver um relatório detalhado dos achados para entender exatamente o que foi encontrado, quão grave é e onde está a evidência. |
| **US-004** | Campanhas de Phishing | Como **Analista**, quero criar campanhas de phishing simulado com templates personalizáveis para medir se os colaboradores saberiam identificar esse tipo de ataque na vida real. |
| **US-005** | Treinamento Pós-Clique | Como **Colaborador**, quero receber um treinamento específico ao ataque que acabei de sofrer para entender exatamente o que deveria ter feito diferente. |
| **US-006** | Dashboard Unificado | Como **Analista** ou **Administrador**, quero visualizar num único painel o risco técnico e humano da organização para tomar decisões de segurança com base em dados consolidados. |
| **US-007** | Autenticação Segura | Como **usuário do sistema**, quero me autenticar de forma segura na plataforma para que apenas usuários autorizados acessem as funcionalidades do seu perfil. |
| **US-008** | Gestão de Usuários | Como **Administrador**, quero gerenciar usuários e seus perfis de acesso para controlar quem pode fazer o quê na plataforma. |
| **US-009** | Recomendações de Correção | Como **Analista**, quero ver recomendações de como corrigir cada vulnerabilidade para conseguir orientar o time de desenvolvimento sem precisar pesquisar em fontes externas. |
| **US-010** | Histórico de Varreduras e Campanhas | Como **Analista** ou **Administrador**, quero acompanhar o histórico completo de varreduras e campanhas para enxergar a evolução da maturidade de segurança ao longo do tempo. |
| **US-011** | Exportação de Relatório em PDF | Como **Analista**, quero exportar o relatório em PDF para compartilhar com gestores e outros times que não têm login na plataforma. |
| **US-012** | Métricas de Campanha | Como **Analista**, quero visualizar os resultados detalhados de cada campanha para entender quais perfis e departamentos têm maior vulnerabilidade ao phishing. |
| **US-013** | Alertas de Risco | Como **Administrador**, quero configurar alertas automáticos para ser notificado quando um ativo atingir pontuação de risco crítica ou alta. |
