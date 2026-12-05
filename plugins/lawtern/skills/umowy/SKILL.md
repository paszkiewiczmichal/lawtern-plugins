---
name: umowy
description: "Analiza, audyt ryzyk, redakcja i przygotowanie umów, aneksów, ugód i regulaminów w prawie polskim (B2B, IT, IP, SaaS, NDA, body leasing, usługi prawne), z przepisami, klauzulami i danymi stron sprawdzonymi w Lawtern. Use when the user pastes or attaches a contract or asks „sprawdź tę umowę”, „czy mogę to podpisać”, „audyt ryzyk”, „popraw klauzulę”, „napisz umowę / NDA / regulamin”, „przygotuj aneks”, „ugoda”, „jak druga strona to przyjmie”, „sprawdź odesłania”. Not for a legal question without a contract or terms to review (pytanie-prawne) or for court and authority proceedings (spory)."
---

# Lawtern: umowy

## Kroki

1. **Procedura.** Wywołaj `wybierz_procedure` z opisem czynności, a nie samego tematu: co ma powstać, w jakiej sprawie albo postępowaniu, po której stronie, np. „audyt ryzyk umowy SaaS po stronie dostawcy” albo „projekt umowy dostawy dla dostawcy”. Podaj dziedzinę `umowy`. Wybierz kandydata, którego czynność odpowiada zadaniu (pole `opis` i `nie_dla`), i pobierz go `procedura`.
2. **Praca według procedury.** Procedura mówi, jakie fakty ustalić, które narzędzia Lawtern wywołać, co musi zawierać umowa i co sprawdzić przed oddaniem. Gdy procedura ma kilka etapów, pobieraj kolejne (`nastepny_etap`). Gdy odsyła do notatki źródłowej, pobierz ją narzędziem wskazanym w polu `notatka`. Gdy coś w sprawie nie pasuje do procedury, powiedz to użytkownikowi.
3. **Gdy procedury nie ma** (`wybierz_procedure` zwraca NIE_ZNALEZIONO albo żaden kandydat nie odpowiada czynności): powiedz użytkownikowi, że Lawtern nie ma procedury dla tej czynności, i pracuj na narzędziach źródłowych: karta typu umowy `karta_typu_umowy`, klauzule `szukaj_klauzul` i `pobierz_klauzule`, przepisy `brzmienie_przepisu`, dane stron `sprawdz_podmiot_krs` albo `sprawdz_ceidg`.
4. **Przed oddaniem tekstu** pobierz reguły `reguly_redakcji` dla rodzaju tekstu i sprawdź według nich tekst.

## Gdy nie ma narzędzi Lawtern

Powiedz o tym i zaproponuj podłączenie konektora Lawtern (`https://mcp.lawtern.com/`). Jeśli użytkownik chce pracować bez niego, korzystaj z oficjalnych źródeł publicznych (m.in. isap.sejm.gov.pl, dziennikustaw.gov.pl, orzeczenia.ms.gov.pl, sn.pl, orzeczenia.nsa.gov.pl, eur-lex.europa.eu, curia.europa.eu, wyszukiwarka-krs.ms.gov.pl, biznes.gov.pl) z adresem i datą stanu; czego nie da się sprawdzić, oznacz [niesprawdzone]. Brzmienia przepisów, sygnatur i danych z rejestrów nie podawaj z pamięci.

Odpowiedzi przygotowane z użyciem Lawtern mają charakter informacyjny i nie stanowią porady prawnej.
