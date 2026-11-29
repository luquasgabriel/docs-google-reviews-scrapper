---
sidebar_position: 1
sidebar_label: Visão geral
title: Google Reviews Scraper
description: Visão geral da ferramenta para coletar avaliações públicas de estabelecimentos no Google Maps.
---

# Google Reviews Scraper

O **Google Reviews Scraper** é uma ferramenta em Python que coleta dados de avaliações de estabelecimentos publicados no Google Maps. A entrada é uma ou mais URLs de estabelecimentos; a aplicação reúne informações como nome do avaliador, nota e texto da avaliação.

O projeto oferece duas implementações: uma salva os resultados em arquivos JSON e outra usa PostgreSQL. Ambas usam multithreading para processar a coleta e o armazenamento.

## Para quem é esta documentação

- **Quem vai executar a ferramenta:** comece pelo [guia de instalação](./guia-do-usuario/instalacao.mdx) e siga para os [primeiros passos](./guia-do-usuario/primeiros-passos.md).
- **Quem quer entender as versões e os dados:** consulte a [visão da arquitetura](./arquitetura/visao-geral.md) e o [modelo de dados](./arquitetura/modelo-de-dados.md).

:::warning[Uso responsável]
Use a ferramenta de acordo com os termos e as políticas aplicáveis do Google Maps, respeitando a privacidade das pessoas avaliadoras e a legislação local.
:::

![Ilustração de uma avaliação sendo coletada e organizada](/img/reviews-flow.svg)
