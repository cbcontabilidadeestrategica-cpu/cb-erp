# Proposta: funcionário digital de follow-up de lead

**Status: proposta/especificação apenas — não implementado.** Este documento existe como **prova de conceito do padrão** (`padrao-funcionario-digital.md`), preenchido com dados reais do CRM que já existiam antes desta fundação — não é uma declaração de que o setor comercial é prioridade sobre fiscal, financeiro ou operacional. É só o setor que já tinha, no banco, os dados prontos (`data_followup`, `proximo_passo`) para preencher o contrato sem exigir levantamento novo.

## 1. Entrada esperada
Leitura periódica da tabela `lead` no Supabase, filtrando por `data_followup` vencida (menor ou igual a hoje) e `estagio` ainda ativo (não `won`/`lost`).

## 2. Resultado esperado
Para cada lead qualificado: um rascunho de mensagem de follow-up preparado, usando `proximo_passo` e o histórico do lead como contexto — **nunca enviado automaticamente**.

## 3. Ferramentas autorizadas
- Leitura da tabela `lead` (Supabase) — só leitura, nenhuma escrita nesta etapa do fluxo.
- Nenhuma ferramenta de envio (WhatsApp/e-mail/mensagem) está autorizada a ser chamada diretamente por este funcionário — o envio é sempre uma ação humana, mesmo depois da aprovação do rascunho.

## 4. Tratamento de erro e incerteza
Se a leitura do Supabase falhar ou retornar parcial, o funcionário registra `resultado: indefinido` e não prepara rascunho para os leads não lidos com certeza — nunca assume "sem follow-up pendente" por timeout.

## 5. Validação do próprio resultado
Antes de considerar um rascunho "pronto", confirma que o lead ainda está no mesmo estágio e ainda tem a mesma `data_followup` pendente no momento da preparação. **Se qualquer um dos dois mudou entre a leitura inicial e a preparação, o resultado para aquele lead é `conflito`** (ver `registro-de-execucao.md`) — não `falha` nem um `sucesso` forçado. O rascunho não é preparado para esse lead nessa execução; a mudança é concorrência real (outra pessoa ou processo alterou o lead nesse intervalo), não um erro do funcionário.

## 6. Registro de execução
Segue o formato de [`registro-de-execucao.md`](../registro-de-execucao.md). `entrada_resumida` deve conter só a contagem de leads lidos e qualificados, nunca nome completo ou conteúdo do rascunho.

## 7. Ações que exigem aprovação humana
- **Enviar qualquer mensagem a um lead real** — sempre aprovação humana explícita, sem exceção.
- Qualquer escrita na tabela `lead` (ex: marcar follow-up como "tratado") só acontece depois da aprovação humana da ação correspondente.

**A aprovação é específica ao conteúdo do rascunho, ao destinatário (o lead) e ao escopo apresentados no momento em que foi pedida** — não é um "sim" genérico reutilizável para "enviar follow-up a esse lead" de forma vaga.

**Antes de executar o envio aprovado, o funcionário revalida os dados do lead** (estágio, `proximo_passo`, e qualquer outro parâmetro usado no rascunho) — nunca envia o rascunho antigo direto sobre um estado que pode ter mudado entre a aprovação e o envio. Se a revalidação não encontrar nenhuma mudança relevante, o envio segue com a aprovação já dada. **Se encontrar uma mudança relevante que invalide o rascunho aprovado** (ex: o lead mudou de estágio, o `proximo_passo` mudou, o destinatário não é mais o mesmo), o envio para, a aprovação anterior deixa de valer, e uma nova aprovação é exigida sobre o rascunho atualizado — nunca enviar o rascunho antigo sobre o estado novo, mesmo que a ação pareça "a mesma" em categoria.

## 8. O que fazer quando não consegue concluir
Se não conseguir preparar um rascunho coerente (contexto insuficiente no histórico do lead), registra `resultado: indefinido` para aquele lead especificamente e segue para os próximos — nunca força um rascunho genérico.

## Por que este foi o exemplo escolhido
Não por prioridade de setor — por não exigir nenhuma migração de schema nem nova integração: os campos `proximo_passo` e `data_followup` já existem e já são mantidos pelo fluxo normal de edição de lead no CRM.

## Antes de implementar (fora do escopo desta proposta)
- Confirmar com o usuário qual canal de envio é usado de fato hoje (WhatsApp, e-mail, outro) — não assumir.
- Definir onde o rascunho fica visível para aprovação (dentro do próprio CRM, ou fora) — decisão de produto, não técnica.
- Repetir este mesmo levantamento para fiscal, financeiro e operacional antes de considerar qualquer um deles "pronto para especificar".
