# Aula 2C — Os melhores caminhos: custo baixo, resultado uau

**Objetivo:** escolher entre mais de um caminho profissional de produção — não existe um único jeito certo. Existe o caminho que cabe no seu orçamento sem entregar vídeo mediano.

**A regra da casa (decisão de Luan, 30/12/2026):** mostrar os melhores caminhos, não um caminho único. Custo tem que ser baixo, resultado tem que ser excelente — aquele vídeo que faz dizer "uau". Caminho que economiza e entrega morno está fora; caminho que entrega uau queimando dinheiro à toa também.

## O truque que mantém custo baixo sem perder o uau

O custo de vídeo com IA não está no preço por segundo. Está no **retrabalho**: cada plano gerado errado é dinheiro jogado fora. Orce **2–3 tentativas por plano** mesmo trabalhando bem; sem método, são 4–5 ou mais.

O que corta o retrabalho pela metade é aprovar barato antes de gastar caro:

1. **Still aprovado antes de animar.** Gere a imagem do plano (personagem, produto, cenário, luz) e aprove a imagem. Imagem é barata; vídeo é caro. Só anima o que já está certo parado.
2. **Referência travada, não adjetivo.** Character sheet, packshot limpo e plate de cenário entram como referência em toda geração. É isso que segura o mesmo personagem e o mesmo produto de cena em cena.
3. **First/last frame e encadeamento.** O último frame de um plano vira o primeiro do próximo: continuidade sem pagar regeneração da cena inteira.
4. **Plano-herói recebe o orçamento; plano de apoio, não.** O uau mora em 20% dos planos. Gaste neles; o resto resolve com motion, corte e som.
5. **Upscale só no corte final.** Gerar tudo em 4K desde o rascunho é pagar caro para descartar.

Exemplo com os números desta aula: o curta na Rota B custa ~US$ 123 com 2,5 tentativas por plano. Com 5 tentativas — gerar direto sem still aprovado — o mesmo curta passa de US$ 240. **O still aprovado vale mais que qualquer desconto de plano.**

## As três rotas

### Rota A — Econômico inteligente
*Para quem está começando, produzindo volume ou testando ideia. Uau por desenho, não por força bruta.*

| Etapa | Ferramenta |
|---|---|
| Roteiro/spec | Equipe de agentes (OpenBot) |
| Still/referência | Modelo de imagem; character sheet e packshot travados |
| Vídeo | Veo 3.1 Lite/Fast nos planos de apoio; Kling 4.0 720p nos planos-herói. Com GPU própria (12 GB+), Wan 2.2 local no ComfyUI assume rascunho, previs e plano de apoio a custo marginal zero — Apache 2.0, comercial livre; Fun-Camera dá preset de pan/zoom sem pagar Higgsfield |
| Voz | ElevenLabs (medido em produção: 0,07 centavos num vídeo de 45 s) ou Chatterbox local grátis |
| Avatar | Nenhum — motion e tela cheia seguram o vídeo |
| Motion/3D | Remotion + Three.js/R3F (grátis), Blender para asset exato |
| Montagem | DaVinci Resolve (grátis); upscale só se o destino exigir |

- **Onde economiza:** sem avatar, sem 4K, modelo barato no apoio, metade do curta resolvida com motion/still/corte em vez de geração.
- **Onde gasta:** nos 2–4 planos-herói e na voz boa (que custa quase nada).
- **Risco de qualidade:** consistência de personagem/produto mais frágil nos modelos baratos; exige still aprovado rigoroso e conferência frame a frame. Desenhe cenas que o modelo barato acerta: menos mão, menos texto, menos multidão.
- **Para quem serve:** aluno começando, criador de volume, teste de conceito antes de vender.

### Rota B — Equilíbrio recomendado ⭐
*O caminho padrão do curso: melhor relação custo × uau para trabalho profissional.*

| Etapa | Ferramenta |
|---|---|
| Roteiro/spec | Equipe de agentes (OpenBot), spec cena a cena |
| Still/referência | Modelo de imagem forte; bible de personagem/produto |
| Vídeo | Kling 4.0 1080p como cavalo de batalha; Veo 3.1 Fast no diálogo/plano-herói; Seedance em cena longa de personagem. Alternativa de casa única: Higgsfield Plus (todos os modelos num saldo, presets de câmera) quando o movimento de câmera carrega o uau do comercial/curta |
| Voz | ElevenLabs |
| Avatar | HeyGen Turbo só onde o rosto paga: abertura, fechamento, apresentação |
| Motion/3D | Remotion + Three.js/R3F; Blender para produto/objeto idêntico |
| Montagem | DaVinci Resolve; upscale no corte final |

- **Onde economiza:** avatar parcial em vez de vídeo inteiro falado; modelo certo por plano em vez do mais caro em tudo; still aprovado segurando tentativas em 2–3.
- **Onde gasta:** geração 1080p dos planos principais e os segundos de avatar.
- **Risco de qualidade:** baixo a médio. O risco vira direção (roteiro, ritmo, som), não ferramenta.
- **Para quem serve:** profissional vendendo para cliente, aluno no projeto final, produção de autoridade séria.

### Rota C — Premium / uau máximo
*Para quando o vídeo precisa parar o dedo, ganhar prêmio ou fechar contrato grande — e o orçamento acompanha.*

| Etapa | Ferramenta |
|---|---|
| Roteiro/spec | Equipe de agentes + revisão humana de direção |
| Still/referência | Stills premium; Blender para asset/produto perfeito virando referência |
| Vídeo | Veo 3.1 Standard (áudio/diálogo nativo) nos heróis e diálogos; Seedance nas cenas longas de personagem; Runway para direção/edição fina; Higgsfield Ultra quando preset de câmera + geração paralela em volume (Supercomputer) encurtam o prazo |
| Voz | ElevenLabs; diálogo nativo do Veo onde atuação manda |
| Avatar | HeyGen Avatar V, vídeo inteiro se o formato for apresentador |
| Motion/3D | Remotion + Three.js/R3F; Blender/Unreal se o mundo pedir |
| Montagem | DaVinci Resolve, cor caprichada, upscale no final |

- **Onde economiza:** quase nada — economiza tempo e risco, não dinheiro. Ainda assim usa still aprovado: premium não é sinônimo de desperdício.
- **Onde gasta:** preço por segundo 2–6× a Rota A, 3 tentativas por plano, avatar no motor caro.
- **Risco de qualidade:** o menor dos três em imagem/consistência; o risco passa a ser gastar premium em ideia fraca. Uau não salva roteiro ruim.
- **Para quem serve:** campanha de marca grande, peça de portfólio, curta de festival, cliente pagando pelo melhor.

## Quanto custa cada entregável (estimativa dez/2026)

Base: preços de `../../referencias/ferramentas-e-custos.md` (verificados em 30/12/2026). Custo **marginal de geração**, já com retrabalho: segundos finais × tentativas × preço/segundo. Assinaturas fixas fora da conta (ver nota abaixo). Confira o preço oficial antes de comprar: muda toda semana.

| Entregável | A — Econômico | B — Equilíbrio ⭐ | C — Premium |
|---|---:|---:|---:|
| Vídeo de autoridade 45 s | ~US$ 0,01 (voz ElevenLabs; motion grátis) | ~US$ 0,35 (avatar Turbo em ~20 s + voz) | ~US$ 10 (Avatar V inteiro + plano-herói Veo Standard) |
| Comercial 30 s | ~US$ 6 | ~US$ 15 | ~US$ 28–35 |
| Curta 5 min | ~US$ 45–70 | ~US$ 100–140 | ~US$ 240–320 |

Como a conta foi feita (para você refazer com o preço do dia):

- **Autoridade 45 s, Rota A:** voz ElevenLabs medida em produção, 0,07 centavos, Remotion/DaVinci grátis. **Rota B:** HeyGen Turbo US$ 0,97/min × 20 s ≈ US$ 0,32 + voz. **Rota C:** Avatar V US$ 2,32/min × 0,75 min ≈ US$ 1,74 + plano-herói Veo Standard 8 s × US$ 0,40 × 2,5 tentativas = US$ 8.
- **Comercial 30 s, Rota A:** 20 s Veo Lite (~US$ 0,065/s) + 10 s Kling 720p (US$ 0,157/s), 2 tentativas ≈ US$ 5,70. **Rota B:** 20 s Kling 1080p (US$ 0,235/s) + 10 s Veo Fast (~US$ 0,11/s), 2,5 tentativas ≈ US$ 14,50. **Rota C:** 15 s Veo Standard (US$ 0,40/s) + 15 s Seedance (~US$ 0,23/s), 3 tentativas ≈ US$ 28, sem contar upscale/acabamento.
- **Curta 5 min, Rota A:** ~180 s gerados em Kling 720p × 2 tentativas ≈ US$ 57 + voz (5 min ≈ US$ 1 no Starter) — o resto é motion, still e corte. **Rota B:** 180 s Kling 1080p + 60 s Veo Fast, 2,5 tentativas ≈ US$ 122 + voz. **Rota C:** 120 s Veo Standard + 180 s Seedance, 3 tentativas ≈ US$ 268 + voz/acabamento.

**Nota das assinaturas:** em volume baixo, o fixo domina — Kling desde US$ 8,80/mês, ElevenLabs Starter US$ 6/mês, Runway Standard US$ 15/mês, HeyGen Creator US$ 29/mês. Não assine tudo: escolha **uma** casa principal (um agregador tipo Runway ou Higgsfield revende Kling/Seedance/Veo num saldo só) + ElevenLabs, e só adicione HeyGen no mês em que avatar entrar. Uso comercial, em geral, só em plano pago. Higgsfield na conta das rotas: Starter US$ 19/mês trava parte do catálogo, então não serve de casa única na Rota A; o Plus (US$ 59/mês ou US$ 30/mês no anual, 1.200 créditos, dez/2026) é a porta de entrada real dele e mora na Rota B como alternativa ao assinar Kling+Veo separados — vale quando preset de câmera reduz tentativa errada, porque crédito dele também queima a cada retentativa e não acumula para o mês seguinte.

## Como escolher a rota

| Pergunta | Se sim → |
|---|---|
| É teste, volume ou primeiro produto? | Rota A |
| Cliente pagando, prazo e padrão profissional? | Rota B |
| A peça precisa ser a melhor da sala e há orçamento? | Rota C |
| O roteiro ainda está fraco? | Nenhuma: volte para a spec. Rota nenhuma salva ideia fraca |

Você pode misturar: curta na Rota B com abertura e clímax na C é, na prática, o que produção profissional faz. A rota é por plano, não uma religião.

## Exercício

Para o seu projeto (autoridade, comercial ou curta), monte a tabela dos planos e marque cada um: rota A, B ou C, ferramenta, segundos e tentativas orçadas. Some e chegue no custo estimado do seu entregável antes de gerar qualquer coisa.

## Critério de pronto

Você defende sua rota em 1 minuto: onde economiza, onde gasta, qual plano carrega o uau — e mostra a conta com retrabalho incluído.

Fontes e preços completos em `../../referencias/ferramentas-e-custos.md`.
