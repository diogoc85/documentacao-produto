---
name: documentacao-produto-entrega
description: Conduz a Camada ENTREGAR de documentacao de produto com Codex. Use quando o contexto e a especificacao ja existem e o usuario quer gerar PRD, briefing de design, handoff para engenharia, plano de validacao ou outro documento final em documentos/.
---

# Skill: Camada ENTREGAR

Gere documentos finais a partir do contexto versionado. A saida deve ser util para execucao, nao apenas apresentacao.

## Antes de comecar

Leia, nesta ordem:

1. `contexto/produto.md`
2. `contexto/glossario.md`
3. `contexto/decisoes.md`
4. `contexto/requisitos.md`
5. `contexto/fluxos.md`
6. `contexto/regras-negocio.md`
7. `contexto/criterios-aceite.md`

Se faltar contexto relevante, diga exatamente o que falta e proponha continuar com uma premissa marcada ou voltar para a camada anterior.

## Escolha do documento

Se o usuario nao especificar o documento, proponha uma lista curta:

- `prd.md`: alinhamento geral de produto
- `briefing-design.md`: entrada para exploracao visual e UX
- `handoff-engenharia.md`: entrada para implementacao
- `plano-validacao.md`: roteiro de teste, pesquisa ou QA

## Templates

### PRD

Salve em `documentos/prd.md`.

```markdown
# PRD: [nome]

## Resumo
## Problema
## Publico
## Objetivos
## Fora do escopo
## Solucao proposta
## Requisitos
## Fluxos principais
## Regras de negocio
## Criterios de aceite
## Metricas e sinais de sucesso
## Riscos
## Perguntas abertas
```

### Briefing de design

Salve em `documentos/briefing-design.md`.

```markdown
# Briefing de design: [nome]

## Contexto
## Usuario e situacao de uso
## Objetivo da experiencia
## Fluxos a desenhar
## Estados necessarios
## Conteudos e termos canonicos
## Restricoes
## Criterios de sucesso
## Perguntas abertas
```

### Handoff para engenharia

Salve em `documentos/handoff-engenharia.md`.

```markdown
# Handoff para engenharia: [nome]

## Escopo da entrega
## Requisitos funcionais
## Requisitos nao funcionais
## Regras de negocio
## Dados e estados
## Fluxos
## Erros e estados limite
## Criterios de aceite
## Dependencias
## Fora do escopo
## Duvidas bloqueantes
```

### Plano de validacao

Salve em `documentos/plano-validacao.md`.

```markdown
# Plano de validacao: [nome]

## Objetivo da validacao
## Hipoteses
## Publico ou participantes
## Roteiro
## Tarefas
## Sinais a observar
## Criterios de sucesso
## Riscos da validacao
## Proximas decisoes
```

## Regras de qualidade

- Nao copie contexto bruto sem sintetizar.
- Preserve IDs de requisitos, regras e criterios quando existirem.
- Marque perguntas abertas no final de cada documento.
- Se houver conflito entre arquivos de contexto, pare e aponte o conflito antes de gerar a entrega.

## Mensagem final

Informe os documentos criados ou atualizados e liste as pendencias que ainda precisam de decisao humana.
