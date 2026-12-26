# SensusPlay Lab

W Homebrew dodaj `klusekP/SensusPlay` albo odśwież repozytorium i wybierz aktualizację. IHU 3.2, pakiet 0x000000E7. Testy wykonuj na postoju.

## 0.1.2-alpha

Wybierz **6 testów**. Nagraj pasek diagnostyczny przez kilka sekund dla każdego testu.

1. MP4 auto uruchamia lokalny film 320 × 240 przez adres file:///.
2. MP4 ręcznie używa tego samego pliku. Dotknij Start MP4.
3. Qt Multimedia ładuje odtwarzacz bez filmu. Czarny ekran jest spodziewany. Jeśli API dostępności nie istnieje, sam załadowany moduł nie potwierdza dostępności dekodera.
4. Animacja C++ pokazuje białą kulę na gradiencie. C++ tworzy arkusz BMP z 16 klatkami, QML wyświetla kolejne fragmenty.
5. Klatki JPEG pokazują 24 zdjęcia w pętli. Pierwszy problem ma numer od 0 do 23.
6. FPS interfejsu pokazuje liczbę zdarzeń frameSwapped okna na sekundę. Odczekaj dwie sekundy. Wynik nie mierzy wydajności dekodera.

Przy starcie aplikacja sprawdza obecność i odczytuje wszystkie bajty plików. Znak ? oznacza nieustalony stan. OS to kod błędu systemu plików. Odczyt OK nie oznacza poprawnego dekodowania. Po zmianie plików uruchom aplikację ponownie.

Wersja diagnostyczna bez obsługi telefonu ani CarPlay. Sprawdzona na Macu, jeszcze bez testu 0.1.2 w aucie. Licencje w archiwum ZIP.
