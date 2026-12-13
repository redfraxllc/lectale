# Lectale • Offline ebook reader for Android and Windows

[Lectale](https://lectale.com/) brings ebooks, PDFs, comics and audiobooks into one library. Open a file from your device, adjust the page to fit your screen and keep reading offline.

[Download Lectale](https://lectale.com/download/) · [Support](https://lectale.com/support/) · [Privacy](https://lectale.com/privacy/) · [По-русски](README.ru.md)

## Reading your books

- **EPUB, FB2 and FB2.zip** — import a book directly, including a zipped FictionBook. Adjust the font, margins and line spacing.
- **PDF and DjVu** — keep the printed page for figures and tables. Try Magic Reflow for a column of readable text on a phone. Scanned pages may need OCR first.
- **CBZ and CBR** — keep comic pages in their original layout.
- **M4B and MP3** — add audiobooks to your library. For text books, use read aloud with a voice available on your device.

For a book received in a messenger, save the attachment and select it from Lectale’s file picker. On Windows you can also drag a book into the library. If a file fails to open, tell us its extension, which app sent it and whether a locally saved copy works.

## Downloads and updates

The [download page](https://lectale.com/download/) lists the available builds for each platform. This repository hosts release files, checksums and issue reports. GitHub’s automatically generated source archives contain the public documentation only.

When a release includes an Android APK, use [the Obtainium guide](OBTAINIUM.md) to track it. Download the installer and `SHA256SUMS` from the same [release](https://github.com/redfraxllc/lectale/releases). In Windows PowerShell, run `Get-FileHash .\Lectale.apk -Algorithm SHA256` and compare the result with the line for that file. Keep the same installation channel when updating.

## Feedback

[Report a bug or suggest a feature](https://github.com/redfraxllc/lectale/issues/new/choose). Issues are public. Please leave out books, private notes, logs containing personal data and payment details. Use [private support](https://lectale.com/support/) for account questions.
