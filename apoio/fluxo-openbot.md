# Fluxo de trabalho no OpenBot — produção de vídeo

Desenho do fluxo (nós na ordem). A montagem na tela do OpenBot segue este desenho; nomes exatos dos agentes conforme criados por Luan.

## Nós
1. **Entrada (Luan)** — tema/resumo do segundo cérebro + objetivo. Dispara o fluxo manualmente; nada roda sozinho.
2. **Gerente de marketing** — recebe a entrada, define pauta/ângulo e delega ao roteirista com spec fechada (formato, duração, números liberados).
3. **Roteirista** — devolve roteiro-spec cena a cena + 2 ganchos.
4. **⛔ Portão 1 — Spec (Luan aprova)** — sem aprovação, fluxo para aqui. Reprovou: volta ao roteirista com o ajuste.
5. **Voz** — gerar áudio por cena no motor vencedor do A/B (Chatterbox local na RTX 5070 ou ElevenLabs). Etapa de ferramenta, executada pelo motion/gerente via script.
6. **⛔ Portão 2 — Voz (Luan ouve e aprova)** — reprovou: regerar só as cenas ruins.
7. **Motion/editor** — Remotion + Whisper, render local 9:16/16:9, MP4 + frames.
8. **Revisor** — checklist contra a spec. Reprovou: volta ao dono da etapa (motion ou roteirista) via gerente, com defeito específico. Limite: 2 voltas; na terceira, gerente escala para Luan.
9. **⛔ Portão 3 — Publicação (Luan aprova)** — título, descrição com disclosure, plataforma. Só então publica.
10. **Registro** — gerente grava spec, custo, tempo, erros e aprendizados (alimenta o curso).

## Regras do fluxo
- Portão é parada dura: o fluxo não atravessa sem o "aprovado" de Luan.
- Avatar (HeyGen) entra depois da v1 como nó entre Voz e Motion, com portão próprio de trecho curto.
- Custo estimado aparece antes de qualquer nó pago.

## Tipos de nó do OpenBot (print de Luan, 30/12/2026)
- **Entradas:** Gatilho (agendamento, manual, webhook, GitHub), Prompt, Recurso (arquivo)
- **Etapas:** LLM, Agente, Imagem, Vídeo
- **Fluxo:** Condição, Aprovação, Saída

## Montagem com os nós reais
1. Gatilho **manual** (Luan dispara) + **Prompt** de entrada com o tema/resumo — é daqui que o tema entra; sem isso o gerente executa vazio (aconteceu no primeiro teste, 30/12/2026).
2. Agente: Gerente de Marketing (Claude Opus) — instrução da etapa escrita no nó.
3. Agente: Roteirista.
4. **Aprovação** (portão 1, spec).
5. Voz (etapa de ferramenta/script; nó a definir após o A/B).
6. **Aprovação** (portão 2, voz).
7. Agente: Motion.
8. Agente: Revisor (+ Condição: reprovado volta ao motion, máx. 2 voltas).
9. **Aprovação** (portão 3, publicação) → Saída.

## Canal criado (30/12/2026)
- Canal "Produção de vídeos" criado por Luan no OpenBot, com Gerente de Marketing já como líder. Instruções do canal em `canal-producao-de-videos.md`. Caminho oficial: provar o processo no canal antes de desenhar o canvas.

## Resultado 30/12/2026 (tarde)
- Primeiro vídeo gerado pela equipe no canal "Produção de vídeos".
- Teste A/B de voz feito por Luan: ElevenLabs ficou muito melhor que o Chatterbox local na voz dele. Ele criou conta no ElevenLabs, pagou US$ 1 e recebeu cerca de 30 mil créditos (número aproximado, relatado por ele).
- Custo de voz do vídeo de 45 s: 0,07 centavos de dólar no ElevenLabs (relatado por Luan em 30/12/2026). ElevenLabs vira o padrão de voz; Chatterbox fica como alternativa local gratuita de qualidade inferior na voz dele.
