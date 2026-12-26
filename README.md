# SensusPlay Lab

W Homebrew dodaj `klusekP/SensusPlay` albo odśwież repozytorium i wybierz aktualizację. IHU 3.2, pakiet 0x000000E7. Testy wykonuj na postoju.

## 0.4.6-alpha • Obraz 748 × 856

Na postoju wybierz **CarPlay → Ruch H.264**. Sześć sekund lokalnego filmu wypełnia obszar aplikacji 748 × 856. Osobna próbka nieruchoma pozostaje w formacie 748 × 840. Wersja nie odbiera obrazu z iPhone’a. Interfejs sieciowy pojawiający się po podłączeniu kabla nie potwierdza sesji.

## 0.4.5-alpha • Ponowne wydanie 0.4.4 (kod 18)

Funkcje diagnostyczne pozostają bez zmian.

## 0.4.4-alpha • Etapy USB i sieć

Na postoju odłącz telefon i wybierz **Zdarzenia USB → Włącz odczyt USB**. Po 10 s podłącz odblokowanego iPhone’a, po kolejnych 50 s odłącz kabel. Pozostań w SensusPlay przez całe 90 s. Przejście do fabrycznego widoku CarPlay może przerwać test. Wybierz **Logi → Odśwież** i sfotografuj pierwszą stronę oraz wiersze z indeksami sieci.

Etap opisuje obecność UHB1, URS2 i HID1 w rejestrze. Podsumowanie pokazuje do sześciu ostatnich etapów i zaobserwowane nazwy DLL. Licznik zmian sieci porównuje indeksy, typy i liczbę interfejsów z IPv4 według GetAdaptersInfo. Nie wykrywa zmian samego adresu ani interfejsów dostępnych wyłącznie przez IPv6. Nie zapisuje adresów IP ani MAC. Zmiany mogą dotyczyć innych połączeń. Test nie rozpoznaje roli USB ani aktywnej sesji CarPlay. Nowa historia v3 nie odczytuje historii portów z 0.4.3.

## 0.4.3-alpha • Porównanie z fabrycznym CarPlay

Na postoju rozpocznij **Zdarzenia USB → Włącz odczyt USB** bez telefonu. Po 5 s podłącz iPhone’a. Po pojawieniu się fabrycznego CarPlay pozostaw go na ekranie przez 20 s. Wróć do SensusPlay z podłączonym telefonem, poczekaj 10 s i odłącz kabel. Po zakończeniu obserwacji zrób zdjęcia logów. Zanotuj moment uruchomienia CarPlay i odłączenia kabla.

Porównujemy do 32 nazw portów. Przy przekroczeniu limitu pomijamy porównanie. Wpisy Apple oznaczają dopasowania w rejestrze. DUM [012] grupuje porty 0, 1 i 2 o tym samym wyniku. Odczyt OK oznacza odpowiedź odpowiedniej długości. Nazwy DLL dla EIP1, EIP2 i FIP1 pochodzą z rejestru, jeśli są dostępne. Historia portów używa nowych plików i nie wczytuje zapisów 0.4.2. Aplikacja nie odbiera obrazu CarPlay.

## 0.4.2-alpha • Historia portów USB

Na postoju wybierz **Zdarzenia USB → Włącz odczyt USB** bez kabla. Po 5 sekundach podłącz iPhone’a, zaczekaj na fabryczny CarPlay, wróć do SensusPlay i odłącz telefon. W ciągu 90 sekund program sprawdza urządzenia DUM i wpisy sterowników co około pół sekundy, kiedy działa timer aplikacji i nie trwa test sprzętowy. Taki sam skan uruchamia **CarPlay → Szukaj USB i DiPO**.

W **Logach** szukaj VID 05AC, zmian nazw portów (+/−) oraz oznaczenia „tło”. Gwiazdka oznacza wpis z oznaczeniem Apple. Zniknięcie DUM może wynikać z przejęcia urządzenia przez inny sterownik. Skan nie potwierdza sesji CarPlay. Odczyt nie resetuje USB i nie zapisuje numerów seryjnych.

Ostatnie 24 zmiany są zapisywane naprzemiennie w data/usb-trace0.bin i data/usb-trace1.bin. Po restarcie wpisy „Zapis” podają czas od początku poprzedniej próby. Nowa obserwacja rozpoczyna nową historię. Czas w lewej kolumnie wskazuje moment dodania do bieżących logów.

## 0.4.1-alpha • Buforowanie H.264

Odczyt filmu lokalnego działa w oddzielnym wątku z kolejką czterech klatek.

## 0.4.0-alpha • Pierwszy moduł odbiornika

Na postoju wybierz **CarPlay → Szukaj USB i DiPO** bez kabla. Po pięciu sekundach podłącz iPhone’a. Po uruchomieniu fabrycznego CarPlay wróć do SensusPlay, odłącz telefon i sprawdź **Logi**. Obserwacja trwa do 90 sekund. Zmiana liczby sterowników, nowy wpis Apple i zdarzenie Apple USB to osobne wyniki. Żaden nie potwierdza sesji CarPlay.

**Ruch H.264** prowadzi lokalny film przez moduł sesji C++, wejście OpenMAX i GLES. Odczekaj do końca i sfotografuj liczniki. Kod 137 oznacza błąd modułu sesji. Wersja nie zawiera transportu iAP2, uwierzytelniania MFi ani transmisji z iPhone’a. Zachowaj parowanie fabryczne.

## 0.3.0-alpha • Zmiany USB i pomiary obrazu

Na postoju wybierz **Zdarzenia USB → Włącz odczyt USB** bez kabla. Po 5 s podłącz iPhone’a, zaczekaj na fabryczny CarPlay i wróć do SensusPlay. Wybierz **CarPlay → USB i DiPO** z telefonem, a następnie ponownie po odłączeniu. Podczas 90 s obserwacji aplikacja sprawdza sterowniki co około sekundę, o ile działa jej timer i nie trwa test sprzętowy. Zmiany liczników nie identyfikują telefonu. Powtórzenia są grupowane. Ścieżki DLL i błędy odczytu atrybutów są raportowane osobno.

Po obserwacji wybierz **Ruch H.264** i poczekaj na wynik bez dotykania ekranu. W **Logach** sfotografuj wynik OMX/GLES, liczbę wysłanych i pominiętych klatek, czas kopiowania NV12 i czas wywołań GLES na CPU. Te czasy mogą się pokrywać. Pomiar nie obejmuje wstępnego wczytania pliku. Kod 136 oznacza zmianę okna. Aplikacja nie przejmuje sesji CarPlay.

## 0.2.1-alpha • Logi na ekranie

Na postoju wykonaj próby USB, DiPO i H.264. Wróć do siatki i wybierz **Logi** w prawym górnym rogu. Strona 1 zawiera najnowsze wpisy. Zrób zdjęcie z numerem strony i użyj **Starsze**, aby sfotografować wcześniejsze wyniki. **Nowsze** wraca do późniejszych zdarzeń. **Odśwież** wczytuje nowe wpisy i wraca na stronę 1.

Widok obejmuje ostatnie 120 wpisów bieżącego uruchomienia. Zawiera czas, wynik skanu, kody błędów, brakujące funkcje DiPO i liczniki obrazu. Przełączenie aplikacji w tło zachowuje wpisy, dopóki system nie zakończy procesu. Zrób zdjęcia przed zamknięciem aplikacji.

## 0.2.0-alpha • DiPO i płynność obrazu

Na postoju otwórz **CarPlay → USB i DiPO**. Zapisz wynik bez kabla, a potem powtórz z podłączonym iPhone’em po uruchomieniu fabrycznego CarPlay. Do porównania sterowników użyj też **Skan USB** zgodnie z opisem 0.1.7. Zachowaj parowanie.

Client i Adapter pokazują liczbę znalezionych funkcji spośród 7 i 4 sprawdzanych w bibliotekach z katalogu APL. Błąd DLL oznacza problem z ładowaniem. Szczegóły są w `data/view.log`. Ten test nie wywołuje prywatnych funkcji DiPO i nie uruchamia sesji z telefonem.

Na pełnym ekranie wybierz **Ruch H.264**. Próbka lokalna ma 180 klatek 748 × 840, z docelowym tempem 30 kl./s. Dotknięcie obrazu przerywa próbę. Po zakończeniu sfotografuj wynik. OMX liczy zdekodowane klatki, GLES liczy nowe klatki przekazane do rysowania. Średnia obejmuje czas od rozpoczęcia podawania danych do dekodera. Przy wolnym rysowaniu część klatek może zostać pominięta.

Kody 130–135 oznaczają kolejno przekroczenie czasu, niepoprawny bufor NV12, niepełny wynik, problem z odczytem lub pojemnością bufora wejściowego, przerwanie i błąd programu shaderów. Przy błędzie 114 zamknij aplikację przed następną próbą.

## 0.1.8-alpha • projekcja lokalna

Na postoju wybierz CarPlay. SensusPlay poprosi IHU o pełny ekran. Sprawdź sesję odczytuje ostatnie zdarzenie USB i sprawdza widoczność DiPO.exe i DipoClient.dll w katalogu APL. W tej kompilacji brakuje transportu CarPlay, więc żądanie nie zostanie wysłane. Obecność pliku nie potwierdza dostępności odbiornika. Nie zmieniaj parowania telefonu.

Próbka H.264 przekazuje pojedynczą lokalną klatkę 748 × 840 przez moduł sesji do OpenMAX. Wynik jest wyświetlany jako BMP w QML. Dotknij obrazu, aby wrócić. Nie jest to transmisja z iPhone’a. Podgląd na Macu korzysta z FFmpeg i symuluje odpowiedzi hosta.

## 0.1.7-alpha • Skan USB

Na postoju odłącz urządzenia USB i wybierz **Skan USB → Zapisz bez kabla**. Podłącz pendrive rozpoznawany przez Volvo, odczekaj kilka sekund i wybierz **Skanuj teraz**. Powtórz z samym iPhone’em. Po przełączeniu na CarPlay wróć do SensusPlay i ponów skan bez odłączania telefonu. Nie nadpisuj bazy. Baza zawiera tylko liczniki i jest zapisana w data/usb-base.bin.

Skan liczy zamontowane katalogi UH oraz wpisy aktywnych sterowników Windows CE z oznaczeniami USB lub Apple. Nie mierzy napięcia ani stanu elektrycznego portu. Wpisy mogą pozostać aktywne bez telefonu. Znak ? oznacza niedostępny wynik. Drugi przycisk „Zdarzenia USB” uruchamia poprzedni test. Wersja eksperymentalna, bez odbiornika CarPlay.

## 0.1.6-alpha • diagnostyka USB

Odczyt co około 100 ms. Próby to liczba wywołań, Puste oznacza brak zdarzenia, W tle liczy odczyty przy ukrytym oknie, Ukrycia liczy zmiany widoczności. Po powrocie z CarPlay zrób zdjęcie przed uruchomieniem nowej próby. Historia z 0.1.5 ma inny format i nie jest wczytywana.

To wersja diagnostyczna bez odbiornika CarPlay. Na postoju otwórz Zdarzenia USB, odłącz iPhone’a i włącz odczyt. Po kilku sekundach podłącz telefon do portu CarPlay. Po uruchomieniu fabrycznego CarPlay wróć do SensusPlay i otwórz Zdarzenia USB bez rozpoczynania nowej próby.

Przez maksymalnie 90 sekund program sprawdza ostatnie zdarzenie co około 100 ms, dopóki proces pracuje. Pierwszy odczyt może pochodzić sprzed próby. Historia pokazuje cztery ostatnie zmiany, najnowszą u góry. Czasy oznaczają moment odczytu od początku próby. Apple USB oznacza producenta urządzenia, nie potwierdzenie sesji. Plik data/usb-history.bin nie zawiera numeru seryjnego ani nazwy telefonu. Nowa próba nadpisuje zapis.

## 0.1.4-alpha • test USB

Widok „Zdarzenia USB” odczytuje ostatnie zdarzenie USB przez maksymalnie 90 sekund. Próbę rozpocznij na postoju z odłączonym telefonem. Włącz odczyt i podłącz iPhone’a. Wskazanie Apple oznacza identyfikator producenta, nie aktywną sesję. Brak odbiornika CarPlay. Nie zmieniaj parowania. Odczyt NDeviceLib wymaga weryfikacji na IHU 3.2.

## Testy z 0.1.3-alpha

Wybierz **10 testów**. Nagraj pasek diagnostyczny przez kilka sekund dla każdego testu.

1. MP4 auto uruchamia lokalny film 320 × 240 przez adres file:///.
2. MP4 ręcznie używa tego samego pliku. Dotknij Start MP4.
3. Qt Multimedia ładuje odtwarzacz bez filmu. Czarny ekran jest spodziewany. Jeśli API dostępności nie istnieje, sam załadowany moduł nie potwierdza dostępności dekodera.
4. Animacja C++ pokazuje białą kulę na gradiencie. C++ tworzy arkusz BMP z 16 klatkami, QML wyświetla kolejne fragmenty.
5. Klatki JPEG pokazują 24 zdjęcia w pętli. Pierwszy problem ma numer od 0 do 23.
6. FPS interfejsu pokazuje liczbę zdarzeń frameSwapped okna na sekundę. Odczekaj dwie sekundy. Wynik nie mierzy wydajności dekodera.

7. OpenMAX IL otwiera i zwalnia komponent H.264 Renesas bez podawania obrazu.
8. OpenGL ES sprawdza prywatny bufor RGBA 2 × 2, wykonuje ograniczone czyszczenie i odczytuje piksele. Wynik jest tekstowy.
9. OpenMAX IL dekoduje pojedynczą klatkę 320 × 240 z lokalnego H.264 Annex B.
10. W pełnym ekranie dekoduje pojedynczą klatkę 748 × 840. W testach 9 i 10 oczekuj nieruchomych kolorowych pasów. Aplikacja konwertuje NV12 do BMP i pokazuje obraz przez QML. Nie testuje jeszcze ciągłego strumienia ani przesyłania klatek do tekstur GLES.

Testy 7–10 wymagają IHU 3.2. Uruchamiaj pojedynczo przyciskiem „Uruchom test”, bez aktywnej projekcji telefonu. To eksperymentalna integracja z niezweryfikowanym na urządzeniu interfejsem sterownika. Możliwe jest zawieszenie aplikacji. Zapisz etap i kod błędu. Kody 101–102 oznaczają problem z plikiem, 103–109 konfigurację lub bufory, 110 brak klatki w czasie próby, 111 niezgodny bufor lub błąd zapisu BMP, 112–113 bibliotekę lub symbole, 114 problem przy zwalnianiu zasobów (uruchom aplikację ponownie), 115 brak uchwytu, 116 brak wątku, 120–125 błąd testu GLES. Pozostałe wartości mogą pochodzić ze sterownika.

Przy starcie aplikacja sprawdza obecność i odczytuje wszystkie bajty plików. Znak ? oznacza nieustalony stan. OS to kod błędu systemu plików. Odczyt OK nie oznacza poprawnego dekodowania. Po zmianie plików uruchom aplikację ponownie.

Wersja diagnostyczna bez obsługi telefonu ani CarPlay. Sprawdzona na Macu, jeszcze bez testu 0.1.2 w aucie. Licencje w archiwum ZIP.
