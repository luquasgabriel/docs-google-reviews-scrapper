---
sidebar_position: 2
title: Dados coletados
description: Campos de avaliação descritos pelo projeto e destino de armazenamento de cada versão.
---

# Dados coletados

O projeto informa que coleta o nome do avaliador, a nota e o texto da avaliação, além de outros dados disponíveis. A tabela resume os elementos documentados e as opções de persistência.

| Elemento | Descrição | Observação |
| --- | --- | --- |
| Estabelecimento | Local identificado pela URL do Google Maps | Uma entrada por URL fornecida |
| Avaliador | Nome associado à avaliação | Campo informado na descrição do projeto |
| Nota | Classificação atribuída à avaliação | Valor coletado da página do estabelecimento |
| Texto | Conteúdo escrito na avaliação | Pode estar ausente dependendo da avaliação |
| Arquivo JSON | Destino da versão `json_version` | Um arquivo por estabelecimento, em `extracted` |
| PostgreSQL | Destino da versão `postgres_version` | Tabelas criadas pelo script `sql_commands.txt` |

:::caution[Campos podem variar]
Os dados disponíveis dependem do conteúdo retornado pelo Google Maps. Consulte o formato dos arquivos produzidos ou as tabelas da sua instalação antes de integrar os resultados a outro sistema.
:::

Para preparar a coleta, consulte a [instalação](../guia-do-usuario/instalacao.mdx) e os [primeiros passos](../guia-do-usuario/primeiros-passos.md).
