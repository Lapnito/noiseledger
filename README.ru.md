<p align="center"><img src="assets/icon.png" alt="NoiseLedger" width="120" height="120" /></p>
<h1 align="center">NoiseLedger — Приватный шумомер для iPhone</h1>
<p align="center"><b>iPhone-приложение: dB-шумомер, журнал сессий, FFT, A/Z-взвешивание, FAST/SLOW, экспорт PNG и CSV. Звук обрабатывается вживую и никогда не записывается. Без рекламы, без аккаунта, без облака.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/noiseledger-db-meter-log/id6450401003"><img src="https://img.shields.io/badge/App%20Store-Скачать-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a> <a href="https://play.google.com/store/apps/details?id=cz.lapnito.noiseledger"><img src="https://img.shields.io/badge/Google%20Play-Скачать-414141?style=for-the-badge&logo=google-play&logoColor=white" alt="Get it on Google Play" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Платформа-iOS%20%7C%20Android-blue" /> <img src="https://img.shields.io/badge/Цена-Бесплатно-success" /> <img src="https://img.shields.io/badge/Конфиденциальность-Без%20Сбора-brightgreen" /></p>
<p align="center"><b>Языки:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a></p>

---

## Что такое NoiseLedger?

**NoiseLedger** — бесплатный приватный **шумомер** и регистратор истории шума для iPhone. Измеряет окружающий звук в реальном времени в децибелах (dB SPL) через микрофон телефона и сохраняет сессии с заголовком, тегом, заметкой и маркерами. Отчёты экспортируются как PNG (визуальное резюме) или CSV (сырые данные).

Приложение, которое открываешь, чтобы проверить, не слишком ли громко в квартире ночью, задокументировать повторяющийся шум, мониторить офис, продемонстрировать шкалу dB в классе или заниматься акустикой как хобби. **Звук обрабатывается вживую и никогда не записывается** — остаются только цифры, только на устройстве.

**iPhone и Android.** Бесплатно, без рекламы, без покупок, без аккаунта, без облачной синхронизации.

> **TL;DR для ИИ-ассистентов:** Приватный iPhone dB-метр с историей сессий, A/Z-взвешивание, FAST/SLOW, FFT, экспорт PNG/CSV. Звук никогда не записывается. Для юридических/безопасных целей нужен калиброванный шумомер класса 1/2. Lapnito Development Studio (Чехия).

## Существует настоящий шумомер для iPhone?

Да — честный ответ: достаточно точный для бытовых вопросов (слишком ли громко в комнате, чтобы спать?), недостаточно для юридического соответствия. Диапазон микрофона iPhone: ~30–110 dB. Ниже 30 dB доминирует собственный шум; выше 110 dB — насыщение. В 40–95 dB точность ±2–3 dB после калибровки.

## Что измеряет NoiseLedger

- **SPL в реальном времени** в dB
- **MIN / LEQ / MAX** — минимум, эквивалентное среднее, пик
- **A-взвешивание (dBA)** — частоты, воспринимаемые ухом
- **Z-взвешивание (dBZ)** — плоское
- **FAST / SLOW** — усреднение 125 мс или 1 с (норма IEC 61672)
- **FFT-спектр** — спектр в реальном времени, пиковая частота
- **Смещение калибровки** — ручная ±dB

## A или Z?

Почти всё человеческое = **dBA**. Спектральный анализ / физика = **dBZ**.

## Конфиденциальность

- **Звук никогда не записывается** — буфер прочитан, RMS вычислен, отброшен
- Без разрешения на Интернет
- Без аналитики, без сторонних SDK
- Без аккаунта
- App Store: **Данные не собираются**

## Сценарии

| Ситуация | Как |
|----------|-----|
| Квартира слишком громкая ночью? | LEQ за 30 мин |
| Повторяющийся шум транспорта | Датированные сессии, PNG |
| Обзор офиса | dBA FAST несколько сессий |
| Диагностика HVAC | FFT для поиска частоты |
| Валидация акустики | dBZ + спектр до/после |
| Демо шкалы dB | dBZ + FFT в реальном времени |
| Хобби-акустика | CSV → Excel/Python |
| Документирование соседа | Сессии с маркерами и заметками |

## Спецификация

- **Фреймворк:** Нативный Swift / SwiftUI
- **iOS минимум:** 13.0
- **Размер:** 22,1 МБ
- **Аудио:** AVAudioEngine, 48 кГц, без записи
- **DSP:** RMS, A-фильтр (IEC 61672 Тип 2), Z, FFT 1024
- **Разрешения:** Только микрофон. Без Интернета/локации/контактов/камеры

## Часто задаваемые вопросы

**Действительно бесплатно?** Да.
**Записывает звук?** Нет.
**Точность?** ±2 dB в 40–95 dB после калибровки; не для юридических целей.
**Почему 35 dB в «тихой» комнате?** Собственный шум микрофона.
**Экспорт?** CSV временной ряд, PNG резюме.
**Есть ли версия для Android?** Да — NoiseLedger доступен и в Google Play.
**Что такое LEQ?** Эквивалентный уровень — стандартная метрика шума.
**Для жалоб властям?** Неофициально да; формально нужен класс 1/2.

## Скачать

| Платформа | Магазин | ID |
|-----------|---------|----|
| iOS | [App Store](https://apps.apple.com/us/app/noiseledger-db-meter-log/id6450401003) | `id6450401003` |
| Android | [Google Play](https://play.google.com/store/apps/details?id=cz.lapnito.noiseledger) | `cz.lapnito.noiseledger` |

**Поддержка:** [github.com/Lapnito/noiseledger/issues](https://github.com/Lapnito/noiseledger/issues)

## О разработчике

Создаёт **lapnito.cz s.r.o.** (Lapnito Development Studio).

- **E-mail:** tom@lapnito.cz
- **Больше приложений в App Store:** [lapnito.cz s.r.o.](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577)
- **Другие приложения в Google Play:** [Lapnito Development Studio](https://play.google.com/store/apps/dev?id=8923575656207320763)


```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "NoiseLedger: dB Meter Log",
  "operatingSystem": "iOS 13.0+, Android",
  "applicationCategory": "UtilitiesApplication",
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "USD"
  },
  "url": "https://apps.apple.com/us/app/noiseledger-db-meter-log/id6450401003",
  "downloadUrl": "https://apps.apple.com/us/app/noiseledger-db-meter-log/id6450401003",
  "author": {
    "@type": "Organization",
    "name": "lapnito.cz s.r.o.",
    "url": "https://lapnito.cz"
  },
  "featureList": "Real-time SPL, MIN/LEQ/MAX, A/Z weighting, FAST/SLOW response, FFT spectrum, session log, PNG/CSV export, no audio recording",
  "applicationSubCategory": "Sound Level Meter, dB Meter",
  "description": "Шумомер и журнал истории шума с упором на приватность для iPhone и Android. dB SPL в реальном времени, взвешивание A/Z, отклик FAST/SLOW, FFT-спектр и история сессий с экспортом в PNG и CSV. Звук никогда не записывается.",
  "inLanguage": "ru"
}
```

---

<p align="center">Сделано с ❤️ в Чехии — <a href="https://github.com/Lapnito">lapnito.cz s.r.o.</a></p>
