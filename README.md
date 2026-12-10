# Publiczny czat od środka

Interaktywne demo: co dzieje się z pytaniem i firmowym plikiem, gdy pracownik wkleja je do publicznego czatu AI na prywatnym koncie.

Adres: https://publiczny-czat.warsztaty-ai.com/

## Co pokazuje

Dwa panele zamieniają się miejscami: ekran użytkownika (czat) i zaplecze (droga danych). W jedenastu krokach widać, jak pytanie i plik jadą z firmy w Polsce na serwer dostawcy w USA, jak serwer czyta cały plik, jak jego treść trafia do promptu, co zostaje u dostawcy po odpowiedzi, jakie ryzyka z tego wynikają i jak zrobić to bezpieczniej.

Trzy przykłady: lista klientów z danymi osobowymi, umowa z klauzulą poufności i ten sam plik po anonimizacji.

Dane w przykładach są zmyślone. Opisy zasad przechowywania są celowo ogólne, bo regulaminy dostawców różnią się i zmieniają.

## Obsługa

- Spacja lub strzałka w prawo: następny krok, strzałka w lewo: poprzedni
- 1, 2, 3: przykład, L: język (PL/EN), F: zamiana paneli, A: tryb ciągły, R: od początku
- Odnośniki do konkretnego miejsca: `?sc=0..2&step=0..10&p=0..1&pause&lang=pl|en`

## Budowa i test

Jeden plik `index.html`, bez kroku budowania. Wbudowana sonda sprawdza kontrakt DOM we wszystkich językach, przykładach i krokach: otwórz stronę z `?probe=1`, wynik jest w atrybucie `data-probe` elementu `<html>` i w konsoli.

Układ pochodzi z demo [RAG od środka](https://ekran-zaplecze.warsztaty-ai.com/).
