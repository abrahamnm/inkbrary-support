# Suporte do Inkbrary

[English](README.md) | [Español](README.es.md) | [Português](README.pt_BR.md) | [中文](README.zh_CN.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

![Um livro salta de um celular para um e-reader enquanto um gato laranja observa de uma pilha de livros](images/header.webp)

**O Inkbrary é um app de código fechado. O código-fonte dele não está neste repositório.**
Aqui você pode relatar bugs, pedir recursos e ler o [histórico de versões](CHANGELOG.md) (em inglês).

O Inkbrary é um app para iPhone e iPad que organiza seus e-books e os envia para o seu e-reader pelo Wi-Fi. É gratuito, com uma compra única opcional do Pro, e requer o iOS 17 ou posterior.

- [Site](https://inkbrary.app/pt-br)
- [App Store](https://apps.apple.com/app/inkbrary/id6809373780)
- [E-readers compatíveis](https://inkbrary.app/pt-br/readers)
- [Ajuda e suporte](https://inkbrary.app/pt-br/support)

![Sua biblioteca de e-books no bolso](images/library.pt_BR.webp)

## O Inkbrary está chegando ao Android

A versão para Android está em desenvolvimento e um beta está sendo preparado. Ainda não há data. [Entre na lista de espera](https://inkbrary.app/pt-br/android) para receber um e-mail quando o beta estiver pronto.

## Relate um bug ou peça um recurso

[Abra uma issue](../../issues/new/choose) e informe a versão do Inkbrary, a versão do iOS e o modelo do seu e-reader.

As issues são públicas. Não publique senhas, endereços de servidores nem arquivos pessoais. Se o seu relato precisar disso, use a [página de suporte](https://inkbrary.app/pt-br/support).

## Inkbrary e FileSync

[![Funciona com o FileSync](images/filesync.pt_BR.webp)](https://github.com/abrahamnm/filesync.koplugin)

Eu faço os dois projetos, e eles são independentes:

- [**FileSync**](https://github.com/abrahamnm/filesync.koplugin) é um plugin gratuito e de código aberto para o KOReader (AGPL-3.0). Ele funciona sozinho, em qualquer navegador. Você não precisa do Inkbrary para usá-lo.
- **Inkbrary** é um app de código fechado. Ele pode usar o FileSync para enviar livros ao KOReader e também funciona com o KOReader sem ele.

Relate os bugs do FileSync no [repositório do FileSync](https://github.com/abrahamnm/filesync.koplugin/issues).

## Inkbrary e CrossPoint

[![Funciona com o CrossPoint](images/crosspoint.pt_BR.webp)](https://inkbrary.app/pt-br/crosspoint)

O CrossPoint é um firmware de código aberto para leitores Xteink. O Inkbrary envia para ele seus livros EPUB e telas de descanso pelo Wi-Fi, guarda tudo na sua biblioteca e sincroniza o progresso de leitura com o Pro.

- **Livros EPUB:** Enviados pelo Wi-Fi e guardados na sua biblioteca para enviar de novo quando quiser.
- **Telas de descanso:** Recortadas e ajustadas para a tela do leitor, e enviadas com os seus livros.
- **Progresso de leitura:** Com o Pro, pela sincronização de progresso que já vem no CrossPoint.
- **PDF e quadrinhos:** Não são enviados. O Inkbrary envia só livros EPUB para o CrossPoint.

Para conectar:

1. No leitor, abra File Transfer › Join a Network e escolha o seu Wi-Fi.
2. Mantenha o iPhone no mesmo Wi-Fi. O Inkbrary encontra o leitor pelo nome.
3. Fique nessa tela enquanto os livros são enviados. Sair dela reinicia o leitor.

A sincronização completa foi feita para o X4 e o X3. Outros aparelhos com CrossPoint podem usar o catálogo OPDS do Inkbrary, que ainda não foi testado neles. [Leia o guia completo do CrossPoint](https://inkbrary.app/pt-br/crosspoint).

O Inkbrary não é afiliado ao KOReader, ao CrossPoint nem à Xteink.
