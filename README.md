# Weslley Gonçalves

**Engenheiro de IA. Projeto e construo agentes e as plataformas que os colocam em produção.**

Desenvolvi agentes que atendem milhares de conversas por WhatsApp e voz, da arquitetura
à integração com telefonia. Construí, com meu time, a plataforma de atendimento que
substituiu um fornecedor externo e derrubou o custo para cerca de um décimo. Sou um dos
engenheiros por trás do projeto que a Meta reconheceu como case global de WhatsApp.

Também criei do zero o **[Automata](https://github.com/WellCod/automata)**, plataforma
open source para criar, testar e operar agentes de IA: orquestração, RAG, avaliação
antes de publicar, segurança e controle de custo.

São mais de 10 anos de infraestrutura, redes e telecom por trás de cada decisão de
arquitetura.

[LinkedIn](https://linkedin.com/in/wellcod) · weslleygoncalves18@gmail.com · São Paulo, SP

---

## Projetos

### [Automata](https://github.com/WellCod/automata): plataforma de agentes de IA

Leva um agente do rascunho à produção sem publicar no escuro. Cada versão passa por
testes que podem bloquear a publicação, entra aos poucos e volta atrás se piorar. Times
multiagente, workflows com aprovação humana, RAG, MCP com OAuth e custo por execução no
mesmo painel.

`Python` `FastAPI` `Agno` `PostgreSQL` `pgvector` `MCP` `OpenTelemetry` `Next.js`

[Rodar a demo sem chave de LLM](https://github.com/WellCod/automata/blob/main/DEMO.md) ·
[Manual](https://github.com/WellCod/automata/blob/main/docs/manual/00-mapa.md)

### [multi-K](https://github.com/WellCod/multi-k): multicálculo de seguros

Cota o mesmo risco em várias seguradoras ao mesmo tempo e compara os resultados. Cada
seguradora é um adapter isolado atrás de um contrato único, então integrar a próxima não
mexe no domínio. A transmissão de propostas é idempotente e toda ação fica em uma
auditoria que o banco impede de alterar.

`Python` `FastAPI` `PostgreSQL` `React` `TypeScript` `Docker`

### [Pixelwork](https://github.com/WellCod/Pixelwork): escritório virtual em tempo real

Escritório 2D com voz e vídeo por proximidade e uma recepcionista de IA que ouve, entende
e fala em português rodando inteira na máquina, sem chave de API. O servidor decide todo
movimento e o cliente prevê os passos, o que mantém o jogo fluido sem abrir espaço para
trapaça.

`TypeScript` `React` `Phaser` `Fastify` `WebSocket` `LiveKit` `Faster Whisper` `Piper`

---

## Como eu trabalho

- **Decisão de arquitetura fica escrita**, com as alternativas descartadas e o que faria
  voltar atrás. [Registros do Automata](https://github.com/WellCod/automata/tree/main/docs/adr)
- **Segurança entra no desenho**, não na revisão final.
  [Modelo de ameaças do Automata](https://github.com/WellCod/automata/blob/main/THREAT-MODEL.md)
- **IA acelera, teste decide.** Desenvolvo com Claude Code a partir de specs escritas, e
  cada mudança passa por testes e CI.
  [Regras do projeto](https://github.com/WellCod/automata/blob/main/AGENTS.md)

## Stack

| | |
|---|---|
| **IA** | Agentes e times multiagente · RAG com pgvector · MCP · evals · Agno · Anthropic · OpenAI |
| **Voz e telefonia** | SIP · FreeSWITCH · Twilio · LiveKit · PABX e VoIP |
| **Backend** | Python · FastAPI · SQLAlchemy · Node.js · Fastify |
| **Frontend** | TypeScript · React · Next.js · Tailwind CSS |
| **Dados** | PostgreSQL · Redis |
| **Infra** | AWS · Docker · Linux · Nginx · GitHub Actions · Datadog · OpenTelemetry |

---

## In English

AI Engineer in São Paulo, Brazil. I design and build AI agents and the platforms that take
them to production. My agents handle thousands of WhatsApp and voice conversations, and the
platform I built with my team replaced an external vendor at about one tenth of the cost. I
am one of the engineers behind a project Meta recognized as a global WhatsApp case study,
and the creator of [Automata](https://github.com/WellCod/automata), an open-source platform
to build, test and operate AI agents. Over 10 years in infrastructure, networking and
telecom shape how I design systems.
