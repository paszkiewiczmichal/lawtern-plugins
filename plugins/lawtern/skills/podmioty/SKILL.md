---
name: podmioty
description: "Weryfikacja kontrahenta, klienta lub spółki w rejestrach przez Lawtern: KRS (odpis i historia reprezentacji), CEIDG, REGON, Biała Lista VAT i rachunek bankowy, VIES, beneficjenci rzeczywiści (CRBR), upadłość i restrukturyzacja (KRZ), ogłoszenia MSiG. Use when the user gives a NIP, KRS or REGON number or a company name and asks „sprawdź kontrahenta”, „kto reprezentuje spółkę”, „czy firma jest w upadłości”, „czy rachunek jest na białej liście”, „zrób raport o spółce”. Not for assessing a contract with the company (umowy) or its court proceedings (spory)."
---

# Lawtern: podmioty

## Kroki

1. **Procedura.** Wywołaj `wybierz_procedure` z opisem czynności, a nie samego tematu: co ma powstać, w jakiej sprawie albo postępowaniu, po której stronie, np. „raport o spółce przed podpisaniem umowy” albo „sprawdzenie kontrahenta po NIP”. Podaj dziedzinę `podmioty`. Wybierz kandydata, którego czynność odpowiada zadaniu (pole `opis` i `nie_dla`), i pobierz go `procedura`.
2. **Praca według procedury.** Procedura mówi, jakie fakty ustalić, które narzędzia Lawtern wywołać, co musi zawierać raport i co sprawdzić przed oddaniem. Gdy procedura ma kilka etapów, pobieraj kolejne (`nastepny_etap`). Gdy odsyła do notatki źródłowej, pobierz ją narzędziem wskazanym w polu `notatka`. Gdy coś w sprawie nie pasuje do procedury, powiedz to użytkownikowi.
3. **Gdy procedury nie ma** (`wybierz_procedure` zwraca NIE_ZNALEZIONO albo żaden kandydat nie odpowiada czynności): powiedz użytkownikowi, że Lawtern nie ma procedury dla tej czynności, i pracuj na narzędziach źródłowych: `sprawdz_podmiot_krs`, `historia_podmiotu_krs`, `sprawdz_ceidg`, `sprawdz_rachunek_biala_lista`, `beneficjenci_rzeczywisci`, `krz_szukaj_wszedzie`.
4. **Przed oddaniem tekstu** pobierz reguły `reguly_redakcji` dla rodzaju tekstu i sprawdź według nich tekst.

## Gdy nie ma narzędzi Lawtern

Powiedz o tym i zaproponuj podłączenie konektora Lawtern (`https://mcp.lawtern.com/`). Jeśli użytkownik chce pracować bez niego, korzystaj z oficjalnych źródeł publicznych (m.in. isap.sejm.gov.pl, dziennikustaw.gov.pl, orzeczenia.ms.gov.pl, sn.pl, orzeczenia.nsa.gov.pl, eur-lex.europa.eu, curia.europa.eu, wyszukiwarka-krs.ms.gov.pl, biznes.gov.pl) z adresem i datą stanu; czego nie da się sprawdzić, oznacz [niesprawdzone]. Brzmienia przepisów, sygnatur i danych z rejestrów nie podawaj z pamięci.

Odpowiedzi przygotowane z użyciem Lawtern mają charakter informacyjny i nie stanowią porady prawnej.
