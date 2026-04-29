A ideia do **Baluarte** veio de uma frustração real: empresas de médio porte vivem com dois problemas sérios de segurança ao mesmo tempo, mas quase nunca conseguem atacar os dois juntos. De um lado, as aplicações web têm brechas técnicas — SQLi, XSS, essas coisas do OWASP Top 10 que todo mundo conhece mas pouca gente realmente verifica nos próprios sistemas. Do outro, os funcionários continuam caindo em phishing porque nunca receberam um treinamento que fizesse sentido pra eles.

O problema é que tratar esses dois vetores separadamente cria um ponto cego enorme. Você pode ter uma aplicação parcialmente remediada e ao mesmo tempo um colaborador que entrega as credenciais no primeiro e-mail suspeito que chega. Sem uma visão integrada, é impossível saber qual dos dois riscos está te deixando mais exposto agora.

O objetivo do Baluarte é resolver isso: uma plataforma só que varre vulnerabilidades técnicas, simula campanhas de phishing controlado e mostra tudo num dashboard unificado — com relatórios que qualquer analista consegue entender e recomendações de correção em linguagem acessível, sem precisar de um time dedicado de segurança pra interpretar os resultados.

O público-alvo são empresas de médio porte que sabem que têm um problema de segurança mas não têm estrutura (nem orçamento) pra usar Nessus, Qualys ou KnowBe4 — que são ótimas ferramentas, mas caras e complexas demais pra quem não tem um SOC interno.

---

## O que o sistema cobre

| Módulo | O que faz |
|---|---|
| **Análise de Vulnerabilidades** | Varre aplicações web pelo OWASP Top 10, classifica os achados por severidade via CVSS e gera relatórios com evidências concretas |
| **Phishing Simulado** | Cria e dispara campanhas controladas, rastreia quem clicou e redireciona imediatamente pro treinamento certo |
| **Dashboard Unificado** | Consolida risco técnico e humano num painel só — tanto pra quem opera quanto pra quem precisa tomar decisão |
| **Administração (RBAC)** | Gerencia usuários e ativos com três perfis de acesso: Administrador, Analista e Colaborador |

---

## Contexto que motivou o projeto

Segundo o IBM Cost of a Data Breach 2023, o custo médio de uma violação chegou a **US$ 4,45 milhões**. O Brasil ficou em segundo lugar na América Latina em tentativas de ataque no primeiro semestre de 2023, com mais de 103 bilhões de tentativas registradas (Fortinet, 2023). E o Verizon DBIR 2023 mostra que **74% das violações envolveram o fator humano** — phishing e engenharia social na grande maioria dos casos.

Mesmo com esse cenário, as ferramentas boas são inacessíveis pra quem não tem equipe especializada. Ferramentas gratuitas como OWASP ZAP e GoPhish até resolvem partes do problema, mas são separadas, exigem configuração manual e não se conversam. O Baluarte nasceu pra fechar essa lacuna.
