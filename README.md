# Framework para Documentacao de Produto com Codex

Boilerplate para usar o **Codex** como parceiro de documentacao de produto, mantendo contexto, decisoes e entregaveis organizados em arquivos versionaveis.

Este projeto segue a mesma logica do framework analisado para Claude Code: uma pasta inicial, um arquivo de instrucoes do agente, skills locais que conduzem conversas guiadas e documentos de contexto que viram a fonte de verdade do produto.

---

## O que e o framework

Um metodo em tres camadas para sair de uma ideia, briefing, tela, fluxo ou problema de produto e chegar a documentacao clara para descoberta, alinhamento, design, engenharia e validacao.

- **MAPEAR**: entender produto, publico, problema, objetivos, restricoes e vocabulario comum
- **ESPECIFICAR**: transformar o contexto em requisitos, regras, fluxos, estados, dados e criterios de aceite
- **ENTREGAR**: gerar documentos finais de trabalho, como PRD, briefing de design, handoff para engenharia e plano de validacao

Cada camada e conduzida por uma skill local em `.codex/skills/` e salva artefatos em `contexto/` ou `documentos/`.

---

## Pre-requisitos

Antes de comecar, voce precisa de:

1. **Codex** aberto neste repositorio.
2. Um ponto de partida: ideia, briefing, conversa com stakeholders, tela, Figma, requisito solto, issue, roadmap ou descricao em texto.
3. Vontade de decidir o que ainda esta incerto. O Codex pode propor, mas decisoes de produto precisam ser confirmadas.

Nao precisa de Node, npm, build, servidor local ou dependencias externas. Este repositorio e Markdown puro.

---

## Como comecar

### Passo 1: Abra este repositorio no Codex

Clone ou baixe o projeto e abra a pasta no Codex.

O Codex deve usar automaticamente o arquivo `AGENTS.md` como instrucoes do projeto. Se isso nao acontecer, comece a conversa pedindo:

> Leia `AGENTS.md` antes de continuar.

### Passo 2: Faca a Camada MAPEAR

Diga ao Codex:

> Vamos fazer a Camada MAPEAR deste produto. Vou te passar o contexto inicial.

A skill vai conduzir a conversa por quatro movimentos:

1. **Produto**: o que e, para quem e e que problema resolve
2. **Contexto**: objetivos, restricoes, premissas e riscos
3. **Linguagem**: termos importantes, nomes canonicos e definicoes
4. **Escopo**: o que entra, o que fica fora e o que ainda esta em aberto

Ao final, os arquivos abaixo serao gerados em `contexto/`:

- `contexto/produto.md`
- `contexto/glossario.md`
- `contexto/decisoes.md`

### Passo 3: Faca a Camada ESPECIFICAR

Com o contexto aprovado, diga:

> Vamos fazer a Camada ESPECIFICAR.

O Codex vai transformar o contexto em:

- `contexto/requisitos.md`
- `contexto/fluxos.md`
- `contexto/regras-negocio.md`
- `contexto/criterios-aceite.md`

### Passo 4: Gere os documentos finais

Quando o contexto e a especificacao estiverem bons, diga:

> Vamos fazer a Camada ENTREGAR e gerar os documentos finais.

Os documentos finais ficam em `documentos/`. Exemplos:

- `documentos/prd.md`
- `documentos/briefing-design.md`
- `documentos/handoff-engenharia.md`
- `documentos/plano-validacao.md`

---

## Estrutura do projeto

```text
.
|-- .codex/
|   `-- skills/
|       |-- documentacao-produto-mapeamento/
|       |-- documentacao-produto-especificacao/
|       `-- documentacao-produto-entrega/
|-- contexto/
|   |-- produto.md
|   |-- glossario.md
|   |-- decisoes.md
|   |-- requisitos.md
|   |-- fluxos.md
|   |-- regras-negocio.md
|   `-- criterios-aceite.md
|-- documentos/
|   |-- prd.md
|   |-- briefing-design.md
|   |-- handoff-engenharia.md
|   `-- plano-validacao.md
|-- AGENTS.md
`-- README.md
```

---

## Principios do framework

1. **Produto se documenta por decisoes, nao por texto bonito.** Cada documento deve separar fato, premissa, decisao e pendencia.
2. **Contexto e fonte de verdade.** Antes de gerar documentos finais, atualize `contexto/`.
3. **Documentacao boa reduz reuniao.** O objetivo e deixar claro o suficiente para design, engenharia e negocio seguirem sem reinterpretar tudo.
4. **Codex propoe, humano decide.** Quando houver lacuna, o Codex deve sugerir uma opcao e marcar como premissa ate confirmacao.

---

## Como pedir trabalho ao Codex

Pedidos recomendados:

```text
Vamos fazer a Camada MAPEAR deste produto.
```

```text
Leia os arquivos em contexto/ e gere um PRD em documentos/prd.md.
```

```text
Atualize os criterios de aceite com base nesta nova decisao: ...
```

```text
Revise documentos/handoff-engenharia.md e aponte ambiguidades.
```

---

## Limites deliberados

Este repositorio nao e uma aplicacao. Ele nao deve ganhar framework, build, backend ou dependencias.

Se o trabalho virar prototipo, app ou sistema, crie outro repositorio para implementacao e mantenha este como fonte de verdade de produto.
