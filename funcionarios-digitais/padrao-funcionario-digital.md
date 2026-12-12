# Padrão de funcionário digital

Este documento define o **contrato** que qualquer skill, agente ou fluxo automatizado deve satisfazer para ser considerado um "funcionário digital" da CB — independente do setor (comercial, fiscal, financeiro, operacional, ou qualquer outro). Não é específico de nenhum setor: é o molde que se preenche para cada candidato novo.

Este padrão nasceu da análise de dois casos reais já existentes no ambiente (as skills `reels-cb-contabilidade` e `decupador-reels-cb` — ver [`skills/`](skills/)) e dos princípios já validados na correção de bugs de concorrência do CRM (nunca promover um resultado não confirmado a sucesso). Ele é um ponto de partida, não um padrão definitivo — revisar conforme novos candidatos forem especificados.

## As 8 capacidades do contrato

Para cada funcionário digital, documentar explicitamente:

### 1. Entrada esperada
Formato exato da entrada, de onde ela vem, o que fazer se a entrada não vier no formato esperado (nunca estimar ou inventar dado faltante — parar e pedir).

### 2. Identificação do resultado esperado
Como o funcionário sabe, antes de agir, o que conta como "a tarefa foi cumprida" — critério objetivo, não "parece certo".

### 3. Ferramentas autorizadas
Lista explícita e fechada das ferramentas/sistemas que pode usar (ex: "pode ler a tabela `lead` via Supabase; não pode escrever na tabela `cliente`"). Nunca "todas as ferramentas disponíveis" — autorização é por item, não por categoria.

### 4. Tratamento de erro e incerteza
Regra fixa, já validada no CRM: um resultado não confirmado é **indefinido**, nunca promovido a sucesso nem a falha por suposição. Se uma verificação secundária (ex: nova leitura) é usada para desambiguar, documentar explicitamente em que condições ela pode concluir sucesso e em quais só pode concluir conflito/exclusão/indefinido.

### 5. Validação do próprio resultado
Como o funcionário confirma, antes de declarar "concluído", que o resultado é o esperado. Para fluxos com saída visual/sensível a julgamento humano (ex: um vídeo), um gate de aprovação visual barato antes de qualquer etapa cara é preferível a confiar só em verificação automática (ver o `contact.png` do pipeline de Reels como exemplo já existente e funcional).

### 6. Registro de execução
Todo funcionário digital registra sua execução no formato definido em [`registro-de-execucao.md`](registro-de-execucao.md).

### 7. Ações que exigem aprovação humana
Lista explícita e fechada do que **não pode** executar sozinho — nunca "ações sensíveis" de forma vaga.

**Piso mínimo obrigatório, válido para todo funcionário digital, de qualquer setor**, além do que ele mesmo especificar de adicional:
- Qualquer **comunicação externa** (mensagem, e-mail, notificação a um cliente, lead ou terceiro real).
- Qualquer **movimentação financeira** (cobrança, pagamento, transferência, alteração de valor cobrado).
- Qualquer **exclusão de dado** (apagar registro, arquivo, ou informação que não seja trivialmente recuperável).
- Qualquer **ação com efeito relevante ou irreversível**, mesmo que não se encaixe nas três categorias acima.

Esta lista é **extensível** — cada funcionário digital deve acrescentar categorias próprias, específicas da sua tarefa — mas **nunca pode ser lida ao contrário**: nenhuma ação sensível que não esteja explicitamente listada é automaticamente autorizada só por "não estar na lista". Na dúvida sobre se uma ação é sensível, ela exige aprovação.

**A aprovação é específica para a ação e seu escopo exato, não um "sim" genérico reutilizável.** Se o conteúdo, o destinatário ou qualquer parâmetro relevante da ação mudar depois de aprovada, isso é uma ação diferente e exige nova aprovação — mesmo que pareça "a mesma" ação em categoria.

### 8. O que fazer quando não consegue concluir
Parar, registrar o motivo real (não um erro genérico), e devolver a tarefa para decisão humana — nunca fingir sucesso parcial como sucesso completo.

## Como usar este padrão
1. Para uma skill/fluxo que **já existe** (ex: Reels): preencher o contrato descrevendo o que ela faz de fato hoje, não o que seria ideal — documentar inclusive as lacunas encontradas.
2. Para um candidato **novo** (ex: um funcionário comercial, fiscal, financeiro ou operacional): preencher o contrato **antes** de escrever qualquer automação, baseado em um processo real já levantado (não inventado) daquele setor — ferramentas que o setor já usa de fato, quem aprova o quê hoje manualmente.
3. Nenhum candidato novo deve ser implementado sem primeiro ter esse levantamento de processo real feito para o setor dele.

## Nota sobre ordem entre setores
O primeiro exemplo preenchido com este padrão (ver [`propostos/follow-up-lead.md`](propostos/follow-up-lead.md)) é do setor comercial — **isso é só prova de conceito do molde**, usando dados que já existiam no CRM, não uma decisão de que comercial é prioridade permanente sobre fiscal, financeiro ou operacional. Os outros três setores aguardam, igualmente, seu próprio levantamento de processo antes de qualquer agente ser especificado para eles.
