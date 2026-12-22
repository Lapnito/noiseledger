# NoiseLedger: Spectrum Analyzer - poradnik

Utrzymywane przez dewelopera (lapnito.cz s.r.o.). Sprawdzone ze sklepami 2026-11-27.

Ten poradnik pokazuje, jak w NoiseLedger zmierzyć poziom dźwięku, nagrywać przez noc i wyeksportować raport.

## Czego potrzebuję, żeby korzystać z NoiseLedger?

Potrzebujesz iPhone'a lub telefonu z Androidem z zainstalowanym NoiseLedger. Aplikacja używa wbudowanego mikrofonu telefonu, więc potrzebuje dostępu do mikrofonu. Nie potrzebujesz konta, subskrypcji ani połączenia z internetem.

## Jak zmierzyć, jak głośno jest w pokoju?

1. Zainstaluj NoiseLedger ze sklepu dla swojego telefonu. Zobacz [Dostępność](availability.md).
2. Otwórz aplikację i zezwól na dostęp do mikrofonu.
3. Wybierz korekcję częstotliwościową: A, C lub Z. README dewelopera zaleca korekcję A przy skargach na hałas, hałasie w pracy i pytaniach o sen.
4. Wybierz stałą czasową: FAST dla nagłych dźwięków, SLOW dla stałego dźwięku, takiego jak wentylacja lub odległy ruch uliczny.
5. Odczytaj bieżącą wartość dB razem z MIN, Leq i MAX.
6. Jeśli pojawi się ostrzeżenie o przesterowaniu, mikrofon osiągnął swój limit.

## Jak sprawić, żeby odczyty były bliższe prawdziwemu miernikowi?

1. Uruchom kreator kalibracji.
2. Dostosuj ustawienia, aż odczyt zgodzi się z referencyjnym miernikiem poziomu dźwięku.

Na iPhonie opis w App Store podaje wbudowane profile korekcji dla około 30 modeli iPhone'a.

## Jak nagrywać hałas przez noc?

1. Rozpocznij nagranie nocne. Opis w Google Play wymienia ustawienie na cichą noc.
2. Ustaw timer automatycznego zatrzymania, jeśli chcesz, żeby nagranie zakończyło się samo.
3. Potem znajdziesz nagranie w historii dziennika hałasu.

## Jak wyeksportować raport jako dowód?

1. Otwórz pomiar w historii dziennika hałasu.
2. Dodaj tagi, notatki lub znaczniki, żeby zapis był później czytelny.
3. Wyeksportuj wielostronicowy raport PDF z wykresem, statystykami i tabelą przekroczeń progu.
4. Albo wyeksportuj CSV lub PNG przez standardowe menu udostępniania.

## Jak sprawdzić narażenie na hałas w pracy?

1. Otwórz dozymetr hałasu.
2. Wybierz normę: NIOSH (85 dB, współczynnik wymiany 3 dB) lub OSHA (90 dB, 5 dB).
3. Odczytaj bieżącą dawkę w %, TWA i prognozowany czas do dziennego limitu.

To nieformalne sprawdzenie, a nie pomiar zgodności z przepisami. Zobacz [Ograniczenia](limitations.md).

## Jak usunąć swoje dane?

Wszystkie dane możesz w każdej chwili usunąć w Ustawieniach, jak podaje opis w Google Play.

## Jak zmierzyć hałas bez aplikacji?

Użyj skalibrowanego miernika poziomu dźwięku klasy 1 lub klasy 2. Opis w Google Play zaleca go do pomiarów prawnych, pomiarów zgodności BHP w miejscu pracy lub pomiarów krytycznych dla bezpieczeństwa.
