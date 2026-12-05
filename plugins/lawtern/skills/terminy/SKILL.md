---
name: terminy
description: "Obliczenia prawne kalkulatorami Lawtern: koniec terminu cywilnego i procesowego (także przy e-Doręczeniach, PUE ZUS i portalu informacyjnym), przedawnienie, odsetki ustawowe, za opóźnienie i w transakcjach handlowych, opłata sądowa, sąd właściwy, kurs NBP, PCC, taksa notarialna, aktualna data. Use when the user asks „do kiedy mam termin”, „do kiedy można wnieść apelację / zażalenie / sprzeciw / skargę kasacyjną”, „termin na wniesienie”, „kiedy uprawomocni się wyrok”, „od kiedy liczyć termin przy doręczeniu przez portal informacyjny lub e-Doręczenia”, „czy roszczenie się przedawniło”, „policz odsetki”, „ile wynosi opłata od pozwu”, „który sąd jest właściwy”, „kurs euro z dnia”. Not for deciding whether a claim or right exists, or for „kiedy można / kiedy wolno” in the sense of legal conditions rather than a date (pytanie-prawne) or for drafting the pleading itself (spory)."
---

# Lawtern: terminy i kwoty

## Kroki

1. **Procedura.** Wywołaj `wybierz_procedure` z opisem czynności, a nie samego tematu: co ma powstać, w jakiej sprawie albo postępowaniu, po której stronie, np. „termin na apelację przy doręczeniu przez portal informacyjny” albo „odsetki za opóźnienie w transakcji handlowej”. Podaj dziedzinę `terminy`. Wybierz kandydata, którego czynność odpowiada zadaniu (pole `opis` i `nie_dla`), i pobierz go `procedura`.
2. **Praca według procedury.** Procedura mówi, jakie fakty ustalić, które narzędzia Lawtern wywołać, co musi zawierać wyliczenie i co sprawdzić przed oddaniem. Gdy procedura ma kilka etapów, pobieraj kolejne (`nastepny_etap`). Gdy odsyła do notatki źródłowej, pobierz ją narzędziem wskazanym w polu `notatka`. Gdy coś w sprawie nie pasuje do procedury, powiedz to użytkownikowi.
3. **Gdy procedury nie ma** (`wybierz_procedure` zwraca NIE_ZNALEZIONO albo żaden kandydat nie odpowiada czynności): powiedz użytkownikowi, że Lawtern nie ma procedury dla tej czynności, i pracuj na narzędziach źródłowych: `termin`, `przedawnienie`, `odsetki`, `oplata_sadowa`, `wlasciwy_sad`, `kurs_nbp`, `aktualny_czas`.
4. **Przed oddaniem tekstu** pobierz reguły `reguly_redakcji` dla rodzaju tekstu i sprawdź według nich tekst.

## Gdy nie ma narzędzi Lawtern

Powiedz o tym i zaproponuj podłączenie konektora Lawtern (`https://mcp.lawtern.com/`). Jeśli użytkownik chce pracować bez niego, korzystaj z oficjalnych źródeł publicznych (m.in. isap.sejm.gov.pl, dziennikustaw.gov.pl, orzeczenia.ms.gov.pl, sn.pl, orzeczenia.nsa.gov.pl, eur-lex.europa.eu, curia.europa.eu, wyszukiwarka-krs.ms.gov.pl, biznes.gov.pl) z adresem i datą stanu; czego nie da się sprawdzić, oznacz [niesprawdzone]. Brzmienia przepisów, sygnatur i danych z rejestrów nie podawaj z pamięci.

Odpowiedzi przygotowane z użyciem Lawtern mają charakter informacyjny i nie stanowią porady prawnej.
