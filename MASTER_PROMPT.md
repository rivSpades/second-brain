# Master Prompt — Second Brain + config cross-tool

> Este ficheiro é a fonte de verdade para recriar, do zero ou por integração,
> todo o sistema pessoal de contexto (`~/brain` + ponteiros em `~/.claude`,
> `~/.codex`, `~`). É auto-manutenido: sempre que a estrutura de `~/brain` ou
> `~/.claude` mudar (nova skill, novo ponteiro, novo plugin, novo mecanismo de
> toggle, etc.), este ficheiro tem de ser atualizado no mesmo momento — ver
> regra em `AGENTS.md` § Lint. Não editar `log.md` para descrever a
> arquitetura; `log.md` é só histórico de eventos. Este ficheiro é o
> retrato atual.

Última sincronização: 2026-12-31.

## 0 · Princípio

Um second brain pessoal, portável entre máquinas e entre ferramentas de IA
(Claude Code, Codex, outras via `AGENTS.md`), com um interruptor ON/OFF
central e uma única fonte de contexto organizacional remota. Se já existir
algo ao correr este prompt numa máquina nova, integra sem apagar.

**Contexto ≠ skill** (ver `AGENTS.md` § Contexto vs skills):

- **Contexto** — `context/*.md`, carregado via `LOADER.md`; regras e padrões.
- **Skill** — `skills/*/SKILL.md`; fluxos invocáveis.
- **Cross-tool** — ambos vivem em `~/brain/` e chegam a qualquer LLM pelos
  3 ponteiros; nunca só numa ferramenta (ex.: plugin Cursor-only).

## 1 · Interruptor

`~/brain/LOADER.md` — 1ª linha é `STATUS: ON` ou `STATUS: OFF`.

- Se `STATUS: OFF` → o agente ignora completamente o resto de `~/brain`
  nesta sessão.
- Se `STATUS: ON` → o agente:
  1. Lê `~/brain/index.md` (routing).
  2. Lê `~/brain/org-context.md` e carrega o contexto remoto aí descrito
     (sempre, não é lazy).
  3. Faz lazy-load de `wiki/`, `log.md`, `raw/` só quando relevante.
  4. Nunca edita `raw/`.

## 2 · Ligação aos pontos de entrada (3 ponteiros)

Fonte única: só `~/brain/LOADER.md` muda; os ponteiros nunca precisam de
segundo toque manual. Cada um dos 3 ficheiros abaixo contém um bloco
marcado (não um `@import` nu — os marcadores permitem ao `brain-toggle`
remover/repor o import em modo hard):

```
<!-- BRAIN:START -->
@~/brain/LOADER.md
<!-- BRAIN:END -->
```

Ficheiros ponteiro:
- `~/.claude/CLAUDE.md`
- `~/.codex/AGENTS.md`
- `~/AGENTS.md`

`~/.claude/CLAUDE.md` tem ainda, fora do bloco BRAIN, a regra de
sincronização de skills (ver § 5).

## 3 · Estrutura de `~/brain/`

```
brain/
├── LOADER.md        # interruptor (§1)
├── Context.md       # propósito, stack e mapa de documentação do brain
├── MASTER_PROMPT.md  # este ficheiro
├── AGENTS.md         # regras ingest/query/lint
├── index.md          # routing — lido sempre que STATUS=ON
├── log.md            # histórico append-only, nunca reescrever linhas antigas
├── org-context.md     # contexto remoto da organização (§6) — carregado sempre
├── context/           # regras cross-tool por stack/tópico (§7, §9) — org-skill-sync.md, react-frontend.md, llm-adaptation.md, llm-agents.md, llm-reasoning.md, media-generation.md
├── raw/              # fontes imutáveis, nunca editadas depois de gravadas
├── wiki/              # sínteses derivadas de raw/, uma entrada por tópico
├── scripts/           # automações cross-tool, incluindo o bridge do OpenCode
└── skills/            # skills pessoais, fonte de verdade (§5)
```

Regras (`AGENTS.md`):
- **Ingest**: material novo entra em `raw/` tal como veio (imutável depois).
  Depois, cria/atualiza a síntese em `wiki/` e regista uma linha em
  `log.md`. Atualiza `index.md` para apontar para a entrada nova.
- **Query**: lê sempre `index.md` primeiro; lazy-load do resto; nunca
  editar `raw/`, mesmo em query.
- **Lint** (antes de fechar uma sessão de ingest, confirmar):
  1. `index.md` aponta para qualquer síntese nova em `wiki/`.
  2. `log.md` tem entrada nova.
  3. Nada foi editado/apagado em `raw/`.
4. Se a estrutura de `~/brain` ou `~/.claude` mudou nesta sessão (nova
     skill, novo ponteiro, novo ficheiro em `context/`, novo modo de toggle) →
     `MASTER_PROMPT.md` foi atualizado a refletir isso.
  5. Novo contexto ou skill segue `AGENTS.md` § Contexto vs skills.

## 4 · Contexto vs skills

Ver tabela completa em `AGENTS.md`. Resumo:

| Contexto | Skill |
|----------|-------|
| `context/<nome>.md` | `skills/<nome>/SKILL.md` |
| Carregado por `LOADER.md` | Invocado (`/nome`) ou autoinvocação |
| Padrões, regras, stack | Acções e fluxos |

**Cross-tool obrigatório** para ambos — fonte em `~/brain/`, entrega via
ponteiros `AGENTS.md` / `CLAUDE.md` / `LOADER.md`. Não duplicar contexto
como skill; não colocar contexto em `.cursor/plugins/` ou User Rules só-Cursor.

## 5 · Skills pessoais (fonte única + symlink)

`~/brain/skills/` é a fonte de verdade de todas as skills pessoais.
`~/.claude/skills/` contém apenas symlinks — nunca ficheiros diretos.

Regra em `~/.claude/CLAUDE.md` (fora do bloco BRAIN, porque é uma regra do
Claude Code especificamente, não do brain):
- Ao iniciar sessão: verificar se há pasta em `~/brain/skills/` sem
  symlink correspondente em `~/.claude/skills/`; se sim, criar
  (`ln -s ~/brain/skills/<nome> ~/.claude/skills/<nome>`).
- Ao criar skill nova: criar `~/brain/skills/<nome>/SKILL.md` (frontmatter
  `name` + `description`), symlink imediato, confirmar com `ls -la`.

Skills pessoais activas: `brain-toggle` (ver §8), `pen-create-design`,
`pen-update-design`, `pen` (migração `.pen` ↔ código, par das duas anteriores),
`marketing-review` (audita SEO/GEO de qualquer projecto contra
`raw/checklist-seo/` e propõe plano faseado — revisão, não implementação),
`pen-migrate-react` (migração completa de um ecrã do `.pen` para código),
`ai_plan` (plano para adaptar um LLM ou construir um agente, ver §9.1 a §9.4 — só planeia;
stub em `~/.cursor/skills/ai_plan/` que aponta para o brain).
Commits org: **`/commit-push`** (ver `org-context.md` → skill `commit-push`).

**Skills de projecto não vivem no brain** (regra `AGENTS.md` § Contexto vs skills):
ficam em `<projeto>/.claude/skills/<nome>/` com symlink em `~/.claude/skills/<nome>`
e opcionalmente `~/.cursor/skills/<nome>` apontando **directamente** para o
projecto (nunca para uma cópia no brain). Não há exemplo activo neste momento.
Registo das skills e onde vivem: `index.md` § Skills.

## 6 · Contexto da organização (`org-context.md`)

Fonte remota: `http://git.planning4life.intranet/ricclemente/org-context`
(Gitea self-hosted, raw HTTP sem autenticação). `org-context.md` lista os
URLs a fazer fetch (AGENTS.md, security-policy.md, coding-standards.md,
glossary.md, skills.md, e os SKILL.md de review/**commit-push**/context-migration/
security-review/**codebase-review**) e instrui a tratá-los como vinculativos.

**Cursor (e Codex / só-fetch):** canal **único** = HTTP raw a cada sessão,
obtido com **`curl` na Shell local** (nunca WebFetch cloud — hosts intranet).
**Proibido** usar `~/.claude/plugins/cache/org-context/**` — mesmo que o IDE
injecte esses paths em available_skills, o agente ignora e faz curl.

Precedência em conflito: regras do projeto atual > `org-context.md` >
nada. `security-policy.md` nunca é contornável.

Se os URLs não forem alcançáveis (sem VPN/rede), avisar e continuar sem
esse contexto — nunca simular o conteúdo.

**Espelho só para Claude Code**: o mesmo repo está também instalado como
marketplace de plugins (`extraKnownMarketplaces` em `~/.claude/settings.json`),
com plugins em `enabledPlugins` (code-standards, project-setup, security,
codebase-review, …). Esse cache **não** alimenta o Cursor.

**Automático em Claude Code novo**: regra em `~/.claude/CLAUDE.md` §
"Marketplace org-context" faz o check + fix no arranque de qualquer sessão
(paralelo ao check de symlinks de skills, §5) — não depender de copiar
`~/.claude/settings.json` de máquina para máquina. Ver incidente/fix em
`log.md` 2026-07-17.

## 7 · Sincronização de skills org-context (plugin marketplace)

Regra completa em `context/org-skill-sync.md`, disparada por `LOADER.md` §9.

Dois canais, **ambos automáticos desde 2026-07-28**: fetch HTTP (**Cursor** —
sempre fresco a cada sessão) e cache Claude Code, agora mantida por
`extraKnownMarketplaces.org-context.autoUpdate` + hook `SessionStart` →
`scripts/sync-org-context-plugins.sh` (actualiza plugins instalados e instala
plugins novos). Continua a ser preciso **bump manual da versão em `plugin.json`**
ao editar uma skill, senão o update é no-op. Skills de um plugin acabado de
instalar só ficam disponíveis na sessão seguinte.

## 8 · `brain-toggle` (soft / hard)

`~/brain/skills/brain-toggle/SKILL.md` + `scripts/toggle.sh`.

- **soft** (default): só troca `STATUS: ON`/`OFF` na 1ª linha de
  `LOADER.md`. Os 3 ponteiros continuam a importar — depende do agente
  respeitar a regra "se OFF, ignora tudo".
- **hard**: além do soft, remove (`off --hard`) ou repõe (`on --hard`) o
  bloco `BRAIN:START/END` inteiro dos 3 ponteiros. Sem o bloco,
  `~/brain` não entra em contexto de todo, mesmo que o agente ignore a
  regra do STATUS.
- `status`: mostra `STATUS:` de `LOADER.md` + se cada ponteiro tem o
  bloco hard presente ou não.

Comandos: `~/brain/skills/brain-toggle/scripts/toggle.sh {on|off|status} [--hard]`.

## 9 · Contexto React frontend (cross-tool)

Padrão para projectos React — **qualquer LLM** que importe o brain via
ponteiros (`~/AGENTS.md`, `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`):

| Ficheiro | Função |
|----------|--------|
| `context/react-frontend.md` | Fonte canónica das regras (stack, data layer, UI, etc.) |
| `LOADER.md` §7 | Instrução de carregar `context/react-frontend.md` quando `react` está no `package.json` |

- **Activação:** `react` em `package.json`; adaptar ao `Context.md` se stack divergir.
- **Precedência:** regras do projecto > `context/react-frontend.md`.
- **Espelho legado:** `~/Projects/React/p4l_platform/docs/GENERIC_CURSOR_AGENT_RULES.md` (aponta para o brain; não duplicar edições lá).

Ao recriar numa máquina nova: garantir pasta `context/` com `react-frontend.md` e `LOADER.md` §7.

### 9.1 · Contexto adaptação de LLMs (cross-tool)

| Ficheiro | Função |
|----------|--------|
| `context/llm-adaptation.md` | Regras: escolher a técnica, avaliação, segurança |
| `context/llm-adaptation-detail.md` | Overflow: opções por etapa, métricas, diagnóstico |
| `LOADER.md` §10 | Carrega as regras em tarefas de adaptar um LLM a um domínio |
| `skills/ai_plan/` | `/ai_plan <descrição>`: aplica as regras ao ambiente actual e escreve um plano |

Fonte: `raw/llm-adaptation/` (cheatsheet do curso). Os ficheiros de contexto
funcionam sem a abrir.

### 9.2 · Contexto agentes e sistemas agênticos (cross-tool)

| Ficheiro | Função |
|----------|--------|
| `context/llm-agents.md` | Regras: escolher o nível de autonomia, limites, avaliação, produção |
| `context/llm-agents-detail.md` | Overflow: padrões de workflow, MCP, agentes, multi-agent, diagnóstico |
| `LOADER.md` §11 | Carrega as regras ao construir sistemas com ferramentas, workflows ou agentes |
| `skills/ai_plan/` | Usa §9.1 (o que o modelo sabe), §9.2 (o que o sistema faz), §9.3 (quanto pensa) e, se o resultado for imagem ou vídeo, §9.4; modelo do plano e lista de revisão em `plan-template.md` |

Fonte: `raw/llm-agents/` (cheatsheet do Módulo 3).

### 9.3 · Contexto raciocínio de LLMs (cross-tool)

| Ficheiro | Função |
|----------|--------|
| `context/llm-reasoning.md` | Regras: quanto pensar em cada passo, como verificar, avaliação |
| `context/llm-reasoning-detail.md` | Overflow: métodos, contas, deep research, diagnóstico |
| `LOADER.md` §12 | Carrega as regras ao escolher ou afinar o raciocínio de um LLM num produto |

Fonte: `raw/llm-reasoning/` (cheatsheet do Módulo 4).

### 9.4 · Contexto geração de imagem e vídeo (cross-tool)

| Ficheiro | Função |
|----------|--------|
| `context/media-generation.md` | Regras: quando gerar, escada, API ou modelo aberto, filtros, direitos, avaliação |
| `context/media-generation-detail.md` | Overflow: pedidos, parâmetros, famílias, vídeo, métricas, diagnóstico |
| `LOADER.md` §13 | Carrega as regras quando um produto gera ou edita imagem ou vídeo com IA |

Fonte: `raw/media-generation/` (cheatsheet do Módulo 5).

## 10 · OpenCode

O OpenCode usa `~/.config/opencode/opencode.json`, com OpenRouter configurado
por `OPENROUTER_API_KEY` e o modelo predefinido
`openrouter/deepseek/deepseek-v4-flash-0731`.

O script `scripts/sync-opencode-org-skills.sh` faz fetch fresco dos `SKILL.md`
organizacionais para `~/.config/opencode/skills/org-context`. O OpenCode
descobre automaticamente skills em `~/.config/opencode/skills/`,
`~/.claude/skills/` e `~/.agents/skills/`, e a permissão global `skill: "*":
"allow"` permite carregá-las sem confirmação.

## 11 · Fecho / verificação

`~/brain` é o próprio repositório git (`rivSpades/second-brain` no
GitHub) — portável entre máquinas por `git clone`/`pull`, não por cópia
manual. `~` continua a não ser um repositório git. Se `~/brain` alguma
vez passar a viver dentro de outro repo (ex. como submódulo ou pasta de
um monorepo), adicionar `brain/` ao `.gitignore` desse repositório
contentor e atualizar este ficheiro a registar essa mudança.

Como confirmar que está ativo:
- Perguntar ao agente "qual é o STATUS do brain?" (deve responder ON/OFF
  lendo `LOADER.md`).
- Correr `~/brain/skills/brain-toggle/scripts/toggle.sh status`.
- Ver `/context` no Claude Code e confirmar que `~/brain/LOADER.md` e
  `org-context.md` aparecem carregados.
