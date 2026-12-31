STATUS: ON

# Brain Loader

Isto é o interruptor do second brain pessoal em `~/brain`.

## Se STATUS acima for OFF

Ignora completamente o resto deste ficheiro. Não leias nada em `~/brain` durante esta sessão.

## Se STATUS for ON

1. Lê `~/brain/index.md` para saberes o que existe e onde (routing).
2. Lê `~/brain/org-context.md` e **faz fetch HTTP via shell local `curl`**
   (nunca WebFetch cloud — intranet) do contexto e das skills da organização
   aí descritas (raw Gitea, sem clone local, **sem**
   `~/.claude/plugins/cache/`) — isto aplica-se **sempre**, em especial no
   **Cursor**: cada sessão nova deve ir buscar conteúdo fresco; o cache de
   plugins do Claude Code **não** é fonte de verdade fora do Claude Code.
   Detalhe do método: secção «Como fazer o fetch» em `org-context.md`.
3. Faz lazy-load: só abras ficheiros de `wiki/`, `log.md` ou `raw/` quando forem relevantes para a tarefa atual. Não carregues tudo de uma vez.
4. Nunca editar ficheiros dentro de `raw/` — é imutável (fonte primária, tal como foi capturada).
5. Sínteses e notas vivem em `wiki/`. Novas entradas de histórico vão para `log.md` (append-only, nunca reescrever linhas antigas).
6. Para gravar algo novo no brain (ingest), segue as regras em `~/brain/AGENTS.md`.
7. **React frontend (qualquer LLM):** se o workspace for um projecto com `react` em
   `package.json` (`dependencies` ou `devDependencies`, na raiz ou numa subpasta
   frontend óbvia de monorepo), lê `~/brain/context/react-frontend.md` **antes**
   de implementar ou alterar código nesse projecto. Se a stack divergir do padrão
   (Next.js, CRA, Remix, etc.), adapta ao `Context.md` do projecto. Precedência:
   regras do projecto > `context/react-frontend.md`.
8. **Skills de projeto (qualquer LLM):** skills específicas de um projecto vivem
   **dentro desse projecto**, em `<projeto>/.claude/skills/<nome>/SKILL.md`. Para
   ficarem disponíveis no Claude Code, têm um symlink em `~/.claude/skills/<nome>`
   que aponta para esse caminho (e opcionalmente `~/.cursor/skills/<nome>` para
   Cursor). O brain **não** guarda skills de projecto — só as skills genuinamente
   transversais (ex.: `brain-toggle`). Ao criar uma skill nova de projecto:
   criar `SKILL.md` no projecto → criar o symlink → confirmar com `ls -la ~/.claude/skills/`.
9. **Skills do marketplace org-context (só Claude Code):** desde 2026-07-28 o
   sync é automático (`autoUpdate` do marketplace + hook `SessionStart` que
   auto-instala plugins novos — detalhe em `~/brain/context/org-skill-sync.md`).
   Se estiveres a criar, editar ou remover um `SKILL.md` dentro de
   `~/Projects/org-context` e vais dar push, lê esse ficheiro na mesma **antes de
   terminar a tarefa** — continua a ser preciso subir a versão em `plugin.json`
   manualmente, e é o sítio para troubleshooting se o hook falhar (VPN em baixo,
   etc.). **No Cursor isto não se aplica ao consumo:** o Cursor consome via
   fetch (§2), não via esse cache.
10. **Adaptar um LLM a um domínio (qualquer LLM):** se a tarefa for pôr um LLM a
    responder com conhecimento, estilo ou regras de uma empresa ou produto
    (chatbot sobre documentos internos, RAG, fine-tuning, avaliação de
    respostas), lê `~/brain/context/llm-adaptation.md` **antes** de propor ou
    implementar. Não se aplica a usar um LLM só como ferramenta de trabalho.
    Precedência: regras do projecto > `context/llm-adaptation.md`. Para um plano
    completo: skill `ai_plan`.
11. **Agentes e workflows com LLM (qualquer LLM):** se a tarefa for construir um
    sistema em que um LLM usa ferramentas, segue vários passos ou executa acções
    (tool calling, MCP, workflow, agente, multi-agent), lê
    `~/brain/context/llm-agents.md` **antes** de propor ou implementar. Não se
    aplica a usar agentes só como ferramenta de trabalho. Complementa o §10;
    mesma precedência e mesma skill (`ai_plan`).
12. **Raciocínio e verificação de respostas de LLM (qualquer LLM):** se a tarefa
    for escolher ou afinar quanto um LLM pensa num produto (reasoning models,
    esforço, várias tentativas, revisão com crítica, deep research), lê
    `~/brain/context/llm-reasoning.md` **antes** de propor ou implementar.
    Complementa os §10 e §11; mesma precedência e mesma skill (`ai_plan`).
13. **Gerar imagem ou vídeo com IA (qualquer LLM):** se um produto ou processo
    tiver de gerar ou editar imagem ou vídeo com IA, lê
    `~/brain/context/media-generation.md` **antes** de propor ou implementar.
    Não se aplica a UI, SVG ou gráficos feitos por código. Mesma precedência
    e mesma skill (`ai_plan`).
