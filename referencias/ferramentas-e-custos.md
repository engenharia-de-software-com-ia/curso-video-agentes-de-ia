# Ferramentas e custos — estado em dezembro de 2026

> Verificado em 30/12/2026 a partir das fontes abaixo. Preço de vídeo IA muda toda semana: confira a página oficial antes de comprar. Valores em US$, antes de imposto, salvo indicação.

## Geradores de vídeo (curta e propaganda)
| Modelo | Forte em | Duração/plano | Consistência | Preço de referência |
|---|---|---|---|---|
| Veo 3.1 (Google) | plano curto fotorrealista, diálogo e áudio nativo | 4–8 s | Ingredients: até 3 imagens; first/last frame; Extend | API Standard US$ 0,40/s com áudio (720p/1080p), 4K US$ 0,60/s; Fast US$ 0,10–0,12/s; Lite US$ 0,05–0,08/s |
| Kling 4.0 (Kuaishou) | takes longos, ação, keyframes | 3–30 s (4.5 Preview até 45 s) | Omni Reference até 15 referências, 7 elements, até 10 keyframes, voice profiles | API ~US$ 0,157/s 720p, US$ 0,235/s 1080p; planos desde US$ 8,80/mês (660 créditos), uso comercial no plano pago |
| Seedance 2.5 (ByteDance) | personagem em cena longa, muitas referências | até 30 s | até 30 imagens + vídeo/áudio de referência | ~US$ 0,23/s (via API/agregadores; estimativa de comparativo) |
| Runway Gen-4.5 | controle, edição, estúdio multi-modelo | 2–10 s | References até 3 imagens; Aleph 2.0 edição vídeo-a-vídeo | 12 créditos/s (Turbo 5); Standard US$ 15/mês, 625 créditos ≈ 52 s de Gen-4.5 |
| Higgsfield (agregador) | **controle de câmera por preset** + dezenas de modelos de terceiros num saldo só | depende do modelo escolhido | Soul ID: identidade treinada com 20+ fotos, vale entre modelos; Marketing Studio p/ anúncio de produto | Starter US$ 19/mês (270 créditos, modelos selecionados); Plus US$ 59/mês ou US$ 30/mês no anual (1.200 créditos, todos os modelos); Ultra desde US$ 129/mês ou US$ 45/mês no anual (3.000 créditos) — preços US lidos 21–29/12/2026, promoções frequentes |
| Hailuo / Luma / Pika | variantes rápidas, social | curto | referências de produto/marca | varia; Pika citado para volume de variantes curtas |

Leitura prática dos comparativos de dez/2026: personagem que precisa sobreviver a cena longa → Seedance/Kling; plano-herói curto com diálogo → Veo; direção e edição no mesmo lugar → Runway (que também revende Kling, Seedance e Veo num saldo só). Taxa de retrabalho importa mais que preço por segundo: orce 2–3 tentativas por plano.

**Higgsfield em detalhe (pesquisado 30/12/2026):** não é um modelo, é uma camada de direção sobre modelos de terceiros (Veo, Kling, Seedance e outros; a contagem do catálogo varia por fonte) com um saldo de créditos só. O diferencial é câmera: biblioteca de 65–70+ presets nomeados de movimento (dolly in/out, dolly zoom, crash zoom, crane, FPV drone, bullet time, orbital, whip pan, rack focus etc.), empilháveis até 3 movimentos, mais o Cinema Studio com controles de lente, luz, gênero e cor — em vez de descrever o movimento no prompt e torcer, você escolhe o preset. Isso conversa direto com a coluna de câmera da shot list (Aula 17). Consistência: **Soul ID** treina identidade a partir de 20+ fotos de referência e reaplica o mesmo rosto entre cenas e modelos — forte para apresentador/embaixador de marca; para personagem fictício sem fotos reais, a bible com character sheet continua sendo o caminho, e animal (a Baleia) não é caso de Soul ID. Extras: Marketing Studio (anúncio a partir da URL do produto), lip-sync/localização, Canvas e Supercomputer (geração paralela em volume, planos altos). Limites: créditos de assinatura **não acumulam** (expiram no ciclo); retentativa e upscale cobram de novo; plano Free não tem créditos mensais e pode sair com marca d'água visível; "ilimitado" vale só na web e com velocidade dinâmica em pico; Starter trava parte do catálogo (Plus é o primeiro plano com todos os modelos); preços e promoções mudam com frequência — confira a página oficial no dia da compra.

## Open source / local (alternativa ao Higgsfield e aos geradores pagos)

Rodando na sua GPU via **ComfyUI** (GPL-3.0, interface de nós; templates oficiais de Wan e LTX), custo marginal ≈ energia elétrica, sem marca d'água, sem crédito expirando e com privacidade total (produto sob NDA não sai da máquina). O preço é tempo, curva de aprendizado e qualidade abaixo do topo fechado. **A licença que manda é a dos pesos, não a do código** — separe:

| Modelo | Câmera/controle | VRAM prática | Licença dos pesos |
|---|---|---|---|
| **Wan 2.2 TI2V-5B** (Alibaba) | prompt + first/last frame, LoRAs | 8 GB+ no ComfyUI com offload (720p 24 fps); script oficial pede 24 GB | **Apache 2.0** — comercial livre, sem teto |
| **Wan 2.2 A14B** (T2V/I2V) + **Fun-Camera-Control** | presets nomeados: pan ↑↓←→, zoom in/out, rotação e combinações; LoRAs de dolly/orbital/crane da comunidade | oficial 80 GB; na prática GGUF Q4 + offload roda em 12 GB a 480p, lento (minutos por clipe de 5 s) | **Apache 2.0** |
| **LTX-2.5** (Lightricks) | prompt, IC-LoRAs de câmera; **áudio sincronizado nativo**, até 20 s | oficial 32 GB; fp8/int8 tenta 9–12 GB sem recomendação do fabricante | Community: comercial grátis **abaixo de US$ 10M/ano** de receita; acima, licença paga. Não é OSI |
| **HunyuanVideo 1.5** (Tencent) | prompt, I2V | mínimo 14 GB com offload (6 GB via WanGP) | Tencent Community: **não vale em UE, Reino Unido e Coreia do Sul**; teto de MAU |
| **FramePack** (sobre HunyuanVideo 13B) | I2V progressivo, até 60 s contínuos | **6 GB** (RTX 30/40/50) | código Apache 2.0, mas herda os termos dos pesos Hunyuan; sem manutenção ativa desde out/2025 |
| CogVideoX, Open-Sora, Mochi 1 | — | 4–24 GB conforme variante | Apache no código/pequenos, licenças próprias nos grandes; **parados/sem pesos novos desde 2025** — não baseie produção neles |

Leitura honesta dez/2026: Wan 2.2 é o open de uso comercial limpo e o melhor I2V local; o Fun-Camera é o equivalente aberto mais próximo dos presets do Higgsfield, mas com vocabulário menor (pan/zoom/rotação, sem crash zoom/FPV/bullet time prontos) e bem mais lento. LTX-2.5 é o único local com som sincronizado, mas qualidade medida fica atrás de Veo/Kling (meio da tabela em ranking público de dez/2026) e a licença tem teto de receita. Nenhum local de 12 GB entrega o fotorrealismo, a duração e a consistência de Veo 3.1/Kling 4.0 hoje: local ganha em rascunho infinito, previs, plano de apoio, privacidade e custo zero por tentativa; plano-herói continua pedindo modelo fechado.

**Hardware de referência do curso:** desktop RTX 5070 12 GB roda Wan TI2V-5B 720p e, com GGUF+offload, A14B/Fun-Camera em 480p lento; notebook RTX 4050 6 GB fica com FramePack e rascunho leve. RAM do sistema importa tanto quanto VRAM no offload (32 GB+ recomendado).

## Voz, avatar e lip-sync
- **ElevenLabs**: Starter US$ 6/mês, 30 mil créditos ≈ 30 min de voz, clone instantâneo e uso comercial; gratuito sem licença comercial. Caso real do curso: US$ 1 no primeiro mês, ~30 mil créditos; voz de vídeo de 45 s = 0,07 centavos de dólar (30/12/2026).
- **Chatterbox** (Resemble AI, MIT, local): gratuito e comercial, mas perdeu o A/B na voz de Luan em 30/12/2026. Plano B.
- **HeyGen**: Creator US$ 29/mês (US$ 24 anual), 600 créditos; Avatar 6 Turbo 20 créditos/min ≈ US$ 0,97/min; Avatar V 48 créditos/min ≈ US$ 2,32/min. Regeneração cobra de novo.
- Lip-sync dedicado sobre footage existente existe (ex.: Eleven Lipsync, lançado dez/2026, ~US$ 3,30/min 1080p segundo fonte secundária) — caro; planeje diálogo já gerado sincronizado.

## Produto e marca (propaganda)
- Runway é citado como referência mais clara para preservar embalagem, texto, logo e cor a partir de foto limpa do produto; HeyGen para apresentador + produto e versões multilíngues; Pika para muitas variantes curtas.
- Regra de produção: packshot limpo como referência em toda geração, still aprovado antes de animar, conferência frame a frame de rótulo/logo/proporção.

## Som, montagem e acabamento
- Trilha: Suno/Udio ou biblioteca licenciada. Efeitos/ambiente: ElevenLabs e bibliotecas.
- Montagem/cor: DaVinci Resolve (gratuito), Premiere ou CapCut. Upscale: Topaz Video AI ou similar, só no corte final.

## Licenças e disclosure
- Uso comercial: em geral só em plano pago (Kling, ElevenLabs e congêneres); gratuito = marca d'água e/ou sem direito comercial. Confira os termos do plano contratado.
- Higgsfield: uso comercial nos planos pagos, sem licença separada; termos (atualizados 16/12/2026, seção 4.4) dizem que a empresa não reivindica propriedade dos outputs nem restringe uso comercial, direitos sobrevivem ao cancelamento e podem ser transferidos/sublicenciados ao cliente. Ressalvas: abaixo do Enterprise, inputs/outputs podem treinar os modelos deles; output pode carregar marca invisível de proveniência (C2PA) que não deve ser removida; unicidade do output não é garantida. Para trabalho de cliente, gere em plano pago.
- Brasil: guia do CONAR (efeitos desde 01/06/2026) aplica as regras de publicidade ao conteúdo feito/editado/segmentado com IA, mantém identificação de publicidade e proíbe induzir a erro; não cria rótulo geral obrigatório de IA. Responsabilidade é de anunciante, agência e criador.
- Plataformas: TikTok exige rótulo em anúncio totalmente feito ou significativamente alterado por IA (sem rótulo, rejeita/restringe); YouTube pede declaração em conteúdo realista gerado/alterado; Meta rotula conteúdo de IA e exige declaração em anúncio político/social. EU AI Act art. 50 exige disclosure de deepfake desde 02/08/2026 para quem veicula na UE.

## Fontes (verificadas em 30/12/2026)
- Comparativo dez/2026 (preços conferidos 05/12/2026): https://zcc.app/best-ai-video-generators-december-2026.html
- Custos por segundo e modelos (atualizado dez/2026): https://ai.vi.ki/video
- Seedance × Kling × Veo × Runway, preços nas páginas oficiais em 01/12/2026: https://www.antheia.win/en/posts/seedance-kling-veo-runway-cost-comparison/
- Kling 4.0, planos e uso comercial (conferido 28/12/2026): https://blog.kreativemedia.io/kling-review/
- Runway Gen-4 References e preços (dez/2026): https://no-lang.com/en/learn/runway-gen-4-en
- Veo 3.1 Ingredients e preços: https://hookflint.com/models/veo-3-1
- HeyGen × ElevenLabs, custo por minuto (páginas oficiais lidas 10 e 18/12/2026): https://theaivideoreport.com/ai-video-price-tracker/
- Produto/packshot consistente (dez/2026): https://www.cloudspress.com/which-ai-video-platform-best-preserves-product-packaging-in-ads/
- Workflow de curta com IA: https://domer.io/blog/ai-video-creation-workflow-from-prompt-to-final-cut
- Disclosure em ads por plataforma (lido 28/12/2026): https://sarra.pro/en/guides/ai-video-ads-rules/
- CONAR e IA na publicidade (guia 2026): https://www.pdka.com.br/novo-guia-do-conar-atualiza-publicidade-com-influenciadores-afiliados-e-inteligencia-artificial/
- Higgsfield, página oficial de preços (lida 30/12/2026): https://higgsfield.ai/pricing
- Higgsfield, Soul ID e Cinema Studio (blog oficial): https://higgsfield.ai/blog/best-ai-video-consistent-characters
- Higgsfield, planos/créditos conferidos 21/12/2026 na folha oficial de preços e termos de 16/12/2026: https://genaipicks.com/blog/higgsfield-pricing-plans-discount/
- Higgsfield, preços lidos 25/12/2026: https://routerank.io/guides/higgsfield-pricing
- Higgsfield, review de controle de câmera (preços de 15/12/2026, conferidos 23/12/2026): https://intelligencejet.com/articles/melhores-ferramentas-de-ia/higgsfield-ai-review/
- Higgsfield, uso comercial e termos seção 4.4 (conferido 17–30/12/2026): https://aliteq.com/higgsfield-commercial-use
- Open source local, licenças dos pesos e VRAM (pesquisado 03/12/2026): https://awesomeosai.com/self-hosted/video-generation
- Wan 2.2 no ComfyUI, VRAM oficial × prática (conferido 04/12/2026): https://pixelrope.com/blog/comfyui-wan-2-2
- Wan2.2 Fun Camera Control, presets e workflow (docs ComfyUI, atualizado 19/12/2026): https://docs.comfy.org/tutorials/video/wan/wan2-2-fun-camera
- Câmera local × Higgsfield, tempos medidos (lido 14/12/2026): https://kalarislabs.com/blog/camera-control-image-to-video
- LTX-2.5, licença abaixo de US$ 10M e VRAM oficial (dez/2026): https://creatide.ai/blog/ltx-2-5-complete-guide-features-limits-workflows
- Ranking/qualidade dez/2026, LTX-2.5 × Veo/Kling (atualizado 27/12/2026): https://rctv.com/posts/ai-video-stack-2026/
- Licenças e VRAM por projeto, conferido 24/12/2026: https://www.aitoolscout.io/projects/open-source-ai-video-generator

## 3D tradicional e navegador (para a Aula 2B)
- Blender × Unreal × Cinema 4D para vídeo IA (páginas oficiais lidas 06/11/2026): https://kreatorflow.ai/guides/blender-unreal-cinema-4d-cascadeur-for-ai-video
- Blender 5.3 × Unreal 5.9, licenças (conferido 18/12/2026): https://irendering.net/unreal-engine-vs-blender-which-one-is-better-to-choose/
- EULA Unreal 5.9: linear gratuito sem seat, limiar US$ 10M (10/12/2026): https://www.unrealengine.com/news/whats-changing-in-the-unreal-engine-eula-with-5-9
- Three.js/R3F no Remotion, render determinístico (dez/2026): https://shortsblink.com/blog/3d-video-threejs-remotion
- Bibliotecas 3D no navegador para vídeo de produto: https://github.com/anastasiyaw/knowledge-space/blob/HEAD/docs/web-frontend/3d-browser-libs-for-video.md
