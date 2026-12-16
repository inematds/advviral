# CLAUDE.md — advviral

Conta/autor: `inematds <inematds@gmail.com>`, repo `inematds/advviral`. Fluxo e agenda: README.md. Base de cada edição: `edicoes/<ed>/base.md`. Projetos irmãos (mesmo motor): `~/projetos/saudeviral` (de onde foi clonado) e `~/projetos/finviral`.

- **Radar Viral (Nei, 10/11/2026) — vale sobre as notas antigas de canal e horário abaixo:** este nicho faz parte do Radar Viral e publica no **lives24** pela fila única `~/projetos/radar-viral` (timer `radar-viral`, 1 vídeo por hora, `radar.json`). Gera às 06:00; o vídeo fica `PUBLICAR_PENDENTE` (serviço com `RADAR_VIRAL=1`) e sai já na hora seguinte. Pendente com mais de 24 h é esquecido. Segurar: `touch <edição>/SEGURAR`.
- Base do que já foi publicado: `auto/usados.tsv` (local, fora do git; `auto/usados.py ids|recentes|registrar`, igual ao finviral). Cada edição publicada registra só os vídeos CITADOS no base.md, com o assunto; o diário exclui esses vídeos e recebe no prompt os assuntos dos últimos 7 dias. Assunto repetido por OUTRO canal pode (outro ponto de vista): a fala liga os dois ("o Fulano também falou sobre isso") e mostra o que muda; só não reconta igual. (Nei, 14/10/2026)

- Criado em 13/10/2026 a pedido do Nei: "vamos criar um novo nicho chamado advviral sobre área de direito, os principais juristas e pessoas de direito que viralizam e que agregam para as pessoas … criar um repo, postar no portal e já criar o vídeo como você faz com o saudeviral; o canal pode ser o mesmo do saudeviral". Sai SEMPRE com o avatar HeyGen, é PUBLICADO no YouTube **Radar Viral (lives24)** por `auto/publicar.sh` (yt-pubx) e vai SEMPRE ao bot v3 com o link. A versão com foto (avatar falhou) só vai ao bot.
- **Canal trocado em 14/10/2026:** do lives12 (Inema Pro, junto do saudeviral) para o **lives2 (INEMA TIA), junto do finviral**, a pedido do Nei ("o advviral coloca junto no lives2"). Marca na tela do longo: "INEMA TIA · RADAR DIREITO".
- Agenda (systemd usuário, `systemd/`): diário seg–sex 08:00, semanal sáb 08:00, domingo dom 08:00 → `auto/rodar.sh <modo>`. 08:00 para não disputar GPU/Whisper e o perfil do HeyGen com o finviral (02:00) e o saudeviral (05:00). Avulso: `auto/rodar.sh <modo> <data>`.
- Influenciadores em `canais.json` (só YouTube; base em `pesquisa/influenciadores.md`). O Nei inclui/exclui. Eu posso SUGERIR (no bot) nome consolidado (advogado com OAB, professor, promotor, juiz, jurista) — nunca emergente nem quem vende causa ganha; só entra com ok dele. Os juristas de doutrina (Tartuce, Lenza, Streck) estão pequenos ou parados no YouTube em 13/10/2026: fora da coleta.
- Coleta só por yt-dlp (metadados) + inemavox (áudio e Whisper local). Roteiro por `claude -p` (assinatura). Sem API paga.
- Avatar: HeyGen pelo ESTÚDIO (assinatura, `motor/avatar_heygen.sh`, trava compartilhada `~/.cache/inemaccbot/heygen-estudio.lock`). Títulos `ADVVIRAL-…`. Oferta de troca de plano do HeyGen: SEMPRE recusar.
- Sábado e domingo: além do curto 9:16, o LONGO 16:9 "A semana explicada" (`auto/roteiro-longo.md` → `auto/checar.py --longo` → `auto/longo.sh`).
- Regras de direito (no roteiro): todo fato/número tem trecho literal no base.md; tudo relatado e atribuído; nada de "faça X" como instrução jurídica (fecha com "cada caso é um caso: procure um advogado ou a defensoria pública"); lei/artigo/prazo/tema do STF só como dito no transcript; proposta não é lei em vigor; política e caso criminal atribuídos, sem lado, sem chamar ninguém de culpado; propaganda do escritório fora; "Não substitui orientação de um advogado." obrigatório (o `checar.py` reprova sem).
- Referência de formato: `edicoes/referencia/` é uma edição do saudeviral (o roteiro diz para copiar só o formato). Trocar por uma edição do advviral aprovada pelo Nei quando houver.

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule under ## Lessons, so it never happens again.

## Lessons

- Cartão de assunto: máximo 24 caracteres incluindo espaços; antes de entregar, medir cada título com len(), sem alterar o texto falado. (17/11/2026)

- Tratar por "você" (nunca "tu/teu/ti/te prepara") e CTA SEMPRE só o inema.club — nada de "segue o canal", vídeo longo ou canal do YouTube; o portão (checar.py / rodar.sh) reprova. (Nei, 11/10/2026)
- Motor do curto: f1 com hero não leva numero/ficha/caixa (ficava número sobre número); o numero entra no início da fala e fica até o próximo visual (senão a parte de cima fica vazia); legenda cola número partido pelo Whisper ("7 ,7 %" → "7,7%"). (11/10/2026)
- Narração e pergunta tratam por "você", nunca "tu"/"teu"/"te prepara" (pedido do Nei, 10/10/2026). A edição de referência foi convertida também, porque o modelo copia o tom dela.
- Miniatura do fundo aparece INTEIRA (16:9, sem zoom) no meio da tela escura, sem preenchimento desfocado: o Nei reprovou o zoom de cover em 9:16 e depois o desfocado ("parece que quer esconder algo"). (10/10/2026)
- Curto = RESUMO DOS DEZ com meta de 5 assuntos (um por influenciador sempre que der; o diário aceita 3 quando o período não rende outro, Nei 16/12/2026; semanal e domingo mantêm 5), 2–3 min, 14–20 falas, até 420 palavras; cada assunto continua inteiro (contexto, o que ele disse, o que muda pra quem assiste) e termo técnico explicado na fala. Substitui o "no máximo 3 assuntos" de 10/10: o Nei pediu em 13/10/2026; o portão conta os vídeos distintos do base.md (MIN_ASSUNTOS).
- Viradas (Nei, 14/10/2026): 1 s de cartão "ASSUNTO n DE N" antes de cada assunto e antes da pergunta, com a voz parada (gerar_cena.py abre o buraco e grava respiros.json; motor/respiros.py faz o mesmo no áudio/avatar). Fala sem ficha nem número leva manchete no topo; sem caixa, o lado do avatar mostra o índice do radar.
- Quadro 0: o rosto do Nei ocupa toda a parte de baixo (1080x720 em y=1200, sem moldura) até o fim da 1ª fala; depois o quadro padrão (palco.html + compor_avatar.sh). (13/10/2026)
- gov.br na fala = "gov bê érre", sem "ponto" ("consumidor gov bê érre"); o checar.py reprova "ponto gov". O avatar leu "consumidor ponto gov ponto bê erre" no advviral de 13/10 e o Nei reprovou. (13/10/2026)
- Título do hero mede depois de carregar a fonte (document.fonts.load). (10/10/2026)
- (Herdadas do finviral, mesmo motor.) Cadeia longa (HeyGen + render + publicação) disparada à mão vai por `systemd-run --user --unit …`, nunca como background da sessão. O `avatar_heygen.sh` retoma sem reenviar.
- Legenda palavra a palavra: bloco por TAMANHO (≤18 letras); palavra da legenda vem do roteiro (o Whisper erra nome próprio).
- No palco.html, função global não pode se chamar `render` (usar `desenhar`).
- Âncora `"em"` casa com o Whisper, que escreve números em algarismos: ancorar em palavra comum.
- O conferidor de voz reprova "dois e meio por cento": escrever "dois vírgula cinco".
- Citação no quadro e no base.md = literal do transcript; o `auto/checar.py` reprova paráfrase.
- Não editar `auto/rodar.sh` (ou qualquer .sh) enquanto uma rodada está em execução: editar cópia e trocar com `mv`.
- Longo: deixa `"trecho#2"` (da docstring) é reprovada pelo checar.py (o `2` conta como número) e "duas"/"uma" escapam do portão mas o Whisper escreve "2": escolher deixa única só com palavra comum. (31/10/2026)
- A voz do HeyGen chega ~-26 dB: mixar SEMPRE com loudnorm -14 LUFS e medir antes de enviar.
