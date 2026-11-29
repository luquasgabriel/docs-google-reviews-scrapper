---
sidebar_position: 5
title: Configurar o PostgreSQL
description: Preparar as tabelas e os dados de conexão usados pela versão PostgreSQL.
---

# Configurar o PostgreSQL

A versão `postgres_version` exige uma instância PostgreSQL acessível. Antes de rodar o scraper, crie um banco para o projeto e execute nele os comandos de `postgres_version/sql_commands.txt`.

## Criar as tabelas

O script cria duas tabelas:

- `estabelecimento`: cadastro do nome e do identificador Google do local.
- `avaliacao`: nome do avaliador, nota, texto, hash, estado de remoção e referência ao estabelecimento.

Se executar o script mais de uma vez no mesmo banco, o `CREATE TABLE` poderá falhar porque as tabelas já existem. Use o script uma vez por banco vazio ou confirme o estado do schema antes de executá-lo novamente.

## Preencher a conexão

Edite `postgres_version/env.py` e informe os dados do banco nos campos que o módulo `db.py` usa:

```python title="postgres_version/env.py"
dbname = "nome_do_banco"
user = "usuario_do_banco"
password = "senha_local"
host = "localhost"
port = "5432"
```

Esses valores são exemplos de formato. Substitua-os pelos dados da sua instância. O programa importa essas variáveis e abre uma conexão com `psycopg2` quando precisa gravar avaliações.

:::danger[Proteja as credenciais]
Não publique uma senha real no repositório. Se o projeto estiver compartilhado, mantenha credenciais fora dos commits e não copie valores secretos para exemplos ou capturas de tela.
:::

## Executar a coleta

Com o PostgreSQL ativo, as tabelas criadas e o ambiente Python da pasta `postgres_version` ativado, execute `python main.py`. Informe URLs de estabelecimento e encerre a lista com uma linha vazia. Ao final, confira os registros nas tabelas `estabelecimento` e `avaliacao`.

Veja a [estrutura das tabelas](../arquitetura/modelo-de-dados.md#estrutura-postgresql) e como a versão PostgreSQL evita duplicatas em [Persistência e deduplicação](../arquitetura/armazenamento.md).
