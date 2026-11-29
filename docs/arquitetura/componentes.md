---
sidebar_position: 4
title: Componentes do projeto
description: Responsabilidades dos módulos Python nas versões JSON e PostgreSQL.
---

# Componentes do projeto

O repositório mantém duas implementações paralelas. Ambas têm módulos de entrada, processamento, scraping e utilitários; a diferença principal está na persistência dos resultados.

| Módulo | Responsabilidade |
| --- | --- |
| `main.py` | Lê URLs do terminal até uma linha vazia e submete os estabelecimentos a um `ThreadPoolExecutor` |
| `processing.py` | Valida o identificador, percorre as páginas de avaliações, filtra os dados e calcula a média |
| `scraping.py` | Monta a URL de requisição ao Google Maps e converte respostas válidas em estruturas Python |
| `utils.py` | Extrai nome e identificador do estabelecimento e nome, nota e texto da avaliação; formata o token de paginação |
| `db.py` | Exclusivo da versão PostgreSQL: calcula hashes, conecta ao banco e insere ou marca avaliações |
| `env.py` | Exclusivo da versão PostgreSQL: fornece os parâmetros de conexão ao banco |
| `sql_commands.txt` | Exclusivo da versão PostgreSQL: define as tabelas, chaves e restrições do schema |

## Versão JSON

Em `json_version/`, `processing.py` cria `extracted/`, prepara o nome de saída e escreve um arquivo por estabelecimento. Os dados coletados e a média ficam no mesmo JSON. A pasta não precisa de uma conexão com banco de dados.

## Versão PostgreSQL

Em `postgres_version/`, `processing.py` acumula as avaliações antes de chamar `salvar_dados_no_banco`. O módulo `db.py` abre a conexão usando valores de `env.py` e grava os registros nas tabelas definidas pelo script SQL.

## Paralelismo

O pool de threads é criado no `main.py` das duas versões e recebe as URLs para processamento. A coleta de páginas de um estabelecimento ocorre dentro do processamento daquela URL; o código não divide as avaliações de uma mesma URL entre threads.

O ponto de entrada e o percurso dos dados estão detalhados em [Fluxo de coleta](./fluxo-de-coleta.md). Para decisões de armazenamento, consulte [Persistência e deduplicação](./armazenamento.md).
