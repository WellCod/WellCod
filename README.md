# Weslley Gonçalves

**Engenheiro de IA** · agentes de IA em produção, LLM, RAG e MCP · São Paulo, SP

Trabalho com **Python/FastAPI** e **TypeScript/Next.js**. No trabalho, opero dezenas
de agentes em produção que atendem milhares de conversas no WhatsApp e por voz.
Com o time, construí a plataforma interna que substituiu um fornecedor externo a
cerca de um décimo do custo. Também integrei o time de tecnologia de um projeto
reconhecido pela Meta como case global de soluções via WhatsApp.

Antes de escrever software, passei mais de uma década em infraestrutura, redes e segurança.

[LinkedIn](https://linkedin.com/in/wellcod) · weslleygoncalves18@gmail.com

<details>
<summary><b>In English</b></summary>

<br>

AI Engineer in São Paulo, Brazil. I work with Python/FastAPI and TypeScript/Next.js.
I operate dozens of production AI agents that handle thousands of conversations over
WhatsApp and voice. The platform I built with my team replaced an external vendor at
about one tenth of the cost. I also worked on a project Meta recognized as a global
WhatsApp case study. Before software, I spent over a decade in infrastructure,
networking and security.

- **[Automata](https://github.com/WellCod/automata)** — an open-source platform
  for teams to build, test and operate AI agents, multi-agent teams and workflows.
  The platform includes versioned configuration with canary rollout and rollback,
  publication gates, OAuth for MCP clients, tool contract review, and a durable
  OpenTelemetry queue. The first public release is pending. A
  [local demo](https://github.com/WellCod/automata/blob/main/DEMO.md) uses recorded
  responses and runs without an LLM key.
- **[k-voice](https://github.com/WellCod/k-voice)** — a GPU-streaming text-to-speech
  server for voice agents (LiveKit/SIP) and WhatsApp audio, with pt-BR normalization,
  consent-based voice cloning, an MCP server and ElevenLabs fallback. 8 ADRs, 329 tests.
- **[Pixelwork](https://github.com/WellCod/Pixelwork)** — a real-time 2D virtual office
  with an authoritative server, client-side prediction, proximity audio/video over
  LiveKit, and an AI voice receptionist running fully local (Faster Whisper, Qwen, Piper),
  with no API key. Load-tested with 50 bots (p99 of 2 ms).
- **[multi-K](https://github.com/WellCod/multi-k)** — multi-carrier insurance quoting:
  each insurer is an isolated adapter behind one contract, exercised against a real
  insurer API, with row-level security, a Postgres job queue and append-only audit.

I build AI-native: Claude Code driven by written specs and phased plans, with tests
and CI validating every change.

</details>

---

## Projetos

### [Automata](https://github.com/WellCod/automata) — plataforma de operação de agentes de IA

Projeto open source em desenvolvimento, com a Fase 55 concluída e a primeira
release pública pendente. Equipes podem criar, testar e operar agentes, times
multiagente e workflows pelo painel.

- **Publicação e revisão.** Versões imutáveis, canário, rollback, suítes que podem
  bloquear a publicação e aprovação humana em ferramentas e etapas do workflow.
- **Integração e segurança.** RAG com pgvector e conectores, SSO por OIDC, guardrails
  de dados pessoais e OAuth para clientes MCP com tokens de curta duração,
  audiência exclusiva e permissões por ferramenta e recurso. Mudanças de contrato
  nas ferramentas exigem nova aprovação e deixam histórico.
- **Operação.** Analytics de custo e latência, fila persistente de traces
  OpenTelemetry e ensaio local de recuperação com backup cifrado e restauração
  em banco separado.

`Python` · `FastAPI` · `Agno` · `PostgreSQL` · `pgvector` · `MCP` · `OpenTelemetry` · `Next.js` · `TypeScript`

[Demo local sem chave de LLM](https://github.com/WellCod/automata/blob/main/DEMO.md)
· [Manual](https://github.com/WellCod/automata/blob/main/docs/manual/00-mapa.md)
· [OAuth para MCP](https://github.com/WellCod/automata/blob/main/docs/api-integracao.md#configurar-oauth-no-servidor-mcp)

### [k-voice](https://github.com/WellCod/k-voice) — servidor de síntese de voz com streaming em GPU

Servidor Qwen3-TTS próprio para agentes de voz em chamadas via LiveKit/SIP e para
áudios de WhatsApp, atrás de uma interface única de motor.

- **Streaming.** Sintetiza enquanto recebe texto do LLM, permite interrupção
  e reutiliza falas frequentes em cache. O fallback para ElevenLabs cobre fila cheia.
- **Português do Brasil.** Normalização determinística e dicionário por cliente.
  A transcrição automática mediu 1,7% de WER nas frases de referência.
- **Vozes e integração.** Clonagem com consentimento e referências cifradas, plugin
  LiveKit, síntese em lote, MCP e API compatível com ElevenLabs.
- **Engenharia.** 8 ADRs, 329 testes com PostgreSQL via Testcontainers e mypy strict.

`Python` · `FastAPI` · `PyTorch + CUDA` · `Qwen3-TTS` · `LiveKit Agents` · `PostgreSQL` · `S3` · `MCP` · `Docker`

### [Pixelwork](https://github.com/WellCod/Pixelwork) — coworking virtual em tempo real com recepcionista de IA por voz

Escritório 2D em pixel art com voz e vídeo por proximidade. O foco é o núcleo de
tempo real e uma recepcionista de IA que roda toda na máquina.

- **Servidor autoritativo.** O cliente manda intenção, nunca posição. O servidor
  valida movimento e acesso às salas, e o cliente prevê os passos e reconcilia.
  O tick binário reduziu o tamanho por movimento em cerca de 10x.
- **Mídia por proximidade.** LiveKit (SFU) com salas autorizadas pelo servidor,
  reuniões privadas, chamadas 1:1 e compartilhamento de tela.
- **Recepcionista com voz local.** Faster Whisper transcreve, Qwen interpreta e Piper
  fala, sem chave de API, num worker Python supervisionado pelo servidor e ligado ao
  LiveKit. Responde só a intenções permitidas, consultando o estado real do coworking,
  e traça rotas no mapa. Áudio processado em memória e cota diária por coworking.
- **Medido.** Teste de carga com 50 bots (p99 de 2 ms e 5% de CPU em máquina de
  desenvolvimento), E2E no Playwright com LiveKit no CI e 312 ms (p50) até o primeiro
  áudio da recepção, medido com os modelos simulados.

`TypeScript` · `React` · `Phaser` · `Fastify` · `WebSocket` · `PostgreSQL` · `LiveKit` · `Faster Whisper` · `Piper`

[Telas da demo](https://github.com/WellCod/Pixelwork#telas) · [Configuração e medições de voz local](https://github.com/WellCod/Pixelwork#recepcionista-com-voz-local)

### [multi-K](https://github.com/WellCod/multi-k) — multicálculo e gestão de seguros

Plataforma que cota o mesmo risco em várias seguradoras e compara os resultados.
Cada seguradora entra como *adapter* isolado atrás de um contrato único, então
integrar a próxima não toca o domínio. A integração foi exercitada contra a API
real de uma seguradora: JWT ES256, fila de trabalho no próprio Postgres, RLS por
corretora e auditoria append-only.

`Python` · `FastAPI` · `PostgreSQL` · `React` · `TypeScript` · `Docker`

---

## Como eu trabalho

- **Decisão escrita.** Cada escolha relevante vira um ADR com as alternativas
  descartadas e o que faria voltar atrás.
- **Teste contra o banco de verdade.** Integração com Postgres em container, sem
  mock de banco; com LLM, eval que mede comportamento e não só se o código roda.
- **Segurança desde o primeiro commit.** Segredo fora do bundle, dado pessoal
  tratado na entrada, proteção contra SSRF e falha visível em vez de silenciosa.
- **IA no próprio fluxo.** Desenvolvo com Claude Code a partir de specs e planos
  por fase, com regras do projeto em `CLAUDE.md` e `AGENTS.md`; testes e CI validam
  cada mudança.
- **Leio log antes de chutar.** Penso em *failure mode* e trato credencial como
  responsabilidade, não como detalhe de configuração.

---

## Stack

| | |
|---|---|
| **IA generativa** | Agno · Anthropic e OpenAI · RAG com pgvector · embeddings (Voyage, OpenAI) · MCP · evals |
| **Voz e telefonia** | Twilio · FreeSWITCH (SBC em produção) · SIP · PABX e VoIP · LiveKit · Qwen3-TTS · Faster Whisper · Piper |
| **Backend** | Python · FastAPI · SQLAlchemy · Alembic · Node.js · Fastify · Express |
| **Frontend** | TypeScript · React · Next.js · Tailwind CSS · TanStack Query |
| **Dados** | PostgreSQL · pgvector · Redis · SQLite · MongoDB |
| **Infra e DevOps** | AWS (EC2, S3) · Docker · Docker Compose · Nginx · Linux · GitHub Actions · Datadog · OpenTelemetry |
| **Fundamentos** | Redes (TCP/IP, DNS, VPN) · Segurança da informação · LGPD |
