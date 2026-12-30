# Aula 11 — Embaixador e produto consistentes: packshot sem deformar

**Objetivo:** manter rosto, roupa, embalagem, logo e cor iguais em todas as cenas.

## Conceito
Consistência vem de referência, não de adjetivo no prompt. Embaixador: character sheet com frente, 3/4, perfil, corpo inteiro e expressões. Produto: packshot limpo, bem iluminado, rótulo legível, usado como referência em toda geração (Runway References, Kling Elements/Omni Reference, Veo Ingredients). Separe o que é travado (forma, logo, cor, tipografia) do que pode mudar (cenário, luz, ângulo).

## Passo a passo
1. Fotografe/renderize o packshot limpo em fundo neutro.
2. Monte a bible do embaixador e do produto (template em `../../templates/`).
3. Gere primeiro os stills de cada cena e aprove lado a lado.
4. Só anime still aprovado; corrigir still é barato, corrigir vídeo é caro.
5. Confira frame a frame: rótulo, logo, tampa, proporção, reflexo.

## Exercício
Gerar 6 stills do mesmo produto em cenários diferentes sem deformar o rótulo.

## Critério de pronto
Packshot e embaixador reconhecíveis e idênticos nas 6 cenas.

Pesquisa dez/2026: Runway é citado como referência mais clara para preservar embalagem/texto/logo a partir de foto; Kling aceita até 15 referências e 7 elements; Veo até 3 ingredientes. Fontes em `../../referencias/ferramentas-e-custos.md`.
