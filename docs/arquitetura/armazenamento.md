---
sidebar_position: 5
title: Persistência e deduplicação
description: Diferenças entre os arquivos JSON e o banco PostgreSQL, incluindo a chave de deduplicação.
---

# Persistência e deduplicação

Escolha a implementação conforme o destino que pretende usar. Ambas coletam os mesmos campos principais, mas mantêm os dados de formas diferentes.

| Aspecto | `json_version` | `postgres_version` |
| --- | --- | --- |
| Destino | Um arquivo por estabelecimento em `extracted/` | Tabelas `estabelecimento` e `avaliacao` |
| Média | Gravada no campo `media`, com uma casa decimal | Calculada para a mensagem final; não existe coluna de média |
| Identidade do estabelecimento | Identificador incluído no nome do arquivo | `google_id` único na tabela `estabelecimento` |
| Identidade da avaliação | Sem mecanismo de deduplicação entre execuções | Hash único de nome, nota e texto |
| Nova execução | Regrava o arquivo daquele estabelecimento | Insere avaliações novas e verifica registros já existentes |

## Como a versão PostgreSQL identifica duplicatas

Para cada avaliação, `db.py` monta o texto `nome|nota|texto` (usando texto vazio quando o comentário está ausente) e calcula um hash SHA-256. O campo `hash` possui restrição `UNIQUE`; o código só insere hashes que ainda não encontrou para o estabelecimento.

:::caution[Limite da chave]
O hash é baseado apenas em nome, nota e texto, pois esses são os componentes implementados. Duas avaliações distintas com os mesmos três valores geram a mesma chave e não ficam distinguidas por data ou identificador de perfil.
:::

## Estado de remoção

Depois de uma coleta com avaliações, a versão PostgreSQL compara os hashes recebidos com os já armazenados para aquele estabelecimento. Os que não aparecem na coleta são atualizados com `removido = TRUE`; o registro não é apagado. Isso preserva a linha no banco para consulta histórica.

O schema define `removido` com padrão `FALSE`. A rotina não redefine para `FALSE` um hash que já exista e depois volte a aparecer; confirme esse comportamento antes de usar o campo como estado sincronizado em uma integração.

Para os campos e as restrições das tabelas, consulte [Dados coletados](./modelo-de-dados.md). Para criar as tabelas e configurar a conexão, siga [Configurar o PostgreSQL](../guia-do-usuario/configurar-postgresql.md).
