**Erros nos testes: o que falhou e como foi corrigido** · 24/11/2026

Esta página mostra os testes do Baluarte **ficando vermelhos** e depois **voltando ao verde**. São dois grupos, que não se misturam:

1. **Erros reais.** Defeitos que aconteceram de verdade durante o desenvolvimento. Um teste pegou cada um, e o conserto foi registrado.
2. **Falhas injetadas de propósito.** Um erro é colocado no código numa cópia descartável, para provar que algum teste fica vermelho se alguém cometer aquele erro. **O sistema nunca teve esses erros.** É a técnica conhecida como teste de mutação.

As saídas completas dos testes (vermelho e verde), os patches e o script estão no repositório, em [`testes/qualidade/injecao-de-falhas/`](https://github.com/Leonardolraf/Baluarte/tree/main/testes/qualidade/injecao-de-falhas).

---

## 1. Erros reais (vermelho → conserto → verde)

| # | Nível do teste | O que estava errado | Como o teste mostrou o erro | Conserto | Depois |
|---|---|---|---|---|---|
| R1 | Unitário | O teste do DT28 tentava subir o servidor numa porta livre, mas o servidor trata a porta `0` como "não informada" e sobe sempre na 8080. Com a 8080 ocupada por outro serviço, o teste quebrava. | 350 de 351 aprovados: `EADDRINUSE: address already in use :::8080` | O teste passou a reservar uma porta livre de verdade e entregá-la ao servidor (commit `3a5008b`) | 351 de 351, mesmo com a 8080 ocupada |
| R2 | Desempenho (carga) | Depois que a exportação de PDF passou a aceitar um pedido por vez, o teste de carga continuava disparando 10 ao mesmo tempo e contava as recusas como respostas rápidas. Resultado: "atende" com só 54 PDFs gerados de 3.159 pedidos. **Era um falso verde.** | Relatório aprovado com 3.105 respostas 429 (recusadas) | O cenário passou a usar 1 usuário, mede só respostas de sucesso, reprova se houver recusa e ganhou um cenário próprio para a fila de 1 (commit `87a3459`) | 55 de 55 PDFs gerados, p95 de 574 ms (autocannon). A fila responde 1 sucesso e 2 recusas, como deve |
| R3 | Integração / segurança | O limite de 5 tentativas de login falhava sob rajada: 20 senhas erradas enviadas ao mesmo tempo eram todas avaliadas, porque cada pedido lia "0 falhas" antes de as outras serem gravadas | 0 de 5 testes aprovados (4 do limite de login e 1 da redefinição de senha): `20 tentativas avaliaram a senha (limite 5)` | A vaga de tentativa passou a ser reservada **antes** de conferir a senha (commit `4a7c00c`, 08/10/2026) | 5 de 5 testes aprovados |
| R4 | Integração | O histórico de status de uma vulnerabilidade podia ficar fora de ordem quando duas pessoas mudavam o status ao mesmo tempo, porque o horário era lido antes de esperar a vez | 0 de 1: evento com horário 232 ms anterior à liberação da trava | O horário passou a ser lido depois de garantir a vez (commit `5459b65`, 10/10/2026) | 1 de 1 |

Os erros R3 e R4 foram reproduzidos de novo em 24/11/2026 com o código antigo tirado do histórico do git, não com código alterado à mão.

---

## 2. Falhas injetadas de propósito (os testes pegam o erro?)

Como foi feito:
- cada erro foi aplicado numa cópia descartável do código;
- o teste correspondente foi rodado, e a saída vermelha foi guardada;
- o erro foi desfeito e o mesmo teste rodou de novo, com a saída verde guardada;
- no fim, a cópia foi apagada. O código entregue não tem nenhuma dessas mudanças.

| # | Erro colocado | Teste que pegou | Com o erro | Sem o erro | O que isso prova |
|---|---|---|---|---|---|
| I1 | Tirar a exigência de login do cadastro de ativo (`POST /assets`) | `autorizacao.test.ts` | **5 falhas** (de 27) | 27 de 27 | Se alguém tirar a exigência de login de uma rota, os testes avisam: as 5 falhas mostram que a rota passou a responder 403 em vez de 401 (sem login não há perfil, então ela ficou fechada para todos, não aberta). Inclui o teste que percorre **todas** as rotas protegidas |
| I2 | Mudar a borda da faixa "Alto" do CVSS (`<= 8.9` vira `< 8.9`), fazendo a nota 8,9 virar "Crítico" | `cvss-catalogo.test.ts` | **1 falha** (de 17) | 17 de 17 | Os testes conferem exatamente as bordas das faixas (8,9 e 9,0), não só valores do meio |
| I3 | Desligar o limite de tentativas de login (de 5 para 1000) | `conta-forca-bruta.test.ts` | **3 falhas** (de 20) | 20 de 20 | Se a proteção contra força bruta for desligada, os testes avisam |
| I4 | Deixar o Analista excluir usuários (só o Administrador pode) | `autorizacao.test.ts` | **2 falhas** (de 27) | 27 de 27 | Se as permissões por perfil forem quebradas, os testes avisam |

---

## Resumo dos níveis de teste

Medido em 25/11/2026 no build entregue (`a7ee5f4`, merge do PR #80), salvo onde a linha diz outra coisa.

| Nível | Ferramenta | Resultado |
|---|---|---|
| Backend inteiro (`npm test`: unidade + integração + segurança) | node:test + PostgreSQL | 1.086/1.086, dos quais 364 de unidade (sem banco) |
| Segurança (pentest), separada | node:test | 159/159 em 5 execuções seguidas (24/11, no `20ef962` + commits só de teste) |
| Unitário (frontend) | Vitest | 752/752 |
| Funcional (interface) | Playwright · Robot Framework | 59 aprovados e 14 pulados (modo simulado) · 29/29 (24/11) |
| Funcional (API) | Postman/Newman | 35 requisições, 70 verificações (24/11) |
| Desempenho | JMeter 5.6.3 · autocannon | dashboard p90 1.083 ms (JMeter); PDF p95 563 ms (JMeter) e 574 ms (autocannon); 0 erros (24/11, no `20ef962`) |

A cobertura de linhas (backend 93,87%, frontend 93,23%) e o IQG são de 24/11, medidos no `20ef962` mais commits só de teste; o build entregue não foi remedido pelo IQG. As saídas do JMeter, da S1, das falhas injetadas e dos casos reais estão no repositório (`testes/`); os logs brutos das outras suítes ficaram fora do git, e os números estão no Plano de Qualidade v2 (seção 7) e no IQG.
