# Inkbraryサポート

[English](README.md) | [Español](README.es.md) | [Português](README.pt_BR.md) | [中文](README.zh_CN.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

![スマートフォンから電子書籍リーダーへ本が飛び移り、本の山の上でオレンジ色の猫が見守っている](images/header.webp)

**Inkbraryはクローズドソースのアプリです。このリポジトリにソースコードは含まれていません。**
ここでは、不具合の報告、機能のリクエスト、[変更履歴](CHANGELOG.md)（英語）の確認ができます。

Inkbraryは、電子書籍を整理し、Wi-Fiで電子書籍リーダーに送るiPhone・iPad用アプリです。無料で使え、任意の買い切りPro版があります。iOS 17以降が必要です。

- [ウェブサイト](https://inkbrary.app/ja)
- [App Store](https://apps.apple.com/app/inkbrary/id6809373780)
- [対応リーダー](https://inkbrary.app/ja/readers)
- [ヘルプとサポート](https://inkbrary.app/ja/support)

![電子書籍を、ポケットに](images/library.ja.webp)

## InkbraryはAndroidにも登場します

Android版は現在開発中で、ベータ版の準備を進めています。時期はまだ未定です。[ウェイトリストに登録](https://inkbrary.app/ja/android)すると、ベータ版の準備ができたときにメールでお知らせします。

## 不具合の報告・機能のリクエスト

[issueを作成](../../issues/new/choose)し、Inkbraryのバージョン、iOSのバージョン、リーダーの機種を書いてください。

issueは公開されます。パスワード、サーバのアドレス、個人的なファイルは投稿しないでください。報告に必要な場合は、[サポートページ](https://inkbrary.app/ja/support)をご利用ください。

## InkbraryとFileSync

[![FileSyncに対応](images/filesync.ja.webp)](https://github.com/abrahamnm/filesync.koplugin)

どちらも私が開発していますが、それぞれ独立したプロジェクトです。

- [**FileSync**](https://github.com/abrahamnm/filesync.koplugin)は、無料のオープンソースのKOReaderプラグインです（AGPL-3.0）。どのブラウザからも単体で使え、Inkbraryは必要ありません。
- **Inkbrary**は、クローズドソースのアプリです。FileSyncを使ってKOReaderに本を送れます。FileSyncがなくてもKOReaderと連携できます。

FileSyncの不具合は、[FileSyncのリポジトリ](https://github.com/abrahamnm/filesync.koplugin/issues)に報告してください。

## InkbraryとCrossPoint

[![CrossPointに対応](images/crosspoint.ja.webp)](https://inkbrary.app/ja/crosspoint)

CrossPointはXteinkリーダー向けのオープンソースのファームウェアです。InkbraryはEPUBの本とスリープ画面をWi-Fiで送り、ライブラリに保管し、Proなら読書の進捗も同期します。

- **EPUBの本**：Wi-Fiで送信。ライブラリに残るので、いつでも送り直せます。
- **スリープ画面**：リーダーの画面に合わせてトリミングと階調調整をし、本と一緒に送ります。
- **読書の進捗**：Proで、CrossPoint内蔵の進捗同期を使います。
- **PDFとコミック**：送信しません。CrossPointにはEPUBの本だけを送ります。

つなぎ方：

1. リーダーで File Transfer › Join a Network を開き、Wi-Fiを選びます。
2. iPhoneを同じWi-Fiにつないだままにします。Inkbraryがリーダーを名前で見つけます。
3. 本の送信中はその画面のままにしてください。画面を離れるとリーダーが再起動します。

完全な同期はX4とX3向けです。CrossPointが動くほかの端末ではInkbraryのOPDSカタログを使えますが、まだ動作確認していません。[CrossPointの詳しいガイドを読む](https://inkbrary.app/ja/crosspoint)。

InkbraryはKOReader、CrossPoint、Xteinkとは提携していません。
