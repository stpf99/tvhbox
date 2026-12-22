# tvhbox 0.3.1 dla La Frite (AML-S805X-AC, 512 MB i 1 GB)

Klient TVHeadend, który startuje z pendrive'a albo z kości SPI NOR i cały działa z pamięci RAM: telewizja, program TV, nagrania,
filmy z sieci i pilot w telefonie. Jądro mainline z łatkami LibreELEC 13, obraz przez DRM/KMS, dekodowanie MPEG-2, H.264 i HEVC w układzie,
menu na bibliotekach EFL rysowane przez Mali-450. Steruje się pilotem na podczerwień (np. od boxa z Androidem), pilotem telewizora, telefonem albo klawiaturą.

**Zanim zaczniesz.** Wersje 0.2.x działają na prawdziwej La Frite. Nowe w 0.3, czyli menu na Mali i firmware startowy do SPI, były
uruchamiane tylko w emulatorach (co dokładnie, jest na końcu). Dlatego zacznij od pendrive'a, a do SPI wgrywaj dopiero wtedy, gdy wszystko działa.

## Co nowego w 0.3.1

* Pilot na podczerwień: 48 znanych układów (Mecool, X96, Tanix, Beelink, Minix, Khadas i inne) rozpoznaje sam, a każdego innego można nauczyć z ekranu.
* Klawisze głośności, wyciszenia i zasilania, także na klawiaturze USB. Uśpiony tvhbox pokazuje czarny ekran.
* Firmware startowy jest ten sam co w 0.3. Do aktualizacji wystarczy podmienić `tvhbox.bin` i `boot.scr` albo użyć strony www.

## Co nowego w 0.3

* Menu z animacjami, zawsze czarny tekst na białym tle: Start, Telewizja, Program, Filmy, Seriale, Nagrania, Źródła, Szukaj, Ustawienia.
* Lista kanałów w czterech układach: kategorie z TVHeadend, źródła z internetu, radio osobno i „Teraz leci” według rodzaju trwającej audycji.
* Program TV w trzech układach, nagrywanie pojedyncze i seriami, przypomnienia, ikony stacji z TVHeadend.
* Filmy i kanały ze źródeł dodawanych jak w Kodi: pendrive, UPnP/DLNA, FTP, SFTP, listy M3U (w tym iptv-org), Xtream Codes.
* Pilot w telefonie: `http://tvhbox.local/remote`.
* Aktualizacja przez przeglądarkę albo z pendrive'a, sprawdzana w pamięci RAM przed zapisem.
* Firmware startowy tvhbox do SPI: start bez pendrive'a, a do wyboru także USB, eMMC i sieć LAN.

## Zalecana kolejność

1. **Pendrive.** Wgraj obraz `tvhbox-lafrite-0.3.1.img.gz` (Etcher, Raspberry Pi Imager; kasuje zawartość pendrive'a) albo skopiuj pięć plików
   z folderu `pendrive/` na partycję FAT32. Z wersji 0.2.x wystarczy podmienić i dodać `boot.scr`, `tvhbox.bin`, `tvhbox-fw.bin`
   i `tvhbox-uboot.bin`, a swój `tvhbox.txt` zostawić (z `etap=1`).
2. **Start z pendrive'a** (`etap=1`). SPI zostaje bez zmian. Sprawdź obraz, dźwięk, menu i sieć.
   U-Boot producenta szuka systemu najpierw na eMMC, więc moduł eMMC z innym systemem na razie wyjmij.
3. **Próba firmware'u startowego.** Na telewizorze: Ustawienia → Start i aktualizacja → Zainstaluj w SPI z pendrive'a →
   „tvhbox i firmware startowy” → „Zrób próbę”. Oryginalny firmware wczyta nowy z pendrive'a do RAM i odda mu start. W SPI nic się nie zapisuje.
   Gdy tvhbox znów się pokaże i napisze „Próba firmware'u udana”, firmware działa na tej płytce.
   Gdy ekran zostanie czarny dłużej niż minutę, wyłącz i włącz zasilanie: płytka wróci do oryginalnego firmware'u.
4. **Zapis w SPI** z tego samego miejsca w menu. Najpierw powstaje na pendrivie `kopia-spi.bin` (całe 16 MB, sprawdzone odczytem), potem tvhbox,
   na końcu firmware startowy. Nie wyłączaj wtedy zasilania. Po wszystkim pendrive można wyjąć.
   Tylko ten krok może unieruchomić płytkę: gdyby po nim nie wstała, potrzebny będzie komputer z Linuksem i przewód USB A–A (opis niżej).
5. **Skopiuj `kopia-spi.bin` na komputer.** Jest w niej firmware, z którym przyszła Twoja płytka.

Można też poprzestać na punkcie 2 i zawsze startować z pendrive'a albo w punkcie 4 wybrać „Sam tvhbox”: wtedy firmware producenta zostaje,
a pendrive z `boot.scr` i `tvhbox.txt` jest dalej potrzebny do startu.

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
| prawo | pasek z programem, a drugi raz: opis, ścieżka dźwięku, napisy, nagrywanie |
| wróć | strona Start |
| cyfry | numer kanału |
| żółty, niebieski, czerwony, zielony | dźwięk, napisy, Ustawienia, Start |

Na stronach „wróć” albo „góra” z pierwszego wiersza przechodzi na zakładki, a „wróć” jeszcze raz wraca do telewizji.
Klawiatura USB działa tak samo (strzałki, Enter, Esc).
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
| iptv-org | wybór listy: Polska, po polsku, według kategorii, języka, kraju i kilka krajów osobno |
| M3U | dowolny adres `http://` lub `https://` |
| Xtream Codes | `http://serwer:8080`, użytkownik, hasło |

Listy iptv-org zbierają strumienie dostępne publicznie. Część bywa wyłączona albo działa tylko w swoim kraju; klient pisze wtedy, że kanału nie da się otworzyć.
SFTP zapamiętuje klucz serwera przy pierwszym połączeniu i odmawia, gdy klucz się zmieni. Film zapamiętuje miejsce przerwania.

## Pilot podczerwieni

Płytka ma odbiornik podczerwieni, więc nadaje się pilot od boxa z Androidem, a także od wielu tunerów i starszych telewizorów (NEC, RC-5, RC-6, Sony).
Wystarczy nacisnąć kilka klawiszy: tvhbox zna 48 układów i pisze na ekranie, który rozpoznał. Piloty Bluetooth, zwykle te z mikrofonem, nie zadziałają.

**Inny pilot albo pomylone klawisze:** Ustawienia → Pilot → Pilot podczerwieni → Naucz klawiszy pilota (to samo jest na `http://tvhbox.local/`).
Ekran prosi o kolejne klawisze. Pierwszych sześć jest koniecznych (strzałki, OK, wróć), potem OK pomija klawisz, którego nie ma, a wróć kończy i zapisuje.
Naukę można zacząć pilotem w telefonie, pilotem telewizora albo klawiaturą.

* Dom prowadzi na stronę Start, menu i info pokazują opcje, EPG otwiera program, czerwony ustawienia, żółty zmienia dźwięk, niebieski napisy.
* Głośność zmienia telewizor przez CEC, a gdy nie odpowiada, sam tvhbox.
* Zasilanie usypia tvhbox i telewizor (telewizor tylko przez CEC), a naciśnięte drugi raz budzi.
* Gdy pilot telewizora też nadaje na podczerwień i przeszkadza, wyłącz odbiornik w tym samym menu albo wpisz `podczerwien=0`.

## Pilot w telefonie

`http://tvhbox.local/remote` albo `http://<adres>/remote`. Kod QR jest w Ustawienia → Pilot → Pilot w telefonie. Telefon musi być w tej samej sieci.
Oprócz klawiszy są tam kanały z ikonami w tych samych czterech układach, program, nagrania, głośność, wyszukiwanie i przewijanie filmu.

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
    serwer=                    puste = sam poszuka TVHeadend w sieci
    uzytkownik=
    haslo=

`etap=0` próba firmware'u startowego z RAM, `etap=1` start z pendrive'a, `etap=2` kopia SPI i zapis samego tvhbox od 2 MB, `etap=3` start z SPI.
Pozostałe klucze są opisane w samym pliku.

Ustawienia, źródła, przypomnienia i miejsca przerwania filmów są zapisywane na pendrivie startowym (`etap=1`) albo w SPI (po instalacji).
Hasła do serwerów leżą tam zwykłym tekstem.

## Gdy coś nie działa

* **Czarny ekran zamiast menu albo menu w paskach**: wpisz w `tvhbox.txt` `gpu=0`. Menu rysuje wtedy procesor. Klient przechodzi na to także sam,
  gdy układ graficzny się zawiesi albo zgłosi błąd.
* **Nic nie widać od początku**: `komunikaty=1` pokaże napisy jądra. `raport.txt` na pendrivie mówi, czy skrypt startowy w ogóle ruszył.
* **Zacina się obraz**: Ustawienia → O systemie pokazuje dekoder, pamięć i stan odbioru.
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
  Strefa: Polska z czasem letnim, inna przez `strefa=`.

## Mapa SPI (16 MB)

| Adres | Zawartość |
|---|---|
| 0x000000 | firmware startowy (producenta albo tvhbox), 2 MB |
| 0x200000 | tvhbox: jądro, sterowniki, klient, menu (13,2 z 14,4 mln bajtów) |
| 0xFC0000 | źródła, przypomnienia, miejsca przerwania filmów (dwie kopie na zmianę) |
| 0xFE0000 | ustawienia |
| 0xFF0000 | polecenie jednorazowego startu i licznik nieudanych startów |

## Co sprawdzone, a co nie

**Na prawdziwej La Frite (0.2.x):** start z pendrive'a, HDMI, dekodowanie HEVC i H.264 w układzie, dźwięk, DHCP, połączenie z TVHeadend.

**W emulatorach i na komputerze (0.3):**

* pełny start w QEMU z pamięcią płytki 512 MB: U-Boot, pendrive USB, skrypt, jądro, klient; instalacja z ekranu do emulowanego SPI
  i porównanie całych 16 MB z plikami; start z tego SPI, zapis ustawień i przypomnień, kasowanie licznika startów,
* skrypt startowy i środowisko firmware'u w U-Boot sandbox: 44 sytuacji, w tym uszkodzony plik, przerwany zapis, zawieszona próba, trzy nieudane starty,
* aktualizacja, instalacja, próba i przywracanie: 22 sprawdzianów,
* menu: sterownik Mali (lima) skompilował wszystkie programy graficzne, rysowanie sprawdzone na programowym OpenGL, wymiana klatek na wirtualnym wyświetlaczu jądra,
* prawdziwy serwer TVHeadend z 21 kanałami i programem na 14 dni, FTP, SFTP, UPnP, M3U (3004 pozycje), Xtream Codes, HTTPS; losowe klawisze pod kontrolą błędów pamięci,
* CEC na szynie jądra z udawanymi telewizorami dziesięciu rodzajów,
* pilot podczerwieni: impulsy NEC, RC-5 i RC-6 wysłane przez prawdziwe dekodery jądra w QEMU (także zniekształcone o 12 %, trzymany klawisz, szybkie naciśnięcia)
  i 17 sprawdzianów rozpoznawania i nauki. Kody pochodzą z publicznych zbiorów i nie były sprawdzane na prawdziwych pilotach.

**Nie sprawdzone, bo wymaga Twojej płytki:** firmware startowy na prawdziwym SPI, menu rysowane przez prawdziwe Mali i jego płynność,
szybkość zapisu SPI, CEC z Twoim telewizorem, odbiornik podczerwieni na płytce.

## Budowanie i testy

`./zbuduj.sh` w paczce źródeł pobiera przypięte wersje i składa ten sam zestaw (Ubuntu 24.04, ok. 6 GB miejsca). Testy są w `testy/`.
Firmware startowy to U-Boot ze źródeł Libre Computer spakowany narzędziem i plikami producenta, tak jak oryginalny.

Wygląd menu jest własny, tylko w duchu dekoderów z oprogramowaniem ADB; nie ma w nim ich grafik ani znaków.

Kody pilotów: zbiór CoreELEC/remotes (CC0) i mapy klawiszy jądra Linux (GPL-2.0), w osobnym pliku danych.

Pełne teksty licencji są w folderze `licencje/`. W skrócie: jądro, U-Boot, BusyBox GPL-2.0; EFL BSD i LGPL-2.1; Mesa, libdrm MIT; FFmpeg LGPL-3.0+; mbedTLS Apache-2.0; libssh2, tinyalsa BSD;
FreeType FTL; Lua, stb MIT; libpng, zlib, libjpeg-turbo na własnych licencjach typu BSD; czcionki Inter (OFL) i DejaVu; mikrokod dekodera (c) Amlogic,
pliki startowe BL2/BL30/BL31 z repozytorium Libre Computer.
