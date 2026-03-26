# Regras de Negócio

As regras de negócio do Baluarte expressam as políticas, restrições e condições que governam o uso da plataforma. Elas refletem obrigações do domínio de segurança, conformidade legal e continuidade operacional — independente de como cada funcionalidade é implementada tecnicamente.

---

## RN-001 — Política de Senhas

O processo de criação ou alteração de credenciais exige que a senha atenda a critérios mínimos de complexidade: pelo menos 8 caracteres, combinando letras maiúsculas, minúsculas, números e ao menos um caractere especial. Senhas que não atendam a esses requisitos devem ser rejeitadas imediatamente, antes de qualquer persistência.

> **Base:** NIST SP 800-63B, Seção 5.1 — Memorized Secrets.

---

## RN-002 — Garantia de Continuidade Administrativa

A organização deve ter ao menos um usuário com perfil Administrador ativo na plataforma em todo momento. Operações que resultem na remoção ou desativação do último Administrador devem ser bloqueadas pelo sistema, preservando a capacidade de gestão da plataforma.

> **Base:** Política interna de continuidade operacional.

---

## RN-003 — Controle de Varreduras em Ativos

Uma varredura técnica só pode ser iniciada em ativos com status "Ativo". Ativos desativados não podem ser selecionados como alvo. Além disso, não é permitido executar duas varreduras simultâneas sobre o mesmo ativo — o processo exige conclusão ou cancelamento explícito antes de uma nova execução.

> **Base:** Política de uso seguro da plataforma.

---

## RN-004 — Restrição de Destinatários em Campanhas de Phishing

Campanhas de phishing simulado só podem ser disparadas para endereços de e-mail previamente cadastrados pelo Administrador. O envio para endereços externos à organização é expressamente vedado, tanto por questões éticas quanto por exigência legal.

> **Base:** LGPD, Art. 6º (Finalidade e Adequação); Ética em testes de segurança.

---

## RN-005 — Treinamento Obrigatório Pós-Clique

Ao interagir com um link de phishing simulado, o colaborador deve ser imediatamente redirecionado para o módulo de treinamento associado ao template da campanha. O conteúdo exibido deve ser específico ao tipo de engano utilizado na simulação (ex.: apelo de urgência, autoridade, recompensa).

> **Base:** Boas práticas de Security Awareness Training (SANS Institute).

---

## RN-006 — Privacidade nos Resultados de Campanhas

Os registros individuais de interação com campanhas de phishing (quem abriu, clicou ou submeteu dados) são acessíveis apenas por usuários com perfil Administrador ou Analista. Colaboradores têm acesso somente ao próprio histórico. Todo tratamento desses dados deve estar em conformidade com a LGPD.

> **Base:** LGPD, Art. 6º, 7º e 18º; Política RBAC da plataforma.

---

## RN-007 — Cálculo da Pontuação de Risco por Ativo

A pontuação de risco de um ativo é calculada com base na soma ponderada das pontuações CVSS de suas vulnerabilidades em aberto, resultando em uma das quatro faixas: **Crítico** (≥ 9.0), **Alto** (7.0–8.9), **Médio** (4.0–6.9) ou **Baixo** (< 4.0). O recálculo deve ocorrer automaticamente sempre que o status de uma vulnerabilidade for alterado.

> **Base:** CVSS v3.1 (FIRST.org).

---

## RN-008 — Log de Auditoria Imutável

Toda ação relevante executada na plataforma deve ser registrada em log de auditoria com data/hora em UTC, identificador do usuário e descrição da ação. Esses registros devem ser imutáveis — qualquer tentativa de edição deve ser bloqueada — e devem ser retidos por no mínimo 12 meses.

> **Base:** ISO/IEC 27001, Controle A.12.4; LGPD.