---
name: spory
description: "Praca procesowa i przed organami w prawie polskim z Lawtern: analiza pozwu i pisma, ocena szans, odpowiedź na pozew, replika, sprzeciw, apelacja, pozew, chronologia akt (także karnych), pytania do świadków, negocjacje i ugoda, obrona i oskarżenie w sprawie karnej, odwołanie od decyzji ZUS, urzędu skarbowego lub innego organu. Use when the user asks „napisz odpowiedź na pozew”, „sprzeciw od nakazu zapłaty”, „apelacja”, „zażalenie”, „pozew o zapłatę”, „odwołanie od decyzji”, or attaches or describes a pleading, lawsuit, judgment, case file or an authority's decision, or asks „jakie mamy szanse”, „sprawdź argumentację”, „jak odwołać się od decyzji ZUS”, „co odpisać urzędowi”, „przygotuj mnie do negocjacji”, „bronię oskarżonego”. Not for reviewing or drafting a contract (umowy) or for a general legal question without proceedings (pytanie-prawne)."
---

# Lawtern: spory i pisma procesowe

## Kroki

1. **Procedura.** Wywołaj `wybierz_procedure` z opisem czynności, a nie samego tematu: co ma powstać, w jakiej sprawie albo postępowaniu, po której stronie, np. „apelacja od wyroku sądu rejonowego w sprawie o zapłatę, strona pozwana” albo „skarga do WSA na decyzję SKO”. Podaj dziedzinę `spory`. Wybierz kandydata, którego czynność odpowiada zadaniu (pole `opis` i `nie_dla`), i pobierz go `procedura`.
2. **Praca według procedury.** Procedura mówi, jakie fakty ustalić, które narzędzia Lawtern wywołać, co musi zawierać pismo i co sprawdzić przed oddaniem. Gdy procedura ma kilka etapów, pobieraj kolejne (`nastepny_etap`). Gdy odsyła do notatki źródłowej, pobierz ją narzędziem wskazanym w polu `notatka`. Gdy coś w sprawie nie pasuje do procedury, powiedz to użytkownikowi.
3. **Gdy procedury nie ma** (`wybierz_procedure` zwraca NIE_ZNALEZIONO albo żaden kandydat nie odpowiada czynności): powiedz użytkownikowi, że Lawtern nie ma procedury dla tej czynności, i pracuj na narzędziach źródłowych: przepisy `brzmienie_przepisu` na datę zdarzenia, orzecznictwo `szukaj_orzeczen` i `pobierz_orzeczenie`, sygnatury `sprawdz_sygnatury`, termin `termin`, opłata `oplata_sadowa`, sąd `wlasciwy_sad`.
4. **Przed oddaniem tekstu** pobierz reguły `reguly_redakcji` dla rodzaju tekstu i sprawdź według nich tekst.

## Gdy nie ma narzędzi Lawtern

Powiedz o tym i zaproponuj podłączenie konektora Lawtern (`https://mcp.lawtern.com/`). Jeśli użytkownik chce pracować bez niego, korzystaj z oficjalnych źródeł publicznych (m.in. isap.sejm.gov.pl, dziennikustaw.gov.pl, orzeczenia.ms.gov.pl, sn.pl, orzeczenia.nsa.gov.pl, eur-lex.europa.eu, curia.europa.eu, wyszukiwarka-krs.ms.gov.pl, biznes.gov.pl) z adresem i datą stanu; czego nie da się sprawdzić, oznacz [niesprawdzone]. Brzmienia przepisów, sygnatur i danych z rejestrów nie podawaj z pamięci.

Odpowiedzi przygotowane z użyciem Lawtern mają charakter informacyjny i nie stanowią porady prawnej.
