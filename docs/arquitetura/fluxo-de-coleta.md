---
sidebar_position: 3
title: Fluxo de coleta
description: Como a ferramenta recebe URLs, pagina respostas e transforma avaliações em dados.
---

# Fluxo de coleta

As implementações JSON e PostgreSQL repetem a mesma sequência geral: recebem URLs pelo terminal, identificam estabelecimentos, buscam páginas de avaliações e encaminham os dados válidos para o armazenamento escolhido.

```mermaid
flowchart TD
  A[Lista de URLs no terminal] --> B[Extrair nome e ID do estabelecimento]
  B --> C[Solicitar página de avaliações]
  C --> D{Resposta válida?}
  D -- Sim --> E[Extrair nome, nota e texto]
  E --> F{Existe token de próxima página?}
  F -- Sim --> C
  F -- Não --> G[Salvar resultado]
  D -- Não --> H[Encerrar o processamento do local]
```

## 1. Entrada no terminal

`main.py` solicita uma URL por vez até receber uma linha vazia. Depois encaminha os estabelecimentos para um `ThreadPoolExecutor`, que permite processar mais de uma URL concorrentemente. A execução termina depois que as tarefas submetidas são consumidas pelo iterador do executor.

## 2. Identificação do estabelecimento

O processamento procura na URL um trecho que começa por `1s` e captura caracteres alfanuméricos e `:` como identificador. O nome vem do caminho da URL e é limpo para uso no nome do arquivo JSON. Se nenhum identificador for encontrado, a URL não é processada.

## 3. Solicitações e paginação

O módulo `scraping.py` monta uma solicitação para o endpoint usado pelo projeto e tenta interpretar a resposta como JSON após remover um prefixo anti-XSSI. O processamento lê as avaliações na posição esperada da resposta e usa o token retornado para pedir a próxima página. Quando não há resposta interpretável ou não há token de continuação, encerra as tentativas para aquele estabelecimento.

:::warning[Formato externo]
A lógica depende de posições específicas em uma resposta interna do Google Maps. Se o serviço alterar essa estrutura, a extração pode parar de encontrar avaliações, mesmo que a URL esteja correta. O código não documenta uma API pública estável para essa resposta.
:::

## 4. Extração e encaminhamento

O módulo `utils.py` lê nome, nota e texto em posições da estrutura aninhada. Nome e nota são obrigatórios; texto pode faltar. Ao final, `processing.py` calcula a média para exibição e entrega a lista à rotina de armazenamento da versão escolhida.

Para ver as funções por arquivo, consulte [Componentes do projeto](./componentes.md). Para comparar os destinos, consulte [Persistência e deduplicação](./armazenamento.md).
