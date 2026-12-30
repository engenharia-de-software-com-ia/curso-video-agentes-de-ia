# Aula 18 — Geração das cenas: escolher modelo por plano

**Objetivo:** gerar cada plano no modelo certo, em rascunho antes do final.

## Conceito
Não existe melhor modelo, existe melhor para o plano (dez/2026): Veo 3.1 para plano curto fotorrealista com diálogo e áudio nativo (4–8 s); Kling 4.0 para takes longos de até 30 s com keyframes e referências; Seedance 2.5 para personagem que precisa sobreviver a cena longa com muitas referências; Runway Gen-4.5 para controle e edição dentro do estúdio; Higgsfield quando o movimento de câmera é o plano — preset nomeado (crash zoom, crane, FPV, orbital, rack focus) sobre esses modelos, e Soul ID se o mesmo rosto real precisa atravessar o filme inteiro. Prompt em 5 partes: sujeito, ação, câmera, luz, áudio. Rascunho barato primeiro, teto de 3 tentativas por plano.

## Passo a passo
1. Classifique cada plano: diálogo, ação, ambiente, detalhe.
2. Escolha o modelo por classe e gere em rascunho — com GPU local, o rascunho pode ser Wan 2.2 no ComfyUI (custo zero por tentativa, preset de câmera no Fun-Camera) e só o take aprovado sobe para o modelo fechado.
3. Aprove take por take contra o still do storyboard.
4. Encadeie planos contínuos usando o último frame de um como primeiro do próximo.
5. Registre custo e tentativas por plano.

## Exercício
Gerar 1 minuto do curta em rascunho e montar o corte bruto.

## Critério de pronto
Continuidade de personagem e cenário se sustenta no corte bruto.

## Câmera no prompt

A parte "câmera" do prompt de 5 partes usa o vocabulário da Aula 17, em inglês, um movimento por plano: `extreme wide shot, deep focus, slow crane down` · `close-up, shallow depth of field, rack focus` · `slow dolly in` (não confundir com `slow zoom in`) · `lateral tracking shot` · `slow tilt up`. Regras práticas: movimento lento gera mais estável que rápido; câmera fixa com sujeito em movimento costuma acertar mais que os dois se movendo; se o plano pede foco raso, diga também o que fica nítido. Teste a mesma cena com duas câmeras em rascunho barato antes de fechar a shot list — câmera é decisão de direção, não de sorte.
