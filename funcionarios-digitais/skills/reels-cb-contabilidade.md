# Ficha: reels-cb-contabilidade

**Não duplica o conteúdo do `SKILL.md` real** — só documenta o que a inspeção direta confirmou, para auditoria e referência rápida. Em caso de divergência, o `SKILL.md` real é a fonte de verdade.

- **Local real do arquivo da skill:** `AppData\Local\Claude-Data\claude_pzs8sxrjxfjjc\rpm\f9342716\8ba89e1d\plugin_01KbMFU4TFxHzeYytt6QQj4w\skills\reels-cb-contabilidade\SKILL.md` (fora deste repositório — plugin pessoal, enviado manualmente, marketplace "My Uploads", criado em 2026-10-24).
- **Local do código que a skill invoca:** pacote `reelcb/` — **dentro deste repositório**, desde o commit `7178883` ("Adiciona pipeline reelcb", 2026-11-25, outra sessão do Claude Code), integrado à branch `main` local pelo merge `727a465` (2026-12-12).

## Quatro camadas distintas, que esta ficha não confunde
1. **Código persistido e versionado** — o pacote `reelcb/` neste repositório (`audio.py`, `brand.py`, `build.py`, `captions.py`, `compose.py`, `ocr_transcribe.py`, `qa_check.py`, `reference.py`, `sync.py`, `templates.py`, `__init__.py`, fontes).
2. **Skill / instruções de trabalho** — o `SKILL.md` acima, que descreve o padrão visual/sonoro e orienta como usar o código.
3. **Registro formal de execução** — o formato definido em [`../registro-de-execucao.md`](../registro-de-execucao.md). Nenhuma etapa do pacote gera esse formato (ver seção própria abaixo).
4. **Validação e aprovação humana** — o gate do `contact.png` (produzido pela skill `decupador-reels-cb`) e, opcionalmente, o relatório do `qa_check.py` (ver abaixo) — nenhum dos dois é aprovação de ação sensível, são validação de qualidade do resultado.

## O que faz
Transforma uma gravação falando para a câmera em um Reel vertical 9:16 editado no padrão visual da CB (navy/creme, tipografia Inter + Playfair Display Italic), por código (FFmpeg, Python, NumPy/SciPy, Pillow, OpenCV, Tesseract OCR).

## Entrada
Idealmente duas: a gravação 4K crua sem legenda (= vídeo final) e a mesma já legendada (usada só para OCR). Se faltar uma, a skill pede.

## O que o código executa (verificado lendo `reelcb/build.py`, `reelcb/qa_check.py`)
`python -m reelcb.build <cam4k> <spec.json> <out_dir>` orquestra: extração do recorte de câmera em 1404×2496, extração da voz do 4K, renderização do vídeo mudo (`compose.Reel`), construção do áudio (`audio.build_audio` — normalização de voz, SFX, riser, master) e mux final via `ffmpeg` (chamado por `subprocess`) em `final.mp4`. Depois do build, `python -m reelcb.qa_check out/ spec.json` pode ser rodado como verificação auxiliar (ver seção própria).

**O que isso demonstra, e o que não demonstra:** o código existe, é executável por esses comandos explícitos, documentados no `reelcb/README.md`. **Isso não demonstra que a skill executa essas etapas automaticamente ou que elas rodam encadeadas sem intervenção** — cada comando do README é disparado manualmente (por uma pessoa ou por uma sessão de agente a mando de alguém); não há nenhum orquestrador no pacote que chame `ocr_transcribe` → decupagem → `sync` → `build` → `qa_check` em sequência sozinho. A existência do código prova que a ferramenta está disponível e versionada — não prova automação de ponta a ponta.

## Verificação auxiliar do pacote: `qa_check.py` (não documentada no `SKILL.md` original)
Depois do render, `python -m reelcb.qa_check out/ spec.json [--sync-report ...]` confere, contra os números de `reference.py`: loudness do master vs. alvo, cortes com deslocamento de sincronia grande ou sem pausa encontrada, cartões com campo vazio ou texto placeholder (`TODO`/`EXEMPLO`/`...`), legendas repetidas/vazias/em caixa alta, duração de cartão fora da janela aprovada, e dois cartões seguidos sem câmera no meio. Gera `qa_report.json` com cada achado marcado `OK` ou `REVISAR`.

**O que isso é e o que não é:** é uma **triagem automática de pontos a revisar antes de publicar** — o próprio script termina com "não bloqueia, é checklist" e sempre sai com código 0, mesmo com achados `REVISAR`. **Não é** um bloqueio automático, **não é** aprovação de publicação, e **não substitui** a inspeção visual humana do `contact.png` (que continua sendo o único gate de aprovação visual do pipeline, produzido na etapa da skill `decupador-reels-cb`, antes do render completo — `qa_check.py` roda depois, sobre o resultado já renderizado).

## Gate de aprovação humana já existente
Nenhum formal na própria skill de render — ela consome o `spec.json` já aprovado visualmente pela skill `decupador-reels-cb` (ver ficha correspondente) antes do render completo. O relatório do `qa_check.py` (acima) é informativo, não um gate.

## Saída
Pasta de saída (`out_dir`, documentada no `reelcb/README.md` como `edit/` nas instruções originais da skill): `final.mp4`, `master.wav`, `stems/`, `audio_report.json` (medição de loudness/TP) e, se rodado, `qa_report.json`.

## Risco antigo, agora corrigido (histórico)
Até 2026-11-25 (commit `7178883`), o pacote `reelcb` citado nas instruções **não existia persistido em nenhum lugar acessível** ao diagnóstico original desta fundação — a busca feita em todo o perfil do usuário não encontrou vestígio dele, e a conclusão registrada então era que o código era reconstruído do zero, por sandbox, a cada execução. **Isso está superado**: o pacote está versionado neste repositório desde `7178883`, integrado à branch local pelo merge `727a465` (2026-12-12). O achado de risco original (ausência de artefato de código versionado, dependência total do texto da skill como única fonte de verdade) não se aplica mais ao código em si — continua valendo, porém, que não há teste automatizado de regressão sobre esse código.

## Capacidades do padrão (`padrao-funcionario-digital.md`) já cobertas
- Entrada esperada: ✅ explícita na skill.
- Identificação do resultado esperado: ✅ (checklist de verificação final descrita no próprio `SKILL.md`; reforçado pelo `qa_check.py` como triagem adicional, não substituta).
- Ferramentas autorizadas: ✅ implícito — rede restrita a PyPI/npm/raw.githubusercontent (conforme `SKILL.md`), sem modelos de IA; o código em `reelcb/` confirma as dependências reais (`opencv-contrib-python-headless`, `scipy`, `pillow`, `numpy`, `pytesseract`, `ffmpeg`/`tesseract` externos via `subprocess`).
- Tratamento de erro/incerteza: parcial — OCR tem fallback via try/except (na skill); `qa_check.py` sinaliza pontos a revisar, mas não decide sucesso/falha por conta própria.
- Validação do próprio resultado: ✅ — o checklist textual do `SKILL.md` mais o relatório do `qa_check.py`, que é uma camada adicional de triagem (ver seção própria), não um substituto do checklist nem do `contact.png`.
- Registro de execução: ❌ não gera registro no formato de `registro-de-execucao.md`. `audio_report.json` e `qa_report.json` são artefatos técnicos do pipeline, não o log formal (sem `funcionario`, `resultado`, `evidencia` etc. no formato definido).
- Ações que exigem aprovação humana (piso mínimo de `padrao-funcionario-digital.md`, capacidade 7: comunicação externa, movimentação financeira, exclusão de dados, efeito relevante ou irreversível): **nenhuma das quatro categorias é acionada pelo que esta skill/código de fato executa** — lê entrada, grava saída local, não comunica externamente, não movimenta dinheiro, não exclui dado, e não realiza nenhuma chamada de rede para publicar ou enviar o resultado a qualquer serviço externo (rede restrita a PyPI/npm/raw.githubusercontent). Publicar o Reel final em qualquer canal é sempre uma ação humana, fora do escopo técnico deste código. Por isso, o piso mínimo não exige aprovação adicional aqui, além do gate de `contact.png` já existente na etapa anterior — que é capacidade 5 (validação de resultado), não capacidade 7 (aprovação de ação sensível). **Importante:** esta é uma avaliação documental desta ficha, não algo que o código verifica ou aplica sozinho — nenhum mecanismo técnico impede uma versão futura do pacote de ganhar uma etapa que acionasse uma dessas categorias sem que esta ficha fosse atualizada.
- O que faz quando não consegue concluir: parcial — documentado para falha de OCR (na skill); `build.py` propaga exceções de `subprocess`/ffmpeg sem tratamento próprio documentado.

## Referência externa citada pelo `reelcb/README.md` (não verificada diretamente)
O `README.md` do pacote cita `claude/producao-reels/processo-ponta-a-ponta.md`, descrito como estando "no projeto MARKETING (claude.ai)", para o mapa completo do processo desde o roteiro até o vídeo publicado. **Esta ficha não verificou esse documento diretamente** — é uma referência externa mencionada pelo `README.md` do pacote, fora do alcance desta auditoria (que cobriu este repositório e o perfil local do usuário, não outros projetos do claude.ai). Se esse documento for relevante para a fundação de funcionários digitais, precisa ser lido e citado separadamente, não presumido a partir desta menção.
