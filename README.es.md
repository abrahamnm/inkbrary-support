# Soporte de Inkbrary

[English](README.md) | [Español](README.es.md) | [Português](README.pt_BR.md) | [中文](README.zh_CN.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

![Un libro salta de un teléfono a un lector mientras un gato naranja mira desde una pila de libros](images/header.webp)

**Inkbrary es una app de código cerrado. Su código fuente no está en este repositorio.**
Aquí puedes reportar errores, pedir funciones y leer el [registro de cambios](CHANGELOG.md) (en inglés).

Inkbrary es una app para iPhone y iPad que organiza tus libros electrónicos y los envía a tu lector por Wi-Fi. Es gratis, con una compra única opcional de Pro, y requiere iOS 17 o posterior.

- [Sitio web](https://inkbrary.app/es)
- [App Store](https://apps.apple.com/app/inkbrary/id6809373780)
- [Lectores compatibles](https://inkbrary.app/es/readers)
- [Ayuda y soporte](https://inkbrary.app/es/support)

![Tu biblioteca de ebooks, en el bolsillo](images/library.es.webp)

## Inkbrary llega a Android

La versión para Android está en desarrollo y se está preparando una beta. Todavía no hay fecha. [Únete a la lista de espera](https://inkbrary.app/es/android) y recibirás un correo cuando la beta esté lista.

## Reporta un error o pide una función

[Abre un issue](../../issues/new/choose) e incluye tu versión de Inkbrary, tu versión de iOS y el modelo de tu lector.

Los issues son públicos. No publiques contraseñas, direcciones de servidores ni archivos personales. Si tu reporte los necesita, usa la [página de soporte](https://inkbrary.app/es/support).

## Inkbrary y FileSync

[![Funciona con FileSync](images/filesync.es.webp)](https://github.com/abrahamnm/filesync.koplugin)

Yo hago los dos proyectos, y son independientes:

- [**FileSync**](https://github.com/abrahamnm/filesync.koplugin) es un plugin gratuito y de código abierto para KOReader (AGPL-3.0). Funciona por su cuenta desde cualquier navegador. No necesitas Inkbrary para usarlo.
- **Inkbrary** es una app de código cerrado. Puede usar FileSync para enviar libros a KOReader, y también funciona con KOReader sin él.

Reporta los errores de FileSync en el [repositorio de FileSync](https://github.com/abrahamnm/filesync.koplugin/issues).

## Inkbrary y CrossPoint

[![Funciona con CrossPoint](images/crosspoint.es.webp)](https://inkbrary.app/es/crosspoint)

CrossPoint es un firmware de código abierto para lectores Xteink. Inkbrary le envía tus libros EPUB y pantallas de reposo por Wi-Fi, los guarda en tu biblioteca y sincroniza el progreso de lectura con Pro.

- **Libros EPUB:** Se envían por Wi-Fi y se quedan en tu biblioteca para volver a enviarlos cuando quieras.
- **Pantallas de reposo:** Recortadas y ajustadas a la pantalla del lector, y enviadas con tus libros.
- **Progreso de lectura:** Con Pro, mediante la sincronización del progreso que trae CrossPoint.
- **PDF y cómics:** No se envían. Inkbrary solo envía libros EPUB a CrossPoint.

Para conectarlo:

1. En el lector, abre File Transfer › Join a Network y elige tu Wi-Fi.
2. Deja el iPhone en la misma red Wi-Fi. Inkbrary encuentra el lector por su nombre.
3. Quédate en esa pantalla mientras se envían los libros. Si sales, el lector se reinicia.

La sincronización completa está hecha para el X4 y el X3. Otros dispositivos con CrossPoint pueden usar el catálogo OPDS de Inkbrary, que aún no se ha probado en ellos. [Lee la guía completa de CrossPoint](https://inkbrary.app/es/crosspoint).

Inkbrary no está afiliada a KOReader, CrossPoint ni Xteink.
