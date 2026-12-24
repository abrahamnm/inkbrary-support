# Inkbrary support

[English](README.md) | [Español](README.es.md) | [Português](README.pt_BR.md) | [中文](README.zh_CN.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

![A book hops from a phone to an e-reader while an orange cat watches from a stack of books](images/header.webp)

**Inkbrary is a closed-source app. Its source code is not in this repository.**
This is where you can report bugs, request features and read the [changelog](CHANGELOG.md).

Inkbrary is an iPhone and iPad app for organizing your ebooks and sending them to your e-reader over Wi-Fi. It is free, with an optional one-time Pro purchase, and requires iOS 17 or later.

- [Website](https://inkbrary.app/en)
- [App Store](https://apps.apple.com/app/inkbrary/id6809373780)
- [Supported e-readers](https://inkbrary.app/en/readers)
- [Help and support](https://inkbrary.app/en/support)

![Your ebook library, in your pocket](images/library.webp)

## Inkbrary is coming to Android

The Android version is in development and a beta is being prepared. There is no date yet. [Join the waitlist](https://inkbrary.app/en/android) to get an email when the beta is ready.

## Report a bug or request a feature

[Open an issue](../../issues/new/choose) and include your Inkbrary version, iOS version and e-reader model.

Issues are public. Please don't post passwords, server addresses or personal files. If your report needs any of those, use the [support page](https://inkbrary.app/en/support) instead.

## Inkbrary and FileSync

[![Works with FileSync](images/filesync.webp)](https://github.com/abrahamnm/filesync.koplugin)

I make both projects, and they are separate:

- [**FileSync**](https://github.com/abrahamnm/filesync.koplugin) is a free, open-source KOReader plugin (AGPL-3.0). It works on its own from any browser. You don't need Inkbrary to use it.
- **Inkbrary** is a closed-source app. It can use FileSync to send books to KOReader, and it also works with KOReader without it.

Please report FileSync bugs in the [FileSync repository](https://github.com/abrahamnm/filesync.koplugin/issues).

## Inkbrary and CrossPoint

[![Works with CrossPoint](images/crosspoint.webp)](https://inkbrary.app/en/crosspoint)

CrossPoint is open-source firmware for Xteink readers. Inkbrary sends it your EPUB books and sleep screens over Wi-Fi, keeps them in your library, and syncs reading progress with Pro.

- **EPUB books:** Sent over Wi-Fi, and kept in your library to send again at any time.
- **Sleep screens:** Cropped and toned for the reader's screen, and sent with your books.
- **Reading progress:** With Pro, through the progress sync built into CrossPoint.
- **PDF and comics:** Not sent. Inkbrary sends CrossPoint EPUB books only.

To connect:

1. On the reader, open File Transfer › Join a Network and pick your Wi-Fi.
2. Keep your iPhone on the same Wi-Fi. Inkbrary finds the reader by its name.
3. Stay on that screen while books are sent. Leaving it restarts the reader.

Full sync is made for the X4 and X3. Other devices with CrossPoint can use Inkbrary's OPDS catalog, which has not been tested on them yet. [Read the full CrossPoint guide](https://inkbrary.app/en/crosspoint).

Inkbrary is not affiliated with KOReader, CrossPoint or Xteink.
