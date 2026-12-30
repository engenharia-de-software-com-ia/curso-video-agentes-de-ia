<div align="center">

# 🎬 Edição de vídeo profissional com agentes de IA

### Claude Code + Remotion · avatar falando + desenho explicando

![status](https://img.shields.io/badge/status-em%20constru%C3%A7%C3%A3o-f59e0b)
![stack](https://img.shields.io/badge/Claude%20Code-Remotion-8b5cf6)
![avatar](https://img.shields.io/badge/avatar-HeyGen-ec4899)
![voz](https://img.shields.io/badge/voz-ElevenLabs-6366f1)
![render](https://img.shields.io/badge/render-local%20%2F%20custo%20zero-22c55e)

<img src="assets/fluxo.svg" alt="Fluxo de produção animado" width="920"/>

**Luan produz o conteúdo. A equipe de agentes edita. Nada publica sem aprovação.**

</div>

---

## A ideia em uma frase

Edição de vídeo virou **código**: o agente escreve os componentes da cena, o Remotion renderiza local sem custo por vídeo, e o resultado é o avatar de Luan falando com cortes sincronizados para desenhos e diagramas que explicam a fala.

## O fluxo

```mermaid
flowchart LR
    A["📚 Conteúdo<br/>resumo dos cursos<br/>+ roteiro-spec"] --> B["🎙️ Voz<br/>ElevenLabs<br/>clone por cena"]
    B --> C["🧑 Avatar<br/>HeyGen<br/>lip-sync no áudio"]
    C --> D["✂️ Motion<br/>Claude Code + Remotion<br/>+ Whisper"]
    D --> E["✅ Revisão<br/>contra a spec"]
    E --> F["🚀 Publicação<br/>aprovação do Luan"]
    E -.->|reprovou| D
```

## A equipe no OpenBot

```mermaid
flowchart TD
    L["👤 Luan<br/>dono da marca, aprova nos portões"] --> G["🧭 Gerente de marketing<br/>orquestra, controla custo"]
    G --> R["✍️ Roteirista<br/>spec cena a cena"]
    G --> M["🎞️ Motion / Editor<br/>Remotion, MP4 9:16 e 16:9"]
    G --> V["🔍 Revisor<br/>nunca aprova o próprio trabalho"]
    G -.->|ferramentas| T["ElevenLabs · HeyGen · Whisper"]
```

| Peça | Quem faz | Custo |
|---|---|---|
| Conteúdo e roteiro | Luan + roteirista | tempo |
| Voz clonada | ElevenLabs | por caractere |
| Avatar falante | HeyGen | por minuto |
| Motion e montagem | Claude Code + Remotion | **zero por render** |
| Sincronia palavra a palavra | Whisper local | **zero** |

## Aulas

| # | Aula | Estado |
|---|---|---|
| 1 | [Visão geral: o que precisa ser feito](aula-01-visao-geral.md) | ✅ |
| 2 | Remotion na prática: projeto, skill, primeiro render | ⏳ |
| 3 | Roteiro-spec: do resumo do curso às cenas | ⏳ |
| 4 | Voz clonada e avatar sem queimar crédito | ⏳ |
| 5 | Motion que explica: diagramas, números, legendas | ⏳ |
| 6 | A equipe no OpenBot: prompts, portões, custo | ⏳ |

## Regras da casa

- Spec antes de produção; gancho nos 3 primeiros segundos; uma ideia por vídeo.
- Avatar fala, tela explica: afirmação importante ganha visual sincronizado.
- Disclosure sempre: avatar e voz de IA identificados como IA.
- Nada público sem aprovação de Luan, item a item.
