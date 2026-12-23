<div align="center">

# Warattil Audio — صوتيات ورتّل

### Warsh Quran recitation audio assets for the Warattil app

**ملفات تلاوات القرآن الكريم برواية ورش عن نافع، المستعملة داخل تطبيق ورتّل**

[![Website](https://img.shields.io/badge/website-warattil.eu.cc-0f766e?style=for-the-badge)](https://warattil.eu.cc)
[![Releases](https://img.shields.io/github/v/release/KIRA222847584/wartil-audio?label=latest%20release&style=for-the-badge)](https://github.com/KIRA222847584/wartil-audio/releases)
[![Reciters](https://img.shields.io/badge/reciters-4-0f766e?style=for-the-badge)](#reciters--القرّاء)

[**Download the app → warattil.eu.cc**](https://warattil.eu.cc)

</div>

---

## About | حول هذا المستودع

This repository is the **audio distribution point (CDN) for the [Warattil](https://warattil.eu.cc) Quran memorization app**. The complete Warsh recitations are published as assets on [GitHub Releases](https://github.com/KIRA222847584/wartil-audio/releases), and the app downloads and streams them directly from there. Keeping the audio in Releases keeps the app itself small and lets recitations be updated without shipping a new app version.

هذا المستودع هو **مصدر توزيع الصوتيات لتطبيق [ورتّل](https://warattil.eu.cc) لحفظ القرآن الكريم**. تُنشر التلاوات الكاملة برواية ورش كملفات في [GitHub Releases](https://github.com/KIRA222847584/wartil-audio/releases)، ويقوم التطبيق بتحميلها وتشغيلها مباشرة من هناك، مما يبقي حجم التطبيق صغيرًا ويسمح بتحديث التلاوات دون إصدار نسخة جديدة منه.

## Reciters | القرّاء

| Reciter | القارئ | Release | Format |
| --- | --- | --- | --- |
| Yassin El Djazairi | ياسين الجزائري | [`yassin-v1`](https://github.com/KIRA222847584/wartil-audio/releases/tag/yassin-v1) | One ZIP archive per surah |
| Hicham Harraz | هشام هراز | [`hicham-v1`](https://github.com/KIRA222847584/wartil-audio/releases/tag/hicham-v1) | One MP3 per surah |
| Ibrahim Al-Dosary | إبراهيم الدوسري | [`dosary-v1`](https://github.com/KIRA222847584/wartil-audio/releases/tag/dosary-v1) | One MP3 per surah |
| Abdul Basit Abdul Samad | عبد الباسط عبد الصمد | [`abdulbasit-v1`](https://github.com/KIRA222847584/wartil-audio/releases/tag/abdulbasit-v1) | One MP3 per surah |

Each release contains the **114 surahs** of the Holy Quran in the Warsh narration.

يحتوي كل إصدار على **سور القرآن الكريم الـ114** كاملة برواية ورش.

## How the app uses it | كيف يستعمله التطبيق

```text
Warattil app ──► GitHub Releases (this repo) ──► MP3 / ZIP per surah
      │
      └──► https://warattil.eu.cc  (official website & APK download)
```

1. The user picks a reciter and a surah inside the app.
2. The app downloads the matching asset from this repository's Releases.
3. The audio is cached on the device for offline listening and memorization.

## Downloading manually | التحميل اليدوي

Open the [Releases page](https://github.com/KIRA222847584/wartil-audio/releases), choose a reciter, and download the surah files you need. Direct links follow this pattern:

```text
https://github.com/KIRA222847584/wartil-audio/releases/download/<tag>/<file>
```

## Related projects | مشاريع ذات صلة

| Project | Description |
| --- | --- |
| [warattil-site](https://github.com/KIRA222847584/warattil-site) | Source code of the official website |
| [warattil.eu.cc](https://warattil.eu.cc) | Live website and Android APK download |

## Contact | تواصل

- Website: [warattil.eu.cc](https://warattil.eu.cc)
- Email: [admin@warattil.eu.cc](mailto:admin@warattil.eu.cc)

## License & rights

The recitations belong to their respective reciters and rights holders. They are distributed here for use inside the Warattil app and for personal listening and memorization. If you are a rights holder and have a concern, please contact [admin@warattil.eu.cc](mailto:admin@warattil.eu.cc).
