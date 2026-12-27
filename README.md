# tvhbox 0.14 dla La Frite (AML-S805X-AC, 512 MB i 1 GB)

Klient TVHeadend, który startuje z pendrive'a albo z kości SPI NOR i cały działa z pamięci RAM: telewizja, program TV, nagrania, radio, filmy i serwisy z internetu, ulubione,
panel urządzeń w domu, pogoda i własne aplikacje, gry z komputera, pilot w telefonie. Serwer TVHeadend nie jest konieczny. Jądro mainline z łatkami LibreELEC 13, obraz przez DRM/KMS, dekodowanie MPEG-2, H.264 i HEVC w układzie,
menu na bibliotekach EFL rysowane przez Mali-450. Steruje się pilotem na podczerwień (np. od boxa z Androidem), pilotem telewizora, telefonem, klawiaturą albo padem.

**Zanim zaczniesz.** Od 0.3 każda wersja jest sprawdzana u mnie tylko w emulatorach i na komputerze (co dokładnie, jest na końcu), a dopiero u Ciebie na prawdziwej La Frite.
Dlatego nową wersję wypróbuj najpierw z pendrive'a, a do SPI wgrywaj ją dopiero wtedy, gdy wszystko działa.

## Co nowego w 0.14

* **Napisy z mowy**, dodatek w Sklepiku. Robi napisy z tego, co ktoś mówi w programie, tłumaczy je, domyślnie na polski, i może je czytać na głos na przyciszonym oryginale. Mowę rozpoznaje telefon z Androidem albo komputer
  w domu, bez internetu. Obraz idzie wtedy kilka sekund później, żeby napisy zdążyły.
* **Aplikacja na telefon** `tvhbox-napisy.apk` (osobny plik, Android 7 albo nowszy) pracuje w tle, także przy zgaszonym ekranie. Lektora może puścić na telewizorze albo tylko w telefonie, np. w słuchawkach.
* **Czytanie napisów na głos.** Gdy kanał albo film ma napisy zapisane jako tekst, ten sam dodatek tłumaczy je i czyta bez rozpoznawania mowy.
* **Dodatki dostają dźwięk programu i napisy kanału**, a oddają własne napisy i głos. Każdy program w domu, który mówi po HTTP, może więc zastąpić mój: opis jest w `APLIKACJE.md`, część „Dźwięk programu i napisy z powrotem”.

## Co nowego w 0.13

* **Sklepik** (ikona koszyka w menu, `http://tvhbox.local/sklepik`). Dodatki pod jednym adresem: projekt na GitHubie, serwer www, FTP albo pendrive. Po dodaniu sklepiku tvhbox pobiera każdy dodatek i sprawdza,
  czy plik się zgadza i czy pasuje do tej wersji. Przy każdym widać, co dostaje z tvhbox i co do niego oddaje.
* **Dodatki wymieniają dane z tvhbox.** Czytają kanały, program, nagrania, przypomnienia i to, co gra. Dostają zdarzenia, np. początek i koniec oglądania. Oddają program TV dla kanału, który go nie ma, własne stacje z okładkami
  zmienianymi w trakcie (np. DAB+), okienka na telewizorze, przypomnienia, nagrania i pliki dla innych programów, np. kalendarz.
* **Strona dla dewelopera** (`http://tvhbox.local/deweloper`). Dodatek uruchamia się na próbę, bez instalowania. Widać dziennik, wszystko, co dostał i oddał, oraz błędy z wierszem kodu i podpowiedzią.
* **Próbnik**, dodatek testowy w Sklepiku, używa wszystkich wejść i wyjść naraz.
* „Dom” i „Pogoda” są bez zmian.

## Co nowego w 0.12.3

* **Menu u góry się nie zasłania.** Gdy nazwy zakładek się nie mieszczą, są same ikony, a podpis ma wybrana. Nazwa głośnika, na którym gra muzyka, i pogoda zajmują tylko wolne miejsce.
  Same ikony na stałe: Ustawienia → Wygląd → Menu u góry.

## Co nowego w 0.12.2

* **Klucze bez komputera.** Dom → Urządzenia → Konto Xiaomi albo Konto Smart Life: telewizor pokazuje kod QR, telefon go skanuje i zatwierdza, a tvhbox sam pobiera klucze. To samo działa na `http://tvhbox.local/dom`.
  Karta urządzenia, które czeka na klucz, ma skrót „Pobierz klucz z konta”. Dla eWeLink (Sonoff) zostaje `klucze.py`.
* Długie opisy kart widać w całości w oknie szczegółów.

## Co nowego w 0.12.1

* **Dom znajduje nowsze urządzenia Tuya** (Smart Life, Setti+, LSC i podobne). Takie urządzenie milczy, dopóki nikt go nie zapyta, a 0.12 tylko nasłuchiwała.
* Działa barwa bieli żarówek Tuya. W 0.12 suwak nic nie zmieniał.
* `narzedzia/klucze.py` pobiera klucze z eWeLink, Xiaomi i Smart Life albo Tuya Smart, wczytuje je do tvhbox i sprawdza, co odpowiada. Zastępuje `klucze-ewelink.py`.
* `narzedzia/iot-skan.py` widzi nowsze urządzenia Tuya i podaje nazwy z routera.

## Co nowego w 0.12

* **Dom.** Gniazdka, żarówki, oczyszczacze i czujniki z domowej sieci na jednym panelu, podzielone na pokoje: Sonoff (eWeLink), Xiaomi, Tuya i Smart Life, Shelly, Tasmota, Yeelight, WLED, WiZ, TP-Link Kasa,
  a przez MQTT i Home Assistant także Zigbee, głowice grzejników i stacje pogodowe 433 MHz. Nowe urządzenia dochodzą same, niedostępne zostają z napisem „Brak połączenia od …”.
* **Aplikacje.** Małe programy z własnym panelem w stałej ramce, na telewizorze, w telefonie i w przeglądarce. Dodaje się je z pendrive'a, FTP, SFTP, UPnP, z adresu albo z komputera, a klucze i hasła zostają w domu.
  Jak napisać własną, mówi `APLIKACJE.md` w paczce źródeł.
* **Pogoda** jest pierwszą z nich: działa w tle i pokazuje temperaturę w pasku menu.
* **Ulubione** (gwiazdka): stacje, filmy, kanały, foldery i pozycje serwisów w jednym miejscu. **Kontynuuj**: niedokończone filmy z dowolnego źródła, od miejsca przerwania.
* `tvhbox.bin` jest mniejszy niż w 0.11.1, bo jądro jest mocniej spakowane. Zwolnione miejsce w SPI dostały dodane aplikacje. Start może przez to trwać o 2–3 sekundy dłużej.
* Firmware startowy jest ten sam co w 0.3. **Kto ma 0.3 albo nowszą, podmienia `tvhbox.bin` i `boot.scr` albo używa aktualizacji na stronie www.** Stary `tvhbox.txt` zostaje.

W 0.11.1: instalacja z pendrive'a przenosi do SPI wszystkie dane, świeży pendrive bierze ustawienia z SPI, komunikat o zaporze blokującej DLNA.
W 0.11: gry z komputera (Steam) i pady USB z nauką układu.
W 0.10: odbieranie z iPada i iPhone'a (AirPlay) oraz z Androida i Windows (DLNA).
W 0.9: wysyłanie radia, filmów i kanałów na głośnik Google, Chromecast i telewizor z Google Cast, dźwięk telewizora na głośniku.
W 0.8: opieka rodzicielska (tryb dziecka, kłódki, PIN i kod ratunkowy), hasło do strony www.
W 0.7: polskie serwisy (TVP, Polskie Radio, Open FM, RMF ON, Wolne Lektury, ARTE po polsku, Sejm), pobieranie filmów kilkoma połączeniami, dziewięć stylów wyglądu i edytor własnych.
W 0.6: praca bez serwera TVHeadend, kraj i język, serwisy z internetu według opisów, podcast albo API z samego adresu, kodowanie napisów według kraju, ostatnio otwierane na stronie Start.
W 0.5.3: oglądanie od początku na kanałach TVP, przewijanie transmisji z internetu, okładki z programu TV Emitela, komunikat o filmie z zabezpieczeniem DRM.
W 0.5.2: koniec z brakiem pamięci po włączeniu prądu, transmisje i przeglądanie w TVP VOD, zajętość pamięci w dzienniku.
W 0.5.1: obraz HEVC nie staje po zmianie kanału, obraz bez przycięcia przy 1280x720, zgody i ustawienia portali zostają po restarcie, strzałki i OK na kafelkach nadawcy,
TVP VOD i filmy MPEG-DASH, cztery kolorowe przyciski w menu.
W 0.5: portale nadawców (HbbTV) z własnym silnikiem stron i kolorowe klawisze. W 0.4: kreator kanałów dla pustego serwera, obrazki na kafelkach, kanały hybrydowe.
W 0.3.1: piloty podczerwieni (48 znanych i nauka dowolnego). W 0.3: menu z animacjami, program TV w trzech układach, nagrania, źródła filmów jak w Kodi, pilot w telefonie,
aktualizacja przez przeglądarkę, start z SPI bez pendrive'a.

## Zalecana kolejność

1. **Pendrive.** Wgraj obraz `tvhbox-lafrite-0.14.img.gz` (Etcher, Raspberry Pi Imager; kasuje zawartość pendrive'a) albo skopiuj pięć plików
   z folderu `pendrive/` na partycję FAT32. Z wersji 0.2.x wystarczy podmienić i dodać `boot.scr`, `tvhbox.bin`, `tvhbox-fw.bin`
   i `tvhbox-uboot.bin`, a swój `tvhbox.txt` zostawić (z `etap=1`).
2. **Start z pendrive'a** (`etap=1`). SPI zostaje bez zmian. Sprawdź obraz, dźwięk, menu i sieć.
   U-Boot producenta szuka systemu najpierw na eMMC, więc moduł eMMC z innym systemem na razie wyjmij.
3. **Próba firmware'u startowego.** Na telewizorze: Ustawienia → Start i aktualizacja → Zainstaluj w SPI z pendrive'a →
   „tvhbox i firmware startowy” → „Zrób próbę”. Oryginalny firmware wczyta nowy z pendrive'a do RAM i odda mu start. W SPI nic się nie zapisuje.
   Gdy tvhbox znów się pokaże i napisze „Próba firmware'u udana”, firmware działa na tej płytce.
   Gdy ekran zostanie czarny dłużej niż minutę, wyłącz i włącz zasilanie: płytka wróci do oryginalnego firmware'u.
4. **Zapis w SPI** z tego samego miejsca w menu. Najpierw powstaje na pendrivie `kopia-spi.bin` (całe 16 MB, sprawdzone odczytem), potem tvhbox razem z ustawieniami i danymi z pendrive'a,
   na końcu firmware startowy. Wersje pośrednie można pominąć: każdy plik jest kompletny. Nie wyłączaj wtedy zasilania. Po wszystkim pendrive można wyjąć.
   Tylko ten krok może unieruchomić płytkę: gdyby po nim nie wstała, potrzebny będzie komputer z Linuksem i przewód USB A–A (opis niżej).
   **Gdy firmware tvhbox (od 0.3) już jest w SPI**, menu to rozpoznaje: punkt 3 odpada, zapisywany jest sam tvhbox od 2 MB, a firmware startowy zostaje nietknięty.
5. **Skopiuj `kopia-spi.bin` na komputer.** Jest w niej firmware, z którym przyszła Twoja płytka.

Można też poprzestać na punkcie 2 i zawsze startować z pendrive'a albo w punkcie 4 wybrać „Sam tvhbox”: wtedy firmware producenta zostaje,
a pendrive z `boot.scr` i `tvhbox.txt` jest dalej potrzebny do startu.

## Pierwsze uruchomienie

1. **Kraj.** Zaznaczona jest Polska w Europie, więc wystarczy OK. Strzałkami wybiera się inny kraj albo inną część świata. Gdy telewizor poda przez CEC język swojego menu, zaznaczony jest pasujący kraj.
2. **Ustawienia kraju.** Obok widać godzinę, więc od razu wiadomo, czy strefa jest dobra.

   | Pozycja | Polska | Inne możliwości |
   |---|---|---|
   | Język menu | polski | angielski; kraje bez własnego tłumaczenia mają angielski |
   | Strefa czasowa | Europe/Warsaw | strefy wybranego kraju, UTC albo taka jak na serwerze TVHeadend |
   | Serwer czasu | pl.pool.ntp.org | dowolna nazwa lub adres, także `nazwa:port` |
   | Kodowanie napisów | Windows-1250 | 13 kodowań; UTF-8 jest rozpoznawane zawsze |
   | Język dźwięku | pol,qaa | kody ścieżek po przecinku; qaa to dźwięk oryginalny |

3. **Serwer TVHeadend.** Klient sam szuka go w sieci. Można wpisać adres, użytkownika i hasło albo wybrać „Nie mam serwera TVHeadend”.

Kto nie ma pilota pod ręką, może użyć `http://<adres>/remote` w telefonie; adres jest na dole ekranu. Ekrany można otworzyć jeszcze raz: Ustawienia → Start i aktualizacja.

## Bez serwera TVHeadend

| Przycisk na planszy | Co robi |
|---|---|
| Pomiń | otwiera Start, a serwera szuka dalej w tle; gdy się odezwie, wracają zakładki telewizji |
| Nie mam serwera | przestaje go szukać; włącza się to z powrotem w Ustawienia → TVHeadend → Serwer TVHeadend |
| Ustawienia | adres serwera, użytkownik i hasło, sieć |

Zakładki Program, Filmy, Seriale i Nagrania pochodzą z serwera, więc bez niego ich nie ma. Telewizja pokazuje wtedy kanały z list M3U i Xtream Codes; gdy nie ma żadnej, OK dodaje listę iptv-org wybranego kraju.

## Serwisy z internetu

Źródła → Serwisy z internetu albo półka na stronie Start.

| Serwis | Co jest w środku |
|---|---|
| Radio internetowe | radio-browser.info: popularne w kraju, gatunki, kraje, wyszukiwanie; na ekranie jest tytuł utworu, jeśli stacja go nadaje |
| Telewizja internetowa | listy iptv-org: Twój kraj, filmy, wiadomości, sport, muzyka i inne |
| Portale telewizyjne | tylko w Polsce: TVP VOD i CDA jako aplikacje HbbTV, bez anteny (we Włoszech RaiPlay) |
| Podcasty | najpopularniejsze w kraju według Apple i wyszukiwarka fyyd.de |
| Archiwum Internetu | kino nieme, komedie, film noir, kreskówki, książki czytane (osobno po polsku), koncerty, wyszukiwanie; film ma zwykle kilka plików, najmniejszy jest pierwszy |
| Arte, ARD, ZDF i inne | programy niemieckich i francuskich telewizji publicznych z mediathekviewweb.de; część działa tylko w swoim kraju |
| PeerTube | filmy z niezależnych serwerów, wyszukiwarka sepiasearch.org |
| hearthis.at | sety i utwory DJ-ów |

Tylko gdy w Ustawienia → Kraj i język wybrana jest Polska:

| Serwis | Co jest w środku |
|---|---|
| TVP | kanały na żywo razem z regionalnymi, powtórki z ostatnich dni, filmy, seriale, programy, dokumenty, teatr, dla dzieci, wyszukiwanie; TVP Sport: transmisje i nagrania; odnowione cyfrowo filmy i seriale |
| Polskie Radio | stacje na żywo, audycje z ostatnich dni, podcasty |
| Open FM | kilkaset stacji według nastroju i gatunku, a także Radio ZET, Antyradio i TOK FM |
| RMF ON | RMF FM, RMF Classic, RMF Maxx i stacje muzyczne według gatunku |
| Wolne Lektury | audiobooki według epok i gatunków, wyszukiwanie |
| ARTE po polsku | filmy, seriale, dokumenty i koncerty z polskimi napisami |
| Sejm | dzisiejsze posiedzenia i komisje na żywo, nagrania |
| Telewizja internetowa → Polskie bez logowania | kanały, które ich nadawcy udostępniają bez konta |

Nie ma tu serwisów, które wymagają konta albo mają zabezpieczenie DRM (Polsat Box Go, Player, Canal+, WP Pilot, Ninateka, 35mm.online), ani takich, które udostępniają cudze filmy bez zgody.

Żaden z nich nie wymaga konta. „Szukaj” pyta o tekst; wygodniej wpisać go w telefonie. „Pokaż dalsze” na końcu listy pobiera następną stronę. Zapytania idą prosto z La Frite, więc serwis widzi Twój adres IP, tak samo jak wtedy, gdy otwierasz go w przeglądarce.

### Własny serwis: od adresu do opisu

Nie ma otwartej bazy, z której dałoby się wprost odtwarzać dowolny serwis: istniejące opisy API (np. APIs.guru) mówią programistom, o co można zapytać, ale nie, które pole jest nagraniem. Dlatego są dwie drogi:

1. **Adres podcastu albo API** (Źródła → Dodaj źródło → „Podcast (RSS) albo API serwisu (JSON)” albo `http://tvhbox.local/`). tvhbox szuka w odpowiedzi listy, której pozycje mają tytuł i adres nagrania.
   Tak otwiera się na przykład kanał RSS podcastu, `https://all.api.radio-browser.info/json/stations/bytag/jazz?limit=100` albo `https://api-v2.hearthis.at/feed/?type=popular&count=20`.
2. **Opis** w pliku `serwisy.json`, gdy trzeba kilku zapytań, menu, wyszukiwania albo stronicowania. Mówi, skąd pobrać listę i gdzie w odpowiedzi jest tytuł, obrazek i adres nagrania.

Wbudowane opisy są w pliku `gui/dane/serwisy.json` w paczce źródeł i nadają się na wzór. Swój plik `serwisy.json` można podać na dwa sposoby:

* z internetu: Źródła → Dodaj źródło → Opisy serwisów z własnego adresu albo `http://tvhbox.local/`. Wystarczy plik w repozytorium GitHub (adres `raw.githubusercontent.com/...`).
  tvhbox pobiera go po wpisaniu adresu i potem raz dziennie, a ostatnią dobrą wersję ma u siebie,
* na pendrivie startowym, obok `tvhbox.txt`.

Serwis z takim samym `id` zastępuje wbudowany, inne są dodawane. `"builtin": false` chowa wszystkie wbudowane. Przykład:

    {"version": 1, "services": [{
      "id": "moje", "icon": "film",
      "name": {"pl": "Moje filmy", "en": "My films"},
      "vars": {"api": "https://example.org/api"},
      "menu": [
        {"name": "Nowe", "url": "{api}/films?page={page}", "view": "filmy"},
        {"name": "Szukaj", "icon": "search", "ask": true, "url": "{api}/films?q={q:url}&page={page}", "view": "filmy"}],
      "views": {
        "filmy": {"list": "items", "page": 20, "title": "{title}", "image": "{poster}", "info": "{year}[  ·  {length:time}]", "play": "{stream}", "kind": "video"}}
    }]}

**Serwis**: `id`, `name` i `info` (tekst albo teksty w kilku językach; tak samo tytuły i dopiski w widokach), `icon` (radio, tv, film, music, podcast, search, star, kids, news, sport, book, series, culture), `countries` (np. `["PL"]`: pokazuj tylko tam),
`vars` (własne skróty), `map` (inne oznaczenia krajów, np. `{"cc": {"gb": "uk"}}`), `agent` i `referer` (nagłówki, gdy serwis ich wymaga), `menu`, `views`.

**Pozycja menu** ma jedno z pięciu: samo `view` (lista wpisana w widoku, patrz `data`), `url` (lista z odpowiedzi serwisu; z `view` czyta ją według widoku, a bez niego pola rozpoznaje sam; `"ask": true` najpierw pyta o tekst), `m3u` (lista M3U), `hbbtv` (aplikacja HbbTV) albo `play` (od razu gra).

**Widok** mówi, jak czytać odpowiedź JSON, RSS albo Atom:

| Pole | Znaczenie |
|---|---|
| `list` | gdzie jest lista, np. `result.items`; `zones.*.items` zbiera listy ze wszystkich pozycji `zones`; w RSS nazwa znacznika, np. `item`; bez niego cała odpowiedź jest listą |
| `data` | lista wpisana od razu w opisie, bez pobierania czegokolwiek |
| `title`, `image`, `info`, `date`, `size`, `subs` | tytuł, obrazek, dopisek, data, rozmiar w bajtach, plik z napisami |
| `play` | adres nagrania |
| `resolve` | gdy adres trzeba dopiero pobrać: `{"url": "...", "play": ["pole", "pole zapasowe"]}`; `"deny": {"geo": "pole", "drm": "pole"}` mówi, po czym poznać blokadę kraju i DRM |
| `open` | gdy pozycja jest katalogiem: `{"view": "...", "url": "...", "vars": {...}}`; zamiast `url` może być `resolve`; z `only` tylko niektóre pozycje są katalogami, a reszta gra |
| `join` | druga lista, z której bierze się resztę danych: `{"url": "...", "list": "...", "by": "id", "key": "{.}", "as": "s"}`; jej pola to potem `{s.nazwa}` |
| `kind` | video, audio, radio, live albo image |
| `page` | ile pozycji ma strona; gdy przyjdzie tyle samo, na końcu jest „Pokaż dalsze” |
| `next` | adres następnej strony, gdy wynika z odpowiedzi, np. z daty ostatniej pozycji |
| `only`, `not` | które pozycje pokazać, a które pominąć: `{"field": "name", "ends": [".mp4"]}`, `is` (równe), `has` (zawiera), a samo `field` znaczy „jest i nie jest puste”; kilka warunków w `[ ]` |
| `sort` | `title`, `size` albo `date` |
| `skip` | 1: gdy lista ma jeden katalog, otwórz go od razu |
| `icon` | ikona pozycji bez obrazka |

**Szablony**: `{pole}`, `{a.b.0.c}` w głąb odpowiedzi, `{a??b}` pierwsze niepuste, `{pole:url}` i `{pole:path}` do adresu, `{pole:time}` czas z sekund, `{pole:country}` nazwa kraju z kodu,
`{pole:size}` rozmiar z bajtów, `{pole:day}` i `{pole:clock}` dzień i godzina z daty, `{pole:noq}` adres bez parametrów, `{pole:320x180}` adres obrazka z miejscem na rozmiar; kilka po kolei: `{pole:noq:url}`.
Z tablicy: `{typy.[id=5].nazwa}` i `{typy.[nazwa~sport].adres}` wybierają pozycję po polu, `{adresy.[~.m3u8]}` napis po fragmencie, a `{/a.b}` liczy się od początku odpowiedzi.
Tekst w nawiasach `[ ]` w tytule i dopisku znika, gdy pole w środku jest puste. Znane są też `{CC}` i `{cc}` (kraj), `{country}`, `{lang}`, `{q}` (wpisany tekst), `{page}`, `{page0}`, `{offset}`, `{today}`, `{today-1}` (daty), `{zone}` (strefa, np. +0100), `{#}` (numer pozycji), `{.}` (cała pozycja) i `{self}` (adres tej listy).
W RSS nazwy podaje się bez przedrostka (`{duration}`, nie `itunes:duration`), atrybut to `{enclosure@url}`, a pole całego kanału `{channel/title}`.
Adresy nagrań muszą zaczynać się od `http://` albo `https://`.

## Start z własnym firmware'em

Kolejność przy włączeniu zasilania:

1. polecenie jednorazowe: Ustawienia → Start i aktualizacja → Uruchom inny system (USB, eMMC, sieć LAN, menu U-Boota) albo te same przyciski na stronie www,
2. włożony pendrive tvhbox z `etap=1`: start z pendrive'a, więc start z USB dalej działa. Z `etap=3` startuje wersja z SPI, a pendrive podaje tylko ustawienia
   (zmiana na ekranie: „Pierwszeństwo startu: pendrive czy SPI”),
3. tvhbox z SPI,
4. gdy w SPI nie ma dobrego tvhbox albo trzy razy z rzędu nie doszedł do działania: inny system z USB, potem z eMMC, na końcu menu.

Inny system na włożonym pendrivie (np. Armbian) nie startuje sam. Wybierz go poleceniem jednorazowym albo naciśnij **Esc na klawiaturze USB**
w ciągu dwóch sekund po pokazaniu się logo. Menu ma tvhbox, USB, eMMC, sieć LAN (PXE), listę wszystkich znalezionych systemów, ustawienia UEFI,
„eMMC jako dysk USB dla komputera” i konsolę U-Boota. Piloty w tym menu nie działają, bo uruchamia je dopiero tvhbox.

## Gdy płytka nie wstaje po zapisie firmware'u

Sam pendrive tego nie naprawi. Przycisk U-Boot na płytce (K11) włącza w układzie tryb USB, w którym płytka czeka na polecenia z komputera.
Potrzebny jest komputer z Linuksem i przewód USB A–A:

1. Odłącz zasilanie. Jeden koniec przewodu włóż do komputera, drugi do lewego gniazda USB płytki, tego przy odbiorniku podczerwieni.
2. Trzymaj przycisk podczas podłączania. `lsusb` na komputerze pokaże urządzenie `1b8e:c003`.
3. Na komputerze:

       sudo apt install python3-usb python3-setuptools dfu-util git wget
       git clone https://github.com/libre-computer-project/pyamlboot.git
       cd pyamlboot

4. Wybierz jedno:
   * **Oryginalny firmware producenta** z internetu do SPI: `sudo ./run.sh aml-s805x-ac firmware-update`
   * **Firmware tvhbox bez zapisu**, prosto z komputera do pamięci RAM: `sudo python3 boot.py --timeout 60 --board-files /ścieżka/do/ratunek aml-s805x-ac`
     (folder `ratunek/` z tej paczki). Włóż przy tym pendrive tvhbox do drugiego gniazda. Gdy tvhbox wstanie, wybierz
     Ustawienia → Start i aktualizacja → „Przywróć firmware z kopii SPI”.
     Kto ma taki przewód, może tak wypróbować cały firmware jeszcze przed zapisem do SPI.

Jeśli tvhbox działa, a chcesz tylko wrócić do firmware'u producenta, wystarczy to ostatnie polecenie z menu i pendrive z `kopia-spi.bin`.
Całe SPI z kopii przywraca się z konsoli U-Boota:

    load usb 0:1 0x0a000000 kopia-spi.bin
    sf probe
    sf update 0x0a000000 0 0x1000000

## Obsługa

| Klawisz | Podczas oglądania |
|---|---|
| góra/dół, P+/P- | następny i poprzedni kanał z ostatnio wybranej listy (jej nazwa jest na pasku kanału) |
| OK | lista kanałów |
| lewo | poprzednio oglądany kanał |
| prawo | pasek z programem, a drugi raz: opis, ścieżka dźwięku, napisy, nagrywanie, wysłanie na inny ekran lub głośnik |
| wróć | strona Start |
| cyfry | numer kanału |
| czerwony | portal nadawcy (HbbTV) |
| zielony, żółty, niebieski | dla strony nadawcy, a gdy ona ich nie używa: Start, dźwięk, napisy |

Na stronach „wróć” albo „góra” z pierwszego wiersza przechodzi na zakładki, a „wróć” jeszcze raz wraca do telewizji.
Klawiatura USB działa tak samo (strzałki, Enter, Esc). Na padzie krzyżak to strzałki, dolny przycisk to OK, prawy to „wróć”, a Start otwiera menu.
Wyłączenie telewizora usypia klienta, a włączenie go budzi.

**Telewizja.** Cztery układy listy, przełączane u góry strony:

* **Kategorie**: grupy (tagi) z TVHeadend i „Wszystkie”.
* **Źródła**: kanały z dodanych list M3U i Xtream Codes, z ich własnymi grupami.
* **Radio**: stacje radiowe z serwera i z list, bez mieszania z telewizją.
* **Teraz leci**: Filmy, Seriale, Bajki i dla dzieci, Wiadomości, Sport, Rozrywka, Muzyka, Dokument i nauka, Publicystyka, Kultura, Hobby i poradniki.
  Grupy zmieniają się same razem z audycjami. Rodzaj pochodzi z programu TV z serwera, a gdy go tam nie ma, z tytułu, nazwy kanału i jego kategorii.
  Czego nie da się rozpoznać, trafia do „Pozostałe”.

Kanał+ i kanał- chodzą po liście, z której kanał został wybrany, więc po wejściu w „Wiadomości” przełączają tylko kanały, na których są teraz wiadomości.

**Program.** Siatka, „Teraz i potem”, „Kanał po kanale”. OK na audycji: oglądaj, nagraj, nagraj serię, przypomnij.

**Filmy i Seriale.** Wybrane z programu TV na najbliższe dni, z podpowiedziami według rodzajów, które oglądasz. Tę statystykę ma tylko to urządzenie.

**Nagrania.** Nagrane, zaplanowane, serie, przypomnienia, nieudane. Nagrywa serwer TVHeadend, więc użytkownik musi mieć tam prawo do nagrywania.

**Źródła.** Pendrive'y i serwery UPnP/DLNA pojawiają się same. Resztę dodaje się na telewizorze („Dodaj źródło”) albo wygodniej na `http://tvhbox.local/`:

| Rodzaj | Adres |
|---|---|
| FTP | `192.168.1.5` albo `192.168.1.5:2121/filmy` |
| SFTP | `192.168.1.5` albo `192.168.1.5/home/jan/filmy` |
| iptv-org | wybór listy: Twój kraj, inny kraj, Twój język albo wszystkie według kategorii, języka i kraju |
| M3U | dowolny adres `http://` lub `https://` |
| Xtream Codes | `http://serwer:8080`, użytkownik, hasło |
| Podcast albo API | adres kanału RSS albo odpowiedzi JSON z listą nagrań |
| Opisy serwisów | adres pliku `serwisy.json`, opis formatu jest wyżej |

Listy iptv-org zbierają strumienie dostępne publicznie. Część bywa wyłączona albo działa tylko w swoim kraju; klient pisze wtedy, że kanału nie da się otworzyć.
SFTP zapamiętuje klucz serwera przy pierwszym połączeniu i odmawia, gdy klucz się zmieni. Film zapamiętuje miejsce przerwania.

## Dom: gniazdka, żarówki, czujniki

Zakładka Dom pojawia się po pierwszym otwarciu: Aplikacje → Dom, klawisz „Dom” na pilocie w telefonie albo `http://tvhbox.local/dom`.

Urządzenia, które się ogłaszają, wchodzą same do grupy „Nowe”. Pozostałe znajduje Urządzenia → Szukaj urządzeń. Menu (albo Info) na karcie otwiera szczegóły: tam wybiera się pokój, nazwę i ikonę.
OK na karcie włącza i wyłącza, P+ i P- zmieniają jasność.

| Urządzenia | Co jest potrzebne |
|---|---|
| Shelly, Tasmota, WLED, WiZ, TP-Link Kasa (starsze, bez konta Tapo) | nic; hasło ustawione w Shelly lub Tasmocie wpisuje się w szczegółach |
| Yeelight | w aplikacji Yeelight włącz „Sterowanie w sieci LAN” |
| Sonoff | w eWeLink włącz „Sterowanie LAN” przy urządzeniu; potrzebny jest jego klucz: `python3 klucze.py sonoff` |
| Xiaomi (oczyszczacze, nawilżacze, żarówki, wentylatory…) | token: Urządzenia → Konto Xiaomi (kod QR) albo `python3 klucze.py xiaomi` |
| Smart Life, Tuya Smart i marki, które korzystają z Tuya (Setti+, LSC i wiele innych) | klucz lokalny: Urządzenia → Konto Smart Life (kod użytkownika i kod QR) albo `python3 klucze.py tuya`. Aplikacje samych marek kluczy nie wydają: usuń urządzenie z takiej aplikacji i dodaj je do Smart Life albo Tuya Smart. Po każdym przeniesieniu klucz jest nowy |
| Zigbee, ESPHome, stacje pogodowe 433 MHz (rtl_433) | serwer MQTT w domu: Urządzenia → MQTT, adres, użytkownik, hasło |
| Wszystko, co jest w Home Assistant | Urządzenia → Home Assistant: adres i token długoterminowy (profil → Zabezpieczenia). Pomieszczenia przychodzą razem z urządzeniami |
| Czujnik, który podaje pomiary w JSON (ESPEasy, sensor.community, własny układ) | Urządzenia → Czujnik z adresu |

* **Logowanie kodem QR.** Xiaomi: kod otwiera na telefonie stronę Xiaomi, tam się logujesz i potwierdzasz; tvhbox nie widzi hasła. Smart Life albo Tuya Smart: kod użytkownika znajdziesz w aplikacji
  (Ja → ⚙ → Konto i bezpieczeństwo), a kod QR skanujesz w niej przez + → Skanuj. Zgoda nosi nazwę „Home Assistant”, bo tvhbox korzysta z tego samego logowania; jego ustawienia czyta z GitHuba przy każdym logowaniu, a zgodę cofa po pobraniu kluczy.
* **Na komputerze** to samo robi `klucze.py` z folderu `narzedzia` tej paczki, także dla eWeLink: loguje się na konto, wczytuje klucze do tvhbox i pokazuje, które urządzenia odpowiadają. Kluczy nie wypisuje.
* **Plik z kluczami** (`klucze.py --plik`, tokeny Xiaomi jako tekst albo JSON, `devices.json` z tinytuya) wczytasz na `http://tvhbox.local/dom` → Klucze z pliku. Potem można go skasować.
* Starsze urządzenia Tuya przyjmują tylko jedno połączenie. Gdy panel pokazuje „nie odpowiada”, zamknij aplikację w telefonie.
* Klucze zostają w pamięci tvhbox (pendrive startowy albo SPI). Panel, strona www ani dziennik ich nie pokazują, a tvhbox nigdzie ich nie wysyła. Leżą tam zwykłym tekstem, jak hasła do źródeł.
* Polecenia idą prosto do urządzenia w domowej sieci, więc działają też bez internetu. Wyjątek: za pierwszym razem opis nowego modelu Xiaomi jest pobierany z miot-spec.org.
* **Brak połączenia** pokazuje godzinę i ostatni znany stan. Gdy urządzenie wróci, karta odżyje sama.
* Temperatura z dowolnego czujnika może stać w pasku menu: szczegóły → Temperatura w pasku menu.
* Co jest w sieci i jak się ogłasza, pokazuje `narzedzia/iot-skan.py` (tylko czyta, działa na komputerze z Pythonem).
* Zamki są tylko do odczytu, a alarmów panel nie pokazuje.
* **Dziecko** widzi Dom i aplikacje dopiero po zdjęciu kłódki. Gdy strona www ma hasło, bez logowania można przełączać, ale nie zmieniać nazw, pokoi i kluczy.
* Wagi i termometry Bluetooth nie zadziałają, bo La Frite nie ma Bluetootha. Można je dodać przez Home Assistant albo ESPHome.

## Aplikacje

Strona Aplikacje pokazuje wbudowane (Dom, Pogoda) i dodane. Każda działa w osobnym, zamkniętym procesie i ma własny limit pamięci. Zanim dojdzie nowa, tvhbox wymienia, o co prosi: sieć domowa, nazwy serwerów, praca w tle.

| Skąd | Jak |
|---|---|
| pendrive | plik `.js` w głównym folderze albo w `aplikacje`: Aplikacje → Dodaj aplikację |
| FTP, SFTP, UPnP | OK na pliku `.js` na stronie Źródła |
| adres | Aplikacje → Z adresu www |
| komputer | `http://tvhbox.local/` → Aplikacje → Wybierz plik .js |

* Dodane aplikacje zapisują się na stałe: na pendrivie startowym albo w osobnym miejscu w SPI (384 KB po spakowaniu). Instalacja z pendrive'a do SPI przenosi je razem z danymi.
* **Kopia danych** aplikacji, np. kluczy i pokoi z Domu: Menu na aplikacji → „Zapisz dane na pendrivie (hasło)” albo „Kopia danych” na stronie www. Plik jest zaszyfrowany hasłem; bez niego nie da się go otworzyć.
* Powrót do 0.11.1 lub starszej w SPI kasuje dodane aplikacje, bo zajmują miejsce, którego tamten plik potrzebował.
* **Pogoda** pyta raz o miejscowość. Dane: [Open-Meteo.com](https://open-meteo.com/), licencja CC BY 4.0, do użytku niekomercyjnego bez klucza. Wychodzą tam tylko współrzędne miejscowości.

## Sklepik i dodatki

Dodatek to aplikacja, która wymienia dane z tvhbox. Instaluje się go i usuwa na stronie Sklepik, a otwiera na stronie Aplikacje.

* **Instalacja:** Sklepik → dodatek → Zainstaluj. Najpierw widać, o co prosi: co przeczyta, co zmieni i z czym się połączy.
* **Własny lub cudzy sklepik:** Sklepik → Dodaj sklepik. Adres najwygodniej wkleić na `http://tvhbox.local/sklepik`; dla GitHuba wystarczy strona projektu. Sklepiku z pendrive'a szukaj w tym samym oknie. Mieści się ich 11 oprócz wbudowanego.
* **Sprawdzanie:** dodatek z inną sumą kontrolną niż w spisie, z błędem w opisie albo dla nowszej wersji tvhbox zostaje na liście z podanym powodem, ale nie da się go zainstalować. tvhbox nie ocenia, czy kod jest uczciwy:
  sprawdza tylko, czy pasuje, i pilnuje, żeby dodatek nie robił więcej, niż mu pozwolono. Instaluj więc z miejsc, którym ufasz.
* **Aktualizacje:** nowsza wersja w sklepiku pojawia się w dziale „Do aktualizacji”. Nic nie aktualizuje się samo.
* **Stacje z dodatków** są w Telewizja → Radio i w Telewizja → Źródła. Program dopisany przez dodatek widać tylko tam, gdzie serwer nie ma własnego.
* **Kalendarz i inne pliki** dodatku są pod `http://tvhbox.local/apl/<nazwa>/`, bez hasła i tylko w domowej sieci. Kalendarz Próbnika: `http://tvhbox.local/apl/probnik/tvhbox.ics`.
* **Radio DAB+:** `narzedzia/dab.js` dodaje stacje z odbiornika SDR. Sygnał dekoduje program `welle-cli` na komputerze, także przez `rtl_tcp`. Wczytaj plik na stronie dla dewelopera albo na `http://tvhbox.local/#aplikacje`.
  Sprawdziłem go z udawanym `welle-cli`, nie z prawdziwym odbiornikiem.
* Jak napisać własny dodatek i sklepik: `APLIKACJE.md`.

## Napisy z mowy i lektor

La Frite sama tego nie policzy. Robi to telefon z Androidem albo komputer w domu, włączony w czasie oglądania. Wystarczy jedno z nich.

Najpierw na telewizorze: Sklepik → Napisy z mowy → Zainstaluj.

**Telefon** (Android 7 albo nowszy)

1. Skopiuj do niego `tvhbox-napisy.apk` (osobny plik obok tej paczki) i otwórz. Android zapyta, czy wolno instalować z tego źródła, a Play Protect może ostrzec, że nie zna autora. Działa też `adb install tvhbox-napisy.apk`.
2. Otwórz aplikację i naciśnij „Uruchom”. Sama znajdzie tvhbox. Za pierwszym razem pobierze 126 MB modeli, a potem 28 MB na każdy nowy język programu.
3. Naciśnij „Nie usypiaj tej aplikacji”. Bez tego Android może ją zatrzymać przy zgaszonym ekranie.
4. Lektor mówi głosami, które telefon ma u siebie. Gdy nie ma polskiego, doinstaluj go: przycisk „Głosy lektora w telefonie”.

Gdy przez 2 godziny nic nie gra, aplikacja się wyłącza, żeby nie zużywać baterii. Wtedy wystarczy „Uruchom” albo ten sam przycisk na stronie `http://tvhbox.local/apl/napisy/` (prowadzi do niej kod QR: Aplikacje → Napisy z mowy → Kto rozpoznaje).

**Komputer** (sprawdzone na Linuksie z Pythonem 3.13)

```
curl -O http://tvhbox.local/apl/napisy/napisy.py
python3 napisy.py
```

Ten sam plik jest w paczce: `narzedzia/napisy.py`. Gdy nazwa `tvhbox.local` nie działa, podaj adres: `python3 napisy.py 192.168.1.20`. Za pierwszym razem program pyta, czy zainstalować biblioteki
we własnym folderze (`~/.local/share/tvhbox-napisy`, 250 MB), i pobiera modele.

| Ustawienie na telewizorze | Co robi |
|---|---|
| Na jaki język | domyślnie język menu; ten sam co w programie daje napisy bez tłumaczenia, np. dla niedosłyszących |
| Lektor | czyta przetłumaczone napisy; oryginał cichnie do 25%, głos i tło można zmienić |
| Opóźnienie obrazu | dobiera się samo, na początek 7 s; przy „bez opóźnienia” napis rośnie w trakcie mówienia i zjawia się po 1–4 s |
| Skąd tekst | napisy kanału zapisane jako tekst, a gdy ich nie ma: mowa. Napisów, które kanał nadaje jako obrazki (zwykłe DVB), dodatek nie przeczyta |
| Dokładność | szybka: 10 języków, 98 MB do pobrania; dokładna: 25 języków, 466 MB. Na komputerze zajmują razem z tłumaczeniem i głosem 0,8 i 1,3 GB pamięci. Bez wyboru komputer decyduje sam, a telefon bierze szybką |

* **Która dokładność:** w moich próbach dokładna myliła 1–6% słów, a szybka 3–10%, przy głośnym szumie 16%. Na telefonie z 8 GB pamięci albo na komputerze warto włączyć dokładną.
* **Języki:** szybka zna polski, niemiecki, angielski, francuski, hiszpański, włoski, chorwacki, białoruski, rosyjski i ukraiński. Dokładna zna wszystkie duże języki Unii, rosyjski i ukraiński, ale nie białoruski. Języka programu nie trzeba podawać.
* **Prywatność:** dźwięk nie wychodzi z domu. Do internetu oba programy sięgają tylko po modele (GitHub, npm, a komputer przy rzadszych językach także serwer Mozilli) i biblioteki (PyPI). Zbieranie danych o użyciu, które ma jedna z bibliotek (ONNX Runtime), jest wyłączone.
* **Pamięć:** modele wczytują się zaraz po połączeniu. Gdy przez 10 minut nic nie gra, oba programy oddają pamięć.
* **Próba na komputerze bez telewizora:** `python3 napisy.py --plik film.mp4 --na pl --glos` wypisuje napisy i zapisuje głos lektora obok filmu. Potrzebny jest `ffmpeg`.
* **Uruchamianie na komputerze po zalogowaniu:** `python3 napisy.py --autostart`, a `--bez-autostartu` to cofa. Wszystko usuwa skasowanie folderu `~/.local/share/tvhbox-napisy`.
* Przy grach z komputera i w portalach nadawców napisów z mowy nie ma.
* **Z czego to jest zrobione:** rozpoznawanie sherpa-onnx z modelami NVIDIA (FastConformer, Parakeet TDT v3), tłumaczenie modelami z Firefoksa (fxtranslate), głos Piper na komputerze, a w telefonie jego własny. Tłumaczenie z niemieckiego na polski
  idzie przez angielski, więc zdarzają się potknięcia.

## Ulubione i Kontynuuj

* **Dodawanie:** strzałka w prawo na stacji, filmie, folderze albo serwisie → „Dodaj do ulubionych”. Szybciej: żółty przycisk. W czasie odtwarzania: menu odtwarzacza, a przy kanale telewizji menu kanału. W telefonie: gwiazdka.
* **Zakładka z gwiazdką** ma półki: Kontynuuj, Radio i muzyka, Telewizja i transmisje, Filmy, Serwisy, katalogi i gry. Mieści 120 pozycji, a Kontynuuj 24 ostatnie.
* **Kontynuuj** zbiera same filmy i nagrania z internetu, pendrive'ów i serwerów. Kanałów na żywo tam nie ma. Obejrzany do końca znika, a „Usuń z tej listy” wyrzuca wcześniej.
* Obie listy przeżywają restart, a te z tvhbox w SPI także wyjęcie pendrive'a. Dziecko widzi tylko to, co samo dodało i co jest odblokowane.
* Nie da się zapamiętać adresów podpisanych na kilka godzin (część serwisów). tvhbox pisze wtedy dlaczego; dodaj zamiast tego folder albo serwis.

## Głośniki i ekrany w domu (Google Cast)

Głośniki Google i Nest, Chromecast, telewizory z Android TV i Google TV oraz inne urządzenia z Google Cast pojawiają się same, gdy są włączone i w tej samej sieci.

| Co zrobić | Na telewizorze | W telefonie |
|---|---|---|
| Włączyć radio, podcast, film lub kanał internetowy na innym urządzeniu | Zaznacz pozycję, strzałka w prawo → Graj na… | Kanały → Radio albo Źródła → ikona przy stacji |
| Wysłać kanał telewizji | Podczas oglądania dwa razy strzałka w prawo → Graj na innym ekranie lub głośniku; albo Program → OK na audycji → Graj na… | Okno audycji → Graj na…, albo ikona u góry → Wyślij tu to, co na telewizorze |
| Przenieść film w trakcie | Podczas filmu strzałka w dół → Graj na innym ekranie lub głośniku. Tam zacznie się od tego samego miejsca, a tu ucichnie | Ikona u góry → Wyślij tu to, co na telewizorze |
| Wysłać nagranie z TVHeadend | Nagrania → OK → Graj na… | Nagrania → Graj na… |
| Pauza, głośność, zatrzymanie, ostatnia stacja | Strona Start → półka „Głośniki i ekrany w domu” | Ikona u góry (świeci, gdy coś gra) |
| Dźwięk telewizora na głośniku | Podczas oglądania dwa razy strzałka w prawo → Gdzie ma grać dźwięk; albo Ustawienia → Obraz i dźwięk → Wyjście dźwięku | Ikona u góry → Przenieś tu dźwięk telewizora |

Dobrze wiedzieć:

* **Radio i zwykłe pliki** (MP3, AAC, MP4, WebM) urządzenie pobiera wprost od nadawcy, a tvhbox tylko nim steruje. Reszta przechodzi przez tvhbox: kanały z anteny, transmisje HLS, MKV, pliki z pendrive'a i z domowych serwerów.
  Obraz nie jest wtedy kodowany od nowa, dźwięk zamienia się na AAC stereo.
* **Czego nie da się wysłać:** kanałów z obrazem MPEG-2, starych filmów DivX i WMV oraz treści z zabezpieczeniem DRM. Kanały HEVC (polska DVB-T2) wymagają urządzenia, które umie HEVC: telewizory 4K i Chromecast z Google TV umieją, Chromecast do 3. generacji nie.
  Na sam głośnik idzie dźwięk każdego kanału.
* **Dźwięk telewizora na głośniku** gra z opóźnieniem około pół sekundy i o tyle samo czeka obraz. Gdy mimo to się rozjeżdża, popraw „Głośnik względem obrazu”. Klawisze głośności sterują wtedy głośnikiem.
  Do gier i portali HbbTV lepiej zostawić dźwięk w telewizorze.
* **Kanał na drugim ekranie** to osobne połączenie z TVHeadend, więc zajmuje tuner jak każdy dodatkowy telewizor. Zwalnia się dwie minuty po tym, jak drugie urządzenie przestanie pobierać.
* **Urządzenia nie widać:** niektóre routery nie przepuszczają rozgłaszania między Wi-Fi a kablem. Wtedy wpisz jego adres: „Dodaj po adresie IP” na telewizorze albo na stronie www. Adres jest w aplikacji Google Home, w ustawieniach urządzenia.
* **W trybie dziecka** nie ma wysyłania z telewizora, a z telefonu idą tylko odblokowane kanały.
* **W drugą stronę**, z telefonu na tvhbox, Google Cast się nie uda: odbiornik musi mieć certyfikat Google. Zostają AirPlay i DLNA, opisane niżej.

## Z telefonu, tabletu i komputera na tvhbox

| Skąd | Jak | Co przechodzi |
|---|---|---|
| iPad 1 i inne starsze urządzenia Apple | przycisk AirPlay → tvhbox | muzyka, filmy, zdjęcia |
| Nowszy iPhone i iPad, Mac, iTunes | przycisk AirPlay → tvhbox | dźwięk |
| Android | aplikacja z DLNA, np. BubbleUPnP → urządzenie odtwarzające: tvhbox | filmy, muzyka, zdjęcia |
| Windows | prawy przycisk na pliku → polecenie Cast to Device, po polsku „Rzutuj na urządzenie” lub podobnie → tvhbox | filmy, muzyka, zdjęcia |

* Uśpiony tvhbox sam się budzi i włącza telewizor. Po zakończeniu wraca kanał, który był wcześniej.
* **Pilot:** OK to pauza, Stop i Wróć kończą. Przy muzyce z AirPlay OK, P+ i P- sterują iPadem: pauza, następny i poprzedni utwór. Zdjęcie znika po naciśnięciu dowolnego klawisza.
* Głośność ustawiona na telefonie działa tylko na czas odtwarzania.
* Muzyka z AirPlay gra z opóźnieniem około półtorej sekundy, tak jak w innych odbiornikach. Zgubione pakiety Wi-Fi tvhbox zamawia ponownie.
* **Czego nie będzie:** kopii ekranu iPhone'a (Apple szyfruje ją zabezpieczeniem FairPlay), filmów kupionych w iTunes i obrazu z aplikacji z DRM.
* Może wysyłać każdy, kto jest w domowej sieci. W trybie dziecka odbieranie jest wyłączone, a tvhbox znika z listy na telefonach.
* Nazwa na liście to `nazwa` z `tvhbox.txt`, a gdy jej nie zmieniono: tvhbox.

## Gry z komputera (Steam)

Gra działa na komputerze ze Steamem, a tvhbox odbiera obraz i dźwięk i oddaje komputerowi przyciski pada, klawiaturę i mysz. Potrzebne są: komputer włączony i zalogowany do Steama,
Remote Play włączone w ustawieniach Steama i ta sama sieć domowa. Komputer najlepiej podłączyć kablem.

1. **Źródła → Gry z komputera (Steam).** Komputery pojawiają się same. Gdy Twojego nie widać, wybierz „Podaj adres” i wpisz jego adres.
2. **OK na komputerze.** Za pierwszym razem telewizor pokazuje czterocyfrowy kod, a Steam na komputerze okno, w które się go wpisuje.
3. Na telewizorze otwiera się Big Picture z Twoją biblioteką. Następnym razem wystarczy OK, także na półce „Ostatnio otwierane” na stronie Start.

| Co | Na pilocie | Na padzie | Na klawiaturze |
|---|---|---|---|
| Menu tvhbox: wróć do gry, menu Steama, pomiary, rozłącz | Menu | przytrzymaj Select i Start | Ctrl+Shift+Alt+Q |
| Rozłączenie | Stop | z menu | z menu |
| Pomiary: klatki, Mbit/s, opóźnienie w tvhbox | Info | z menu | z menu |

* **Opóźnienie** to suma trzech części: komputera (kodowanie obrazu), tvhbox i telewizora. Tę ostatnią zmniejsza tryb gry w telewizorze; włącz go dla gniazda HDMI, w którym jest La Frite.
* **Gdy gra się zacina:** Ustawienia → Obraz i dźwięk → „Obraz z gier” (mniej klatek albo 720p) i „Strumień z gier”. Złącze sieciowe La Frite ma 100 Mbit/s, więc 30 Mbit/s zostawia spory zapas.
* **Gry w HEVC** dają ładniejszy obraz przy tym samym strumieniu, jeśli umie je karta graficzna komputera. Gdy obraz nie rusza, wróć do H.264.
* Obraz do 1080p i 60 klatek, dźwięk stereo. Bez 4K, HDR i mikrofonu. Dźwięk gry idzie zawsze na telewizor, także wtedy, gdy kanały grają na głośniku Google.
* **W trybie dziecka** gry są zamknięte, dopóki rodzic nie zdejmie z nich kłódki, bo przez Big Picture widać całą bibliotekę i można wyjść na pulpit komputera.
* Program do gier jest osobnym procesem bez dostępu do plików. Gdy przestanie działać, telewizja gra dalej.

### Pady

| Pad | Jak podłączyć |
|---|---|
| Xbox One, Xbox Series | kabel USB |
| Xbox 360 | kabel USB albo odbiornik USB do padów Xbox 360 |
| Pady innych firm w trybie XInput | kabel USB albo odbiornik radiowy z pudełka pada |
| DualShock 3, DualShock 4, DualSense, Switch Pro | kabel USB |
| Tanie pady USB z przyciskami 1–4 i przejściówki z padów PlayStation | kabel USB |

La Frite nie ma Bluetootha, więc oryginalne pady PlayStation i Switch bezprzewodowo nie zadziałają. **Kupując pad radiowy, szukaj takiego z własnym odbiornikiem 2,4 GHz i trybem XInput**, np. 8BitDo Ultimate 2C Wireless,
GameSir Nova Lite albo Logitech F710: ich numery są w sterowniku jądra. Odbiornika Microsoft Xbox Wireless jądro nie obsługuje.

Po podłączeniu tvhbox pisze, jaki pad widzi. **Gdy przyciski się mylą:** Ustawienia → Pilot → Pad do gier → Naucz układu przycisków. Ekran prosi po kolei o przyciski, pierwsze osiem jest konieczne, resztę można pominąć klawiszem OK na pilocie.
Układ jest zapamiętany dla tego modelu także po restarcie. Jeśli pad ma przycisk ANALOG, włącz go przed nauką. Pad po odłączeniu w trakcie gry wraca do niej po ponownym podłączeniu.

## Wygląd

**Na telewizorze**: Ustawienia → Wygląd. Każdy kafelek jest namalowany swoim stylem: Biały (domyślny), Grafit, Granat, Krem, Szałwia, Bordo, Noc, Wysoki kontrast i Kolorowy. OK przełącza od razu.

**W przeglądarce**: `http://tvhbox.local/` → Wygląd. „Zrób własny z tego” albo „Dodaj własny styl” otwiera edytor, a każda zmiana jest od razu widoczna na telewizorze. Bez zapisania wraca poprzedni wygląd.

* Dziewięć kolorów, w tym dwa tła (gdy są różne, menu ma przejście tonalne), zaokrąglenia, cienie i grubość ramki.
* „Ułóż z jednego koloru” dobiera resztę do wybranego odcienia, w wersji jasnej albo ciemnej.
* **Kalibracja**: jasność, kontrast pól, nasycenie i ciepło barw. Przydaje się, gdy na danym telewizorze pola zlewają się z tłem albo biel razi.
* **Czytelność jest pilnowana.** Gdy tekst za słabo odcina się od tła (mniej niż 4,5 do 1), tvhbox poprawia kolor i pisze, co zmienił.
* Styl można zapisać do pliku i wczytać na innym tvhbox. Własnych mieści się 16.

Przejście tonalne rysuje tylko układ graficzny; przy `gpu=0` tło jest jednolite. Kody QR są zawsze czarne na białym, żeby telefon je odczytał.

## Opieka rodzicielska

**Włączenie**: Ustawienia → Opieka rodzicielska → Tryb dziecka, albo `http://tvhbox.local/` → Opieka. Podajesz PIN (4–8 cyfr) i wybierasz, co dziecko ma widzieć na początek:

| Wybór | Kanały TV i nagrania | Internet, pendrive'y, UPnP |
|---|---|---|
| Kanały TV, a z internetu i plików tylko to, co odblokuję | widoczne | ukryte |
| Wszystko oprócz tego, co zablokuję | widoczne | widoczne |
| Tylko to, co odblokuję | ukryte | ukryte |

To ustawienie dotyczy rzeczy bez kłódki, także tych, które dopiero dojdą, np. nowych kanałów po skanowaniu.

**Kod ratunkowy** (12 cyfr) pokazuje się raz, zaraz po ustawieniu PIN-u. Zapisz go i schowaj. Wpisany zamiast PIN-u albo hasła otwiera tvhbox i pozwala ustawić nowe.

**Tryb dziecka** włącza się po każdym starcie, po uśpieniu telewizora i na żądanie. Co się wtedy zmienia:

* zablokowanego kanału nie ma na listach, w programie TV, w Szukaj ani pod jego numerem, a P+ i P- go omijają; nie włączy go też telefon,
* w Źródłach i na stronie Start jest tylko to, co odblokowane; „Ostatnio otwierane” pokazuje tylko rzeczy otwarte w trybie dziecka,
* nagrania można oglądać, ale nie usuwać ani planować,
* zamiast Ustawień jest kłódka. OK na niej pyta o PIN; dobry PIN przywraca pełny widok do uśpienia albo wyłączenia,
* menu ma osobny wygląd (domyślnie Kolorowy, do zmiany w Opiece), a Start zaczyna się od bajek, które właśnie lecą.

**Kłódki**, w pełnym widoku po ustawieniu PIN-u:

* Ustawienia → Opieka rodzicielska → Kłódki: kanały, radio, grupy, źródła, serwisy i pozycje ich menu, nagrania, portale nadawców,
* strona www → Opieka: to samo z wyszukiwarką, wygodniej przy wielu kanałach,
* podczas oglądania: strzałka w prawo dwa razy → „Zablokuj kanał dla dziecka”,
* na stronie Źródła strzałka w prawo na dowolnym serwisie, folderze, filmie albo stacji.

Kłódka na grupie albo katalogu obejmuje wszystko w środku, a pojedynczą rzecz w nim można odblokować: katalog widać wtedy tylko z nią. Kanał jest zapamiętany po numerze i po nazwie, więc kłódka zostaje po zmianie jednego z nich.

**Zabezpieczenia.** Po pięciu złych PIN-ach jest minuta przerwy, po następnych pięciu dwie i tak dalej do 32 minut; wyłączenie prądu jej nie skraca. PIN, hasło i kod są zapisane tylko jako skróty (PBKDF2).
Gdy przepadnie i PIN, i kod: włącz tvhbox z pendrive'em, na którym jest plik `tvhbox-odblokuj.txt` (może być pusty). PIN i hasło znikną, kłódki zostaną. Potem skasuj ten plik.
To znaczy też, że opieka działa wobec dziecka z pilotem i telefonem, a nie wobec kogoś, kto zna tę instrukcję i ma dostęp do płytki.

## Hasło do strony www

`http://tvhbox.local/` → Opieka → Hasło do tej strony, albo Ustawienia → Opieka rodzicielska na telewizorze. Użytkownik: `admin`, hasło co najmniej 6 znaków.

* Hasła wymagają: stan, dziennik, ustawienia, wygląd, opieka, źródła, HbbTV, aktualizacja i restart. **Pilot w telefonie (`/remote`) działa bez hasła**, ale w trybie dziecka pokazuje tylko to, co telewizor.
* Gdy jest PIN, a nie ma osobnego hasła, strona pyta o PIN.
* Logowanie trwa 12 godzin od ostatniego użycia i kończy się po restarcie. Po pięciu złych próbach jest przerwa.
* Skrypty: `curl -u admin:hasło http://tvhbox.local/log`.
* Połączenie w domowej sieci to zwykłe `http`, bez szyfrowania. Nie używaj tu hasła, które masz gdzie indziej, i nie wystawiaj tej strony do internetu.

## Pusty serwer: kreator kanałów

Gdy klient połączy się z TVHeadend, a lista kanałów jest pusta, kreator otwiera się sam. Zawsze można go też otworzyć:
Ustawienia → TVHeadend → Szukaj kanałów na serwerze. Wybierać można pilotem albo w telefonie na `http://tvhbox.local/remote`.

1. **Rodzaj telewizji.** Kreator pokazuje te, do których serwer ma tunery:
   * naziemna: wszystkie 36 częstotliwości w DVB-T2 (ok. 5 sekund na każdą, z dwoma tunerami dwa razy krócej) albo 72 razem z DVB-T,
   * kablowa: jedna częstotliwość, np. 306 MHz, a resztę serwer odczytuje z sieci; można też sprawdzić całe pasmo,
   * satelitarna: lista transponderów, które ma serwer (pakiet `dtv-scan-tables`),
   * do tego tunery sieciowe SAT>IP i telewizja internetowa z listy M3U.
2. **Skanowanie.** Znalezione programy widać na bieżąco. „Wróć” chowa okno, a serwer szuka dalej.
3. **Kanały** powstają z numerami od nadawcy, z podziałem na TV i radio. Kodowane są pomijane, chyba że zmienisz to w kreatorze.
   Potem serwer zbiera z anteny program TV, co trwa kilka minut.

Kreator nie usuwa niczego, co było na serwerze wcześniej, sprząta tylko własne puste częstotliwości. Gdy serwer ma już listę kanałów, przed dodaniem nowych pyta.
Poza siecią, częstotliwościami i kanałami zmienia jedno ustawienie serwera: na pustym włącza odczyt informacji HbbTV, potrzebny portalom i kanałom hybrydowym.
Zmiany na serwerze może robić tylko administrator. Jeśli konto wpisane w tvhbox nim nie jest, kreator poprosi o login administratora
i zapomni go po wyłączeniu. Kilka satelitów (DiSEqC, Unicable) trzeba ustawić na stronie TVHeadend.

## Obrazki na kafelkach

Dla każdej audycji tvhbox próbuje po kolei:

1. obrazka z programu TV na serwerze,
2. programu TV Emitela, tego samego, który pokazuje aplikacja HbbTV kanału EmiTV: 25 kanałów naziemnych, tydzień wstecz i tydzień naprzód, zdjęcie przy prawie każdej audycji,
3. baz w internecie, po tytule: TMDB (tylko z Twoim kluczem), TVmaze dla seriali, Wikipedia,
4. kadru z kanału, na którym audycja właśnie leci; wiadomości, sport i programy rozrywkowe zaczynają od niego, gdy Emitel nie ma zdjęcia,
5. logo stacji.

* Do Emitela nie trzeba klucza ani konta. To dane jego aplikacji, bez obietnicy, że zawsze będą dostępne; gdy przestanie odpowiadać, zostają pozostałe źródła.
  tvhbox rozpoznaje kanał po nazwie, a audycję po tytule i godzinie. Gdy nie ma pewności, zdjęcia nie bierze.
* Dla kanałów spoza listy Emitela najwięcej okładek ma TMDB. Darmowy klucz API dostaje się po założeniu konta na themoviedb.org, a wpisuje w Ustawienia → TVHeadend → Klucz TMDB.
* Wikipedia odpowiada programom bez podanego kontaktu najwyżej 10 razy na minutę, więc obrazki z niej pojawiają się wolno. Z kontaktem
  (Ustawienia → TVHeadend → Kontakt dla Wikipedii, adres e-mail albo strony) odpowiada 200 razy na minutę. Kontakt trafia tylko tam, w nagłówku zapytań.
* Baza musi mieć dokładnie ten sam tytuł. Dlatego czasem zostaje samo logo, ale rzadko trafi się obca okładka.
* Do kadru klient na sekundę lub dwie otwiera kanał w tle, z niskim priorytetem, więc nie zabiera tunera oglądaniu ani nagrywaniu.
  Gdy konto w TVHeadend ma limit jednego połączenia, kadrów nie będzie.
* Do internetu wychodzą tylko tytuły audycji z ekranu, a do Emitela numer kanału i pora. Wyłącza to Ustawienia → TVHeadend → Obrazki na kafelkach. Obrazki są tylko w pamięci RAM.

## Portale nadawców (HbbTV)

Adres aplikacji przychodzi z anteny razem z kanałem, tvhbox bierze go z TVHeadend. Kilka sekund po włączeniu kanału stacja może pokazać
swoją etykietę. Kiedy i jak długo ją widać, decyduje nadawca. Gdy stacja czeka na czerwony przycisk, ale nic nie rysuje, etykietę „Naciśnij czerwony przycisk” pokazuje sam tvhbox.

| Klawisz | Co robi |
|---|---|
| czerwony | otwiera portal; w portalu to, co napisała strona (zwykle „zamknij”) |
| dwa razy prawo, potem OK | to samo na pilocie bez kolorowych klawiszy: menu kanału, „Portal nadawcy” |
| OK | w portalu wybiera; przy etykiecie, która na niego czeka (np. Polsat), otwiera portal |
| strzałki, OK, wróć | przy etykiecie, kafelkach i pasku najpierw dostaje je strona, a gdy nic z nimi nie zrobi, działa telewizor; w otwartym portalu są strony |
| cyfry | w otwartym portalu są strony, a poza nim zmieniają kanały |
| wróć | cofa w portalu; gdy strona nie reaguje, otwiera menu z „Zamknij portal” i kolorowymi przyciskami; stronę, która utknęła na „Trwa wczytywanie”, zamyka |
| graj, stop, przewijanie | sterują filmem z portalu |

Kolorowe klawisze są też na pilocie w telefonie i na klawiaturze USB (F1–F4), a wszystkie cztery w menu kanału i w menu portalu.
Etykietę, która przeszkadza, chowa „Ukryj etykietę nadawcy” w menu kanału.

**Zgody i ustawienia.** Zgoda, kod pocztowy czy wybrany język to zwykłe ciasteczka i dane strony. tvhbox trzyma je u siebie, obok źródeł i przypomnień,
więc nadawca nie musi do tego niczego śledzić. Wszystkie portale z zapisu, na którym sprawdzałem, zajęły razem 6,5 KB, a miejsca jest na 20 KB.
PULS i Republika tworzą przy pierwszym uruchomieniu klucz (około 2 KB), po którym ich serwer poznaje zgody; bez niego pytałyby za każdym razem.
Identyfikatorów statystyk (Google Analytics, Gemius) i ciasteczek obcych serwerów tvhbox nie zapisuje.
Wszystko usuwa Ustawienia → TVHeadend → Portale nadawców → „wyczyść zgody i ustawienia portali” albo przycisk na `http://tvhbox.local/`.

**Oglądanie od początku (TVP).** Kafelek w portalu TVP (czerwony przycisk) włącza bieżącą audycję przez internet. Potem:

| Klawisz | Co robi |
|---|---|
| OK na „OD POCZĄTKU” | początek audycji, która teraz leci |
| OK na „NA ŻYWO” | powrót do tego, co nadawca nadaje teraz |
| lewo, prawo na pasku czasu | 10 sekund wstecz i naprzód |
| OK na pasku czasu, graj | pauza i dalej |

Przyciski chowają się po 5 sekundach, dowolny klawisz je przywraca. Jak daleko można się cofnąć, decyduje TVP: tvhbox pokazuje całe okno, które podaje serwer.
Obraz idzie wtedy przez internet i jest kilkanaście sekund za anteną.

* W TVHeadend musi być włączone „Analizuj informacje HbbTV” (Parse HbbTV info): Konfiguracja → Ogólne → Podstawowe, grupa „Ustawienia różne”.
* Strony są z internetu, więc nadawca widzi, że kanał jest oglądany, tak samo jak przy telewizorze z HbbTV. Wyłącza to Ustawienia → TVHeadend → Portale nadawców albo `portale=0`.
* Strona działa w osobnym, zamkniętym procesie: nie ma dostępu do plików, ustawień ani sieci domowej. Gdy się zawiesi, telewizja gra dalej, a tvhbox zamyka stronę.
* TVP VOD: regulamin trzeba najpierw przewinąć strzałką w dół do końca, dopiero wtedy działa OK. Materiały grają bez reklam, bo moduł reklam wymaga ramek, których tu nie ma.
* **Nie zadziała** film zaszyfrowany (DRM) ani strona, która wymaga pełnej przeglądarki. Część filmów w TVP VOD i CDA jest zaszyfrowana; tvhbox pisze wtedy, że film jest zabezpieczony.
  Wygląd bywa trochę inny niż w telewizorze.
* Gdy coś nie działa, na `http://tvhbox.local/` w części HbbTV jest dziennik strony i lista pobranych plików. To najlepiej przysłać.

## Kanały hybrydowe (HbbTV)

W niektórych programach z listy DVB nadawca wysyła z anteny tylko planszę albo nic, a obraz podaje przez internet. Po wybraniu takiego kanału tvhbox:

1. rozpoznaje go po nazwie albo po aplikacji HbbTV i po tym, że z anteny nie idzie prawdziwy obraz,
2. kanały TVP otwiera z publicznego serwisu TVP VOD, tego samego, z którego korzysta vod.tvp.pl (większość działa tylko w Polsce),
3. w pozostałych szuka adresu strumienia w plikach aplikacji HbbTV, której adres przychodzi z anteny,
4. gdy go tam nie ma, uruchamia aplikację nadawcy tak jak portal, a ta sama włącza obraz.

Gdy strumień się urwie, klient próbuje jeszcze trzy razy, a potem wraca do obrazu z anteny. „Prawo” naciśnięte dwa razy otwiera menu kanału, a w nim
„Oglądaj przez internet” albo „Pokaż obraz z anteny”. Na `http://tvhbox.local/` w części HbbTV widać, co klient znalazł, i można wpisać własny adres strumienia HLS albo aplikacji.

* Nagrywa serwer, i to tylko z anteny, więc na tych kanałach nagra samą planszę.
* TVHeadend sam nie robi kanałów z programów, które nie mają z anteny żadnego obrazu. Dodaje je kreator: „Przeszukaj ponownie”.

## Pilot podczerwieni

Płytka ma odbiornik podczerwieni, więc nadaje się pilot od boxa z Androidem, a także od wielu tunerów i starszych telewizorów (NEC, RC-5, RC-6, Sony).
Wystarczy nacisnąć kilka klawiszy: tvhbox zna 48 układów i pisze na ekranie, który rozpoznał. Piloty Bluetooth, zwykle te z mikrofonem, nie zadziałają.

**Inny pilot albo pomylone klawisze:** Ustawienia → Pilot → Pilot podczerwieni → Naucz klawiszy pilota (to samo jest na `http://tvhbox.local/`).
Ekran prosi o kolejne klawisze. Pierwszych sześć jest koniecznych (strzałki, OK, wróć), potem OK pomija klawisz, którego nie ma, a wróć kończy i zapisuje.
Naukę można zacząć pilotem w telefonie, pilotem telewizora albo klawiaturą.

* Dom prowadzi na stronę Start, menu i info pokazują opcje, EPG otwiera program, czerwony portal nadawcy. Zielony otwiera Start, żółty zmienia dźwięk,
  niebieski napisy, chyba że używa ich otwarta strona nadawcy.
* Pilot nauczony w starszej wersji nie zna kolorowych klawiszy. Naucz go jeszcze raz, są w kolejnych krokach.
* Głośność zmienia telewizor przez CEC, a gdy nie odpowiada, sam tvhbox.
* Zasilanie usypia tvhbox i telewizor (telewizor tylko przez CEC), a naciśnięte drugi raz budzi.
* Gdy pilot telewizora też nadaje na podczerwień i przeszkadza, wyłącz odbiornik w tym samym menu albo wpisz `podczerwien=0`.

## Pilot w telefonie

`http://tvhbox.local/remote` albo `http://<adres>/remote`. Kod QR jest w Ustawienia → Pilot → Pilot w telefonie. Telefon musi być w tej samej sieci.
Oprócz klawiszy są tam kanały z ikonami w tych samych czterech układach, serwisy z internetu i zapisane źródła (otwierają się na telewizorze), program, nagrania, głośniki i ekrany w domu, głośność, wyszukiwanie i przewijanie filmu.
Bez serwera TVHeadend zostają pilot, kanały z list i serwisy.

Skrót na ekranie głównym:

* **Android (Chrome)**: menu ⋮ → Dodaj do ekranu głównego. Strona jest bez HTTPS, więc Chrome robi zwykły skrót otwierany w przeglądarce;
  pełny ekran włącza przycisk na stronie. Starsze telefony nie rozumieją nazw `.local`, wtedy użyj adresu z kodu QR.
* **iPhone (Safari)**: Udostępnij → Do ekranu początkowego. Otwiera się jak aplikacja.

Strona nie ma hasła: może z niej korzystać każdy w sieci domowej. Nie wystawiaj urządzenia do internetu.

## Aktualizacja następnych wersji

* **Przeglądarka**: `http://tvhbox.local/` → Aktualizacja → plik `tvhbox.bin`. Plik trafia do RAM, klient sprawdza sumę, a zapis rusza po wpisaniu
  na stronie kodu, który pokaże telewizor. Gdy tvhbox działa z SPI, zapisuje do SPI. Gdy działa z pendrive'a, podmienia plik na pendrivie.
* **Pendrive**: plik `tvhbox*.bin` w głównym katalogu dowolnego pendrive'a i Ustawienia → Start i aktualizacja → Aktualizuj z pendrive'a.
* Przerwany zapis tvhbox nie blokuje płytki: firmware startowy zauważy złą sumę i poszuka innego systemu, więc wystarczy pendrive tvhbox.
  Przerwany zapis samego firmware'u startowego wymaga ratunku opisanego wyżej, dlatego w zwykłej aktualizacji nie jest on ruszany.

Ustawienia i źródła przechodzą do nowej wersji.

## Ustawienia w tvhbox.txt

Wszystko oprócz etapu można zmienić na ekranie i na stronie www. Plik przydaje się przed pierwszym startem:

    siec=dhcp                  albo   siec=static
                                      adres=192.168.1.60/24
                                      brama=192.168.1.1
                                      dns=192.168.1.1
    kraj=PL                    puste = zapyta przy pierwszym starcie (chyba że w SPI są już ustawienia)
    serwer=                    puste = sam poszuka TVHeadend w sieci
    uzytkownik=
    haslo=

`etap=0` próba firmware'u startowego z RAM, `etap=1` start z pendrive'a, `etap=2` kopia SPI i zapis samego tvhbox od 2 MB, `etap=3` start z SPI.
Plik, w którym niczego nie wpisano, nie zmienia ustawień zapisanych w SPI. Przy `etap=3` plik poprawiony ręcznie działa raz, a potem wygrywa to, co ustawiono na ekranie.
Gdy brakuje w nim miejsca (3800 bajtów), tvhbox usuwa komentarze, a ustawienia zostawia. Pozostałe klucze są opisane w samym pliku. PIN-u i hasła do strony www w nim nie ma: są razem ze źródłami w pamięci stałej.

Ustawienia, źródła, własne opisy serwisów, przypomnienia i miejsca przerwania filmów są zapisywane na pendrivie startowym (`etap=1`, plik `tvhbox.dat`) albo w SPI (po instalacji). Instalacja przenosi je z pendrive'a do SPI.
Hasła do serwerów leżą tam zwykłym tekstem.

## Gdy coś nie działa

* **Czarny ekran zamiast menu albo menu w paskach**: wpisz w `tvhbox.txt` `gpu=0`. Menu rysuje wtedy procesor. Klient przechodzi na to także sam,
  gdy układ graficzny się zawiesi albo zgłosi błąd.
* **Nic nie widać od początku**: `komunikaty=1` pokaże napisy jądra. `raport.txt` na pendrivie mówi, czy skrypt startowy w ogóle ruszył.
* **Film z internetu staje**: Ustawienia → O systemie → „Film z internetu” pokazuje liczbę połączeń, ich łączną prędkość i to, ile film potrzebuje. Gdy prędkość jest mniejsza, tvhbox zbiera większy zapas,
  ale lepiej wziąć mniejszy plik tego samego filmu (na liście jest wyżej). W Archiwum Internetu o prędkości decyduje jego serwer, a nie Twoje 100 Mb/s.
* **Głośnik albo telewizor z Google Cast milczy**: Ustawienia → O systemie → „Inne urządzenia” mówi, na czym stanęło, a szczegóły są w dzienniku w wierszach `cast:` i `przekaz:`. Wyślij mi cały dziennik, bo przesyłanie nie było jeszcze próbowane na prawdziwym urządzeniu.
* **iPad albo telefon nie widzi tvhbox**: oba muszą być w tej samej sieci, a router musi przepuszczać rozgłaszanie między Wi-Fi a kablem (w ustawieniach routera bywa to „izolacja klientów”, którą trzeba wyłączyć). O systemie → „Odbieranie” pokazuje, czy tvhbox nasłuchuje. W dzienniku szukaj wierszy `airplay:`, `odbior:` i `dlna:`.
* **Komputera ze Steamem nie ma na liście**: Steam musi być uruchomiony i zalogowany, a Remote Play włączone w jego ustawieniach. Zapora na komputerze musi wpuszczać Steama w sieci domowej (UDP 27036). Pomaga wpisanie adresu komputera. W dzienniku szukaj wierszy `gra:`.
* **Komputer z Linuksem i zaporą (ufw)** blokuje DLNA i Steama. Serwer multimediów GNOME (Rygel) bierze przy każdym starcie losowy port, więc otwarcie samego 1900 nie wystarcza. Na komputerze wpisz `sudo ufw allow from 192.168.1.233 comment 'tvhbox'`
  z adresem swojego tvhbox (Ustawienia → O systemie) i zarezerwuj ten adres w routerze. Reguła działa od razu, w obie strony: przeglądanie plików z komputera, wysyłanie pliku na tvhbox i gry ze Steama.
* **Pad nie działa albo działa źle**: Ustawienia → O systemie → „Pad” mówi, co widzi tvhbox. W dzienniku wiersz `pad:` podaje model i to, skąd wziął się układ. Przyślij go, jeśli model powinien być znany.
* **Zacina się obraz**: Ustawienia → O systemie pokazuje dekoder, pamięć i stan odbioru. Gdy obraz stoi dłużej niż parę sekund, przyślij dziennik od razu po tym, przed zmianą kanału.
* **„Volume was not properly unmounted” w dzienniku**: pendrive został kiedyś odłączony w trakcie pracy i ma to zapisane. Nie przeszkadza, a usuwa to na komputerze
  `sudo fsck.fat -a /dev/sdX1` (sdX1 to partycja pendrive'a).
* Do wysłania: `http://tvhbox.local/log` (są tam też ostatnie kody pilota podczerwieni), a przy kłopotach z pilotem telewizora `http://tvhbox.local/cec`.

## Pilot telewizora (CEC)

1. **Zworka 9J3 na La Frite** łączy CEC z gniazdem HDMI. Bez niej CEC nie jest połączone z niczym. Przekładaj ją tylko przy odłączonym zasilaniu.
2. **Przewód HDMI z żyłą CEC (pin 13).** Część przewodów jej nie ma, a obraz i dźwięk idą przez nie normalnie. To najbardziej prawdopodobna przyczyna,
   gdy telewizor i La Frite nadają, a żadne nie słyszy drugiego. Sprawdzenie: inny przewód albo miernik między pinami 13 obu wtyczek.
3. **CEC włączone w telewizorze**: Samsung Anynet+, LG SIMPLINK, Sony BRAVIA Sync, Panasonic VIERA Link, Philips EasyLink, Android TV i Xiaomi:
   Ustawienia → Preferencje dotyczące urządzenia → Wejścia → Sterowanie HDMI. Wersja HDMI (1.4, 2.0, 2.1) nie ma znaczenia.

Po starcie klient pisze na ekranie, co ustalił: że CEC działa, że telewizor nie odpowiada albo że linia wisi w powietrzu.
Gdy telewizor milczy, wyjmij wtyczkę HDMI z La Frite na 10 sekund i włóż ją z powrotem: klient porówna linię z przewodem i bez niego.
Bez CEC wszystko da się obsłużyć pilotem na podczerwień, telefonem albo klawiaturą USB.

## Obraz, dźwięk, godzina

* Wyjście HDMI: 1080p50, a gdy telewizor go nie podaje, 1080p60 lub 720p. S805X jest przewidziany do 1080p, więc na kanały 4K nie licz.
* 1080i i 576i: każde pole jest pokazywane osobno (50 na sekundę). Ruch jest płynny, ale drobne poziome linie mogą lekko drgać.
* Gdy dekoder w układzie odmówi, klient przechodzi na dekodowanie procesorem, co wystarcza na SD.
* Płytka nie ma zegara z baterią. Czas podaje serwer TVHeadend, a gdy go nie ma, serwer czasu z DHCP, router albo pool.ntp.org.
  Strefa wynika z kraju, a inną wybiera się w Ustawienia → Kraj i język albo przez `strefa=` (np. `Europe/Warsaw`). Serwer czasu można wpisać tam samo; wtedy godzina z TVHeadend go nie zmienia.

## Mapa SPI (16 MB)

| Adres | Zawartość |
|---|---|
| 0x000000 | firmware startowy (producenta albo tvhbox), 2 MB |
| 0x200000 | tvhbox: jądro, sterowniki, klient, menu, silnik stron i aplikacji (12,8 z 13,6 mln bajtów) |
| 0xF00000 | dodane aplikacje, 768 KB (dwie kopie na zmianę; do 0.11.1 było tu zakończenie poprzedniego pola) |
| 0xFC0000 | 128 KB danych, do 60 KB na kopię: źródła, opisy serwisów, własne style, kłódki i skrót PIN-u, ulubione, dane aplikacji, ostatnio otwierane, przypomnienia, miejsca przerwania filmów, zgody i ustawienia portali (dwie kopie na zmianę) |
| 0xFE0000 | ustawienia |
| 0xFF0000 | polecenie jednorazowego startu i licznik nieudanych startów |

## Co sprawdzone, a co nie

**Na prawdziwej La Frite (według Twoich dzienników):** start z SPI z firmware'em tvhbox, HDMI 1920x1080 i 1280x720, menu rysowane przez Mali-450, dekodowanie HEVC i H.264
w układzie, także powrót obrazu po przerwanej pracy dekodera, dźwięk, TVHeadend z 232 kanałami, portale nadawców z zapisem ustawień, kanały TVP z internetu, transmisje i filmy bez DRM w TVP VOD, filmy z CDA, radio Emitel,
pilot podczerwieni. Wolna pamięć przez półtorej godziny stała w miejscu, około 90 MB z 420. 0.6 (dziennik z 25.12): radio i serwisy z internetu, TVP VOD na żywo i CDA bez anteny. TVP GO nie podawało już adresów, a filmy z Archiwum stawały; obu rzeczy dotyczy 0.7.
0.12 (26.12): gniazdka Sonoff i oczyszczacz Xiaomi działają w panelu Dom. O pozostałych nowościach od 0.7 nie mam jeszcze wiadomości z płytki.

**W emulatorach i na komputerze:**

* Dom: 64 sprawdziany z udawanymi urządzeniami, które mówią tymi samymi protokołami co prawdziwe (`testy/test_dom.py`): Sonoff z szyfrowaniem i bez, oczyszczacz Xiaomi, Shelly i Tasmota także z hasłem, Yeelight, WLED, WiZ, Kasa,
  Tuya 3.3, 3.4 i 3.5. Udawane urządzenia Tuya sprawdził osobno prawdziwy klient tinytuya. Żarówka Tuya, która milczy, dopóki panel nie zapyta. Klucze z plików, pokoje, złe klucze, zerwane połączenia, urządzenie wyłączone z prądu, restart,
* serwery: 55 sprawdzianów (`testy/test_serwery.py`) z prawdziwym brokerem MQTT (mosquitto) i wymyślonymi zgłoszeniami w formacie Zigbee2MQTT, Home Assistant i rtl_433. Z prawdziwym Home Assistant 2026.2 i jego urządzeniami
  pokazowymi panel pokazał pomieszczenia i sterował światłem, pompą ciepła, roletą i wentylatorem. Szablony z MQTT dają to samo co prawdziwa biblioteka Jinja (34 przypadki),
* aplikacje: 48 sprawdzianów (`testy/test_aplikacje.py`), także z kontrolą błędów pamięci: dodawanie z pendrive'a i ze strony, zgody, nieskończona pętla, brak pamięci, kopia danych (odczytana też niezależną biblioteką), strona www z hasłem i bez.
  Pogoda: 18 sprawdzianów na odpowiedziach w kształcie z dokumentacji Open-Meteo (`testy/test_pogoda.py`),
* dodatki i Sklepik: 201 sprawdzianów (`testy/test_wymiana.py`), także z kontrolą błędów pamięci, z prawdziwym TVHeadend i udawanym tunerem: każde wejście, wyjście i zdarzenie, złe dane, brak zgody, własne stacje i strumienie,
  okienka, pliki i wywołania z hasłem i bez, tryb dziecka. Sklepik z serwera www i z pendrive'a: dodatki zgodne, dla nowszej wersji, uszkodzone, podmienione i brakujące, aktualizacja i usuwanie pilotem. Próba dodatku z pętlą bez końca i z brakiem pamięci.
  Strony Sklepik i „Dla dewelopera” w prawdziwej przeglądarce, po polsku i po angielsku. Sklepik na GitHubie sprawdzony tylko co do adresów, bo żadnego jeszcze nie ma,
* napisy z mowy po stronie tvhbox: 135 sprawdzianów (`testy/test_mowa.py`), także z kontrolą błędów pamięci: dźwięk zgodny z filmem w AAC, AC-3, MP2 i MP3, napis i lektor na swoim miejscu, opóźnienie obrazu, zmiana kanału z prawdziwym TVHeadend, napisy SRT, ASS i MP4, uprawnienia,
* napisy z mowy w całości: 40 sprawdzianów (`testy/test_napisy.py`) z prawdziwym programem i modelami. Niemieckie wiadomości nadawane na żywo dostawały polskie napisy w chwili, gdy ktoś to mówił (różnica do 0,3 s), a lektora było wyraźnie słychać. Mowa pochodziła z syntezatora, z dodanym szumem:
  model dokładny mylił 1–6% słów, szybki 3–10%, a przy głośnym szumie 16% (niemiecki, polski, angielski i francuski). Prawdziwej telewizji, z muzyką i kilkoma osobami naraz, nie próbowałem i tam błędów będzie więcej,
* aplikacja na telefon: 27 sprawdzianów (`testy/test_telefon.py`) jej rdzenia na komputerze, w zwykłej Javie, z prawdziwym tvhbox, modelami i tłumaczeniem: napisy, lektor na telewizorze i w telefonie, napisy filmu, telefon obok komputera,
  restart tvhbox. Strona, która w telefonie tłumaczy, zadziałała w Chrome, a biblioteki dla ARM mają wszystkie funkcje, których aplikacja używa. **Na telefonie z Androidem jej nie uruchomiłem, bo tu go nie mam**: ekranu, pracy w tle, głosów i zużycia baterii nie sprawdziłem,
* Ulubione i Kontynuuj: 45 sprawdzianów (`testy/test_ulubione.py`) z udawanymi serwisami, prawdziwym TVHeadend i trybem dziecka,
* logowanie w panelu: 18 sprawdzianów samej aplikacji (`testy/test_konta.py`) i 18 na całym kliencie (`testy/test_konta_tv.py`) z udawanymi serwerami Xiaomi i Tuya, które sprawdzają podpisy zapytań. Kody z ekranu telewizora i ze strony odczytał niezależny dekoder. Na prawdziwym serwerze Xiaomi sprawdziłem tylko pierwszy krok, wydanie adresu do kodu QR (26.12), a logowania do Smart Life wcale,
* `klucze.py`: pełny przebieg z udawanymi serwerami eWeLink, Xiaomi i Tuya, które szyfrują i podpisują tak jak prawdziwe. Logowanie eWeLink i Xiaomi zadziałało też u Ciebie na prawdziwych kontach, Smart Life jeszcze nie był próbowany,
* aktualizacja z 0.13 w emulowanym SPI na jądrze ARM: klucze, pokoje, źródła i zainstalowany dodatek zostają, Sklepik proponuje nowszego Próbnika. Na tym samym jądrze niemiecki film był tłumaczony na polski od pierwszego zdania, a robił to program pobrany wprost ze strony dodatku,
* aktualizacja z 0.12.3 w emulowanym SPI na jądrze ARM: klucze, pokoje i źródła zostają, a Próbnik zainstalowany ze Sklepiku działa także po restarcie,
* aktualizacja z 0.11.1 w emulowanym SPI na jądrze ARM (na pliku 0.12): źródła i ustawienia zostają, dodana aplikacja z danymi przeżywa odcięcie zasilania, uszkodzona kopia w SPI ustępuje starszej,
* pierwsze uruchomienie, kraj i język, praca bez serwera, serwisy, opisy, półka ostatnio otwieranych, serwer czasu, kodowania napisów i strona www po polsku i po angielsku w prawdziwej przeglądarce (279 sprawdzianów, `testy/test_start.py`,
  te same także z kontrolą błędów pamięci). Serwer znikał i wracał w trakcie. Serwisy były przy tym udawane, a kształt ich odpowiedzi obejrzałem 25.12 w przeglądarce na prawdziwych stronach,
* polskie serwisy: na prawdziwych stronach obejrzałem 25.12 odpowiedzi TVP, TVP Sport, odnowionych archiwów, Open FM (kategorie i stacje dodatkowe), RMF ON, Sejmu i polskiej półki Archiwum.
  W teście odpowiadają udawane serwery z wymyślonymi pozycjami w tych samych kształtach (`testy/serwisy_pl.py`),
* filmy z daleka: udawany serwer, który daje jednemu połączeniu 330 albo 700 kB/s, wpuszcza tylko jedno albo dwa i zrywa co czwartą odpowiedź. Film 5 Mb/s przy 330 kB/s na połączenie otwiera się w 2 sekundy i gra bez przerw,
* opieka rodzicielska i hasło: 134 sprawdziany (`testy/test_opieka.py`), także z kontrolą błędów pamięci. Prawdziwy TVHeadend z 14 kanałami: każda droga do zablokowanego kanału (lista, numer, P+ i P-, program, szukanie, telefon,
  nagrania, kłódka na grupie, zmiana w trakcie oglądania), serwisy i foldery, zgadywanie PIN-u i hasła, restart w czasie przerwy, kod ratunkowy, pendrive z plikiem, wszystkie strony i polecenia www bez logowania, a całość także w prawdziwej przeglądarce,
* przesyłanie: 188 sprawdzianów (`testy/test_cast.py`), także z kontrolą błędów pamięci. Udawany głośnik i udawany telewizor Google Cast rozmawiają tym samym protokołem (według dokumentacji Google i źródeł openscreen), a odebrany obraz i dźwięk rozkodowuje FFmpeg:
  radio wprost i przez tvhbox, MP4, MKV, HLS, kanały HEVC z E-AC-3 i H.264 z przeplotem z prawdziwego TVHeadend, nagranie, przewijanie, przeniesienie filmu, dźwięk telewizora (różnica względem obrazu 2–6 ms), 5 % gubionych pakietów,
  zerwane połączenie, głośnik wyłączony z prądu, głośnik zajęty przez kogoś innego, wyszukiwanie w sieci i dodawanie po adresie, tryb dziecka, obie strony w prawdziwej przeglądarce,
* odbieranie: 115 sprawdzianów (`testy/test_odbior.py`), także z kontrolą błędów pamięci. Udawany iPad (szyfrowany dźwięk ALAC, 8 % gubionych pakietów i pomieszana kolejność, filmy, zdjęcia) oraz prawdziwe biblioteki innych programów:
  pyatv dla AirPlay, async_upnp_client z Home Assistant dla DLNA i zeroconf dla wyszukiwania w sieci. Do tego sterowanie iPadem z pilota, tryb dziecka i 400 zepsutych zapytań,
* gry: 106 sprawdzianów (`testy/test_gry.py`), także z kontrolą błędów pamięci. Udawany komputer ze Steamem, napisany osobno w Pythonie według tego samego protokołu: wyszukanie, kod PIN, odmowy, obraz H.264 i HEVC, dźwięk, zmiana rozdzielczości, 1 % gubionych pakietów,
  komputer, który nagle milknie, przerwany proces gier, klawiatura, mysz i kursor, tryb dziecka. Pady udawane zapisem zdarzeń: znany z bazy, Xbox 360, dwa naraz, odłączenie w trakcie gry, nauka całego układu i restart,
* gra na jądrze ARM w QEMU: obraz przez wirtualny dekoder jądra pokazuje się około 30 ms po przyjściu pakietu. Tani pad USB udawany w samym jądrze przeszedł całą drogę: rozpoznanie, przyciski, wibracje, menu, odłączenie (16 sprawdzianów),
* style: każdy gotowy i 150 losowych, za każdym razem policzony kontrast tekstu; wybór pilotem, restart, edytor w prawdziwej przeglądarce, rysowanie programowe i przez OpenGL,
* pierwszy start z SPI w QEMU: puste ustawienia, wybór kraju, odcięcie zasilania i drugi start bez pytań,
* rozpoznawanie odpowiedzi serwisów: kilkadziesiąt tysięcy losowo zepsutych opisów, odpowiedzi JSON i kanałów RSS bez błędu pamięci (`testy/serwisy_test.c`),
* obraz HEVC po zmianie kanału: cały klient w QEMU z wirtualnym dekoderem jądra, któremu dodałem te same powody odmowy, jakie ma układ La Frite. 0.5 traciła obraz w 3 z 12 zmian,
  0.5.1 w żadnej z 36. Do tego strumienie, w których co kilka sekund ginie obraz albo pakiet, i dekoder przerywający pracę: obraz za każdym razem wracał (`testy/test_hevc.py`),
* portale: prawdziwy TVHeadend, udawany multipleks z adresem aplikacji w tablicy AIT i strony testowe: etykieta, kafelki, kolorowe klawisze, okienko z obrazem, filmy MP4, HLS i DASH,
  pauza, przewijanie, powrót do anteny, zgody po restarcie, zerwana, zawieszona i zjadająca pamięć strona, adresy z sieci domowej (156 sprawdzianów, nowe i najważniejsze także z kontrolą błędów pamięci),
* zgody w emulowanym SPI: zapis, odcięcie zasilania, nowy start, usunięcie,
* pliki prawdziwych aplikacji z zapisów zrobionych w Polsce: etykiety Polsatu, Super Polsatu, TV4, TV6 i Fokus TV, Eska, CDA, radio Emitel, PULS, cały TVP GO i TVP VOD.
  Od etykiety przez portal aż do filmu przechodzi się samym pilotem. Dane, które serwery podają tylko na żywo (treść etykiety TVP, program PULS, adres filmu), były przy tym udawane.
  TVP VOD, TVP GO i CDA otwierają się z tych plików także ze strony Źródła, bez kanału i bez serwera, a film i transmisja grają na całym ekranie,
* ponad 1700 losowo zepsutych stron, 60 tysięcy zepsutych opisów filmów DASH i udawany przejęty proces strony, który zalewał tvhbox błędnymi poleceniami: telewizja grała dalej,
* kreator: prawdziwy TVHeadend bez kanałów i udawany tuner SAT>IP, który nadaje multipleksy z tablicami jak w eterze: DVB-T2 i DVB-T, kablówka z jednej częstotliwości,
  satelita z listy, lista M3U, konto bez uprawnień, przerwanie, ponowne skanowanie, znikający serwer (28 sprawdzianów),
* kanały hybrydowe: ten sam serwer z programami bez obrazu i udawani nadawcy (13 sprawdzianów). Do tego w zwykłej przeglądarce: prawdziwy serwis TVP podaje adres TVP World
  i ten strumień gra bez zabezpieczeń. TVP ABC 2 odpowiedziało blokadą dla zagranicy, bo sprawdzałem spoza Polski,
* obrazki: program TV zebrany z udawanej anteny, bazy odtworzone według odpowiedzi prawdziwych serwisów, język haseł i baz według kraju (35 sprawdzianów),
* pełny start w QEMU z pamięcią płytki 512 MB: U-Boot, pendrive USB, skrypt, jądro, klient, etykieta i portal; instalacja z ekranu do emulowanego SPI
  i porównanie całych 16 MB z plikami; start z tego SPI, zapis ustawień i przypomnień, kasowanie licznika startów,
* skrypt startowy i środowisko firmware'u w U-Boot sandbox: 44 sytuacji, w tym uszkodzony plik, przerwany zapis, zawieszona próba, trzy nieudane starty,
* aktualizacja, instalacja, próba i przywracanie: 43 sprawdziany (`testy/test_akt.py`), w tym przenoszenie danych i ustawień z pendrive'a do SPI, łączenie danych z tym, co tam było, śmieci w partycji danych,
  świeży pendrive przy ustawieniach w SPI, zmiany po wyjęciu i włożeniu pendrive'a, plik pełen ustawień,
* przejście prosto z 0.5.1 w emulowanym SPI, na prawdziwych plikach obu wersji: aktualizacja z menu 0.5.1 i instalacja z pendrive'a 0.11.1. Ustawienia i źródła zostały, a pierwsze 2 MB były nietknięte,
* zapora: prawdziwy ufw i prawdziwy serwer GNOME (Rygel) w osobnej sieci, przed regułą i po niej,
* menu: rysowanie sprawdzone na programowym OpenGL, wymiana klatek na wirtualnym wyświetlaczu jądra. Pamięć po pierwszym starcie zmierzona na prawdziwym sterowniku Mali
  z atrapą jądra: 0.5.1 zajmowała 190 MB, tyle samo co u Ciebie, 0.5.2 zajmuje 23 MB (`testy/test_gl_pamiec.py`),
* prawdziwy serwer TVHeadend z 21 kanałami i programem na 14 dni, FTP, SFTP, UPnP, M3U (3004 pozycje), Xtream Codes, HTTPS; losowe klawisze pod kontrolą błędów pamięci,
* CEC na szynie jądra z udawanymi telewizorami dziesięciu rodzajów,
* pilot podczerwieni: impulsy NEC, RC-5 i RC-6 wysłane przez prawdziwe dekodery jądra w QEMU (także zniekształcone o 12 %, trzymany klawisz, szybkie naciśnięcia)
  i 17 sprawdzianów rozpoznawania i nauki. Kody pochodzą z publicznych zbiorów i nie były sprawdzane na prawdziwych pilotach.

* TVP VOD: strona główna wielkości prawdziwej (1,3 MB danych, 16 sekcji po 30 pozycji). 0.5.1 zajmowała na niej 157 MB i dochodziła do limitu, 0.5.2 zajmuje 103 MB.
  Transmisja z reklamami: cała aplikacja z zapisu i zastępczy moduł reklam, który jak prawdziwy nie odpowiada bez ramek. 0.5.1 czeka bez końca, 0.5.2 gra,
* oglądanie od początku: strona TVP bez żadnych zmian i udawany nadawca, który nadaje na żywo z oknem przewijania (DASH z osią czasu i z numerami, HLS z listą główną).
  Sprawdzone: start, cofnięcie na początek, powrót na żywo, skoki, pauza, sześć rodzajów list i koniec nadawania (`testy/nazywo.py`),
* okładki z programu Emitela: API obejrzane w przeglądarce, a do prób odtworzone z wymyślonymi audycjami; nazwy 25 kanałów porównane z listą z Twojego serwera.

**Nie sprawdzone, bo wymaga Twojej płytki, urządzeń, anteny albo polskiego internetu:** wersje od 0.7 na płytce; panel Dom z prawdziwymi urządzeniami, w tym z Twoimi gniazdkami Sonoff, żarówką i oczyszczaczem; prognoza prosto z Open-Meteo; o ile dłużej startuje jądro w nowym pakowaniu; gra z prawdziwego komputera ze Steamem, jej opóźnienie i płynność na La Frite, prawdziwe pady; przesyłanie na prawdziwy głośnik Google, Chromecast albo telewizor; odbieranie z prawdziwego iPada, telefonu i Windows; odtwarzanie z serwisu TVP (działa tylko w Polsce, a ja sprawdzam spoza niej),
lista „Wszystkie stacje” w Open FM, Polskie Radio, Wolne Lektury i ARTE po polsku (te strony mnie nie wpuściły, opis powstał z kodu wtyczek Kodi i Enigma2 oraz ze źródeł Wolnych Lektur), prędkość Archiwum Internetu na Twoim łączu, podpowiedź kraju z języka telewizora (CEC), oglądanie od początku z prawdziwego serwera TVP (adres strumienia działa tylko w Polsce),
zmiany w sterowniku dekodera (zastępowanie brakującej klatki) na prawdziwym układzie, szybkość dużych stron na La Frite (TVP VOD to ponad 3 MB skryptów i otwiera się u Ciebie przez 12–14 sekund),
połączenia z Emitelem, Wikipedią, TVmaze i TMDB z samej La Frite, CEC z Twoim telewizorem (dziennik pokazuje przewód HDMI bez żyły CEC).

## Inny język menu

W paczce źródeł skopiuj `jezyki/en.txt` na przykład jako `jezyki/de.txt`, przetłumacz drugą kolumnę i zmień nazwę w wierszu `#nazwa`. `python3 tools/jezyki.py` sprawdzi formaty i dołączy język do obrazu,
a `python3 tools/kraje.py de` doda nazwy krajów. Teksty, których jeszcze nie ma, wychodzą po angielsku. Jedno tłumaczenie zajmuje w SPI około 14 KB.

## Budowanie i testy

`./zbuduj.sh` w paczce źródeł pobiera przypięte wersje i składa ten sam zestaw (Ubuntu 24.04, ok. 6 GB miejsca). Testy są w `testy/`. Opis własnych aplikacji jest w `APLIKACJE.md`.
Aplikację na telefon składa `telefon/zbuduj-apk.sh`, bez Android Studio. Będzie podpisana Twoim kluczem, więc przed instalacją odinstaluj moją.
Własne łatki: `kernel/amvdec-hevc-brak-klatki.patch` (sterownik dekodera), `tools/ffmpeg-hevc.patch`, `hb/quickjs-pamiec.patch` i `gry/ihslib.patch` (sprawdzanie danych z sieci, blokady, opóźnienie, ustawienia obrazu).
Firmware startowy to U-Boot ze źródeł Libre Computer spakowany narzędziem i plikami producenta, tak jak oryginalny.

Wygląd menu jest własny, tylko w duchu dekoderów z oprogramowaniem ADB; nie ma w nim ich grafik ani znaków.

Okładki: zdjęcia z programu TV Emitela (należą do ich właścicieli), hasła i obrazki z Wikipedii (teksty CC BY-SA, obrazki na licencjach podanych przy plikach), dane i obrazki TVmaze (tvmaze.com, CC BY-SA),
TMDB: This product uses the TMDB API but is not endorsed or certified by TMDB. Plakaty należą do ich właścicieli i służą tu tylko do pokazania w domu.
Opisy polskich serwisów powstały po przejrzeniu publicznych wtyczek Kodi i Enigma2; w paczce nie ma ich kodu. Znaki i nagrania należą do nadawców.
W paczce nie ma żadnych okładek, adresów strumieni ani plików z aplikacji nadawców; opisy serwisów mają tylko adresy ich publicznych API i stron startowych.

Kraje, języki i strefy czasowe: Unicode CLDR (Unicode License) i baza stref IANA (domena publiczna).

AirPlay i DLNA: własna implementacja według nieoficjalnego opisu AirPlay, źródeł shairport-sync i specyfikacji UPnP. Klucz odbiornika AirPlay, znany od 2011 r. i obecny we wszystkich wolnych odbiornikach, skrypt budowania wyjmuje ze źródeł shairport-sync. AirPlay, iPad i iPhone to znaki Apple Inc.

Dom: własna implementacja według dokumentacji producentów (Shelly, Tasmota, Yeelight, WLED, Home Assistant, Zigbee2MQTT) i opisów protokołów z projektów SonoffLAN, python-miio, python-kasa i tinytuya; ich kodu tu nie ma. Opisy modeli Xiaomi podaje miot-spec.org. Nazwy marek należą do ich właścicieli, a żaden z producentów nie sprawdzał tego programu.

Pogoda: dane [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0).

Google Cast: własna implementacja według dokumentacji Google i źródeł openscreen (Chromium, BSD); kodu z nich tu nie ma. Google Cast, Chromecast i Google Home to znaki Google LLC.

Gry: biblioteka ihslib (LGPL-3.0, autor Mariotaku) z łatką `gry/ihslib.patch`; `./zbuduj.sh` składa program gier od nowa z jej źródeł, także zmienionych przez Ciebie. To nieoficjalny klient, Valve go nie sprawdzało i może kiedyś zmienić protokół. Steam i Steam Remote Play to znaki Valve Corporation.
Układy padów: SDL_GameControllerDB (zlib).

Kody pilotów: zbiór CoreELEC/remotes (CC0) i mapy klawiszy jądra Linux (GPL-2.0), w osobnym pliku danych.

Pełne teksty licencji są w folderze `licencje/`. W skrócie: jądro, U-Boot, BusyBox GPL-2.0; EFL BSD i LGPL-2.1; Mesa, libdrm MIT; FFmpeg LGPL-3.0+; ihslib LGPL-3.0; mbedTLS Apache-2.0; libssh2, tinyalsa, protobuf-c BSD;
FreeType FTL; Lua, stb, QuickJS MIT; nanosvg, SDL_GameControllerDB zlib; libpng, zlib, libjpeg-turbo na własnych licencjach typu BSD; czcionki Inter i Liberation Sans (OFL), DejaVu; mikrokod dekodera (c) Amlogic,
pliki startowe BL2/BL30/BL31 z repozytorium Libre Computer.
