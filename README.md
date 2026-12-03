Aby testować/grać wejdź na https://skalekk.github.io/RGwNN/.

aktualnie jedyny grywalny układ to układ dla wocalu pod ikonką mikrofonu

Wymagania projektu
Przeglądarkowa gra rytmiczna
Strona internetowa z grą rytmiczną, w której gracz naciska odpowiednie klawisze w rytm wybranego utworu muzycznego.
1. Menu główne (strona 1)
- Strona zawiera tytuł gry oraz przycisk „Start”.
- Kliknięcie przycisku „Start” przeniesie użytkownika do menu wyboru utworu (strona 2).
2. Menu wyboru utworu (strona 2)
- Wyświetla listę dostępnych utworów muzycznych.
- Użytkownik może wybrać utwór, który chce zagrać.
- Dostępne jest ustawienie poziomu trudności.
- Przycisk „Start” rozpoczyna rozgrywkę z wybranym utworem i poziomem trudności.
- Przycisk „Chart Editor” przenosi użytkownika do edytora mapy utworu (strona 4).
- Przycisk „Wstecz” przenosi użytkownika do menu głównego (strona 1).
3. Rozgrywka (strona 3)
- Obszar gry podzielony jest na 4 tory, po których poruszają się nuty.
- Każda nuta jest przypisana do konkretnego toru oraz posiada określony czas pojawienia się.
- Rozgrywka rozpoczyna się wraz z odtworzeniem wybranego utworu.
- Nuty przesuwają się w kierunku linii trafienia zgodnie z rytmem muzyki.
- Gracz naciska odpowiednie klawisze (D, F, J, K), aby trafiać w nadlatujące nuty.
- Trafienia oceniane są na podstawie dokładności naciśnięcia klawisza (Perfect, Good, Bad).
- Niezaliczenie nuty w odpowiednim czasie skutkuje oznaczeniem jej jako „Miss”.
- Na ekranie wyświetlane są aktualny wynik, combo oraz liczba pominiętych nut.
- Dostępne są przyciski „Pauza” i „Restart”.
4. Podsumowanie rozgrywki (element strony 3)
- Wyświetlane jest po zakończeniu utworu.
- Zawiera końcowy wynik, liczbę trafień, pominiętych nut oraz maksymalne combo.
- Przycisk „Powrót” przeniesie użytkownika do menu wyboru utworu (strona 2).
5. Edytor mapy utworu (strona 4)
- Strona przeznaczona do tworzenia i edytowania map utworów.
- Na początku może pozostać pusta lub zawierać jedynie podstawowy interfejs.
- Przycisk „Powrót” przeniesie użytkownika do menu wyboru utworu.

Nowe funkcje które są z poza zakresu lekcji:
- Odtwarzanie plików audio za pomocą HTML Audio API (play(), pause(), currentTime, duration).
- Wykorzystanie requestAnimationFrame() do ciągłego aktualizowania pozycji nut.
- Przechowywanie map utworów w tablicach obiektów lub plikach JSON.

Minimalna liczba commitów: 13 (start projektu + 12 wymagań).
