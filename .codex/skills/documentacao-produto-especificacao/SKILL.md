---
name: documentacao-produto-especificacao
description: Conduz a Camada ESPECIFICAR de documentacao de produto com Codex. Use depois da Camada MAPEAR, quando ja existirem contexto/produto.md, contexto/glossario.md e contexto/decisoes.md, para gerar requisitos, fluxos, regras de negocio e criterios de aceite.
---

# Skill: Camada ESPECIFICAR

Transforme contexto aprovado em especificacao acionavel para produto, design, engenharia e QA.

## Antes de comecar

Leia, nesta ordem:

1. `contexto/produto.md`
2. `contexto/glossario.md`
3. `contexto/decisoes.md`

Se algum arquivo nao existir, oriente o usuario a fazer primeiro a Camada MAPEAR.

## Principios

- Especificacao deve ser testavel.
- Requisito sem criterio de aceite fica marcado como incompleto.
- Regras de negocio nao devem ficar escondidas dentro de narrativa.
- Use os termos canonicos do glossario.

## Fluxo

### 1. Requisitos

Proponha requisitos em grupos:
- funcionais
- nao funcionais
- dados e conteudos
- estados e excecoes
- permissao, acesso ou restricoes

Classifique cada requisito por prioridade: `essencial`, `importante` ou `opcional`.

### 2. Fluxos

Mapeie os fluxos relevantes:
- entrada
- passos principais
- decisoes do usuario ou sistema
- saidas
- estados alternativos
- erros e recuperacao

Use listas numeradas ou tabelas. Nao desenhe fluxos complexos se Markdown simples resolver.

### 3. Regras de negocio

Liste regras como frases verificaveis:

```text
RN-001: [condicao] -> [comportamento esperado]
```

Marque origem quando possivel: decisao, premissa, restricao ou pergunta aberta.

### 4. Criterios de aceite

Escreva criterios em formato claro:

```text
CA-001: Dado [contexto], quando [acao], entao [resultado].
```

Inclua happy path, vazio, erro, permissao e estados limite quando forem relevantes.

## Arquivos de saida

Crie ou atualize:

- `contexto/requisitos.md`
- `contexto/fluxos.md`
- `contexto/regras-negocio.md`
- `contexto/criterios-aceite.md`

## Mensagem final

Informe os arquivos salvos e destaque:
- requisitos sem criterio de aceite
- perguntas abertas que bloqueiam entrega
- proximo passo recomendado na Camada ENTREGAR
