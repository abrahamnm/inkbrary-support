# Assistance Inkbrary

[English](README.md) | [Español](README.es.md) | [Português](README.pt_BR.md) | [中文](README.zh_CN.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

![Un livre saute d’un téléphone à une liseuse sous le regard d’un chat orange assis sur une pile de livres](images/header.webp)

**Inkbrary est une app propriétaire (closed source). Son code source ne se trouve pas dans ce dépôt.**
Ici, vous pouvez signaler des bugs, demander des fonctionnalités et lire le [journal des modifications](CHANGELOG.md) (en anglais).

Inkbrary est une app pour iPhone et iPad qui organise vos livres numériques et les envoie sur votre liseuse en Wi-Fi. Elle est gratuite, avec un achat unique facultatif pour Pro, et nécessite iOS 17 ou version ultérieure.

- [Site web](https://inkbrary.app/fr)
- [App Store](https://apps.apple.com/app/inkbrary/id6809373780)
- [Liseuses compatibles](https://inkbrary.app/fr/readers)
- [Aide et assistance](https://inkbrary.app/fr/support)

![Vos livres numériques, dans la poche](images/library.fr.webp)

## Inkbrary arrive sur Android

La version Android est en cours de développement et une bêta se prépare. Il n’y a pas encore de date. [Rejoignez la liste d’attente](https://inkbrary.app/fr/android) pour recevoir un e-mail quand la bêta sera prête.

## Signaler un bug ou demander une fonctionnalité

[Ouvrez une issue](../../issues/new/choose) en indiquant votre version d’Inkbrary, votre version d’iOS et le modèle de votre liseuse.

Les issues sont publiques. Ne publiez pas de mots de passe, d’adresses de serveur ni de fichiers personnels. Si votre signalement en a besoin, passez par la [page d’assistance](https://inkbrary.app/fr/support).

## Inkbrary et FileSync

[![Compatible avec FileSync](images/filesync.fr.webp)](https://github.com/abrahamnm/filesync.koplugin)

Je développe les deux projets, et ils sont indépendants :

- [**FileSync**](https://github.com/abrahamnm/filesync.koplugin) est un plugin KOReader gratuit et open source (AGPL-3.0). Il fonctionne seul, depuis n’importe quel navigateur. Vous n’avez pas besoin d’Inkbrary pour l’utiliser.
- **Inkbrary** est une app propriétaire. Elle peut utiliser FileSync pour envoyer des livres à KOReader, et fonctionne aussi avec KOReader sans lui.

Signalez les bugs de FileSync dans le [dépôt de FileSync](https://github.com/abrahamnm/filesync.koplugin/issues).

## Inkbrary et CrossPoint

[![Compatible avec CrossPoint](images/crosspoint.fr.webp)](https://inkbrary.app/fr/crosspoint)

CrossPoint est un firmware open source pour les liseuses Xteink. Inkbrary lui envoie vos livres EPUB et écrans de veille en Wi-Fi, les garde dans votre bibliothèque et synchronise la progression de lecture avec Pro.

- **Livres EPUB :** Envoyés en Wi-Fi, et gardés dans votre bibliothèque pour les renvoyer à tout moment.
- **Écrans de veille :** Recadrés et ajustés à l’écran de la liseuse, puis envoyés avec vos livres.
- **Progression de lecture :** Avec Pro, via la synchronisation de la progression intégrée à CrossPoint.
- **PDF et BD :** Non envoyés. Inkbrary n’envoie que des livres EPUB à CrossPoint.

Pour se connecter :

1. Sur la liseuse, ouvrez File Transfer › Join a Network et choisissez votre Wi-Fi.
2. Gardez votre iPhone sur le même Wi-Fi. Inkbrary trouve la liseuse par son nom.
3. Restez sur cet écran pendant l’envoi des livres. Le quitter redémarre la liseuse.

La synchronisation complète est conçue pour la X4 et la X3. Les autres appareils sous CrossPoint peuvent utiliser le catalogue OPDS d’Inkbrary, qui n’a pas encore été testé sur eux. [Lire le guide CrossPoint complet](https://inkbrary.app/fr/crosspoint).

Inkbrary n’est affiliée ni à KOReader, ni à CrossPoint, ni à Xteink.
