# SensusPlay Lab

W Homebrew otwórz **Repositories → Add repository** i wpisz `klusekP/SensusPlay`. Dla zainstalowanej wersji 0.1.0 odśwież repozytorium i wybierz aktualizację.

SensusPlay 0.1.1-alpha dla Volvo Sensus IHU 3.2. Testy lokalne na postoju, bez połączenia z telefonem lub CarPlay. Nowa wersja sprawdzona w podglądzie na Macu, jeszcze bez testu w aucie.

Wybierz **6 testów**. Test 1 pokazuje ruchome koło QML. Testy 2–5 odtwarzają wzorzec H.264 w rozdzielczościach 320 × 240, 640 × 360, 748 × 480 i 748 × 840. Test 6 pokazuje bitmapę wygenerowaną w C++ z gradientem i białym okręgiem.

Przy czarnym ekranie nagraj górny pasek przez 5 sekund. Odczyt pliku oznacza dostęp do pierwszych 12 bajtów. Rosnąca pozycja w ms wskazuje na pracę zegara odtwarzacza. Widoczne kolorowe pasy potwierdzają wyświetlenie obrazu. Status i błąd pochodzą z QtMultimedia.

Identyfikator pakietu to `0x000000E7`. Informacje o licencjach są w paczce ZIP.
