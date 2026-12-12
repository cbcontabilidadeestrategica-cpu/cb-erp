# Ficha: decupador-reels-cb

**Não duplica o conteúdo do `SKILL.md` real** — só documenta o que a inspeção direta confirmou. Em caso de divergência, o `SKILL.md` real é a fonte de verdade.

- **Local real do arquivo da skill:** `AppData\Local\Claude-Data\claude_pzs8sxrjxfjjc\rpm\f9342716\8ba89e1d\plugin_01Rt8A2VgRvV6zS4iJzouNt5\skills\decupador-reels-cb\SKILL.md` (fora deste repositório — plugin pessoal, enviado manualmente, marketplace "My Uploads", atualizado em 2026-11-24).
- **Local do código que esta skill invoca:** pacote `reelcb/` — **dentro deste repositório**, desde o commit `7178883` ("Adiciona pipeline reelcb", 2026-11-25, outra sessão do Claude Code), integrado à branch `main` local pelo merge `727a465` (2026-12-12).

## Quatro camadas distintas, que esta ficha não confunde
1. **Código persistido e versionado** — o pacote `reelcb/` neste repositório, incluindo `ocr_transcribe.py` e `sync.py` (ver seções próprias abaixo).
2. **Skill / instruções de trabalho** — o `SKILL.md` acima, que decide a decupagem (cortes, templates, legendas) a partir de uma transcrição.
3. **Registro formal de execução** — o formato definido em [`../registro-de-execucao.md`](../registro-de-execucao.md). Nenhuma etapa do pacote gera esse formato.
4. **Validação e aprovação humana** — o gate do `contact.png`, único ponto de aprovação visual obrigatória do pipeline (ver abaixo).

## O que faz
Lê uma transcrição com tempos reais (de OCR/fala, nunca estimada) e decide a decupagem de um Reel: onde cortar entre câmera e cartão, qual template usar em cada cartão (`checklist`/`compare`/`hero`/`calendar`/`timeline`/`dm`/`BROLL`), e como quebrar as legendas — produzindo um `spec.json` que alimenta a skill `reels-cb-contabilidade`.

## Entrada
Transcrição em blocos com tempo real de início. Se não vier com tempo real ancorado em OCR/áudio, a skill **para e pede** — nunca estima ritmo de fala a olho.

## Transcrição automatizada agora disponível no pacote: `ocr_transcribe.py`
`python -m reelcb.ocr_transcribe video_legendado.mp4 --out transcricao.txt` extrai, por OCR (Tesseract, idioma `por`) sobre a faixa de legenda queimada no vídeo, blocos de texto com o tempo real (em segundos) de início de cada um — exatamente o formato de entrada que esta skill exige.

**O que isso é e o que não é:** é uma ferramenta que **produz** a transcrição com tempo real — ela **não decide a decupagem nem substitui a etapa desta skill**. O próprio script imprime, ao terminar: *"REVISE o arquivo antes de passar pra skill `decupador-reels-cb` — OCR erra nomes próprios e números às vezes. Corrija o texto, nunca os tempos."* Ou seja, o fluxo documentado continua sendo: `ocr_transcribe.py` gera o rascunho → revisão humana do texto (nunca dos tempos) → a skill `decupador-reels-cb` decide cortes/templates/legendas sobre a transcrição revisada. A existência de `ocr_transcribe.py` elimina a necessidade de transcrever manualmente do zero, mas não elimina a revisão humana nem a decisão da skill.

## Sincronia de corte: `sync.py`
Depois que esta skill decide os tempos de corte, `python -m reelcb.sync out/voice_raw.wav <tempos...>` desloca cada corte para o centro da pausa de voz real mais próxima, dentro de uma janela de busca pequena (nunca força um corte para onde não há silêncio). Confirmado lendo o código: se nenhuma pausa é encontrada na janela, o tempo original é mantido e o relatório registra `"obs":"sem pausa na janela de busca"` — não há promoção de incerteza a confirmação, consistente com o princípio geral da fundação.

## Gate de aprovação humana já existente — o mais importante do fluxo inteiro
Depois de montar o `spec.json`, a skill exige rodar `python -m reelcb.compose contact spec.json` e **olhar o `contact.png` resultante antes de qualquer render completo**. É o único ponto de aprovação visual humana obrigatória em todo o pipeline de Reels, e é bem desenhado: barato, rápido, pega erro de template/campo antes de gastar o render completo (caro). A verificação auxiliar `qa_check.py` (documentada na ficha `reels-cb-contabilidade.md`) roda **depois**, sobre o vídeo já renderizado — não substitui nem antecipa este gate.

## Saída
`spec.json` validado, consumido pela skill `reels-cb-contabilidade`.

## Risco antigo, agora corrigido (histórico)
Até 2026-11-25 (commit `7178883`), o pacote `reelcb` que esta skill invoca **não existia persistido em nenhum lugar acessível** ao diagnóstico original — mesma conclusão da outra ficha: reconstruído por sandbox a cada execução. **Isso está superado**: o pacote está versionado neste repositório desde `7178883`, integrado à branch local pelo merge `727a465` (2026-12-12).

## Capacidades do padrão (`padrao-funcionario-digital.md`) já cobertas
- Entrada esperada: ✅ explícita e com recusa clara se não vier no formato certo — agora reforçada por `ocr_transcribe.py` como forma automatizada de produzir essa entrada, sem dispensar a revisão humana do texto.
- Identificação do resultado esperado: ✅ (`spec.json` válido contra os templates existentes).
- Ferramentas autorizadas: ✅ implícito (só decide dados, não escreve Python nem inventa templates novos); confirmado lendo o código: `ocr_transcribe.py` usa OpenCV, NumPy e Tesseract (via `pytesseract`); `sync.py` usa NumPy e SciPy — nenhum dos dois usa rede externa de publicação.
- Tratamento de erro/incerteza: ✅ — "se nenhum dos templates serve, pare e avise, não force encaixe" (skill) e "mantém o tempo original se não há pausa na janela de busca" (`sync.py`, verificado no código) seguem o mesmo princípio de nunca promover incerteza a uma resposta forçada.
- Validação do próprio resultado: ✅ — o gate do `contact.png` é o melhor exemplo já existente no ambiente de validação antes de ação cara.
- Registro de execução: ❌ não gera registro no formato de `registro-de-execucao.md`.
- Ações que exigem aprovação humana (piso mínimo de `padrao-funcionario-digital.md`, capacidade 7: comunicação externa, movimentação financeira, exclusão de dados, efeito relevante ou irreversível): **nenhuma das quatro categorias é acionada pelo que esta skill decide** — só produz um `spec.json` (decisão de dados), não comunica externamente, não movimenta dinheiro, não exclui dado, não executa nenhuma ação irreversível por conta própria. O gate do `contact.png` é capacidade 5 (validação de qualidade do resultado antes de uma etapa cara), **não é a mesma coisa que aprovação de ação sensível da capacidade 7**. Quanto ao piso mínimo da capacidade 7, nenhuma aprovação é exigida aqui; quanto à capacidade 5, o gate já existe e está bem desenhado. **Importante:** esta distinção é uma avaliação documental desta ficha, não algo que a própria skill verifique ou aplique por conta própria.
- O que faz quando não consegue concluir: ✅ — documentado (para e pede transcrição correta; para e avisa se nenhum template serve).

## Referência externa citada pelo `reelcb/README.md` (não verificada diretamente)
O `README.md` do pacote cita `claude/producao-reels/processo-ponta-a-ponta.md`, descrito como estando "no projeto MARKETING (claude.ai)", para o mapa completo do processo desde o roteiro até o vídeo publicado — incluindo onde esta skill se encaixa no fluxo. **Esta ficha não verificou esse documento diretamente**; é uma referência externa mencionada pelo `README.md`, fora do alcance desta auditoria.
