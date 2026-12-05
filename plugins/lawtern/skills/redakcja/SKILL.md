---
name: redakcja
description: "Redakcja językowa, stylistyczna i formalna polskich tekstów prawniczych z regułami redakcji Lawtern: umowy, ugody, regulaminy, klauzule, pisma procesowe, pisma do ZUS, urzędu i innych organów, opinie, notatki, maile do klienta, zespołu, sądu lub urzędu oraz teksty dla osób spoza zawodu. Use when the user asks „popraw styl”, „zredaguj pismo”, „przeredaguj klauzulę”, „wygładź tekst”, „napisz maila do klienta”, „odpisz sądowi”, „odpisz urzędowi”, „przygotuj wersję do wysłania”, „sprawdź przed wysłaniem”, „żeby nie brzmiało jak AI”, „wytłumacz klientowi prostym językiem”. Not for the legal analysis itself (umowy, spory, pytanie-prawne); use it to edit and finalise the text."
---

# Lawtern: redakcja

## Kroki

1. **Rodzaj tekstu**: umowa, pismo procesowe, pismo do organu (ZUS, urząd skarbowy, inny organ), korespondencja (klient, sąd, urząd, zespół), opinia lub notatka, tekst dla osoby spoza zawodu.
2. **Reguły**: pobierz reguły redakcji Lawtern dla rodzaju tekstu, `reguly_redakcji(rodzaj_tekstu)`. Gdy odpowiedź ma `kompletne: false`, pobierz kolejne części (`czesc`), zanim oddasz tekst; typografia i zasady polskiego zdania bywają w dalszych częściach. Sprawdź tekst według reguł i przejdź listę kontroli przed oddaniem, którą zwraca narzędzie.
3. **Treść merytoryczna**: każdy dosłowny cytat przepisu w tekście, który nie pochodzi wprost z wyniku `brzmienie_przepisu`, porównaj przed oddaniem `sprawdz_cytat` (rozbieżny zastąp brzmieniem z narzędzia), sygnatury `sprawdz_sygnatury`, kwoty i terminy kalkulatorami Lawtern (`termin`, `odsetki`, `oplata_sadowa`). Przy przepisie i orzeczeniu podaj link z pola `link`.
4. **Fakty**: daty, nazwiska, kwoty i fakty sprawy bierzesz z materiału użytkownika; czego w nim nie ma, zostawiasz jako pole `[___]` albo pytasz.
5. **Wersja do wysłania lub podpisu**: oddajesz ją po potwierdzeniu użytkownika, że to wersja końcowa.

## Zasady stałe

- Polska typografia: cudzysłów „…”, indeksy górne w numerach artykułów (art. 385¹ KC), spacja nierozdzielająca po skrótach i przed jednostkami.
- Jeden termin na jedno pojęcie w całym tekście; definicje używane konsekwentnie.
- Konkretnie: kto, co, do kiedy, w jakiej formie.

## Gdy nie ma narzędzi Lawtern

Powiedz o tym i zaproponuj podłączenie konektora Lawtern (`https://mcp.lawtern.com/`). Jeśli użytkownik chce pracować bez niego, korzystaj z oficjalnych źródeł publicznych (m.in. isap.sejm.gov.pl, dziennikustaw.gov.pl, orzeczenia.ms.gov.pl, sn.pl, orzeczenia.nsa.gov.pl, eur-lex.europa.eu, curia.europa.eu, wyszukiwarka-krs.ms.gov.pl, biznes.gov.pl) z adresem i datą stanu; czego nie da się sprawdzić, oznacz [niesprawdzone]. Brzmienia przepisów, sygnatur i danych z rejestrów nie podawaj z pamięci.

Odpowiedzi przygotowane z użyciem Lawtern mają charakter informacyjny i nie stanowią porady prawnej.
