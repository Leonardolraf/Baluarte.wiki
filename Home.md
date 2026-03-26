# 🏰 Baluarte — Wiki do Projeto

Bem-vindo à documentação do **Baluarte**, uma plataforma integrada de segurança ofensiva e educacional desenvolvida como Trabalho de Conclusão de Curso em Engenharia de Software na Universidade Católica de Brasília.

---

## O que é o Baluarte?

O Baluarte une, em um único sistema, duas frentes que normalmente vivem separadas nas organizações: a **análise técnica de vulnerabilidades em aplicações web** e a **simulação de campanhas de phishing para conscientização dos colaboradores**. A ideia é simples — não adianta remediar o código se o funcionário entrega as credenciais no primeiro e-mail suspeito que chega. O Baluarte trata os dois riscos juntos, num dashboard unificado e com relatórios que qualquer analista consegue entender.

O público-alvo são empresas de médio porte que reconhecem que têm um problema de segurança, mas não têm orçamento nem estrutura para usar ferramentas enterprise como Nessus, Qualys ou KnowBe4.

---

## Módulos do sistema

| Módulo | Descrição |
|---|---|
| **Análise de Vulnerabilidades** | Varredura automatizada baseada no OWASP Top 10 2021, com classificação por CVSS e relatórios com evidências |
| **Phishing Simulado** | Criação e disparo de campanhas controladas para colaboradores internos, com rastreamento individual |
| **Treinamento Contextual** | Redirecionamento automático para módulos de treinamento específicos ao tipo de ataque simulado |
| **Dashboard Unificado** | Consolidação de risco técnico e humano em uma única interface |
| **Administração (RBAC)** | Gestão de usuários e ativos com três perfis: Administrador, Analista e Colaborador |

---

## Equipe

| Nome | Papel |
|---|---|
| Leonardo Rodrigues | Especialista em Cibersegurança / Desenvolvedor |
| Edson Marcelino | Engenheiro de Dados / Arquiteto de Software |

---

## Navegação da Wiki

| Página | Conteúdo |
|---|---|
| [Objetivo Geral](./Objetivo-Geral) | O propósito macro do sistema e o problema que ele resolve |
| [Objetivos Específicos](./Objetivos-Específicos) | As entregas concretas que o Baluarte precisa realizar |
| [Regras de Negócio](./Regras-de-Negócio) | Políticas, restrições e obrigações do domínio |
| [Histórias de Usuário](./Histórias-de-Usuário) | O que cada perfil de usuário precisa fazer e por quê |
| [Requisitos Funcionais](./Requisitos-Funcionais) | O que o sistema deve fazer, com critérios de aceitação em Gherkin |

---

## Perfis de usuário

O Baluarte opera com três perfis de acesso:

- **Administrador** — configura a plataforma, cadastra usuários e ativos, e tem visão completa de todos os dados
- **Analista de Segurança** — executa varreduras, cria campanhas de phishing e interpreta relatórios
- **Colaborador** — recebe as campanhas de phishing simulado e passa pelos módulos de treinamento

---

## Tecnologias e conformidade

O sistema foi projetado com os seguintes compromissos:

- Varreduras baseadas no **OWASP Top 10 2021**
- Pontuação de severidade via **CVSS v3.1**
- Recomendações de remediação com referência a **OWASP Cheat Sheets** e **NIST SP 800-61**
- Conformidade com a **LGPD** (Lei nº 13.709/2018) no tratamento dos dados dos colaboradores
- Autenticação via **JWT** com controle de acesso baseado em perfis (**RBAC**)
- Deploy via **Docker** com `docker-compose`
- Logs de auditoria imutáveis conforme **ISO/IEC 27001**

---

## Sobre o projeto

O Baluarte foi desenvolvido no contexto da disciplina de **Análise e Projeto de Software** da Universidade Católica de Brasília. Toda a documentação desta wiki foi produzida e validada pela equipe, com suporte pontual de ferramentas de IA generativa devidamente declarado nos documentos de visão e requisitos.

> *"74% das violações de dados envolveram o fator humano."* — Verizon DBIR 2023

Esse número foi uma das motivações centrais do projeto. O Baluarte existe para que organizações de médio porte consigam enxergar e reduzir sua exposição — tanto no código quanto nas pessoas.