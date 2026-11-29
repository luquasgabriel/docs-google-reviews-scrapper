---
sidebar_position: 2
title: Dados coletados
description: Campos de avaliação descritos pelo projeto e destino de armazenamento de cada versão.
---

# Dados coletados

As duas versões extraem nome, nota e texto da avaliação. O nome e a nota são necessários para incluir uma avaliação no resultado; o texto pode ser nulo. Além desses campos, cada versão identifica o estabelecimento e mantém a média das notas (JSON) ou registros relacionais (PostgreSQL).

| Elemento | Descrição | Observação |
| --- | --- | --- |
| Informação | Origem ou cálculo | JSON | PostgreSQL |
| --- | --- | --- | --- |
| Estabelecimento | Nome obtido da URL | `estabelecimento` | `estabelecimento.nome` |
| Identificador | Código Google encontrado após `1s` | Parte do nome do arquivo | `estabelecimento.google_id` |
| Avaliador | Nome extraído da resposta | `avaliacoes[].nome` | `avaliacao.usuario_nome` |
| Nota | Valor numérico da avaliação | `avaliacoes[].nota` | `avaliacao.nota` |
| Texto | Conteúdo escrito na avaliação, quando disponível | `avaliacoes[].texto` | `avaliacao.texto`, que aceita `NULL` |
| Média | Soma das notas dividida pela quantidade de avaliações válidas, arredondada para 1 casa | `media` | Calculada e exibida no terminal; não há coluna de média no schema |
| Remoção | Estado usado pela implementação PostgreSQL | Não se aplica | `avaliacao.removido` |

## Regras de inclusão

O scraper inclui avaliações quando consegue extrair um nome e uma nota. Uma avaliação sem texto continua válida e é salva com `texto` igual a `null` no JSON ou `NULL` no PostgreSQL. A versão JSON só salva a média depois de percorrer as páginas que conseguiu obter.

O banco usa um hash SHA-256 calculado a partir do nome, da nota e do texto para identificar avaliações já registradas. Veja como isso afeta novas coletas em [Persistência e deduplicação](./armazenamento.md).

## Estrutura PostgreSQL

O schema definido em `postgres_version/sql_commands.txt` pode ser resumido assim:

```mermaid
erDiagram
  ESTABELECIMENTO ||--o{ AVALIACAO : possui
  ESTABELECIMENTO {
    integer id PK
    text google_id UK
    text nome
  }
  AVALIACAO {
    integer id PK
    text usuario_nome
    integer nota
    text texto
    text hash UK
    boolean removido
    integer estabelecimento_id FK
  }
```

`google_id` é único para evitar duplicar o estabelecimento. A nota tem uma restrição entre 1 e 5. A chave estrangeira em `avaliacao.estabelecimento_id` usa `ON DELETE CASCADE`, portanto excluir um estabelecimento no banco também exclui suas avaliações.

:::caution[Campos podem variar]
Os dados disponíveis dependem do conteúdo retornado pelo Google Maps. Consulte o formato dos arquivos produzidos ou as tabelas da sua instalação antes de integrar os resultados a outro sistema.
:::

Para preparar a coleta, consulte a [instalação](../guia-do-usuario/instalacao.mdx), os [primeiros passos](../guia-do-usuario/primeiros-passos.md) e o guia de [configuração PostgreSQL](../guia-do-usuario/configurar-postgresql.md).
