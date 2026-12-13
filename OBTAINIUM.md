# Track Lectale with Obtainium

<!-- guides -->
<p align="center" dir="ltr">
  <a href="README.md#obtainium" lang="en">English</a> ·
  <a href="guides/ar.md#obtainium" lang="ar">العربية</a> ·
  <a href="guides/bg.md#obtainium" lang="bg">Български</a> ·
  <a href="guides/bn.md#obtainium" lang="bn">বাংলা</a> ·
  <a href="guides/cs.md#obtainium" lang="cs">Čeština</a> ·
  <a href="guides/de.md#obtainium" lang="de">Deutsch</a> ·
  <a href="guides/el.md#obtainium" lang="el">Ελληνικά</a> ·
  <a href="guides/es.md#obtainium" lang="es">Español</a> ·
  <a href="guides/fr.md#obtainium" lang="fr">Français</a> ·
  <a href="guides/hi.md#obtainium" lang="hi">हिन्दी</a> ·
  <a href="guides/id.md#obtainium" lang="id">Bahasa&nbsp;Indonesia</a> ·
  <a href="guides/it.md#obtainium" lang="it">Italiano</a> ·
  <a href="guides/ja.md#obtainium" lang="ja">日本語</a> ·
  <a href="guides/ko.md#obtainium" lang="ko">한국어</a> ·
  <a href="guides/nl.md#obtainium" lang="nl">Nederlands</a> ·
  <a href="guides/pl.md#obtainium" lang="pl">Polski</a> ·
  <a href="guides/pt.md#obtainium" lang="pt-PT">Português&nbsp;(Portugal)</a> ·
  <a href="guides/pt-br.md#obtainium" lang="pt-BR">Português&nbsp;(Brasil)</a> ·
  <a href="guides/ro.md#obtainium" lang="ro">Română</a> ·
  <a href="README.ru.md#obtainium" lang="ru">Русский</a> ·
  <a href="guides/sv.md#obtainium" lang="sv">Svenska</a> ·
  <a href="guides/th.md#obtainium" lang="th">ไทย</a> ·
  <a href="guides/tr.md#obtainium" lang="tr">Türkçe</a> ·
  <a href="guides/uk.md#obtainium" lang="uk">Українська</a> ·
  <a href="guides/vi.md#obtainium" lang="vi">Tiếng&nbsp;Việt</a> ·
  <a href="guides/zh-cn.md#obtainium" lang="zh-Hans">简体中文</a> ·
  <a href="guides/zh-tw.md#obtainium" lang="zh-Hant">繁體中文</a>
</p>
<!-- /guides -->

This method is available once a stable [GitHub release](https://github.com/redfraxllc/lectale/releases) contains `Lectale.apk`. Check [current availability](https://lectale.com/download/) first.

1. Open [Obtainium](https://github.com/ImranR98/Obtainium) on Android and choose **Add app**.
2. Enter `https://github.com/redfraxllc/lectale` as the source. Select GitHub and leave pre-releases disabled.
3. If you use an APK filename filter, set it to `^Lectale\.apk$`. Each stable tag has the form `v1.2.3`. Select **Add**, then install the APK when offered.
4. For the next release, refresh the app list, select Lectale and approve the update. Check your library and last reading position.

The direct application ID is `com.lectale.ebooks.reader`. A build called `com.lectale.app` is a different app. Google Play signing compatibility has not been verified. Stay on your original channel if Android reports a signing conflict. Uninstalling can erase local data. [Back up your library](https://lectale.com/support/#move) before changing channels.

## Check the downloaded APK

Get `SHA256SUMS` from the same GitHub release as the APK. In the folder containing the download, run one of these commands and compare the result with the entry for `Lectale.apk`. If the values differ, discard the download.

| System | Command |
| --- | --- |
| Windows PowerShell | `Get-FileHash .\Lectale.apk -Algorithm SHA256` |
| Linux | `sha256sum Lectale.apk` |
| macOS | `shasum -a 256 Lectale.apk` |

[Back to the reader guide](README.md) · [Android installation help](https://lectale.com/download/#android)
