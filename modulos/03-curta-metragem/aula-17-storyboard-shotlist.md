# Aula 17 — Storyboard e shot list

**Objetivo:** desenhar o filme antes de gastar geração.

## Conceito
Storyboard é contrato de custo: cada plano tem still, duração, movimento de câmera, diálogo e som. Shot list em tabela (template em `../../templates/shot-list.md`). Plano sem still aprovado não entra em geração.

## Passo a passo
1. Transforme cada cena em planos de 4–10 s.
2. Gere o still de cada plano a partir da bible.
3. Defina câmera: fixa, pan, tracking, close — um movimento por plano.
4. Some as durações e confira os 5 minutos antes de gerar vídeo.

## Exercício
Storyboard completo com stills e shot list somando ~300 s.

## Critério de pronto
Custo estimado do curta calculado plano a plano.

## Linguagem de câmera: cena, foco, zoom, movimento

É a câmera que transforma geração em cinema. O gerador entende vocabulário de set — use os termos certos, **um movimento por plano**:

**Enquadramento:** plano geral extremo (personagem pequeno no mundo) · plano geral · plano médio · plano americano · close · close extremo (olho, mão, objeto). Perto = emoção; longe = contexto e escala.

**Foco e lente:** profundidade de campo profunda (`deep focus`, tudo nítido — paisagem, sertão) × rasa (`shallow depth of field`, fundo desfocado — rosto, detalhe); **rack focus** = transferir o foco de um sujeito para outro no mesmo plano; grande-angular deforma e amplia espaço, tele comprime e isola.

**Zoom × dolly:** zoom aproxima sem mover a câmera (achata, sensação de observação); dolly-in move a câmera (paralaxe, sensação de entrar na cena). Não são sinônimos no prompt: `slow zoom in` ≠ `slow dolly in`.

**Movimentos:** fixa (`static shot`) · pan (giro horizontal) · tilt (giro vertical, ex.: subir para o céu) · tracking/dolly lateral (acompanha) · crane (sobe/desce) · handheld (mão, urgência) · orbital (gira em torno do sujeito).

**Coluna de câmera na shot list:** plano · lente/foco · movimento · duração. Sem essa coluna, o storyboard é álbum de fotos; com ela, é roteiro técnico gerável. Exemplos aplicados aos 5 beats da demonstração: [Vidas Secas](demonstracao-vidas-secas.md).

**Preset de câmera (Higgsfield):** a coluna de movimento da shot list tem tradução direta nos presets nomeados do Higgsfield — dolly in/out, dolly zoom, crash zoom, crane, tracking, FPV drone, orbital, whip pan, rack focus — empilháveis até 3 movimentos, com lente/luz/cor no Cinema Studio. Na prática: escreva o movimento na shot list já com o nome do preset que pretende usar; plano cujo uau é o movimento (a travessia em crane descendo, o close do preá) é candidato a gerar lá, e o resto segue no modelo mais barato que acerta. Preset não dispensa still aprovado: ele dirige a câmera, não conserta personagem nem cenário errados.
