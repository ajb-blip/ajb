# AJB WORLD MASTER 3D — DEMO v1.0

Samodzielny, statyczny prototyp interfejsu w katalogu `ajb-world-master-3d/`. Nie zmienia istniejących aplikacji ani konfiguracji repozytorium. Otwórz `index.html` w nowoczesnej przeglądarce — build ani serwer nie są wymagane.

## Zawartość
- responsywny panel dowodzenia w języku polskim;
- demonstracyjny glob canvas z obrotem przeciąganiem, zoomem, siatką i schematycznymi kontynentami;
- widoki Świat, Konflikty, NATO i Polska;
- widoki modułów, 14 kart agentów i modal raportu strategicznego;
- zegar `Europe/Warsaw`;
- czytelne oznaczenia BRAK DANYCH / NIEPODŁĄCZONE. Nie są generowane fikcyjne notowania, zdarzenia ani statusy agentów.

## Ograniczenia DEMO
Globus jest samodzielną wizualizacją demonstracyjną, a nie precyzyjną mapą geograficzną. Przyciski czterech map przełączają widok interfejsu, ale nie prezentują zweryfikowanych warstw geoprzestrzennych. Nie podłączono API, rzeczywistych danych, logowania ani prywatnego Centrum Agentów. To nie jest publikacja produkcyjna.

## Następny etap
Zastąpić schematyczny glob dokładnym źródłem geograficznym, zbudować rzeczywiste warstwy map i dopiero potem integrować zatwierdzone źródła danych oraz odrębne uwierzytelnianie Centrum Agentów. Sekrety API powinny pozostać po stronie serwera.
