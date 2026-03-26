# Plano de Qualidade

> **Projeto:** Baluarte
> **Versão:** 1.0
> **Data:** 2026
> **Fundamentação normativa:** ISO/IEC 25010 (SQuaRE — Systems and Software Quality Requirements and Evaluation)

---

## Sumário

1. [Introdução](#1-introdução)
2. [Contexto do projeto](#2-contexto-do-projeto)
3. [Índice pretendido para os atributos de qualidade](#3-índice-pretendido-para-os-atributos-de-qualidade)
   - 3.1 [Atributos selecionados e justificativas](#31-atributos-selecionados-e-justificativas)
   - 3.2 [Metas quantitativas por atributo](#32-metas-quantitativas-por-atributo)
   - 3.3 [Índice Global de Qualidade (IQG)](#33-índice-global-de-qualidade-iqg)
4. [Metodologia para validação do índice obtido](#4-metodologia-para-validação-do-índice-obtido)
   - 4.1 [Métricas utilizadas por atributo](#41-métricas-utilizadas-por-atributo)
   - 4.2 [Ferramentas e procedimentos de medição](#42-ferramentas-e-procedimentos-de-medição)
   - 4.3 [Processo de validação](#43-processo-de-validação)
5. [Métodos recomendáveis em contexto profissional, inviáveis no projeto](#5-métodos-recomendáveis-em-contexto-profissional-inviáveis-no-projeto)
6. [Declaração de uso ético e responsável de IA](#6-declaração-de-uso-ético-e-responsável-de-ia)

---

## 1. Introdução

Este documento define o Plano de Qualidade do **Baluarte**, uma plataforma integrada de segurança ofensiva e educacional desenvolvida como Trabalho de Conclusão de Curso em Engenharia de Software na Universidade Católica de Brasília. O Baluarte reúne dois módulos complementares — análise automatizada de vulnerabilidades em aplicações web e simulação de campanhas de phishing para conscientização de colaboradores — em uma interface única voltada a empresas de médio porte.

O objetivo deste plano é estabelecer, de forma estruturada e mensurável, os critérios de qualidade que o sistema deve satisfazer, bem como os procedimentos adotados para aferição, consolidação e validação desses critérios. O plano é fundamentado no modelo de qualidade de produto definido pela **ISO/IEC 25010**, adaptado ao contexto acadêmico do projeto — equipe de dois integrantes, ambiente de desenvolvimento local e ausência de usuários finais reais durante o desenvolvimento.

> Este plano não tem a pretensão de declarar conformidade formal com a norma ISO/IEC 25010. Ele usa o modelo como referência para seleção e mensuração dos atributos mais relevantes ao tipo de sistema desenvolvido.

---

## 2. Contexto do projeto

O Baluarte é organizado em dois módulos principais — Análise de Vulnerabilidades e Conscientização por Phishing Simulado — além de um núcleo transversal que inclui autenticação com RBAC (três perfis: Administrador, Analista e Colaborador), gestão de ativos web e dashboard unificado de risco.

Do ponto de vista técnico, a plataforma processa dados sensíveis de segurança (relatórios de vulnerabilidades com classificação CVSS, evidências de ataques simulados) e dados pessoais de colaboradores (interações com campanhas de phishing), o que torna segurança e conformidade com a LGPD aspectos não negociáveis desde o design. Do ponto de vista do uso, o público-alvo são analistas de TI de médio porte que não necessariamente têm formação especializada em segurança ofensiva, o que exige atenção especial à usabilidade.

---

## 3. Índice Pretendido para os Atributos de Qualidade

### 3.1 Atributos selecionados e justificativas

Dos nove atributos definidos pela ISO/IEC 25010, cinco foram selecionados com base na relevância para o tipo de sistema, no perfil do público-alvo e na verificabilidade dentro do contexto acadêmico do projeto.

| Atributo | Peso | Justificativa |
|---|:---:|---|
| **Adequação Funcional** | 30% | Todas as funcionalidades previstas do Baluarte devem estar implementadas e funcionando corretamente. Sem isso nenhum outro atributo faz sentido. |
| **Segurança** | 25% | A plataforma lida com dados sensíveis de vulnerabilidades e de colaboradores. Controles de autenticação, autorização e proteção de dados são críticos. |
| **Confiabilidade** | 20% | Varreduras e campanhas precisam executar sem erros silenciosos. Um sistema que quebra no meio de uma operação é inútil no contexto de segurança. |
| **Capacidade de Interação** | 15% | O público-alvo são analistas sem background avançado. Fluxos confusos e falta de feedback comprometem diretamente o uso correto da plataforma. |
| **Manutenibilidade** | 10% | Projeto desenvolvido por equipe de dois. Código desorganizado inviabiliza a colaboração e eleva o risco de defeitos a cada entrega. |

#### Atributos descartados

Os demais atributos da norma foram conscientemente descartados:

- **Compatibilidade:** o Baluarte não integra APIs externas nem opera em ambiente compartilhado com outros sistemas.
- **Eficiência de Desempenho:** em ambiente de desenvolvimento local sem carga real, métricas de desempenho têm pouca significância.
- **Flexibilidade:** o escopo é fixo e sem necessidade de implantação em ambientes distintos ou absorção de carga variável.
- **Safety:** o sistema não opera em domínio crítico para vidas, saúde ou meio ambiente. O atributo Safety da ISO/IEC 25010 é destinado a sistemas embarcados, médicos e industriais.

---

### 3.2 Metas quantitativas por atributo

| Atributo | Métricas principais | Meta mínima | Classificação |
|---|---|:---:|:---:|
| Adequação Funcional | Taxa de funcionalidades implementadas / aprovação em testes funcionais / ausência de falhas críticas | IF ≥ 70 | Crítico |
| Segurança | Cobertura de autenticação e autorização / ausência de credenciais expostas / queries parametrizadas | IS ≥ 70 | Crítico |
| Confiabilidade | Taxa de operações CRUD sem erro / ausência de exceções não tratadas / consistência de dados | IC ≥ 65 | Relevante |
| Capacidade de Interação | Taxa de conclusão de tarefas / presença de feedback em ações críticas / validação de formulários | ICI ≥ 60 | Relevante |
| Manutenibilidade | Separação de responsabilidades / ausência de funções longas / cobertura de endpoints no Postman | IM ≥ 60 | Relevante |

---

### 3.3 Índice Global de Qualidade (IQG)

O IQG é calculado em escala de 0 a 100 pontos, resultado da média ponderada dos índices individuais de cada atributo:

```
IQG = (IF × 0,30) + (IS × 0,25) + (IC × 0,20) + (ICI × 0,15) + (IM × 0,10)
```

Onde:
- `IF` = Índice de Adequação Funcional (0–100)
- `IS` = Índice de Segurança (0–100)
- `IC` = Índice de Confiabilidade (0–100)
- `ICI` = Índice de Capacidade de Interação (0–100)
- `IM` = Índice de Manutenibilidade (0–100)

#### Tabela de pesos e mínimos

| Atributo | Peso | Índice mínimo | Classificação |
|---|:---:|:---:|:---:|
| Adequação Funcional | 30% | **70** | Crítico |
| Segurança | 25% | **70** | Crítico |
| Confiabilidade | 20% | 65 | Relevante |
| Capacidade de Interação | 15% | 60 | Relevante |
| Manutenibilidade | 10% | 60 | Relevante |
| **Total** | **100%** | **IQG ≥ 70** | — |

#### Critérios de aceitação

- **IQG ≥ 70 pontos:** condição necessária para aceitação do sistema.
- **IF ≥ 70 e IS ≥ 70 (atributos críticos):** condição independente do IQG. Reprovação em qualquer um implica não aceitação do sistema, independentemente da média global.
- **IC, ICI e IM ≥ 60 (atributos relevantes):** valores abaixo do mínimo não bloqueiam a aceitação isoladamente, mas exigem plano de ação documentado.

#### Escala de classificação do IQG

| Faixa | Classificação |
|:---:|:---:|
| 90 – 100 | Excelente |
| 80 – 89 | Bom |
| 70 – 79 | Adequado (aceitável) |
| 60 – 69 | Insuficiente (requer melhorias) |
| Abaixo de 60 | Reprovado |

---

## 4. Metodologia para Validação do Índice Obtido

### 4.1 Métricas utilizadas por atributo

#### Adequação Funcional

A razão de ser primária do Baluarte é disponibilizar um conjunto bem definido de funcionalidades — varreduras, campanhas de phishing, relatórios, dashboard, autenticação e gestão de ativos. Sem a correta implementação dessas funções, nenhum outro atributo tem relevância.

| Métrica | Como apurar | Meta mínima |
|---|---|:---:|
| Taxa de funcionalidades implementadas | (Funcionalidades entregues / Funcionalidades planejadas) × 100 | ≥ 90% |
| Taxa de aprovação em testes funcionais | (Casos aprovados / Total de casos executados) × 100 | ≥ 85% |
| Ausência de falhas críticas em fluxos principais | Contagem de falhas que impedem completamente um fluxo principal | 0 falhas críticas |
| Consistência dos resultados de consulta e relatório | Verificação manual entre dados inseridos e dados exibidos | 100% de consistência |

**Cálculo:**
```
IF = (0,35 × taxa_implementadas) + (0,40 × taxa_aprovacao_testes) + (0,25 × ausencia_criticas)
```

O fator `ausencia_criticas` assume valor 100 se nenhuma falha crítica for registrada, e 0 se houver ao menos uma falha crítica em fluxo principal.

---

#### Segurança

A plataforma realiza autenticação de usuários, controla permissões via RBAC e armazena dados sensíveis de segurança e dados pessoais de colaboradores. A ausência de controles adequados pode resultar em acesso não autorizado e violação da LGPD.

| Métrica | Como apurar | Meta mínima |
|---|---|:---:|
| Autenticação funcional e obrigatória | Verificar que todas as rotas protegidas exigem sessão autenticada | 100% das rotas |
| Controle de autorização por perfil (RBAC) | Verificar que usuários sem permissão não acessam funcionalidades restritas | 0 brechas identificadas |
| Ausência de credenciais expostas no repositório | Inspeção do Git: ausência de senhas, tokens ou chaves em texto claro | 0 ocorrências |
| Proteção contra injeção de dados | Verificar uso de prepared statements ou ORM parametrizado em todas as queries | 100% das queries |
| Ausência de dados sensíveis em logs e respostas | Verificar que senhas e tokens não aparecem em respostas de API ou logs | 0 ocorrências |

**Cálculo:**
```
IS = (0,25 × autenticacao) + (0,30 × autorizacao) + (0,15 × credenciais) + (0,20 × injecao) + (0,10 × logs)
```

---

#### Confiabilidade

Um sistema de segurança que falha no meio de uma varredura ou de uma campanha perde a confiança do operador imediatamente. As operações principais precisam ser executadas de forma consistente e sem erros silenciosos.

| Métrica | Como apurar | Meta mínima |
|---|---|:---:|
| Taxa de operações CRUD executadas sem erro | (Operações bem-sucedidas / Operações executadas) × 100 em sessão de teste | ≥ 95% |
| Ausência de exceções não tratadas expostas ao usuário | Contagem de exceções que resultam em tela de erro genérica ou quebra da interface | ≤ 2 ocorrências |
| Consistência dos dados após operações | Verificação de que dados inseridos, editados ou excluídos refletem o estado real do banco | 100% de consistência |
| Disponibilidade durante sessão de avaliação | Sistema acessível e funcional durante toda a sessão de testes, sem quedas não programadas | 100% da sessão |

**Cálculo:**
```
IC = (0,40 × taxa_sem_erro) + (0,30 × erros_tratados) + (0,30 × consistencia_dados)
```

---

#### Capacidade de Interação

O público-alvo são analistas de TI que não necessariamente têm formação em segurança ofensiva. Fluxos confusos e falta de feedback comprometem diretamente o uso correto — e aumentam o risco de erro operacional numa plataforma que por natureza executa ações sensíveis.

| Métrica | Como apurar | Meta mínima |
|---|---|:---:|
| Taxa de conclusão de tarefas sem auxílio externo | (Tarefas concluídas sem orientação / Total avaliado) × 100, via checklist com avaliador | ≥ 80% |
| Presença de feedback em ações críticas | Verificar mensagem de confirmação/erro em: login, cadastro, edição, exclusão e busca | 100% das ações críticas |
| Validação de campos em formulários | Verificar que campos obrigatórios e formatos são validados antes do envio (front e back) | 100% dos formulários |
| Clareza das informações exibidas | Checklist: rótulos descritivos, hierarquia visual clara, ausência de termos técnicos sem contexto | ≥ 80% dos itens |

**Cálculo:**
```
ICI = (0,30 × taxa_conclusao) + (0,30 × feedback) + (0,20 × validacao) + (0,20 × clareza)
```

---

#### Manutenibilidade

Num projeto desenvolvido por dois integrantes ao longo do semestre, código desorganizado eleva o risco de defeitos a cada alteração e dificulta a colaboração. A manutenibilidade é diretamente verificável por inspeção de código e análise estática.

| Métrica | Como apurar | Meta mínima |
|---|---|:---:|
| Separação de responsabilidades no backend | Verificar que rotas, controladores e acesso a dados estão em módulos distintos | ≥ 80% dos módulos conformes |
| Ausência de funções excessivamente longas | Verificar que nenhuma função passa de 60 linhas sem justificativa documentada | ≤ 5% das funções com violação |
| Presença de comentários em trechos complexos | Inspeção: trechos de lógica não trivial possuem comentários explicativos | ≥ 70% dos trechos comentados |
| Cobertura de endpoints por testes no Postman | (Endpoints testados / Total de endpoints da API) × 100 | ≥ 80% |
| Ausência de código duplicado relevante | Identificação por inspeção de blocos repetidos com função idêntica | ≤ 3 ocorrências relevantes |

**Cálculo:**
```
IM = (0,25 × separacao) + (0,20 × funcoes_longas) + (0,15 × comentarios) + (0,25 × cobertura_postman) + (0,15 × duplicacao)
```

---

### 4.2 Ferramentas e procedimentos de medição

| Atributo | Ferramenta / Procedimento | Finalidade |
|---|---|---|
| Adequação Funcional | Checklist funcional (planilha de casos de teste) | Verificação de implementação e correção de cada funcionalidade prevista |
| Adequação Funcional | Testes de integração de API via **Postman** | Validação das respostas para os fluxos principais |
| Segurança | Inspeção manual do repositório Git/GitHub | Detecção de credenciais expostas e segredos no código |
| Segurança | Testes manuais de autorização via **Postman** | Verificação de rotas protegidas e respostas para acessos indevidos |
| Segurança | Revisão por pares do código-fonte | Verificação de prepared statements, hash de senhas e tratamento de dados sensíveis |
| Confiabilidade | Roteiros de teste manual (sessões cronometradas) | Verificação de estabilidade das operações CRUD em sequência |
| Confiabilidade | Análise de logs de erro no terminal (Node.js) | Identificação de exceções não tratadas durante os testes |
| Capacidade de Interação | Checklist de avaliação heurística simplificada | Avaliação de feedback, validação, clareza e operabilidade da interface |
| Capacidade de Interação | Inspeção manual da interface no navegador (DevTools) | Comportamento de formulários, mensagens de erro e navegação |
| Manutenibilidade | Revisão de código por pares via pull request (GitHub) | Avaliação de modularidade, clareza e ausência de duplicação |
| Manutenibilidade | **ESLint** (frontend React) | Análise estática de qualidade e conformidade com padrões de código |
| Manutenibilidade | Coleção de testes no **Postman** | Verificação da cobertura de endpoints da API |

#### Checklist funcional

O checklist funcional é o instrumento central de medição da Adequação Funcional. Deve conter um caso de teste por funcionalidade principal, com: pré-condições, passos de execução, resultado esperado, resultado obtido e classificação (**Aprovado**, **Reprovado** ou **Parcial**). A execução dos casos de teste deve ser registrada em planilha compartilhada no repositório.

#### Checklist de usabilidade

Para a Capacidade de Interação, será aplicado um checklist de avaliação heurística simplificada com itens como:
- Presença de mensagem de erro descritiva em caso de falha de login
- Presença de confirmação antes de exclusão de registros
- Validação de campos obrigatórios antes do envio de formulários
- Consistência de rótulos e botões entre as diferentes telas
- Ausência de termos técnicos não explicados na interface

A avaliação será conduzida por um integrante que não desenvolveu o módulo avaliado.

---

### 4.3 Processo de validação

#### Etapa 1 — Planejamento

Antes da sessão de avaliação: garantir que o sistema está em execução local estável (backend, banco e frontend operacionais); preparar o checklist funcional, a coleção Postman, o checklist de usabilidade e a planilha de consolidação; designar responsáveis por cada atributo, preferencialmente integrantes que não desenvolveram o módulo avaliado; definir um conjunto mínimo de dados pré-cadastrados no banco para cobrir todos os casos de teste.

#### Etapa 2 — Coleta de dados por atributo

- **Adequação Funcional:** executar todos os casos de teste do checklist e registrar aprovações, reprovações e parciais.
- **Segurança:** realizar inspeção do repositório, executar requisições não autorizadas via Postman e revisar o código de autenticação e tratamento de dados.
- **Confiabilidade:** executar roteiro de operações sequenciais (CRUD completo) e registrar falhas e exceções no log do terminal.
- **Capacidade de Interação:** aplicar o checklist de avaliação heurística percorrendo todos os fluxos principais da interface.
- **Manutenibilidade:** realizar revisão de código por pares via pull request, verificar a saída do ESLint e avaliar a cobertura da coleção Postman.

Todos os resultados devem ser registrados na planilha de consolidação com evidências (capturas de tela, logs exportados ou registros em texto).

#### Etapa 3 — Cálculo dos índices individuais

Com os dados coletados, cada responsável calcula o índice do atributo sob sua responsabilidade, aplicando as fórmulas da Seção 4.1. Os valores são expressos em escala de 0 a 100, com no máximo uma casa decimal.

**Exemplo ilustrativo — Adequação Funcional:**
```
Funcionalidades implementadas: 9 de 10  →  taxa = 90
Casos de teste aprovados: 38 de 45      →  taxa = 84,4
Falhas críticas: 0                      →  fator = 100

IF = (0,35 × 90) + (0,40 × 84,4) + (0,25 × 100)
IF = 31,5 + 33,8 + 25,0
IF = 90,3
```

#### Etapa 4 — Cálculo do IQG

Com os índices individuais apurados, calcula-se o IQG aplicando a fórmula da Seção 3.3. O resultado deve ser registrado na planilha de consolidação junto com os índices individuais e os dados brutos que os originaram.

#### Etapa 5 — Verificação dos critérios de aceitação

Em ordem:
1. **Atributos críticos:** IF e IS são ≥ 70? Reprovação em qualquer um implica não aceitação, independente do IQG.
2. **Atributos relevantes:** IC, ICI e IM são ≥ 60? Valores abaixo exigem plano de ação.
3. **Índice global:** IQG ≥ 70?

#### Etapa 6 — Plano de ação em caso de não conformidade

Caso algum critério não seja atingido: identificar as métricas específicas que ocasionaram o índice abaixo do mínimo; priorizar correções conforme a criticidade (atributos críticos têm prioridade absoluta); implementar e registrar as correções como commits identificados no repositório; repetir a coleta de dados e recalcular os índices afetados; reavaliar o IQG com os novos valores.

O ciclo de avaliação-correção-reavaliação deve ser documentado no repositório, evidenciando a evolução dos índices ao longo das iterações.

---

## 5. Métodos Recomendáveis em Contexto Profissional, Inviáveis no Projeto

Esta seção descreve procedimentos e ferramentas que representam boas práticas consolidadas na indústria, mas que não podem ser aplicados no presente projeto em razão das limitações de escopo, infraestrutura e ausência de usuários reais.

### 5.1 Teste de invasão (Penetration Testing)

**Por que é inviável:** a realização de um pentest estruturado requer profissionais especializados em segurança ofensiva e ferramentas como OWASP ZAP no modo ativo completo, Burp Suite Pro ou engajamento de red team externo — recursos humanos e financeiros indisponíveis no contexto acadêmico.

**Como seria aplicado num cenário real:** a organização contrataria uma empresa especializada para conduzir testes de penetração em escopo definido, explorando vulnerabilidades como SQLi, XSS, CSRF, broken access control e exposição de dados sensíveis. Os resultados seriam documentados em relatório de achados com classificação de severidade pelo CVSS, e a equipe implementaria as remediações recomendadas. Especialmente relevante para o Baluarte, dado que a própria plataforma expõe relatórios de vulnerabilidades e dados de campanhas.

---

### 5.2 Testes de carga e desempenho com usuários simultâneos

**Por que é inviável:** o projeto não dispõe de ambiente de produção nem infraestrutura de testes de carga. Simular os 200 usuários simultâneos definidos no RNF-04 exigiria ferramentas como Apache JMeter, k6 ou Locust, além de servidor dedicado e análise de métricas de CPU, memória e throughput.

**Como seria aplicado num cenário real:** a equipe definiria perfis de carga realistas com base em métricas de uso histórico, executaria testes de stress e soak testing em ambiente espelhado da produção, e monitoraria os limiares de degradação aceitáveis — dashboard em até 3s para 200 usuários simultâneos e geração de relatórios em até 60s para 50 endpoints, conforme RNF-04. Ajustes de infraestrutura ou otimizações de código seriam feitos conforme os resultados.

---

### 5.3 Observabilidade contínua e monitoramento em produção

**Por que é inviável:** observabilidade contínua pressupõe ambiente de produção com tráfego real. Ferramentas como Datadog, Sentry ou Prometheus + Grafana requerem configuração de agentes, coleta de métricas e alertas automáticos em infraestrutura gerenciada.

**Como seria aplicado num cenário real:** o Baluarte seria instrumentado para coleta contínua de métricas de latência, taxa de erros e uso de recursos, além de logs estruturados de todas as ações de auditoria (conforme RN-008). Dashboards de observabilidade permitiriam identificar degradações, picos de erro e anomalias em tempo real — especialmente relevante durante execuções de varredura e campanhas de phishing, que são operações de longa duração.

---

### 5.4 Testes de usabilidade com usuários reais do público-alvo

**Por que é inviável:** o projeto não conta com analistas de TI de médio porte — o público-alvo real — disponíveis para participar de sessões de teste. A avaliação de Capacidade de Interação é conduzida pelos próprios integrantes, o que introduz viés inevitável.

**Como seria aplicado num cenário real:** a equipe recrutaria analistas de TI sem experiência prévia com o Baluarte para participar de sessões de teste de usabilidade moderadas. O requisito de que o usuário consiga executar a primeira varredura e lançar a primeira campanha em até 10 minutos com taxa de sucesso de 85% (RNF-05) seria aferido com métricas quantitativas de tempo de conclusão e taxa de erros por tarefa. Entrevistas pós-sessão forneceriam dados qualitativos para identificar pontos de fricção.

---

### 5.5 Auditoria formal de acessibilidade (WCAG)

**Por que é inviável:** uma auditoria formal de acessibilidade com conformidade WCAG 2.1 nível AA requer ferramentas especializadas, testes com tecnologias assistivas e, idealmente, envolvimento de usuários com deficiência — todos indisponíveis no contexto do projeto.

**Como seria aplicado num cenário real:** a equipe utilizaria ferramentas como axe DevTools, Lighthouse Accessibility e WAVE para auditorias automatizadas, complementadas por testes manuais de navegação via teclado e leitores de tela. A conformidade com normas de acessibilidade é crescentemente exigida por legislação, incluindo a Lei Brasileira de Inclusão (Lei n.º 13.146/2015), e seria especialmente relevante para os módulos de treinamento do Baluarte, que precisam ser acessíveis a todos os colaboradores.

---

### 5.6 Testes de resiliência e recuperação de falhas

**Por que é inviável:** testes de resiliência (chaos engineering) requerem infraestrutura onde é possível simular falhas controladas — queda de banco de dados, interrupção de serviço, esgotamento de recursos — sem impactar usuários reais. Ferramentas como Chaos Monkey e Gremlin operam em ambientes de cloud gerenciada, indisponíveis no projeto.

**Como seria aplicado num cenário real:** a equipe aplicaria práticas de chaos engineering para validar a capacidade de recuperação do Baluarte sob condições adversas, verificando se os mecanismos de fallback e retry funcionam conforme projetado e mensurando o RTO (Recovery Time Objective) relevante para a continuidade de varreduras em andamento e campanhas agendadas.

---

## 6. Declaração de Uso Ético e Responsável de IA

O grupo declara que ferramentas de inteligência artificial generativa foram utilizadas como apoio na elaboração e revisão deste documento. Toda saída gerada por IA foi criticamente revisada e validada pelos membros do grupo, que permanecem integralmente responsáveis pela exatidão, completude e conformidade acadêmica do conteúdo.

- **Ferramenta utilizada:** Claude (Anthropic), utilizado em 2026.
- **Seções com suporte automatizado:** apoio na estruturação das seções e revisão gramatical geral.
- **Supervisão humana:** todo o conteúdo foi revisado, corrigido e validado pelos integrantes antes da entrega.
- **Checagem de confiabilidade:** as referências normativas (ISO/IEC 25010, OWASP, NIST, LGPD) foram verificadas nas fontes primárias.
- **Privacidade:** nenhuma informação confidencial de clientes, professores ou colegas foi incluída nos prompts enviados à IA.

---

*Documento elaborado pela equipe do projeto Baluarte — Leonardo Rodrigues e Edson Marcelino. Universidade Católica de Brasília. Fundamentado na ISO/IEC 25010 — SQuaRE. Não constitui declaração de certificação ou conformidade formal perante a norma referenciada.*
