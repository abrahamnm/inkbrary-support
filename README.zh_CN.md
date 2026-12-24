# Inkbrary 支持

[English](README.md) | [Español](README.es.md) | [Português](README.pt_BR.md) | [中文](README.zh_CN.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

![一本书从手机跳到电子阅读器，一只橘猫坐在书堆上看着](images/header.webp)

**Inkbrary 是闭源应用，本仓库不包含它的源代码。**
你可以在这里报告问题、提出功能建议，并查看[更新日志](CHANGELOG.md)（英文）。

Inkbrary 是一款 iPhone 和 iPad 应用，用来整理你的电子书，并通过 Wi-Fi 把书发送到电子阅读器。应用免费，另有可选的一次性 Pro 购买，需要 iOS 17 或更高版本。

- [网站](https://inkbrary.app/zh-hans)
- [App Store](https://apps.apple.com/app/inkbrary/id6809373780)
- [支持的电子阅读器](https://inkbrary.app/zh-hans/readers)
- [帮助与支持](https://inkbrary.app/zh-hans/support)

![把电子书库装进口袋](images/library.zh_CN.webp)

## Inkbrary 正在开发 Android 版

Android 版正在开发中，测试版也在准备，目前还没有确定日期。[加入候补名单](https://inkbrary.app/zh-hans/android)，测试版准备好时你会收到邮件通知。

## 报告问题或提出功能建议

[新建 issue](../../issues/new/choose)，并写明 Inkbrary 版本、iOS 版本和阅读器型号。

Issue 是公开的，请不要发布密码、服务器地址或个人文件。如果报告需要这些信息，请改用[支持页面](https://inkbrary.app/zh-hans/support)。

## Inkbrary 与 FileSync

[![支持 FileSync](images/filesync.zh_CN.webp)](https://github.com/abrahamnm/filesync.koplugin)

这两个项目都由我开发，彼此独立：

- [**FileSync**](https://github.com/abrahamnm/filesync.koplugin) 是免费开源的 KOReader 插件（AGPL-3.0）。它可以在任何浏览器中单独使用，不需要 Inkbrary。
- **Inkbrary** 是闭源应用。它可以借助 FileSync 把书发送到 KOReader，没有 FileSync 也能与 KOReader 配合使用。

FileSync 的问题请在 [FileSync 仓库](https://github.com/abrahamnm/filesync.koplugin/issues)中报告。

## Inkbrary 与 CrossPoint

[![支持 CrossPoint](images/crosspoint.zh_CN.webp)](https://inkbrary.app/zh-hans/crosspoint)

CrossPoint 是 Xteink 阅读器的开源固件。Inkbrary 通过 Wi-Fi 把你的 EPUB 书籍和休眠屏幕传给它，书留在你的书库里，Pro 还能同步阅读进度。

- **EPUB 书籍**：通过 Wi-Fi 传送，并保留在你的书库中，随时可以再传。
- **休眠屏幕**：按阅读器屏幕裁剪并调整色调，随书一起传送。
- **阅读进度**：Pro 功能，通过 CrossPoint 内置的进度同步。
- **PDF 和漫画**：不传送。Inkbrary 只向 CrossPoint 传送 EPUB 书籍。

连接方法：

1. 在阅读器上打开 File Transfer › Join a Network，并选择你的 Wi-Fi。
2. 让 iPhone 连接同一个 Wi-Fi。Inkbrary 会按名称找到这台阅读器。
3. 传书期间请停留在这个界面。离开会让阅读器重新启动。

完整同步专为 X4 和 X3 打造。其他运行 CrossPoint 的设备可以使用 Inkbrary 的 OPDS 书目，但尚未在这些设备上测试过。[阅读完整的 CrossPoint 指南](https://inkbrary.app/zh-hans/crosspoint)。

Inkbrary 与 KOReader、CrossPoint 和 Xteink 没有关联。
