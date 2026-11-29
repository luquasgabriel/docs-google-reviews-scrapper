---
sidebar_position: 4
title: Resultado em JSON
description: Localização, estrutura e interpretação dos arquivos produzidos pela versão JSON.
---

# Resultado em JSON

A versão `json_version` cria a pasta `extracted` junto aos arquivos dessa implementação. Para cada URL válida, grava um arquivo com nome semelhante a `avaliacoes_Nome_do_Local_ID.json`.

```json title="Estrutura do arquivo de saída" {2,3,4}
{
  "estabelecimento": "Nome_do_Local",
  "media": 4.5,
  "avaliacoes": [
    {
      "nome": "Nome da pessoa avaliadora",
      "nota": 5,
      "texto": "Texto da avaliação"
    }
  ]
}
```

## Campos do arquivo

| Campo | Conteúdo |
| --- | --- |
| `estabelecimento` | Nome normalizado extraído da URL |
| `media` | Média das notas coletadas, arredondada para uma casa decimal |
| `avaliacoes` | Lista com as avaliações que possuem nome e nota |
| `avaliacoes[].nome` | Nome do perfil associado à avaliação |
| `avaliacoes[].nota` | Nota numérica retornada pelo Google Maps |
| `avaliacoes[].texto` | Texto da avaliação; pode ser `null` quando não há texto |

O programa percorre as páginas disponíveis da resposta e só grava o arquivo final quando a coleta termina. Ao executar novamente para o mesmo estabelecimento, o arquivo com aquele nome é substituído pelos dados coletados nessa execução.

:::note[Coleta vazia]
Se a resposta não trouxer avaliações válidas, o arquivo ainda pode ser criado com `media` igual a `0.0` e uma lista `avaliacoes` vazia. Isso também pode indicar que a URL não foi reconhecida ou que a resposta do serviço mudou.
:::

Para comparar o formato em arquivo com o relacional, consulte [Dados coletados](../arquitetura/modelo-de-dados.md) e [Configurar o PostgreSQL](./configurar-postgresql.md).
