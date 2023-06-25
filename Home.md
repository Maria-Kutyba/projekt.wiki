# SPACE INVADERS
Kultowa gra należąca do historii strzelanek i generalnie gier komputerowych. Jak działa?
## Mechanika gry
Gracz jest statkiem kosmicznym poruszającym się po malowniczej galaktyce. Niestety czyhają na niego kosmiczne potwory, w które musi strzelać tak aby one nie zdołały zestrzelić jego (jak i oczywiście, zbierać punkty). Potwory różnią się wielkością oraz wytrzymałością, więc w niektóre trzeba strzelić więcej razy niż w inne - ostrożnie o własne życie! Gracz także ma ograniczoną wytrzymałość oraz ograniczoną liczbę żyć, które wyświetlają się w lewym górnym rogu okna. Poruszaj się strzałkami, strzelaj klawiszem X i po zabawie użyj ESC do wyjścia. Powodzenia! 
![Zrzut ekranu 2023-06-25 124415](https://github.com/Maria-Kutyba/projekt/assets/135592643/af894990-2104-4b55-9590-cc702d543c34)
## KOD
### test init
Funkcja boolean która sprawdza, czy inicjalizacja wszystkich elementów jest sukcesem, i w przypadku wartości 1 zwraca komunikat "couldn't initialize (problmatyczny element)", po czym kończy pracę.
![Zrzut ekranu (51)](https://github.com/Maria-Kutyba/projekt/assets/135592643/c0a9212c-5380-46d3-8c2b-097eaa003ef9)
### Gracz
Gracz jest strukturą SHIP. Ma życia, współrzędne x i y, shot_timer (potrzebny aby gracz miał "cooldown" na strzałach), czas na respawn, oraz tzw i-frames, czyli moment nietykalnościności po respawnie. Nasz statek jest operowany funkcjami które sprawdzają gdzie się znajduje, ile żyć zostało, w jakim jest stanie etc., etc.
              ![Zrzut ekranu 2023-06-25 130742](https://github.com/Maria-Kutyba/projekt/assets/135592643/9d5d5114-ac86-4ae3-b8e6-2cbff2057546)
![Zrzut ekranu 2023-06-25 152402](https://github.com/Maria-Kutyba/projekt/assets/135592643/f0d31a82-14c7-48a2-84d3-7e4b2876a47c)

### Kosmici
Nasi kosmici typu enum dzielą się na podkategorie różniące się wyglądem czy wytrzymałością. One też są obsługiwane przez funkcje void, tak jak statek gracza.
![Zrzut ekranu 2023-06-25 153139](https://github.com/Maria-Kutyba/projekt/assets/135592643/01f64e76-bd6b-4494-9f78-4a655511af00)
![Zrzut ekranu 2023-06-25 153248](https://github.com/Maria-Kutyba/projekt/assets/135592643/5a10dddb-6edc-4501-bdc8-d135db5843fb)
### Strzały
Wystrzeliwane przez kosmitów i przez nasz statek. Bardzo istotny element, jako że tu zawarte są kolizje strzału z obiektem.
![Zrzut ekranu 2023-06-25 154351](https://github.com/Maria-Kutyba/projekt/assets/135592643/2a1a0be4-9741-4fac-90e4-1d8b56e8d473)

### Gwiazdy
Działają na podobnej zasadzie co poprzednie struktury, ich zadaniem jest iluzja ruchu mapy
![Zrzut ekranu 2023-06-25 153550](https://github.com/Maria-Kutyba/projekt/assets/135592643/180ee2f5-3b92-4e72-9042-0afa1f9db9da)
### MAIN
W funkcji main siedzi pętla while - w niej dzieje się magia. Magia, czyli wywoływanie funkcji, które zarządzają naszymi strukturami. Struktura_update() na podstawie występujący aktualizuje nasze obiekty. Struktura_draw() wyświetla je na ekranie. Na zakończenie sprzątamy zbędne zasoby jak audio czy event_timer. 


