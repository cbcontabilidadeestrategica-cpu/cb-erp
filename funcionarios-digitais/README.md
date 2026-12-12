# Funcionários digitais — fundação

Índice desta pasta. Para o contexto geral do projeto e as regras operacionais do repositório, ver [`../CLAUDE.md`](../CLAUDE.md).

## Objetivo
Estabelecer um padrão reutilizável para transformar agentes e skills do Claude em funcionários digitais capazes de executar trabalho real da empresa — comercial, fiscal, financeiro, operacional — com autonomia controlada, ferramentas definidas, validação, registro de execução e aprovação humana quando necessário. O CRM (`index.html`, na raiz deste repositório) é infraestrutura de apoio a esses funcionários, não o objetivo em si.

## O que existe nesta pasta

| Arquivo | O que é |
|---|---|
| [`padrao-funcionario-digital.md`](padrao-funcionario-digital.md) | O contrato (8 capacidades) que qualquer funcionário digital, de qualquer setor, deve satisfazer |
| [`registro-de-execucao.md`](registro-de-execucao.md) | Formato do log que todo funcionário digital usa para registrar o que fez |
| [`skills/reels-cb-contabilidade.md`](skills/reels-cb-contabilidade.md) | Ficha do único fluxo hoje comprovadamente ponta-a-ponta neste ambiente — edição de Reels |
| [`skills/decupador-reels-cb.md`](skills/decupador-reels-cb.md) | Ficha da skill que prepara a especificação consumida pela anterior |
| [`propostos/follow-up-lead.md`](propostos/follow-up-lead.md) | Especificação (não implementada) de um candidato no CRM, usada como prova de conceito do padrão |

## Estado atual (verificado nesta fundação)
- As duas skills de Reels são plugins pessoais reais, já em uso — mas cada uma é só um arquivo de instruções; o código de execução (`reelcb`) não é persistido em lugar nenhum acessível, sendo reconstruído a cada execução dentro de um sandbox isolado.
- Nenhum agente foi criado ainda para nenhum setor (comercial, fiscal, financeiro, operacional). O exemplo em `propostos/follow-up-lead.md` é prova de conceito do molde, escolhido por já ter dados prontos no CRM — **não** é uma decisão de que comercial tem prioridade sobre os outros setores.
- O CRM hoje não está integrado a nenhum agente: não tem API de serviço, fila de tarefas, gatilho de evento, nem canal de aprovação fora de uma conversa de chat ativa.

## Próximos passos (não autorizados ainda — cada um exige aprovação própria)
1. Levantar, para fiscal, financeiro e operacional, o mesmo que já existe implicitamente para comercial: processos reais, ferramentas que o setor já usa, quem aprova o quê hoje manualmente.
2. Com esse levantamento em mãos, priorizar qual setor recebe o primeiro funcionário digital implementado de fato (não só especificado) — decisão do usuário, baseada em evidência, não em qual já foi investigado primeiro.
3. Só depois disso, implementar o primeiro funcionário digital real (podendo ou não ser o de follow-up de lead já especificado).
