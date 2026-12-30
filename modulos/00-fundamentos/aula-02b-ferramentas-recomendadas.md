# Aula 2B — Ferramentas recomendadas: generativo, 3D tradicional e híbrido

**Objetivo:** conhecer as ferramentas profissionais e onde cada uma ganha. A escolha do caminho de produção — econômico, equilíbrio ou premium — é a [Aula 2C](aula-02c-caminhos-custo-uau.md): mais de um caminho válido, custo baixo e resultado uau.

## A base comum dos caminhos

Não há um caminho único: há uma base híbrida que as três rotas da Aula 2C dosam de jeitos diferentes — generativo no centro:
1. **Imagem/referência:** modelo de imagem forte para character sheet, packshot e still de cada plano.
2. **Vídeo generativo por plano:** Kling 4.0 como cavalo de batalha (takes até 30 s, referências e keyframes), Veo 3.1 para plano-herói curto com diálogo, Seedance quando o personagem precisa sobreviver a cena longa, Runway quando direção/edição no mesmo estúdio importa. **Higgsfield quando a câmera é o plano:** agregador que roda esses mesmos modelos num saldo só, mas com presets nomeados de movimento de câmera (dolly, crash zoom, crane, FPV, orbital, rack focus) e Cinema Studio (lente, luz, cor) — você escolhe o movimento em vez de descrevê-lo no prompt e torcer. Soul ID dele treina um rosto a partir de 20+ fotos e segura a identidade entre cenas/modelos, ótimo para apresentador e embaixador de marca.
3. **Voz:** ElevenLabs (provado no A/B do curso). **Avatar:** HeyGen só quando rosto falando paga o custo.
4. **Motion/programático:** Remotion + React Three Fiber/Three.js para diagramas, dados, produto girando e 3D determinístico dentro do vídeo.
5. **Montagem:** DaVinci Resolve. **Upscale:** só no corte final.

**Blender entra como ferramenta de precisão, não como pipeline principal:** modelar produto/personagem/objeto que precisa ser idêntico sempre, renderizar still perfeito para virar first frame/referência, packshot 3D exato. Gratuito (GPL), uso comercial sem royalty; curva íngreme e render offline lento para filme inteiro.

**Unreal só quando o projeto pede mundo real-time:** cenário grande navegável, câmera virtual, previs de sequência longa, produção virtual. Para curta de 5 min e comercial de 30 s de aluno, é peso e curva sem retorno proporcional. Licença dez/2026: conteúdo linear (filme, curta, render) gratuito sem seat; royalty é para produto interativo/jogo acima de US$ 1M.

**Open source local é a alternativa gratuita ao Higgsfield e aos geradores pagos:** ComfyUI + Wan 2.2 (Apache 2.0, comercial livre) roda na sua GPU com custo marginal zero; o Wan2.2 Fun-Camera-Control traz presets nomeados de pan/zoom/rotação, o parente aberto mais próximo dos presets do Higgsfield, com vocabulário menor e geração bem mais lenta. LTX-2.5 adiciona áudio sincronizado local, mas a licença só é grátis abaixo de US$ 10M/ano de receita; HunyuanVideo/FramePack carregam restrição territorial (UE/Reino Unido/Coreia). Qualidade local de 12 GB ainda fica atrás de Veo/Kling em fotorrealismo e consistência: use local para rascunho infinito, previs e plano de apoio; plano-herói vai para o modelo fechado. Detalhe, VRAM e licenças em `../../referencias/ferramentas-e-custos.md`.

**Three.js/R3F no navegador é a ponte do programador:** cena 3D como código, agente escreve, Remotion exporta MP4 frame a frame. Ideal para produto, dados e motion; não substitui fotorrealismo de Blender/Unreal nem atuação de modelo generativo.

## Quando cada um ganha
| Situação | Escolha |
|---|---|
| Rosto atuando, diálogo, emoção | Generativo (Veo/Kling/Seedance) |
| Movimento de câmera é o efeito (crash zoom, FPV, orbital, bullet time) | Higgsfield (preset de câmera sobre o modelo) |
| Mesmo apresentador/embaixador em dezenas de peças | Higgsfield Soul ID ou HeyGen, conforme formato |
| Vários modelos sem assinar cada um | Agregador: Higgsfield ou Runway, um saldo só |
| Produto idêntico em todo plano, logo perfeito | Packshot de referência + generativo; Blender se precisar do objeto 3D exato |
| Diagrama, dado, interface, produto girando | Remotion + Three.js/R3F |
| Cenário enorme, câmera voando, previs | Unreal |
| Objeto/personagem autoral reutilizável | Blender (asset) → referência para generativo |
| Filme inteiro renderizado em 3D | Só se o estilo for animação 3D e houver tempo/equipe; não é o caminho deste curso |

## Custo e curva (resumo dez/2026)
- Generativo: pago por segundo gerado, curva baixa, retrabalho é o custo escondido.
- Higgsfield: Starter US$ 19/mês (modelos selecionados), Plus US$ 59/mês ou US$ 30/mês no anual com todos os modelos (dez/2026); créditos não acumulam. Não é o mais barato por segundo — paga-se pela direção de câmera e pelo catálogo num lugar só.
- Blender: US$ 0, curva alta, custo é tempo de modelagem/render.
- Unreal: gratuito para linear, curva alta, custo é aprendizado e máquina.
- Three.js/R3F: gratuito (MIT); Remotion gratuito para indivíduo/equipe até 3, licença de empresa acima disso. Curva média para quem programa — e agente de código achata essa curva.

## Exercício
Para o seu projeto (curta ou comercial), preencha a tabela de decisão plano a plano: generativo, 3D programático, Blender ou Unreal — com justificativa de custo.

## Critério de pronto
Você defende a stack do seu projeto em 1 minuto, dizendo o que NÃO vai usar e por quê — e escolhe sua rota na Aula 2C.

Fontes em `../../referencias/ferramentas-e-custos.md`.
