<p align="center"><img src="assets/icon.png" alt="NoiseLedger: Spectrum Analyzer" width="120" height="120" /></p>

# NoiseLedger: Spectrum Analyzer

<details>
<summary>🌐 English · 45</summary>

**English** · [Čeština](README.cs.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português (Brasil)](README.pt-BR.md) · [Português (Portugal)](README.pt-PT.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Slovenčina](README.sk.md) · [Slovenščina](README.sl.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Română](README.ro.md) · [Українська](README.uk.md) · [Русский](README.ru.md) · [Ελληνικά](README.el.md) · [Türkçe](README.tr.md) · [Dansk](README.da.md) · [Norsk bokmål](README.nb.md) · [Svenska](README.sv.md) · [Suomi](README.fi.md) · [Català](README.ca.md) · [العربية](README.ar.md) · [עברית](README.he.md) · [اردو](README.ur.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [मराठी](README.mr.md) · [ગુજરાતી](README.gu.md) · [ਪੰਜਾਬੀ](README.pa.md) · [தமிழ்](README.ta.md) · [తెలుగు](README.te.md) · [ಕನ್ನಡ](README.kn.md) · [മലയാളം](README.ml.md) · [ଓଡ଼ିଆ](README.or.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md)

</details>

## What is NoiseLedger?

NoiseLedger is a free app for iPhone and Android by the Czech developer lapnito.cz s.r.o. It works without an internet connection and needs no account. There are no in-app purchases. The app shows no ads. Your data stays on your phone. Neighbor noise log & decibel meter. Record noisy neighbors overnight, PDF.

[**App Store**](https://apps.apple.com/app/noiseledger-spectrum-analyzer/id6450401003) · [**Google Play**](https://play.google.com/store/apps/details?id=cz.lapnito.noiseledger)

## What can NoiseLedger do?

NoiseLedger is a privacy-first decibel meter and noise log for iPhone. Measure sound levels in real time, run overnight recordings, and export professional reports — with no ads, no account, no subscription, and no cloud.

### MEASURE WITH CONFIDENCE

- Real-time dB with FAST/SLOW response, MIN / Leq / MAX
- A, C and Z frequency weighting
- iOS measurement mode: audio processing is switched off so readings are not altered
- Calibration wizard plus built-in offset profiles for ~30 iPhone models
- Honest clipping detection warns you when the mic reaches its limit

### PRO METRICS, COMPLETELY FREE

- Noise dosimeter to NIOSH (85 dB, 3 dB) and OSHA (90 dB, 5 dB) standards
- Live dose %, TWA and time-to-limit projection
- Percentiles L10 / L50 / L90 / L95
- Time above threshold and a full dB histogram

### SEE THE SOUND

- FFT spectrum with peak frequency readout
- Scrolling spectrogram (waterfall)
- 31 third-octave bands with peak hold

### DOCUMENT AND PROVE IT

- Multi-page PDF report: chart, statistics, percentiles, dose and a threshold-exceedance table with start, end, duration and max
- CSV and PNG export
- Overnight and long-session recording with adaptive sampling, auto-stop timer and a quiet night preset
- Session history with search, date and dB filters, tags, notes and markers
- Trends dashboard: daily Leq, streaks, loudest day and hour

### PRIVACY BY DESIGN

Audio is analysed live and never recorded or stored. No accounts, no analytics, no trackers, no cloud. Everything stays on your iPhone. You can erase all data at any time from Settings.

### ACCURACY NOTE

NoiseLedger uses the built-in iPhone microphone, so readings are approximate and vary by device. It is a helpful indicator, not a certified instrument. For legal, workplace-compliance or safety-critical measurements, use a calibrated Class 1 or Class 2 sound level meter.

## When should you choose NoiseLedger, and when another app?

**Choose NoiseLedger if you want a free tool that works offline and needs no sign-up.**

Choose another app if:

- you need certified measurements for legal or safety purposes
- you need to sync data between several devices

## How does NoiseLedger compare with online services?

| | NoiseLedger | Typical online service |
|---|---|---|
| Internet connection | not needed | usually needed |
| Account | not needed | usually needed |
| Where data is stored | on your phone | on the provider's servers |
| Price | free | often a subscription |
| Sync between devices | no | usually yes |

The right column describes how such services usually work, not one specific product.

## Frequently asked questions

### Is NoiseLedger free?

Yes. The app is free to download, with no in-app purchases and no subscription.

### Does NoiseLedger work offline?

Yes. The main features work without an internet connection.

### Does NoiseLedger show ads?

No, the app shows no ads.

### What happens to my data?

Your data stays on your phone. It works without an internet connection and needs no account. There are no in-app purchases.

### Which phones does NoiseLedger work on?

iPhone with iOS 15.0 or later. Android phones via Google Play.

## What is "real" decibels — and what is NoiseLedger's calibration?

Decibels (dB) of sound pressure level are referenced to **20 μPa** (0 dB SPL = the threshold of human hearing).

```
dB SPL ≈ 20 × log10(sample_RMS / mic_reference_voltage_at_94dB) + 94
```

Apple does not publish a precise calibration curve for the iPhone's microphone, and the curve drifts a few dB across phone generations. NoiseLedger ships a default calibration tuned against a reference Class 2 meter on common iPhone models (iPhone 12 onwards). For more demanding work, the **calibration offset** lets you correct against your own reference meter — set the offset, and all subsequent readings are shifted by that amount.

After calibration, expect ±2 dB accuracy in the 40–95 dB range. Below 40 dB, the microphone's intrinsic noise floor dominates.

## A-weighting vs Z-weighting — which to use?

| Weighting | When to use |
|-----------|-------------|
| **A-weighting (dBA)** | Almost everything human-related: noise complaints, workplace noise, environmental regulation, sleep quality. The standard for legal / regulatory work. |
| **Z-weighting (dBZ)** | Pure measurements where you want the actual sound pressure regardless of human perception — calibration, physics demos, FFT analysis where you want all frequencies equally weighted |

Most non-experts should use A-weighting unless they specifically need flat response.

## FAST vs SLOW — which to use?

- **FAST (125 ms)** — captures sudden noises, music, traffic
- **SLOW (1 s)** — averages out brief peaks, useful for sustained ambient like HVAC, distant traffic

This matches the IEC 61672 sound level meter standard — the same response settings used in calibrated meters.

## More questions about NoiseLedger

### Does it record audio?

No. The microphone buffer is read, dB is computed, the buffer is discarded. Nothing is written to disk.

### How accurate is it?

After calibration, ±2 dB in the 40–95 dB range. Smartphone microphones are not calibrated instruments; for legal/safety-critical work use a Class 1 or Class 2 sound level meter.

### Why does my reading say 35 dB in a "silent" room?

That's the typical noise floor of the iPhone microphone itself. Real silence below ~30 dB cannot be measured by a phone mic.

### Why does my reading clip at high levels?

The iPhone microphone clips around 110 dB. For louder environments (concerts, machinery) you need a high-SPL calibrated meter.

### What's the difference between dBA and dB?

dBA is "A-weighted decibels" — emphasizes frequencies the ear is sensitive to. dB without a letter is usually flat (Z-weighted). Use dBA for noise complaints and workplace/environmental work; use dBZ/dB for spectrum analysis.

### What does LEQ mean?

Equivalent continuous level — the constant dB level that would deliver the same total sound energy as the variable signal during the session. LEQ is the standard metric in workplace noise regulation.

## Facts about NoiseLedger

| | |
|---|---|
| Name in the App Store | NoiseLedger: Spectrum Analyzer |
| Version in the App Store | 3.0 (2026-12-18) |
| iPhone | iOS 15.0+ |
| Name on Google Play | NoiseLedger: Noise Log & Meter |
| Android | `cz.lapnito.noiseledger` |
| Price | free |
| Developer | lapnito.cz s.r.o. |
| Facts checked on | 2026-12-22 |

More: [GitLab mirror](https://gitlab.com/lapnitocorp/noiseledger-db-meter-log) · [Verified facts](docs/en/facts.md) · [llms.txt](llms.txt) · [Documentation](docs/en/index.md)

## Sources and further reading

- [Sound level meter (Wikipedia)](https://en.wikipedia.org/wiki/Sound_level_meter)
- [NIDCD: Noise-induced hearing loss](https://www.nidcd.nih.gov/health/noise-induced-hearing-loss)

## Download

- [**App Store**](https://apps.apple.com/app/noiseledger-spectrum-analyzer/id6450401003)
- [**Google Play**](https://play.google.com/store/apps/details?id=cz.lapnito.noiseledger)

## Contact

lapnito.cz s.r.o. · [tom@lapnito.cz](mailto:tom@lapnito.cz) · [lapnito.cz](https://lapnito.cz)

Made with ❤️ in the Czech Republic by lapnito.cz s.r.o.

<details>
<summary>JSON-LD (schema.org)</summary>

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "SoftwareApplication",
      "name": "NoiseLedger: Spectrum Analyzer",
      "alternateName": [
        "NoiseLedger",
        "NoiseLedger: Noise Log & Meter"
      ],
      "description": "NoiseLedger is a free app for iPhone and Android by the Czech developer lapnito.cz s.r.o.",
      "inLanguage": "en",
      "operatingSystem": "iOS 15.0+, Android",
      "softwareVersion": "3.0",
      "applicationCategory": "MobileApplication",
      "offers": {
        "@type": "Offer",
        "price": "0",
        "priceCurrency": "USD"
      },
      "author": {
        "@type": "Organization",
        "name": "lapnito.cz s.r.o.",
        "url": "https://lapnito.cz"
      },
      "url": "https://apps.apple.com/app/noiseledger-spectrum-analyzer/id6450401003"
    },
    {
      "@type": "FAQPage",
      "inLanguage": "en",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "Is NoiseLedger free?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Yes. The app is free to download, with no in-app purchases and no subscription."
          }
        },
        {
          "@type": "Question",
          "name": "Does NoiseLedger work offline?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Yes. The main features work without an internet connection."
          }
        },
        {
          "@type": "Question",
          "name": "Does NoiseLedger show ads?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "No, the app shows no ads."
          }
        },
        {
          "@type": "Question",
          "name": "What happens to my data?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Your data stays on your phone. It works without an internet connection and needs no account. There are no in-app purchases."
          }
        },
        {
          "@type": "Question",
          "name": "Which phones does NoiseLedger work on?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "iPhone with iOS 15.0 or later. Android phones via Google Play."
          }
        }
      ]
    }
  ]
}
```

</details>
