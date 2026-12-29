# FALHAS — advviral

| data | o que quebrou | menor correção | prompt \| infra |
|---|---|---|---|
| 29/12/2026 | diário sem vídeo: o único vídeo escolhido não baixou ("Requested format is not available"). O `transcrever.sh` usava o Python do sistema, com yt-dlp de agosto, que falhou ao resolver o player do YouTube (3 de 3 vídeos testados) | download pelo `venv/bin/python` do inemavox (yt-dlp de dezembro); o mesmo vídeo baixou e transcreveu | infra |
| 16/12/2026 | diário de 15/12 reprovado com 4 assuntos (mínimo 5): o dia não rendia o quinto na primeira escrita | `auto/rodar.sh`: diário com meta 5 e piso 3 (Nei); o corte por excesso de palavras passa a olhar a contagem real de assuntos | prompt |
| 16/12/2026 | rodada de teste (`VALIDAR=1`) no sábado ou domingo publicaria o vídeo longo no YouTube: só o curto recebia o `SEM_YT` (achado na revisão do playbook do imobviral) | `auto/rodar.sh`: `VALIDAR` passa `SEM_YT=1` também ao `longo.sh` | infra |
| 2026-11-28 | curto perto do teto (até 415 de 420 palavras); nos nichos irmãos o estouro derrubou o vídeo do dia: 19 falas × ~23 palavras não cabem em 400, e a correção só dizia "passou" | pedido de 280 a 350 palavras e até 18 por fala; ao estourar, a correção mostra as falas mais longas e tira o último assunto (aceita 4) | prompt |
| 2026-11-17 | Diário parou por assunto de 27 caracteres; correção automática não identificou o título | Encurtado o cartão f13; portão informa fala, texto e contagem, prompt exige contar espaços | prompt |
| 2026-10-26 | aviso "já publicados nos últimos 7 dias" quebrava (`agora: command not found`): aspas retas do exemplo fechavam o texto do INSTR | aspas do exemplo trocadas por « » (1 linha no rodar.sh) | prompt |
| 2026-10-13 | avatar da validação travou no estúdio (waitForURL 60 s): o título ADVVIRAL-2026-10-13-diario já tinha rascunho da rodada real e o script "continuou dele" | VALIDAR=1 usa título com -validacao | infra |
| 2026-10-13 | avatar leu "consumidor ponto gov ponto bê erre" (o Nei: gov.br se diz "gov br") | regra no roteiro.md + checar.py reprova "ponto gov" na fala (nos três motores) | prompt |
| 2026-10-13 | piloto sem vídeo: perfil HeyGen ocupado por outro processo, o Submit não pegou e o ID salvo era do rascunho ("ID não existe"); a versão com foto caiu na voz do CTA | reenvio com REUSAR_ROTEIRO=1 (avatar ok); CTA sem dois-pontos ("…agentes de IA com o curso gratuito do inema ponto club"): o tts_direct partia no ":" e o pedaço curto saía embolado (83% × 96% depois) | infra + prompt |
