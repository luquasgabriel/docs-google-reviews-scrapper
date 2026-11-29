---
sidebar_position: 3
title: Entrada de URLs
description: Como obter e conferir o endereço de estabelecimento que o scraper consegue processar.
---

# Entrada de URLs

O programa solicita URLs uma a uma no terminal. Para cada endereço, ele procura o identificador Google do estabelecimento no texto da URL e usa também o nome que aparece no caminho para nomear o resultado.

## Copiar o endereço correto

1. Abra o [Google Maps](https://maps.google.com/) e pesquise pelo estabelecimento.
2. Abra a página do estabelecimento, em vez de manter apenas a lista de resultados.
3. Copie o endereço completo da página aberta.
4. Se o link recebido for uma lista ou um endereço curto de compartilhamento, abra-o, selecione o estabelecimento e copie a URL completa exibida depois do redirecionamento.

:::tip[Confira antes de iniciar]
Uma URL compatível normalmente contém `/maps/place/` e um trecho `/data/` com um identificador iniciado por `1s`, por exemplo `1s0x...:0x...`. O scraper procura esse padrão para identificar o estabelecimento.
:::

## Exemplo de entrada

O endereço de exemplo abaixo é apenas ilustrativo. Use a URL atual copiada da página do local:

```text title="Formato ilustrativo de URL"
https://www.google.com/maps/place/Nome+do+Local/@.../data=!4m...!1s0x1234:0xabcd!...
```

O trecho depois de `1s` é usado como identificador. O nome do estabelecimento é obtido do caminho e normalizado para formar o nome do arquivo na versão JSON. Portanto, prefira a URL canônica completa a um link encurtado.

## Enviar várias entradas

No terminal, informe cada URL quando o programa solicitar. Para encerrar a lista e começar o processamento, envie uma linha vazia. Uma URL sem identificador reconhecido é ignorada com uma mensagem no terminal; revise esse endereço e execute a coleta novamente.

:::warning[Não cole uma busca genérica]
O endereço da pesquisa ou de uma lista pode não apontar para um estabelecimento único. Abra o resultado correto no mapa e use a página individual do local.
:::

Continue para [Primeiros passos](./primeiros-passos.md) ou veja como os endereços são transformados em solicitações na [visão do fluxo de coleta](../arquitetura/fluxo-de-coleta.md).
