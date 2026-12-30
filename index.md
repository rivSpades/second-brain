# Index — Second Brain

Routing: onde procurar o quê. Lê isto primeiro, depois faz lazy-load só do que for relevante.

| Área | Onde | Notas |
|---|---|---|
| React frontend (padrão cross-tool) | `context/react-frontend.md` | Carregado via `LOADER.md` §7 quando `react` está no `package.json` |
| React frontend — estrutura/nomes | `context/react-frontend-structure.md` | Overflow — template de pastas + convenções de nomes |
| React frontend — detalhe | `context/react-frontend-detail.md` | Overflow — wizards, setup mobile, anti-duplicação, loading/UX |
| Sincronização de skills org-context | `context/org-skill-sync.md` | Cursor = só fetch HTTP; Claude Code = sync automático (`autoUpdate` + hook `SessionStart`). Via `LOADER.md` §9 ao editar skills em `~/Projects/org-context` |
| Adaptar um LLM a um domínio — regras | `context/llm-adaptation.md` | Escolher entre prompt engineering, RAG, fine-tuning/LoRA e RAFT; avaliação; segurança. Via `LOADER.md` §10 |
| Adaptar um LLM — detalhe | `context/llm-adaptation-detail.md` | Overflow — opções por etapa, métricas, diagnóstico. Fonte: `raw/llm-adaptation/` |
| SEO / GEO (visibilidade em pesquisa tradicional e por IA) | `raw/checklist-seo/` | Biblioteca reutilizável entre projectos (18 ficheiros, 7 categorias: technical, ai-search-geo, on-page, keywords, off-page, content-marketing, social-media), baseada no blog do Semrush — usar ao trabalhar SEO/marketing digital em qualquer projecto |
| _(ainda vazio)_ | `wiki/` | Preenche uma linha por tópico à medida que sintetizas material de `raw/` |

## Skills

| Skill | Onde | Tipo |
|---|---|---|
| `brain-toggle` | `~/brain/skills/brain-toggle/` | Brain (transversal) |
| `pen-create-design` | `~/brain/skills/pen-create-design/` | Brain (transversal) — constrói design system `.pen` de raiz |
| `pen-update-design` | `~/brain/skills/pen-update-design/` | Brain (transversal) — corrige/completa design system `.pen` existente |
| `pen` | `~/brain/skills/pen/` | Brain (transversal) — migração `.pen` ↔ código para um ecrã/componente |
| `marketing-review` | `~/brain/skills/marketing-review/` | Brain (transversal) — audita SEO/GEO de qualquer projecto contra `raw/checklist-seo/` e propõe plano faseado (revisão, não implementação) |
| `pen-migrate-react` | `~/brain/skills/pen-migrate-react/` | Brain (transversal) — migração completa de um ecrã do `.pen` para código, sem dívida técnica por omissão |
| `ai_plan` | `~/brain/skills/ai_plan/` | Brain (transversal) — `/ai_plan <descrição>`: plano para adaptar um LLM ao ambiente actual, segundo `context/llm-adaptation.md` (só planeia) |

Skills de projecto vivem **dentro do projecto** e têm symlink em `~/.claude/skills/`. Ver `AGENTS.md` §Skills de projeto vs skills do brain.

## Ver também

- `MASTER_PROMPT.md` — retrato reproduzível de todo o sistema (brain + ponteiros + skills + plugins). Atualizado sempre que a estrutura mudar (ver lint em `AGENTS.md`).
- `AGENTS.md` — regras de ingest/query/lint; **contexto vs skills** (secção dedicada).
- `org-context.md` — contexto e skills da organização via **fetch HTTP fresco** por sessão (nunca cache Claude). Carregado sempre via `LOADER.md`.
- `context/` — regras cross-tool por stack (ex.: `react-frontend.md`); ver `LOADER.md` §7.
- `log.md` — histórico append-only de eventos.
- `raw/` — fontes imutáveis, nunca editadas.
- `wiki/` — sínteses derivadas de `raw/`.
