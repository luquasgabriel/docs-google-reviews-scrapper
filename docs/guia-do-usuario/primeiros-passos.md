---
sidebar_position: 2
title: Primeiros passos
description: Colete avaliações com a versão JSON ou PostgreSQL.
---

# Primeiros passos

Escolha primeiro onde os dados serão armazenados: a [versão JSON](./resultado-json.md) grava arquivos locais; a [versão PostgreSQL](./configurar-postgresql.md) grava em um banco relacional. Em ambos os casos, a entrada é uma lista de URLs de estabelecimentos do Google Maps.

## 1. Obtenha a URL do estabelecimento

Pesquise o local no [Google Maps](https://maps.google.com/), abra a página específica do estabelecimento e copie o endereço completo. Se recebeu uma lista ou um link compartilhado, abra-o e copie a URL da página do estabelecimento.

:::info[Use a página do estabelecimento]
O programa espera uma URL de estabelecimento que contenha o identificador do lugar no caminho `/data/`. Links de busca, listas e alguns links curtos não trazem esse identificador no formato esperado. Veja [como conferir a URL](./entrada-de-urls.md) antes de iniciar uma coleta.
:::

## 2. Execute a versão JSON

Entre na pasta `json_version`, ative o ambiente virtual criado no [guia de instalação](./instalacao.mdx) e execute `main.py`:

```bash title="Iniciar a coleta JSON" {1}
python main.py
```

Informe uma URL por solicitação. Para encerrar a lista e iniciar a coleta, pressione Enter em uma linha vazia. O programa processa os estabelecimentos em paralelo e grava um arquivo JSON para cada URL válida em `json_version/extracted/`. Consulte [os arquivos de resultado](./resultado-json.md) para entender o conteúdo.

## Versão PostgreSQL

Com o banco e as credenciais configurados, execute os mesmos passos de entrada de URLs dentro de `postgres_version`. Para instruções detalhadas de criação das tabelas e configuração de conexão, veja [Configurar o PostgreSQL](./configurar-postgresql.md).

:::danger[Confira a configuração antes de executar]
Não compartilhe credenciais do banco. Use uma conta com acesso apenas ao banco necessário e não envie senhas ao repositório.
:::

## Se a coleta não produzir resultados

- Confira se cada endereço é a página de um estabelecimento e contém o identificador esperado, conforme [Entrada de URLs](./entrada-de-urls.md).
- Na versão JSON, procure o arquivo na pasta `extracted` da própria pasta `json_version`.
- Na versão PostgreSQL, confirme a conexão e a existência das tabelas antes de executar novamente.
- Se o Google Maps alterar o formato da resposta, a estrutura que o scraper espera pode deixar de funcionar; consulte os avisos na [visão geral da arquitetura](../arquitetura/visao-geral.md).

## Próximas leituras

- Veja como [a coleta e o armazenamento se relacionam](../arquitetura/visao-geral.md).
- Consulte os campos descritos no [modelo de dados](../arquitetura/modelo-de-dados.md).
