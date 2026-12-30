# Curso: Edição de vídeo profissional com agentes de IA e Claude Code

## Aula 1 — Visão geral: o que precisa ser feito

**Objetivo do curso:** você produz o conteúdo (resumos dos cursos do segundo cérebro, roteiros na sua voz) e a edição é automatizada por uma equipe de agentes no OpenBot. Resultado: vídeos profissionais em que seu avatar virtual fala e, em cortes sincronizados, a tela mostra desenhos/diagramas que explicam a fala.

### A ideia central
Edição de vídeo virou código. Em vez de arrastar clipe numa timeline (Premiere, CapCut), o vídeo é um programa: componentes React que desenham cada cena frame a frame. Quem escreve esse código é o agente (Claude Code); quem renderiza é o **Remotion**, local, sem custo por vídeo. Isso muda tudo: edição fica versionável, repetível, parametrizável e delegável a agente — igual software, no seu padrão spec-driven.

### As cinco peças (estado da arte hoje)
1. **Conteúdo** — segundo cérebro (7.755 aulas indexadas) como fonte; você destila resumo e roteiro. Roteiro é spec: cena a cena, fala exata + visual sincronizado + duração.
2. **Voz** — ElevenLabs, clone da sua voz, um áudio por cena. Áudio aprovado é a âncora de sincronia de tudo.
3. **Avatar** — HeyGen (foto ou digital twin) recebe o áudio aprovado e devolve o avatar falando com lip-sync. É a peça paga por minuto: renderize trecho curto de teste antes do vídeo inteiro.
4. **Motion/montagem** — Claude Code + Remotion (skill oficial `remotion-dev/skills`) + Whisper local (tempo exato de cada palavra). Cortes avatar ↔ tela cheia de desenho, legendas karaokê, números contando, diagramas se construindo. Roda local, custo zero por render: é onde se itera.
5. **Revisão e publicação** — revisor independente confere contra a spec; publicação só com sua aprovação, com disclosure de IA.

### A equipe no OpenBot (você cria na mão, uma vez)
- **Gerente de marketing** — orquestra, delega com spec fechada, cobra evidência, controla custo. Não cria agentes nem gasta sem você.
- **Roteirista** — spec cena a cena a partir do seu resumo; nunca inventa número.
- **Motion/Editor** — executor Remotion; entrega MP4 9:16 e 16:9 + frames de conferência.
- **Revisor** — nunca aprova o próprio trabalho; veredito objetivo por cena.
Voz e avatar são ferramentas (APIs), não agentes.

### O fluxo de um vídeo (portões de aprovação)
Pauta → spec aprovada por você → voz aprovada → trecho de avatar conferido → montagem/motion → revisão → sua aprovação final → publicação registrada.

### Custos, sem ilusão
Claude Code você já paga. Remotion e Whisper: grátis, local. HeyGen e ElevenLabs: custo variável por minuto/caractere — o gerente estima antes e pede aprovação acima do teto. Alternativa de custo zero para começar: sua voz gravada + motion puro, sem avatar.

### Próximas aulas
2. Remotion na prática: projeto, skill, primeiro render.
3. Roteiro-spec: transformar resumo de curso em cenas.
4. Voz clonada e avatar: ElevenLabs + HeyGen sem queimar crédito.
5. Motion que explica: diagramas, números e legendas sincronizadas.
6. A equipe no OpenBot: prompts, portões e custo por vídeo.
