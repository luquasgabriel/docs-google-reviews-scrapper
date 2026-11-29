---
sidebar_position: 2
title: Primeiros passos
description: Colete avaliações com a versão JSON ou PostgreSQL.
---

# Primeiros passos

## 1. Obtenha a URL do estabelecimento

Pesquise o local no [Google Maps](https://maps.google.com/), abra a página específica do estabelecimento e copie o endereço. Se recebeu uma lista ou um link compartilhado, abra-o e copie a URL da página do estabelecimento.

:::info[Use a página do estabelecimento]
O programa espera URLs de estabelecimentos do Google Maps. Um endereço de busca ou uma lista de lugares pode não identificar diretamente o local que você quer coletar.
:::

## 2. Execute a versão JSON

Entre na pasta `json_version`, ative o ambiente virtual criado no [guia de instalação](./instalacao.mdx) e execute `main.py`:

```bash title="Iniciar a coleta JSON" {1}
python main.py
```

Informe as URLs solicitadas pelo programa. Ao terminar a lista, envie uma linha vazia (pressione Enter). Os resultados são gravados em arquivos JSON na pasta `extracted`, um arquivo para cada estabelecimento.

## Versão PostgreSQL

Instale e inicie o PostgreSQL. Na pasta `postgres_version`, crie as tabelas com o script `sql_commands.txt` e preencha as informações de conexão em `env.py`. Depois execute:

```bash title="Iniciar a coleta PostgreSQL"
python main.py
```

Informe as URLs e finalize a entrada com uma linha vazia. A aplicação processa as avaliações e grava os dados no banco configurado.

:::danger[Confira a configuração antes de executar]
Não compartilhe credenciais do banco. Use uma conta com acesso apenas ao banco necessário e não envie senhas ao repositório.
:::

## Próximas leituras

- Veja como [a coleta e o armazenamento se relacionam](../arquitetura/visao-geral.md).
- Consulte os campos descritos no [modelo de dados](../arquitetura/modelo-de-dados.md).
