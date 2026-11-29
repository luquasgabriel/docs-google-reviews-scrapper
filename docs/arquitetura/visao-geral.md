---
sidebar_position: 1
title: Visão geral
description: Fluxo de entrada, coleta paralela, processamento e armazenamento das avaliações.
---

# Visão geral

As duas versões recebem URLs do Google Maps pela linha de comando, coletam os dados das avaliações usando múltiplas threads e persistem os resultados em um destino diferente: arquivos JSON ou PostgreSQL.

```mermaid
flowchart LR
  U[Pessoa usuária] -->|URLs do Maps| CLI[main.py]
  CLI --> SCR[Coleta das avaliações]
  SCR --> PROC[Processamento dos dados]
  PROC --> JSON[(Arquivos JSON)]
  PROC --> DB[(PostgreSQL)]
```

O fluxo do diagrama representa as duas alternativas de armazenamento: a versão JSON termina em arquivos e a versão PostgreSQL grava no banco após a configuração de conexão. Para executar cada alternativa, siga os [primeiros passos](../guia-do-usuario/primeiros-passos.md).

:::note[Processamento concorrente]
As duas implementações usam multithreading para otimizar a coleta e o armazenamento. O tempo pode variar conforme o número de avaliações, a conexão e a resposta do serviço externo.
:::
