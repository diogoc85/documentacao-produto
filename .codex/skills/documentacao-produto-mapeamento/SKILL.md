---
name: documentacao-produto-mapeamento
description: Conduz a Camada MAPEAR de documentacao de produto com Codex. Use quando o usuario estiver comecando a documentar um produto, funcionalidade, fluxo ou problema e pedir para mapear contexto, produto, linguagem, escopo, premissas ou decisoes iniciais. Gera contexto/produto.md, contexto/glossario.md e contexto/decisoes.md.
---

# Skill: Camada MAPEAR

Conduza uma conversa guiada para transformar uma ideia, briefing ou requisito solto em contexto de produto versionavel.

## Principios

- Proponha uma primeira leitura preenchida; nao entregue questionario em branco.
- Separe claramente fato, premissa, decisao e duvida.
- Quando faltar informacao, proponha a opcao mais provavel e marque como premissa ate confirmacao.
- Nao gere PRD, requisitos detalhados ou handoff nesta camada.

## Fluxo

### 1. Produto

Pergunta-guia: o que e este produto ou funcionalidade, para quem existe e que problema resolve?

Proponha:
- nome do produto ou funcionalidade
- publico primario
- problema principal
- resultado esperado para usuario e negocio
- contexto de uso

Feche quando o usuario aprovar ou corrigir a leitura.

### 2. Contexto

Pergunta-guia: quais objetivos, restricoes, premissas e riscos moldam o trabalho?

Proponha:
- objetivos
- nao objetivos
- restricoes conhecidas
- dependencias
- riscos
- metricas ou sinais de sucesso

### 3. Linguagem

Pergunta-guia: quais termos precisam ter um significado unico daqui para frente?

Proponha um glossario com:
- termo canonico
- definicao curta
- sinonimos que devem ser evitados
- exemplos de uso

### 4. Escopo e decisoes

Pergunta-guia: o que ja esta decidido, o que ainda e premissa e o que esta fora do escopo?

Organize:
- decisoes confirmadas
- premissas
- perguntas abertas
- fora de escopo

## Arquivos de saida

Crie ou atualize `contexto/` e salve:

### `contexto/produto.md`

```markdown
# Produto: [nome]

## Resumo

## Publico

## Problema

## Resultado esperado

## Contexto de uso

## Objetivos

## Nao objetivos

## Restricoes

## Dependencias

## Riscos

## Sinais de sucesso
```

### `contexto/glossario.md`

```markdown
# Glossario do produto

| Termo | Definicao | Evitar | Exemplo de uso |
|---|---|---|---|
```

### `contexto/decisoes.md`

```markdown
# Decisoes do produto

## Decisoes confirmadas

## Premissas

## Perguntas abertas

## Fora do escopo
```

## Mensagem final

Informe os arquivos salvos e recomende a proxima etapa:

> Proximo passo: fazer a Camada ESPECIFICAR para transformar este contexto em requisitos, fluxos, regras e criterios de aceite.
