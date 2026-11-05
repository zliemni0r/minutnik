2,5
Wartość zostaje zaakceptowana jako poprawna liczba.
Po opuszczeniu pola wyświetlany tekst zostaje sformatowany i zaokrąglony do liczby całkowitej: 26.
W samym minutniku czas pracy aktualizuje się poprawnie.

W polskim środowisku systemowym oficjalnym separatorem dziesiętnym jest przecinek. 
Kontrolka rozpoznaje go poprawnie i parsuje tekst na liczbę 25.5.


2.5
Wartość zostaje odrzucona jako niepoprawny format liczby.
Kontrolka nie przyjmuje nowej wartości i przywraca poprzednią poprawną wartość, a minutnik nie zmienia ustawionego czasu.

Ponieważ kropka nie jest separatorem dziesiętnym. Metoda parsowania tekstu zgłasza błąd niepoprawnego formatu, 
w wyniku czego kontrolka anuluje zmianę i przywraca ostatnią prawidłową wartość.
