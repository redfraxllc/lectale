<h1 align="center"><img src="assets/lectale.png" width="44" alt="Lectale"> Lectale</h1>

<p align="center" dir="ltr"><strong>Offline ebook reader for Android and Windows</strong><br>
EPUB, FB2, PDF, DjVu, comics and audiobooks in one app. Read and listen offline, without ads.</p>

<p align="center" dir="ltr"><strong><a href="https://lectale.com/download/">Download</a></strong> · <a href="https://lectale.com/">lectale.com</a> · <a href="https://lectale.com/#pricing">Pricing</a> · <a href="https://lectale.com/support/">Support</a> · <a href="https://lectale.com/privacy/">Privacy Policy</a></p>

<p align="center" dir="ltr">
  <strong>English</strong> ·
  <a href="guides/ar.md" lang="ar">العربية</a> ·
  <a href="guides/bg.md" lang="bg">Български</a> ·
  <a href="guides/bn.md" lang="bn">বাংলা</a> ·
  <a href="guides/cs.md" lang="cs">Čeština</a> ·
  <a href="guides/de.md" lang="de">Deutsch</a> ·
  <a href="guides/el.md" lang="el">Ελληνικά</a> ·
  <a href="guides/es.md" lang="es">Español</a> ·
  <a href="guides/fr.md" lang="fr">Français</a> ·
  <a href="guides/hi.md" lang="hi">हिन्दी</a> ·
  <a href="guides/id.md" lang="id">Bahasa&nbsp;Indonesia</a> ·
  <a href="guides/it.md" lang="it">Italiano</a> ·
  <a href="guides/ja.md" lang="ja">日本語</a> ·
  <a href="guides/ko.md" lang="ko">한국어</a> ·
  <a href="guides/nl.md" lang="nl">Nederlands</a> ·
  <a href="guides/pl.md" lang="pl">Polski</a> ·
  <a href="guides/pt.md" lang="pt-PT">Português&nbsp;(Portugal)</a> ·
  <a href="guides/pt-br.md" lang="pt-BR">Português&nbsp;(Brasil)</a> ·
  <a href="guides/ro.md" lang="ro">Română</a> ·
  <a href="README.ru.md" lang="ru">Русский</a> ·
  <a href="guides/sv.md" lang="sv">Svenska</a> ·
  <a href="guides/th.md" lang="th">ไทย</a> ·
  <a href="guides/tr.md" lang="tr">Türkçe</a> ·
  <a href="guides/uk.md" lang="uk">Українська</a> ·
  <a href="guides/vi.md" lang="vi">Tiếng&nbsp;Việt</a> ·
  <a href="guides/zh-cn.md" lang="zh-Hans">简体中文</a> ·
  <a href="guides/zh-tw.md" lang="zh-Hant">繁體中文</a>
</p>

<p align="center" dir="ltr">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/library-dark.webp">
    <img src="assets/library.webp" width="73%" alt="The Lectale library · Windows">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/reader-dark.webp">
    <img src="assets/reader.webp" width="21%" alt="Reading a highlighted passage in Moby-Dick on Android">
  </picture>
</p>

## Getting started

- **[Android](https://lectale.com/support/#import-android)** — In the library, tap **Import** to pick one or more files, or **Import folder** to add everything in a folder. From any file manager you can also use **Open with** → Lectale, or send a file with **Share**.
- **[Windows](https://lectale.com/support/#import-windows)** — Drag files onto the Lectale window, or use **Import** in the library.

If your file manager treats `FB2.zip` as an archive, save the file and import it directly from Lectale. Leave it zipped.

**[Language](https://lectale.com/support/#languages)** · The interface is available in English and Russian, with more languages on the way. Your books can be in any language.

## Importing & formats

| [Formats](https://lectale.com/support/#formats) | [Features](https://lectale.com/#features) |
| --- | --- |
| EPUB, FB2, FB2.zip, MOBI, AZW3 | Comfort presets, size, themes and spacing, all one tap away from the page. |
| DOCX, DOC, ODT, RTF, TXT, HTML, Markdown | Find a phrase across your library as you type, even offline. |
| PDF, DjVu, CHM | Fixed pages stay crisp, with search, bookmarks and a page slider. |
| CBZ, CBR | Full-page art edge to edge, with a quiet toolbar. |
| M4B, MP3, M4A, Opus, OGG, FLAC, AAC | [Audiobooks & read-aloud](https://lectale.com/support/#audio) · Chapters, speed, sleep timer, and lock-screen and headset controls. |

Keep the original PDF or DjVu page for charts and tables. For a two-column article, try **[Magic Reflow](https://lectale.com/#reflow)** in Pro. If you can’t select any text on a scan, run on-device [OCR](https://lectale.com/support/#scans) first.

<details>
<summary>Compare the original PDF with the reflowed text</summary>

<p align="center" dir="ltr">
  <img src="assets/original.webp" width="32%" alt="The original two-column PDF page in Lectale">
  <img src="assets/reflow.webp" width="32%" alt="The same paper after Magic Reflow in Lectale">
</p>

</details>

[How do I move my library to a new phone or PC?](https://lectale.com/support/#move) · [DRM](https://lectale.com/support/#drm)

## Choose your platform

**[Windows 10/11 · x64](https://lectale.com/download/#windows)** · **[Android 7+](https://lectale.com/download/#android)** · [GitHub Releases](https://github.com/redfraxllc/lectale/releases)

Check the download page for Windows installers and Android availability. The “Source code” archives on GitHub contain only the public guides and their assets.

<details>
<summary>Verify your download · SHA-256</summary>

Download the APK and `SHA256SUMS` from the same release. In the download folder, run this PowerShell command. Install only if the hash matches the `Lectale.apk` entry.

```powershell
Get-FileHash .\Lectale.apk -Algorithm SHA256
```

[Windows · Linux · macOS (EN)](OBTAINIUM.md#check-the-downloaded-apk)

</details>

### Obtainium

1. Once a stable release includes `Lectale.apk`, add the following GitHub source in [Obtainium](https://github.com/ImranR98/Obtainium) and turn off pre-releases.<br>
   `https://github.com/redfraxllc/lectale`
2. Set the APK filename filter as shown below. Refresh the list and install the update over the existing app.<br>
   `^Lectale\.apk$`

**Android applicationId** · `com.lectale.ebooks.reader`

Google Play signing compatibility is unverified. If Android reports a signature conflict, keep the app installed and use the original channel. Back up your library before switching.

## How can we help?

[Report a bug](https://github.com/redfraxllc/lectale/issues/new?template=bug.yml&title=%5BBug%5D%20%5Ben%5D%20) · [Suggest a feature](https://github.com/redfraxllc/lectale/issues/new?template=feature.yml&title=%5BFeature%5D%20%5Ben%5D%20) · [Correct a translation](https://github.com/redfraxllc/lectale/issues/new?template=translation.yml&title=%5BTranslation%5D%20%5Ben%5D%20&language=English)

Write in your own language. Include your device, Lectale version, file format and steps to reproduce the problem. Issues are public. Keep books, notes and payment details private.

[See known issues or follow a fix](https://github.com/redfraxllc/lectale/issues) · [Email support](https://lectale.com/support/#contact) · [Security issue](https://lectale.com/support/#security)
