# Formato do registro de execução

Todo funcionário digital, ao rodar, registra sua execução neste formato. Proposta inicial: **arquivo de texto por execução**, sem infraestrutura nova — não cria tabela no Supabase nem exige aprovação de escrita em banco. Se o volume de execuções crescer a ponto de justificar um registro centralizado (ex: uma tabela de auditoria no Supabase), essa é uma decisão separada, que precisa de autorização explícita própria — não decidir isso por conta própria no momento de implementar um funcionário novo.

## Campos obrigatórios

```yaml
funcionario: <nome do funcionário digital>
quando: <timestamp ISO 8601>
entrada_resumida: <resumo da entrada recebida, sem dado sensível>
acoes_tomadas:
  - <lista das ações realmente executadas, em ordem>
resultado: <sucesso | falha | conflito | excluido | parcial | indefinido | aguardando_aprovacao>
evidencia: <confirmacao_direta | reconciliacao | nao_aplicavel>
pediu_aprovacao: <true | false>
decisao_aprovacao: <o que foi decidido, se pediu aprovação; omitir se não pediu>
falhas: <descrição real da falha, se houve; omitir se não houve>
```

## Como um resultado é confirmado — evidência exigida

Concluir `sucesso`, `falha`, `conflito` ou `excluido` exige evidência suficiente, de uma das duas formas abaixo — nunca por suposição. **As definições de cada estado, na seção seguinte, usam exatamente estes dois tipos de evidência, sem redefini-los de novo** — isto é a única definição do que conta como confirmação, para todos os estados igualmente, incluindo `sucesso`:

1. **Confirmação direta** — a própria resposta da operação estabelece o resultado, sem consulta adicional.
2. **Confirmação por reconciliação** — uma consulta posterior à fonte de verdade, por um método que o funcionário digital **declara e justifica como adequado para comprovar especificamente o resultado em questão** — não qualquer leitura vale por padrão. Observar um estado compatível com o esperado não basta, por si só: o método só confirma o resultado quando consegue distinguir "esta ação foi aplicada" de "o recurso já estava, ou ficou, nesse estado por outro motivo" — e, quando isso for relevante para a operação, também precisa distinguir "foi aplicada exatamente uma vez" de "foi aplicada mais de uma vez" (ex: duas tentativas da mesma escrita chegando ambas ao destino). Se o método não sustenta essa distinção para a operação em questão, ele **não é adequado**, e o resultado correto é `indefinido` — nunca uma confirmação por reconciliação forçada. Quando a reconciliação for de fato usada e adequada, registrar `evidencia: reconciliacao`.

Se nenhuma das duas formas está disponível — ou o método de reconciliação não é adequado ao que precisa ser comprovado naquela operação — o resultado é `indefinido` (`evidencia: nao_aplicavel`), mesmo que uma tentativa de verificação tenha sido feita sem dar certeza suficiente.

Este documento define só o **contrato** — exige o tipo de evidência e que fique registrada, sem implementar nenhum mecanismo de reconciliação em si. Cada funcionário digital descreve e justifica, na própria especificação, o método que usa, se usar algum.

## Estados possíveis de `resultado`

Cada estado tem um significado próprio e não deve ser forçado dentro de outro — a distinção entre eles é o mesmo princípio já validado na correção de concorrência de leads do CRM (nunca tratar incerteza como sucesso, nem tratar concorrência real como falha do funcionário). Os quatro primeiros abaixo (`sucesso`, `falha`, `conflito`, `excluido`) exigem evidência suficiente conforme a seção acima — confirmação direta ou reconciliação adequada — e nenhum deles deve ser concluído por suposição:

- **`sucesso`** — evidência suficiente (direta ou por reconciliação adequada) de que a ação foi aplicada. Ausência de erro não é, por si só, confirmação.
- **`falha`** — evidência suficiente (direta ou por reconciliação adequada) de que a ação **não** foi aplicada. Receber uma resposta de erro não basta por si só — um erro de rede ou timeout do lado do cliente, sem confirmação da própria fonte de verdade, é `indefinido`, não `falha`.
- **`conflito`** — evidência suficiente de que a ação não foi aplicada porque o recurso mudou, entre a leitura inicial e a tentativa de escrita, para um valor diferente do esperado. **Não é falha do funcionário** — é concorrência real, detectada corretamente.
- **`excluido`** — evidência suficiente de que o recurso que a ação tentou ler ou alterar não existe mais. Também não é falha do funcionário.
- **`parcial`** — a execução foi interrompida no meio de uma sequência de ações. Etapas diferentes de `acoes_tomadas` podem ter evidências diferentes entre si — **a evidência de uma etapa nunca confirma automaticamente o resultado das demais**. Cada etapa de `acoes_tomadas` que tiver um resultado confirmado anota sua própria evidência (direta ou reconciliação); etapas sem confirmação própria permanecem indefinidas, mesmo que etapas vizinhas na mesma execução tenham sido confirmadas.
- **`indefinido`** — não há evidência suficiente (nem confirmação direta, nem reconciliação adequada) para estabelecer nenhum dos outros estados — seja por ausência total de resposta, por resposta ambígua, ou por uma reconciliação cujo método não é adequado para comprovar o resultado relevante daquela operação específica. **Nunca promover `indefinido` a `sucesso` ou `falha`** por uma verificação que não atenda ao exigido na seção acima.
- **`aguardando_aprovacao`** — a ação foi identificada como necessária, mas depende de aprovação humana antes de qualquer tentativa de execução; ainda não houve tentativa.

## Regras de preenchimento

- `entrada_resumida` nunca inclui dado sensível (ex: nome completo de cliente, valor financeiro exato, conteúdo de mensagem) — resumir o suficiente para auditoria sem expor o dado.
- `evidencia` é obrigatório sempre que `resultado` for `sucesso`, `falha`, `conflito` ou `excluido` — declarar se veio de confirmação direta ou de reconciliação. Para `indefinido`, usar `evidencia: nao_aplicavel`. Para `aguardando_aprovacao`, o campo não se aplica. **Para `parcial`, o campo `evidencia` no nível do registro inteiro não se aplica** — a evidência, quando existir, é anotada por etapa dentro de `acoes_tomadas` (ex: "atualizou campo X — confirmado por resposta direta"), nunca como um único valor representando a execução toda.
- `resultado: indefinido`, `conflito`, `excluido` e `parcial` são valores legítimos, não erros de preenchimento — usar sempre que a situação real corresponder à descrição de cada um, em vez de forçar o resultado dentro de `sucesso` ou `falha`.
- `acoes_tomadas` lista o que **de fato** aconteceu, não o que estava planejado — se uma etapa foi abortada (`resultado: parcial`), registrar até onde chegou, e anotar a evidência de cada etapa que tiver um resultado confirmado, individualmente.
- Todo registro com `pediu_aprovacao: true` deve ter `decisao_aprovacao` preenchido antes de ser considerado um registro completo.

## Onde gravar (ainda não decidido)
Esta etapa define só o **formato**. Onde esses registros são gravados (arquivo local, pasta por funcionário, tabela no Supabase) é uma decisão pendente, a ser tomada quando o primeiro funcionário digital for de fato implementado — não antes.
