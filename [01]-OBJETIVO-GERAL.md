# Objetivo Geral

O **Baluarte** é uma plataforma web integrada de segurança ofensiva e conscientização, voltada a empresas de médio porte que precisam reduzir simultaneamente o risco técnico das aplicações e o risco humano associado a phishing — sem depender de um time interno de segurança nem de ferramentas pagas de mercado.

---

## 1. Problema que motivou o projeto

Empresas de médio porte costumam carregar dois problemas de segurança ao mesmo tempo:

- **Risco técnico** — aplicações web com brechas conhecidas (SQLi, XSS, falhas de controle de acesso) que nunca foram verificadas de forma sistemática.
- **Risco humano** — colaboradores caindo em phishing porque nunca receberam um treinamento prático e contextual.

Tratar esses dois vetores em ferramentas separadas cria um ponto cego: o gestor não consegue saber, num único lugar, qual dos dois está deixando a organização mais exposta agora.

---

## 2. O que o Baluarte faz

A plataforma resolve o problema acima reunindo, num único sistema:

- Varredura automatizada de vulnerabilidades em aplicações web.
- Campanhas de phishing simulado para medir a maturidade dos colaboradores.
- Dashboard unificado que consolida risco técnico e risco humano.
- Relatórios em linguagem acessível, com recomendações de correção que qualquer desenvolvedor consegue seguir.

---

## 3. Para quem o sistema foi pensado

O público-alvo são **empresas de médio porte** que reconhecem ter um problema de segurança, mas não têm estrutura — nem orçamento — para adotar ferramentas como Nessus, Qualys ou KnowBe4. São organizações sem SOC interno e sem time dedicado de segurança, onde o gestor de TI acumula a função de avaliar riscos da plataforma.

---

## 4. Módulos do sistema

| Módulo | O que faz |
|---|---|
| **Análise de Vulnerabilidades** | Varre aplicações web pelo OWASP Top 10, classifica os achados por severidade e gera relatórios com evidências concretas |
| **Phishing Simulado** | Cria e dispara campanhas controladas, rastreia quem clicou e redireciona imediatamente para o treinamento certo |
| **Dashboard Unificado** | Consolida risco técnico e humano num painel só — tanto para quem opera quanto para quem decide |
| **Administração (RBAC)** | Gerencia usuários e ativos com três perfis: Administrador, Analista e Colaborador |

---

## 5. Justificativa do projeto

Os números mostram que o problema é real e crescente:

- O custo médio de uma violação de dados chegou a **US$ 4,45 milhões** (IBM, Cost of a Data Breach Report 2023).
- O Brasil foi o segundo país da América Latina em tentativas de ataque no primeiro semestre de 2023, com mais de **103 bilhões de tentativas** registradas (Fortinet, 2023).
- **74% das violações** envolveram o fator humano — phishing e engenharia social na grande maioria dos casos (Verizon Data Breach Investigations Report 2023).

Mesmo nesse cenário, as boas ferramentas continuam inacessíveis para quem não tem equipe especializada. Soluções gratuitas como OWASP ZAP e GoPhish até resolvem partes isoladas do problema, mas são separadas, exigem configuração manual e não conversam entre si. O Baluarte nasce para fechar essa lacuna num único sistema acessível.
