# Regras de Negócio

As regras abaixo descrevem **o que o Administrador da plataforma precisa que aconteça** para que a operação do Baluarte se mantenha segura, controlada e em conformidade. Cada regra parte de uma necessidade do gestor — não da implementação técnica por trás dela.

---

| ID | O que o Administrador precisa garantir | Quando se aplica |
|---|---|---|
| **RN-001** | Que nenhum usuário consiga criar uma senha fraca. A plataforma só aceita senhas com pelo menos 8 caracteres, misturando maiúsculas, minúsculas, números e algum caractere especial. | Ao cadastrar um novo usuário ou ao alterar a senha de um usuário existente. |
| **RN-002** | Que a plataforma nunca fique sem um responsável. Sempre tem que existir pelo menos um Administrador ativo — tentar remover o último é bloqueado pelo sistema. | Ao tentar desativar ou excluir um usuário com perfil Administrador. |
| **RN-003** | Que varreduras só rodem em ativos previamente cadastrados e que estejam ativos. Não pode rodar duas varreduras ao mesmo tempo no mesmo ativo. | Ao tentar iniciar uma varredura — o sistema valida o status do ativo e a existência de varredura em andamento antes de aceitar a solicitação. |
| **RN-004** | Que campanhas de phishing simulado nunca sejam disparadas para gente de fora. Só pessoas internas cadastradas na plataforma recebem o e-mail simulado. | Ao criar ou salvar uma campanha — o sistema valida cada destinatário contra a lista de usuários internos antes de permitir o disparo. |
| **RN-005** | Que o colaborador que clicar no link de phishing receba na hora um treinamento sobre **aquele tipo específico** de ataque — não um conteúdo genérico. | Ao Colaborador clicar no link de phishing simulado — o redirecionamento imediato é acionado com base no template da campanha. |
| **RN-006** | Que os resultados individuais das campanhas (quem clicou, quem caiu) fiquem restritos a Administradores e Analistas. Cada colaborador só vê o próprio histórico. | Ao acessar os resultados de campanha — o middleware de autorização filtra os dados exibidos conforme o perfil do usuário autenticado. |
| **RN-007** | Que a pontuação de risco dos ativos sempre reflita a situação atual: assim que uma vulnerabilidade é resolvida, a pontuação se atualiza sozinha. | Ao marcar uma vulnerabilidade como resolvida e ao concluir uma nova varredura — o score CVSS agregado do ativo é recalculado automaticamente. |
| **RN-008** | Que toda ação importante na plataforma fique registrada de forma permanente. Nem o próprio Administrador consegue apagar ou alterar esses registros. | A cada ação relevante executada por qualquer perfil: login, início de varredura, criação de campanha, gestão de usuários, mudança de status de vulnerabilidade. |

---

> **Observação:** as fontes normativas (NIST, LGPD, CVSS, ISO/IEC 27001), as referências cruzadas com Histórias de Usuário (US-XXX) e os critérios técnicos detalhados de cada regra estão documentados no **Documento de Requisitos de Software (DRS)** — esta página é a visão de gestão da operação.
