---
name: orzecznictwo
description: "Research orzecznictwa polskiego, TSUE i ETPCz z Lawtern: materiał do pisma, stan orzecznictwa, argumenty za i przeciw tezie, podsumowanie wyroku, sprawdzenie sygnatur. Use when the user asks „czy są wyroki”, „jaka jest linia orzecznicza”, „znajdź orzecznictwo do apelacji”, „czy ta sygnatura istnieje”, „podsumuj ten wyrok”, or needs case law to support or test a legal thesis. For a complete answer to a legal question, combining statutes and case law, use pytanie-prawne; for a pleading, spory."
---

# Lawtern: orzecznictwo

## Kroki

1. **Procedura.** Wywołaj `wybierz_procedure` z opisem czynności, a nie samego tematu: co ma powstać, w jakiej sprawie albo postępowaniu, po której stronie, np. „orzecznictwo do zarzutu naruszenia art. 233 k.p.c. w apelacji” albo „podsumowanie wyroku”. Podaj dziedzinę `orzecznictwo`. Wybierz kandydata, którego czynność odpowiada zadaniu (pole `opis` i `nie_dla`), i pobierz go `procedura`.
2. **Praca według procedury.** Procedura mówi, jakie fakty ustalić, które narzędzia Lawtern wywołać, co musi zawierać notatka z orzecznictwem i co sprawdzić przed oddaniem. Gdy procedura ma kilka etapów, pobieraj kolejne (`nastepny_etap`). Gdy odsyła do notatki źródłowej, pobierz ją narzędziem wskazanym w polu `notatka`. Gdy coś w sprawie nie pasuje do procedury, powiedz to użytkownikowi.
3. **Gdy procedury nie ma** (`wybierz_procedure` zwraca NIE_ZNALEZIONO albo żaden kandydat nie odpowiada czynności): powiedz użytkownikowi, że Lawtern nie ma procedury dla tej czynności, i pracuj na narzędziach źródłowych: orzeczenia `szukaj_orzeczen` i `pobierz_orzeczenie`, sygnatury `sprawdz_sygnatury`, sprawy przed SN i TSUE `sprawy_w_toku`, przepisy `brzmienie_przepisu`.
4. **Przed oddaniem tekstu** pobierz reguły `reguly_redakcji` dla rodzaju tekstu i sprawdź według nich tekst.

## Gdy nie ma narzędzi Lawtern

Powiedz o tym i zaproponuj podłączenie konektora Lawtern (`https://mcp.lawtern.com/`). Jeśli użytkownik chce pracować bez niego, korzystaj z oficjalnych źródeł publicznych (m.in. isap.sejm.gov.pl, dziennikustaw.gov.pl, orzeczenia.ms.gov.pl, sn.pl, orzeczenia.nsa.gov.pl, eur-lex.europa.eu, curia.europa.eu, wyszukiwarka-krs.ms.gov.pl, biznes.gov.pl) z adresem i datą stanu; czego nie da się sprawdzić, oznacz [niesprawdzone]. Brzmienia przepisów, sygnatur i danych z rejestrów nie podawaj z pamięci.

Odpowiedzi przygotowane z użyciem Lawtern mają charakter informacyjny i nie stanowią porady prawnej.
