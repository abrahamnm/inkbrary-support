# Inkbrary-Support

[English](README.md) | [Español](README.es.md) | [Português](README.pt_BR.md) | [中文](README.zh_CN.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

![Ein Buch springt von einem Telefon zu einem E-Reader, während eine orangefarbene Katze von einem Bücherstapel aus zusieht](images/header.webp)

**Inkbrary ist eine Closed-Source-App. Der Quellcode befindet sich nicht in diesem Repository.**
Hier können Sie Fehler melden, Funktionen vorschlagen und das [Änderungsprotokoll](CHANGELOG.md) lesen (auf Englisch).

Inkbrary ist eine App für iPhone und iPad, die Ihre E-Books verwaltet und per WLAN an Ihren E-Reader sendet. Sie ist kostenlos, mit einem optionalen Einmalkauf für Pro, und benötigt iOS 17 oder neuer.

- [Website](https://inkbrary.app/de)
- [App Store](https://apps.apple.com/app/inkbrary/id6809373780)
- [Unterstützte E-Reader](https://inkbrary.app/de/readers)
- [Hilfe und Support](https://inkbrary.app/de/support)

![Ihre E-Book-Bibliothek für unterwegs](images/library.de.webp)

## Inkbrary kommt auf Android

Die Android-Version ist in Entwicklung und eine Beta wird vorbereitet. Einen Termin gibt es noch nicht. [Tragen Sie sich in die Warteliste ein](https://inkbrary.app/de/android), und Sie erhalten eine E-Mail, sobald die Beta bereit ist.

## Fehler melden oder Funktion vorschlagen

[Öffnen Sie ein Issue](../../issues/new/choose) und nennen Sie Ihre Inkbrary-Version, Ihre iOS-Version und Ihr E-Reader-Modell.

Issues sind öffentlich. Bitte veröffentlichen Sie keine Passwörter, Serveradressen oder persönlichen Dateien. Falls Ihre Meldung solche Angaben braucht, nutzen Sie die [Support-Seite](https://inkbrary.app/de/support).

## Inkbrary und FileSync

[![Funktioniert mit FileSync](images/filesync.de.webp)](https://github.com/abrahamnm/filesync.koplugin)

Beide Projekte stammen von mir, und sie sind voneinander unabhängig:

- [**FileSync**](https://github.com/abrahamnm/filesync.koplugin) ist ein kostenloses Open-Source-Plugin für KOReader (AGPL-3.0). Es funktioniert eigenständig in jedem Browser. Sie brauchen Inkbrary dafür nicht.
- **Inkbrary** ist eine Closed-Source-App. Sie kann Bücher über FileSync an KOReader senden und funktioniert auch ohne FileSync mit KOReader.

Fehler in FileSync melden Sie bitte im [FileSync-Repository](https://github.com/abrahamnm/filesync.koplugin/issues).

## Inkbrary und CrossPoint

[![Funktioniert mit CrossPoint](images/crosspoint.de.webp)](https://inkbrary.app/de/crosspoint)

CrossPoint ist eine Open-Source-Firmware für Xteink-Reader. Inkbrary sendet ihr Ihre EPUB-Bücher und Ruhebildschirme per WLAN, behält sie in Ihrer Bibliothek und synchronisiert mit Pro den Lesefortschritt.

- **EPUB-Bücher:** Per WLAN gesendet und in Ihrer Bibliothek behalten, um sie jederzeit erneut zu senden.
- **Ruhebildschirme:** Für den Bildschirm des Readers zugeschnitten und abgestimmt, mit Ihren Büchern gesendet.
- **Lesefortschritt:** Mit Pro, über die in CrossPoint eingebaute Fortschritts-Synchronisierung.
- **PDF und Comics:** Werden nicht gesendet. Inkbrary sendet CrossPoint nur EPUB-Bücher.

So verbinden Sie den Reader:

1. Öffnen Sie auf dem Reader File Transfer › Join a Network und wählen Sie Ihr WLAN.
2. Lassen Sie Ihr iPhone im selben WLAN. Inkbrary findet den Reader an seinem Namen.
3. Bleiben Sie auf diesem Bildschirm, während Bücher gesendet werden. Wenn Sie ihn verlassen, startet der Reader neu.

Die vollständige Synchronisierung ist für den X4 und den X3 gemacht. Andere Geräte mit CrossPoint können den OPDS-Katalog von Inkbrary nutzen. Er wurde dort noch nicht getestet. [Zur vollständigen CrossPoint-Anleitung](https://inkbrary.app/de/crosspoint).

Inkbrary steht in keiner Verbindung zu KOReader, CrossPoint oder Xteink.
