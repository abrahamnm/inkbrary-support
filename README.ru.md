# Поддержка Inkbrary

[English](README.md) | [Español](README.es.md) | [Português](README.pt_BR.md) | [中文](README.zh_CN.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

![Книга перепрыгивает с телефона на ридер, а рыжий кот смотрит на неё со стопки книг](images/header.webp)

**Inkbrary — приложение с закрытым исходным кодом. В этом репозитории его кода нет.**
Здесь можно сообщить об ошибке, предложить функцию и прочитать [список изменений](CHANGELOG.md) (на английском).

Inkbrary — приложение для iPhone и iPad, которое хранит ваши электронные книги в порядке и отправляет их на ридер по Wi-Fi. Оно бесплатное, с необязательной разовой покупкой Pro, и требует iOS 17 или новее.

- [Сайт](https://inkbrary.app/ru)
- [App Store](https://apps.apple.com/app/inkbrary/id6809373780)
- [Поддерживаемые ридеры](https://inkbrary.app/ru/readers)
- [Помощь и поддержка](https://inkbrary.app/ru/support)

![Все ваши книги — в кармане](images/library.ru.webp)

## Inkbrary появится на Android

Версия для Android в разработке, готовится бета-версия. Сроков пока нет. [Встаньте в лист ожидания](https://inkbrary.app/ru/android), и вам придёт письмо, когда бета-версия будет готова.

## Сообщить об ошибке или предложить функцию

[Создайте issue](../../issues/new/choose) и укажите версию Inkbrary, версию iOS и модель ридера.

Issues видны всем. Не публикуйте пароли, адреса серверов и личные файлы. Если без них не обойтись, напишите через [страницу поддержки](https://inkbrary.app/ru/support).

## Inkbrary и FileSync

[![Работает с FileSync](images/filesync.ru.webp)](https://github.com/abrahamnm/filesync.koplugin)

Оба проекта делаю я, и они независимы друг от друга:

- [**FileSync**](https://github.com/abrahamnm/filesync.koplugin) — бесплатный плагин для KOReader с открытым исходным кодом (AGPL-3.0). Он работает сам по себе в любом браузере, и Inkbrary для него не нужен.
- **Inkbrary** — приложение с закрытым исходным кодом. Оно может отправлять книги в KOReader через FileSync, но работает с KOReader и без него.

Об ошибках FileSync сообщайте в [репозитории FileSync](https://github.com/abrahamnm/filesync.koplugin/issues).

## Inkbrary и CrossPoint

[![Работает с CrossPoint](images/crosspoint.ru.webp)](https://inkbrary.app/ru/crosspoint)

CrossPoint — прошивка с открытым исходным кодом для ридеров Xteink. Inkbrary отправляет на неё ваши книги EPUB и экраны сна по Wi-Fi, хранит их в вашей библиотеке и синхронизирует прогресс чтения с Pro.

- **Книги EPUB:** Отправляются по Wi-Fi и хранятся в библиотеке, чтобы их можно было отправить снова в любой момент.
- **Экраны сна:** Обрезаются и переводятся в оттенки под экран ридера и отправляются вместе с книгами.
- **Прогресс чтения:** С Pro, через синхронизацию прогресса, встроенную в CrossPoint.
- **PDF и комиксы:** Не отправляются. На CrossPoint Inkbrary отправляет только книги EPUB.

Как подключить:

1. На ридере откройте File Transfer › Join a Network и выберите вашу сеть Wi-Fi.
2. Держите iPhone в той же сети Wi-Fi. Inkbrary найдёт ридер по имени.
3. Оставайтесь на этом экране, пока отправляются книги. Если уйти с него, ридер перезагрузится.

Полная синхронизация рассчитана на X4 и X3. Другие устройства с CrossPoint могут использовать каталог OPDS Inkbrary, но на них он пока не проверялся. [Полная инструкция по CrossPoint](https://inkbrary.app/ru/crosspoint).

Inkbrary не связано с KOReader, CrossPoint и Xteink.
