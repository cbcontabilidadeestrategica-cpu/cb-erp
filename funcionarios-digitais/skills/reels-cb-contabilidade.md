# Ficha: reels-cb-contabilidade

**Não duplica o conteúdo do `SKILL.md` real** — só documenta o que a inspeção direta confirmou, para auditoria e referência rápida. Em caso de divergência, o `SKILL.md` real é a fonte de verdade.

- **Local real do arquivo:** `AppData\Local\Claude-Data\claude_pzs8sxrjxfjjc\rpm\f9342716\8ba89e1d\plugin_01KbMFU4TFxHzeYytt6QQj4w\skills\reels-cb-contabilidade\SKILL.md` (fora deste repositório — plugin pessoal, enviado manualmente, marketplace "My Uploads", criado em 2026-10-24).

## O que faz
Transforma uma gravação falando para a câmera em um Reel vertical 9:16 editado no padrão visual da CB (navy/creme, tipografia Inter + Playfair Display Italic), por código (FFmpeg, Python, NumPy/SciPy, Pillow, OpenCV, Tesseract OCR).

## Entrada
Idealmente duas: a gravação 4K crua sem legenda (= vídeo final) e a mesma já legendada (usada só para OCR). Se faltar uma, a skill pede.

## O que executa (sem aprovação humana)
OCR das legendas, sincronização de corte por correlação cruzada de áudio, processamento de áudio completo (normalização de voz, SFX, riser, master), extração de frames com punch-ins, renderização dos cartões, composição final via FFmpeg.

## Gate de aprovação humana já existente
Nenhum formal na própria skill de render — mas ela consome o `spec.json` já aprovado visualmente pela skill `decupador-reels-cb` (ver ficha correspondente) antes do render completo.

## Saída
Pasta `edit/`: `final.mp4`, stems de áudio separados, `master.wav`, `relatorio.md` com verificação de quadros, loudness e decisões tomadas.

## Risco identificado (verificado, não hipótese)
O pacote de código `reelcb` citado nas instruções (`reelcb.sync`, `reelcb.compose`, `reelcb/reference.py`, `reelcb/templates.py`) **não existe persistido em nenhum lugar acessível deste ambiente** — busca feita em todo o perfil do usuário não encontrou nenhum vestígio dele. Conclusão: o código é reconstruído do zero, dentro de um sandbox de execução isolado, a cada execução, a partir do texto das instruções do `SKILL.md`. Não há teste automatizado de regressão nem artefato de código versionado — a única fonte de verdade persistente é o texto da skill.

## Capacidades do padrão (`padrao-funcionario-digital.md`) já cobertas
- Entrada esperada: ✅ explícita na skill.
- Identificação do resultado esperado: ✅ (checklist de verificação final descrita no próprio `SKILL.md`).
- Ferramentas autorizadas: ✅ implícito (rede restrita a PyPI/npm/raw.githubusercontent, sem modelos de IA).
- Tratamento de erro/incerteza: parcial — OCR tem fallback via try/except, mas sem recuperação automática.
- Validação do próprio resultado: ✅ checklist textual na própria skill.
- Registro de execução: ❌ não gera registro no formato de `registro-de-execucao.md` — gera só o `relatorio.md` interno do pipeline.
- Ações que exigem aprovação humana (piso mínimo de `padrao-funcionario-digital.md`, capacidade 7: comunicação externa, movimentação financeira, exclusão de dados, efeito relevante ou irreversível): **nenhuma das quatro categorias é acionada pelo que esta skill de fato executa** — ela só lê os arquivos de entrada e grava arquivos novos de saída na pasta `edit/`; não comunica externamente, não movimenta dinheiro, não exclui dado nenhum, e não realiza nenhuma chamada de rede para publicar ou enviar o resultado a qualquer serviço externo — a própria skill documenta que sua rede é restrita a PyPI/npm/raw.githubusercontent, sem acesso a redes sociais ou qualquer canal de publicação. O arquivo final fica salvo localmente na pasta `edit/`; publicá-lo em qualquer canal (rede social, cliente, etc.) é sempre uma ação humana, fora do escopo técnico desta skill. Por isso, o piso mínimo não exige nenhuma aprovação adicional aqui, além do gate de `contact.png` já existente na skill anterior — que é capacidade 5 (validação de resultado antes de etapa cara), não capacidade 7 (aprovação de ação sensível); são coisas diferentes. **Importante:** esta é uma avaliação documental feita nesta ficha, não algo que a própria skill verifica ou aplica — não há mecanismo técnico que impeça a skill de, no futuro, ganhar uma etapa que acionasse uma dessas categorias sem que esta ficha fosse atualizada.
- O que faz quando não consegue concluir: parcial — documentado para falha de OCR; não documentado para falha de render.
