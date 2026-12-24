# Inkbrary 지원

[English](README.md) | [Español](README.es.md) | [Português](README.pt_BR.md) | [中文](README.zh_CN.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

![책 한 권이 휴대폰에서 전자책 리더로 뛰어가고, 책 더미 위에서 주황색 고양이가 지켜본다](images/header.webp)

**Inkbrary는 비공개 소스 앱입니다. 이 저장소에는 소스 코드가 없습니다.**
여기에서 버그를 신고하고, 기능을 제안하고, [변경 기록](CHANGELOG.md)(영어)을 볼 수 있습니다.

Inkbrary는 전자책을 정리하고 Wi-Fi로 전자책 리더에 보내는 iPhone 및 iPad용 앱입니다. 무료이며, 한 번만 결제하는 Pro를 선택해 구입할 수 있습니다. iOS 17 이상이 필요합니다.

- [웹사이트](https://inkbrary.app/ko)
- [App Store](https://apps.apple.com/app/inkbrary/id6809373780)
- [지원하는 전자책 리더](https://inkbrary.app/ko/readers)
- [도움말 및 지원](https://inkbrary.app/ko/support)

![주머니 속 전자책 라이브러리](images/library.ko.webp)

## Inkbrary가 Android로 찾아갑니다

Android 버전은 지금 개발 중이며 베타를 준비하고 있습니다. 일정은 아직 정해지지 않았습니다. [대기자 명단에 등록](https://inkbrary.app/ko/android)하시면 베타가 준비되었을 때 이메일로 알려 드립니다.

## 버그 신고 및 기능 제안

[이슈를 열고](../../issues/new/choose) Inkbrary 버전, iOS 버전, 전자책 리더 모델을 적어 주세요.

이슈는 공개됩니다. 암호, 서버 주소, 개인 파일은 올리지 마세요. 신고에 이런 정보가 필요하면 [지원 페이지](https://inkbrary.app/ko/support)를 이용해 주세요.

## Inkbrary와 FileSync

[![FileSync 지원](images/filesync.ko.webp)](https://github.com/abrahamnm/filesync.koplugin)

두 프로젝트 모두 제가 만들며, 서로 독립적입니다.

- [**FileSync**](https://github.com/abrahamnm/filesync.koplugin)는 무료 오픈 소스 KOReader 플러그인입니다(AGPL-3.0). 어떤 브라우저에서든 단독으로 쓸 수 있으며, Inkbrary가 없어도 됩니다.
- **Inkbrary**는 비공개 소스 앱입니다. FileSync로 KOReader에 책을 보낼 수 있고, FileSync 없이도 KOReader와 함께 쓸 수 있습니다.

FileSync 버그는 [FileSync 저장소](https://github.com/abrahamnm/filesync.koplugin/issues)에 신고해 주세요.

## Inkbrary와 CrossPoint

[![CrossPoint 지원](images/crosspoint.ko.webp)](https://inkbrary.app/ko/crosspoint)

CrossPoint는 Xteink 리더용 오픈 소스 펌웨어입니다. Inkbrary는 EPUB 책과 잠자기 화면을 Wi-Fi로 보내고, 라이브러리에 그대로 보관하며, Pro에서는 읽기 진행률도 동기화해요.

- **EPUB 책:** Wi-Fi로 보내고, 라이브러리에 보관해 언제든 다시 보낼 수 있습니다.
- **잠자기 화면:** 리더 화면에 맞게 자르고 톤을 조정해 책과 함께 보냅니다.
- **읽기 진행률:** Pro에서, CrossPoint에 내장된 진행률 동기화로.
- **PDF와 만화:** 보내지 않습니다. Inkbrary는 CrossPoint에 EPUB 책만 보내요.

연결하는 방법:

1. 리더에서 File Transfer › Join a Network를 열고 Wi-Fi를 선택하세요.
2. iPhone을 같은 Wi-Fi에 두세요. Inkbrary가 이름으로 리더를 찾아냅니다.
3. 책을 보내는 동안 그 화면에 머물러 주세요. 화면을 벗어나면 리더가 다시 시작됩니다.

전체 동기화는 X4와 X3에 맞춰 만들었습니다. CrossPoint를 사용하는 다른 기기에서는 Inkbrary의 OPDS 카탈로그를 쓸 수 있지만, 아직 테스트하지 않았습니다. [CrossPoint 전체 가이드 읽기](https://inkbrary.app/ko/crosspoint).

Inkbrary는 KOReader, CrossPoint, Xteink와 제휴 관계가 없습니다.
