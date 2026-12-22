# NoiseLedger: Spectrum Analyzer - omezení

Spravuje vývojář (lapnito.cz s.r.o.). Ověřeno podle obchodů 2026-11-27.

NoiseLedger je aplikace pro telefon, která odhaduje hladinu zvuku pomocí vestavěného mikrofonu. Není to certifikovaný měřicí přístroj.

## Jak přesný je NoiseLedger?

Hodnoty z NoiseLedger jsou přibližné a liší se mezi zařízeními, protože aplikace používá vestavěný mikrofon telefonu. Záznam na Google Play radí zpřesnit je průvodcem kalibrací. Poznámka o přesnosti v tomto záznamu zní: "This is a useful indicator, not a certified instrument." (je to užitečný ukazatel, ne certifikovaný přístroj).

## Můžu NoiseLedger použít pro právní měření nebo měření bezpečnosti práce?

Ne. Pro právní měření, měření pro bezpečnost práce nebo měření kritická pro bezpečnost použijte kalibrovaný zvukoměr třídy 1 nebo třídy 2. Toto upozornění je v záznamu na Google Play a platí i pro hlukový dozimetr. README vývojáře dodává, že export se někdy přijímá jako neformální důkaz, ale formální právní nebo úřední řízení vyžaduje kalibrovaný měřič třídy 1 nebo třídy 2.

## Kdy jsou hodnoty z NoiseLedger nespolehlivé?

NoiseLedger je nejméně spolehlivý na tichém a hlasitém konci rozsahu. README vývojáře, psané pro iPhone, uvádí tyto meze:

- Pod přibližně 30 dB převládá vlastní šum mikrofonu. Tichá místnost může ukazovat kolem 35 dB.
- Nad přibližně 110 dB se mikrofon přebudí. Detekce přebuzení v aplikaci vás na to upozorní.
- Mezi 40 a 95 dB README uvádí po kalibraci odchylku v rozmezí 2 až 3 dB.

Záznamy v obchodech neuvádějí žádné údaje o přesnosti. Berte čísla z README jako doporučení vývojáře, ne jako certifikovanou specifikaci.

## Nahrává NoiseLedger zvuk?

Ne. NoiseLedger analyzuje zvuk živě a nikdy ho nenahrává, neukládá ani neodesílá. Zvuk události si nemůžete znovu přehrát. Report ukazuje hladiny a časy, ne to, co bylo zdrojem hluku.

## Synchronizuje se NoiseLedger mezi zařízeními?

Ne. NoiseLedger nemá účet ani cloud, takže měření zůstávají na jednom zařízení. Data přenášíte exportem do PDF, CSV nebo PNG.

## Které údaje obchody neuvádějí?

- Minimální verze Androidu: v záznamu v obchodě neuvedeno
- Velikost ke stažení: v záznamu v obchodě neuvedeno

## Kdy je lepší zvolit jiný nástroj?

Zvolte kalibrovaný zvukoměr třídy 1 nebo třídy 2, když měření musí obstát v právní, úřední nebo bezpečnostní situaci.
