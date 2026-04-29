| ID | Título da Regra | Descrição da Restrição / Diretriz |
| --- | --- | --- |
| **RN-001** | Política de Senhas | Toda conta exige senha com no mínimo 8 caracteres combinando letras maiúsculas, minúsculas, números e ao menos um caractere especial. Senhas fora do padrão são rejeitadas no cadastro e na alteração. |
| **RN-002** | Continuidade Administrativa | A plataforma deve ter ao menos um Administrador ativo a qualquer momento. A exclusão ou desativação do último Administrador é bloqueada pelo sistema. |
| **RN-003** | Restrição de Varredura | Varreduras só podem ser iniciadas em ativos com status *Ativo*. Não é permitido executar duas varreduras simultâneas no mesmo ativo. |
| **RN-004** | Escopo de Phishing | Campanhas de phishing simulado só podem ser disparadas para e-mails cadastrados internamente na plataforma. O envio para endereços externos é vedado. |
| **RN-005** | Contextualização do Treinamento | Ao clicar no link de phishing simulado, o Colaborador deve ser redirecionado imediatamente para o módulo de treinamento específico ao tipo de ataque da campanha. |
| **RN-006** | Sigilo de Resultados | Dados individuais de interação com campanhas (quem abriu, clicou ou submeteu dados) são visíveis apenas para Administradores e Analistas. Colaboradores visualizam apenas o próprio histórico. |
| **RN-007** | Cálculo Dinâmico de Risco | A pontuação de risco de um ativo é calculada pela soma ponderada das pontuações CVSS v3.1 das vulnerabilidades abertas e recalculada a cada mudança de status. Faixas: Crítico (≥ 9,0), Alto (7,0–8,9), Médio (4,0–6,9), Baixo (< 4,0). |
| **RN-008** | Log de Auditoria Imutável | Toda ação relevante (login, varredura, campanha, mudança de status, gestão de usuários) é registrada em log imutável com timestamp UTC e identificador do executor. Nenhum perfil pode editar ou excluir esses registros. |
