# Ficha: decupador-reels-cb

**Não duplica o conteúdo do `SKILL.md` real** — só documenta o que a inspeção direta confirmou. Em caso de divergência, o `SKILL.md` real é a fonte de verdade.

- **Local real do arquivo:** `AppData\Local\Claude-Data\claude_pzs8sxrjxfjjc\rpm\f9342716\8ba89e1d\plugin_01Rt8A2VgRvV6zS4iJzouNt5\skills\decupador-reels-cb\SKILL.md` (fora deste repositório — plugin pessoal, enviado manualmente, marketplace "My Uploads", atualizado em 2026-11-24).

## O que faz
Lê uma transcrição com tempos reais (de OCR/fala, nunca estimada) e decide a decupagem de um Reel: onde cortar entre câmera e cartão, qual template usar em cada cartão (`checklist`/`compare`/`hero`/`calendar`/`timeline`/`dm`/`BROLL`), e como quebrar as legendas — produzindo um `spec.json` que alimenta a skill `reels-cb-contabilidade`.

## Entrada
Transcrição em blocos com tempo real de início. Se não vier com tempo real ancorado em OCR/áudio, a skill **para e pede** — nunca estima ritmo de fala a olho.

## O que decide (sem aprovação humana)
Cortes câmera↔cartão, escolha de template por cartão, preenchimento de campos com as palavras literais da pessoa (nunca texto genérico inventado), quebra de legendas.

## Gate de aprovação humana já existente — o mais importante do fluxo inteiro
Depois de montar o `spec.json`, a skill exige rodar `python -m reelcb.compose contact spec.json` e **olhar o `contact.png` resultante antes de qualquer render completo**. É o único ponto de aprovação visual humana obrigatória em todo o pipeline de Reels, e é bem desenhado: barato, rápido, pega erro de template/campo antes de gastar o render completo (caro).

## Saída
`spec.json` validado, consumido pela skill `reels-cb-contabilidade`.

## Risco identificado (mesmo da outra skill, compartilhado)
O pacote `reelcb` que esta skill invoca (`reelcb.sync`, `reelcb.compose`, `reelcb/reference.py`, `reelcb/templates.py`) também não existe persistido em nenhum lugar acessível — mesma conclusão: reconstruído por sandbox a cada execução.

## Capacidades do padrão (`padrao-funcionario-digital.md`) já cobertas
- Entrada esperada: ✅ explícita e com recusa clara se não vier no formato certo.
- Identificação do resultado esperado: ✅ (`spec.json` válido contra os templates existentes).
- Ferramentas autorizadas: ✅ implícito (só decide dados, não escreve Python nem inventa templates novos).
- Tratamento de erro/incerteza: ✅ — "se nenhum dos templates serve, pare e avise, não force encaixe" é exatamente o princípio de nunca promover incerteza a uma resposta forçada.
- Validação do próprio resultado: ✅ — o gate do `contact.png` é o melhor exemplo já existente no ambiente de validação antes de ação cara.
- Registro de execução: ❌ não gera registro no formato de `registro-de-execucao.md`.
- Ações que exigem aprovação humana (piso mínimo de `padrao-funcionario-digital.md`, capacidade 7: comunicação externa, movimentação financeira, exclusão de dados, efeito relevante ou irreversível): **nenhuma das quatro categorias é acionada pelo que esta skill decide** — ela só produz um `spec.json` (decisão de dados), não comunica externamente, não movimenta dinheiro, não exclui dado, não executa nenhuma ação irreversível por conta própria. O gate do `contact.png` é capacidade 5 (validação de qualidade do resultado antes de uma etapa cara), **não é a mesma coisa que aprovação de ação sensível da capacidade 7** — a avaliação anterior desta ficha conflava as duas sob a mesma marca "✅". Corrigido: quanto ao piso mínimo da capacidade 7, nenhuma aprovação é exigida aqui; quanto à capacidade 5, o gate já existe e está bem desenhado (ver acima). **Importante:** esta distinção é uma avaliação documental desta ficha, não algo que a própria skill verifique ou aplique por conta própria.
- O que faz quando não consegue concluir: ✅ — documentado (para e pede transcrição correta; para e avisa se nenhum template serve).
