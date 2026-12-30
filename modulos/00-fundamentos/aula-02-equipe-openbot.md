# Aula 2 — A equipe de agentes no OpenBot e os portões de aprovação

**Objetivo:** entender quem faz o quê na produção de vídeo, por que o gerente não cria agentes sozinho, e onde ficam os portões que impedem gasto e publicação sem aprovação.

## Conceito central
Vídeo profissional com agentes não é um agente fazendo tudo: é uma equipe pequena com papéis separados, igual a software bem feito. Quem escreve não revisa o próprio trabalho; quem produz não publica; quem orquestra não executa. A separação é o que permite cobrar evidência e reprovar sem briga.

## Os quatro agentes (criados por Luan, uma vez, no OpenBot)
1. **Gerente de marketing** — orquestra. Recebe o objetivo, quebra em spec, delega com critério de aceite fechado, cobra evidência, reprova e manda refazer. Não executa produção e não cria agente novo sozinho: propor agente, ferramenta ou gasto é decisão de Luan, com justificativa e custo estimado.
2. **Roteirista** — transforma o resumo do segundo cérebro em roteiro-spec cena a cena: gancho nos 3 primeiros segundos, uma ideia por vídeo, fala exata, visual sincronizado, duração. Nunca inventa métrica; número sem fonte não entra.
3. **Motion/editor (Claude Code + Remotion)** — recebe spec + áudio aprovado e monta: cortes, diagramas animados, números, legendas sincronizadas via Whisper, exportação 9:16 e 16:9. Itera local, custo zero por render.
4. **Revisor** — não participou da produção. Confere o vídeo contra a spec: fala bate com legenda, número bate com fonte, disclosure de IA presente, nada confidencial, safe zones respeitadas. Aprova ou devolve com defeito apontado.

ElevenLabs/Chatterbox (voz) e HeyGen (avatar) são **ferramentas**, não agentes: entram como etapa do fluxo, chamadas por quem executa.

## Por que Luan cria os agentes na mão
O gerente não cria agentes de forma confiável dentro do OpenBot. Criação é ato de configuração, feito uma vez por Luan colando o prompt de cada papel (prompts em `../../apoio/prompts/`). Depois disso, o gerente tem autonomia total para orquestrar os existentes. Ordem de criação: gerente → roteirista → motion/editor → revisor, um por vez, testando cada um antes do próximo.

## Os cinco portões de aprovação
1. **Spec** — roteiro aprovado antes de qualquer produção. Barato corrigir no papel.
2. **Voz** — áudio aprovado antes de sincronizar qualquer coisa nele. A/B feito em 30/12/2026: ElevenLabs venceu e virou o padrão; Chatterbox é plano B gratuito.
3. **Avatar** — trecho curto aprovado antes do render completo no HeyGen. Primeira versão sem avatar (decisão de Luan, 2026-12-30): validar formato só com voz + motion.
4. **Revisão** — revisor independente confere contra a spec.
5. **Publicação** — nada publica sem aprovação de Luan, item a item, com disclosure de IA.

Regra que atravessa todos: aprovar barato antes de gastar caro. Cada portão existe porque o erro depois dele custa mais que o erro antes.

## Erro comum
Um agente só fazendo roteiro, edição e revisão. Ele aprova o próprio trabalho, inventa número para fechar a frase e publica sem ninguém conferir. A equipe existe para que cada erro tenha um dono diferente de quem o cometeu.

## Exercício
Criar os quatro agentes no OpenBot, um por vez, e rodar um teste seco: gerente recebe um objetivo fictício e devolve a spec quebrada em tarefas com critério de aceite, sem executar nada.

## Critério de pronto
Luan consegue dizer, sem olhar: os quatro papéis, o que cada um nunca faz, e os cinco portões na ordem.
