# Agent Instructions

## Package Manager
- None. This repository is Markdown-only.
- Do not add build tools, app frameworks, package files, or external dependencies.

## Source Of Truth
- Before any product documentation work, read existing files in this order:
  1. `contexto/produto.md`
  2. `contexto/glossario.md`
  3. `contexto/decisoes.md`
  4. `contexto/requisitos.md`
  5. `contexto/fluxos.md`
  6. `contexto/regras-negocio.md`
  7. `contexto/criterios-aceite.md`
- If a relevant context file is missing, use the matching workflow in `.codex/skills/` before creating final documents.

## Project Flow
- **MAPEAR** creates `contexto/produto.md`, `contexto/glossario.md`, and `contexto/decisoes.md`.
- **ESPECIFICAR** creates `contexto/requisitos.md`, `contexto/fluxos.md`, `contexto/regras-negocio.md`, and `contexto/criterios-aceite.md`.
- **ENTREGAR** creates final files in `documentos/`.

## Documentation Rules
- Write in Brazilian Portuguese unless the user asks otherwise.
- Separate facts, assumptions, decisions, open questions, and out-of-scope items.
- Prefer concise Markdown tables and bullets over long prose.
- Keep names from `contexto/glossario.md` consistent across every document.
- Do not invent product decisions. Mark unconfirmed items as assumptions or open questions.

## Commit Attribution
AI commits MUST include:
```text
Co-Authored-By: Codex <noreply@openai.com>
```
