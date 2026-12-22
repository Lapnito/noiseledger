# NoiseLedger: Spectrum Analyzer - návod

Spravuje vývojář (lapnito.cz s.r.o.). Ověřeno podle obchodů 2026-11-27.

Tento návod ukazuje, jak v NoiseLedger změřit hladinu zvuku, nahrávat přes noc a exportovat report.

## Co potřebuji k používání NoiseLedger?

Potřebujete iPhone nebo telefon s Androidem s nainstalovanou aplikací NoiseLedger. Aplikace používá vestavěný mikrofon telefonu, takže potřebuje přístup k mikrofonu. Nepotřebujete účet, předplatné ani připojení k internetu.

## Jak změřit, jak je v místnosti hlučno?

1. Nainstalujte NoiseLedger z obchodu pro svůj telefon. Viz [Dostupnost](availability.md).
2. Otevřete aplikaci a povolte přístup k mikrofonu.
3. Zvolte frekvenční vážení: A, C nebo Z. README vývojáře doporučuje vážení A pro stížnosti na hluk, hluk na pracovišti a otázky spánku.
4. Zvolte časovou konstantu: FAST pro náhlé zvuky, SLOW pro ustálený zvuk, například ventilaci nebo vzdálenou dopravu.
5. Odečtěte živou hodnotu dB spolu s MIN, Leq a MAX.
6. Pokud se objeví upozornění na přebuzení, mikrofon dosáhl svého limitu.

## Jak dosáhnout hodnot bližších skutečnému měřiči?

1. Spusťte průvodce kalibrací.
2. Upravujte, dokud hodnota neodpovídá referenčnímu zvukoměru.

Pro iPhone popis v App Store uvádí vestavěné korekční profily pro přibližně 30 modelů iPhonu.

## Jak nahrávat hluk přes noc?

1. Spusťte noční nahrávání. Záznam na Google Play uvádí předvolbu pro tichou noc.
2. Nastavte časovač automatického zastavení, pokud chcete, aby nahrávání skončilo samo.
3. Nahrávku pak najdete v historii deníku hluku.

## Jak exportovat report jako důkaz?

1. Otevřete měření v historii deníku hluku.
2. Přidejte štítky, poznámky nebo značky, aby byl záznam později srozumitelný.
3. Exportujte vícestránkový report PDF s grafem, statistikami a tabulkou překročení prahu.
4. Nebo exportujte CSV či PNG přes standardní nabídku sdílení.

## Jak zkontrolovat expozici hluku v práci?

1. Otevřete hlukový dozimetr.
2. Zvolte normu: NIOSH (85 dB, zdvojovací krok 3 dB) nebo OSHA (90 dB, 5 dB).
3. Odečtěte živou dávku v %, TWA a odhadovaný čas do denního limitu.

Jde o neformální kontrolu, ne o měření pro splnění předpisů. Viz [Omezení](limitations.md).

## Jak smažu svá data?

Všechna data můžete kdykoli vymazat v Nastavení, jak uvádí záznam na Google Play.

## Jak změřit hluk bez aplikace?

Použijte kalibrovaný zvukoměr třídy 1 nebo třídy 2. Záznam na Google Play ho doporučuje pro právní měření, měření pro bezpečnost práce nebo měření kritická pro bezpečnost.
