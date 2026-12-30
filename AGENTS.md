# QuestLog Android — sub-regras de releases

Este repositório é atrelado às regras do repositório original do QuestLog. As regras do projeto original mandam; aqui ficam apenas sub-regras específicas de apresentação e publicação das releases do Android. Em caso de conflito, vale a regra do repositório original.

## Para que serve

- Apresentar o QuestLog Android e publicar os APKs oficiais.
- O código-fonte continua privado no repositório original; aqui só entram o APK assinado e a apresentação.

## O que nunca entra

- Código-fonte, segredos, chaves, dados de usuário e documentação interna de desenvolvimento.

## Apresentação

- README enxuto: ícone, descrição curta, instalação pelo Obtainium, privacidade, divulgação de que o projeto é construído por IA dirigida por humano e link para a versão web.

## Cada release

- Mesma versão do QuestLog (SemVer), com changelog resumido em linguagem comum.
- Um único APK universal por versão, com nome previsível, incluindo armv7.
- APK oficial sempre assinado com a mesma chave, para atualizar por cima sem apagar dados.
- Antes de publicar, conferir: versão, changelog, arquivo anexado e se o Obtainium reconhece a release.

## Fluxo de publicação

- O repositório original compila e assina o APK; depois o arquivo é publicado como release aqui.
- Correções de apresentação podem ir direto; APK novo só depois de teste e aprovação do Rian.
