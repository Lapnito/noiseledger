# NoiseLedger: Spectrum Analyzer - ograniczenia

Utrzymywane przez dewelopera (lapnito.cz s.r.o.). Sprawdzone ze sklepami 2026-11-27.

NoiseLedger to aplikacja na telefon, która szacuje poziom dźwięku za pomocą wbudowanego mikrofonu. Nie jest certyfikowanym przyrządem pomiarowym.

## Jak dokładny jest NoiseLedger?

Odczyty NoiseLedger są przybliżone i różnią się między urządzeniami, ponieważ aplikacja używa wbudowanego mikrofonu telefonu. Opis w Google Play radzi poprawić je kreatorem kalibracji. Uwaga o dokładności w tym opisie brzmi: "This is a useful indicator, not a certified instrument." (to przydatny wskaźnik, a nie certyfikowany przyrząd).

## Czy mogę używać NoiseLedger do pomiarów prawnych lub pomiarów BHP w pracy?

Nie. Do pomiarów prawnych, pomiarów zgodności BHP w miejscu pracy lub pomiarów krytycznych dla bezpieczeństwa użyj skalibrowanego miernika poziomu dźwięku klasy 1 lub klasy 2. To zastrzeżenie jest w opisie w Google Play i dotyczy także dozymetru hałasu. README dewelopera dodaje, że eksport bywa przyjmowany jako nieformalny dowód, ale formalne postępowania prawne lub urzędowe wymagają skalibrowanego miernika klasy 1 lub klasy 2.

## Kiedy odczyty NoiseLedger są niewiarygodne?

NoiseLedger jest najmniej wiarygodny na cichym i głośnym końcu zakresu. README dewelopera, napisane dla iPhone'a, podaje takie granice:

- Poniżej około 30 dB dominuje szum własny mikrofonu. Cichy pokój może pokazywać około 35 dB.
- Powyżej około 110 dB mikrofon się przesterowuje. Wykrywanie przesterowania w aplikacji ostrzega, gdy tak się dzieje.
- Między 40 a 95 dB README podaje, że po kalibracji odczyty mieszczą się w granicach 2 do 3 dB.

Opisy w sklepach nie podają żadnych danych o dokładności. Traktuj liczby z README jako wskazówki dewelopera, a nie certyfikowaną specyfikację.

## Czy NoiseLedger nagrywa dźwięk?

Nie. NoiseLedger analizuje dźwięk na bieżąco i nigdy go nie nagrywa, nie zapisuje ani nie wysyła. Nie odtworzysz dźwięku zdarzenia. Raport pokazuje poziomy i godziny, a nie to, czym był hałas.

## Czy NoiseLedger synchronizuje się między urządzeniami?

Nie. NoiseLedger nie ma konta ani chmury, więc pomiary zostają na jednym urządzeniu. Dane przenosisz, eksportując PDF, CSV lub PNG.

## Jakich informacji nie podają sklepy?

- Minimalna wersja Androida: nie podano w opisie w sklepie
- Rozmiar pobierania: nie podano w opisie w sklepie

## Kiedy lepiej wybrać inne narzędzie?

Wybierz skalibrowany miernik poziomu dźwięku klasy 1 lub klasy 2, gdy pomiar musi się obronić w sytuacji prawnej, urzędowej lub związanej z bezpieczeństwem.
