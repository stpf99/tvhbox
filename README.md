# tvhbox 0.2 dla La Frite (AML-S805X-AC, 512 MB i 1 GB)

Klient TVHeadend, który startuje z pendrive'a albo z kości SPI NOR i cały działa z RAM.
Jądro mainline z łatkami LibreELEC 13, obraz przez DRM/KMS, dekodowanie MPEG-2, H.264 i HEVC w układzie (V4L2),
CEC, LAN z DHCP lub stałym adresem, ustawienia przez stronę www.

**Na prawdziwej La Frite ta wersja nie była jeszcze uruchamiana.** Zaczynaj od etapu 1, który niczego nie zapisuje w SPI.

## Pierwsze uruchomienie

1. Wgraj obraz na pendrive (kasuje jego zawartość): Etcher, Raspberry Pi Imager albo

       gunzip -c tvhbox-lafrite-0.2.img.gz | sudo dd of=/dev/sdX bs=4M conv=fsync

   Można też skopiować trzy pliki z folderu `pendrive/` na istniejącą partycję FAT32.
2. Otwórz na pendrivie `tvhbox.txt` i w razie potrzeby wpisz sieć i serwer:

       siec=dhcp                  albo   siec=static
                                         adres=192.168.1.60/24
                                         brama=192.168.1.1
                                         dns=192.168.1.1
       serwer=                    puste = sam poszuka TVHeadend w sieci
       uzytkownik=
       haslo=

3. Wyjmij z płytki moduł eMMC, jeśli jest na nim inny system: U-Boot sprawdza eMMC przed USB.
4. Włóż pendrive do gniazda USB **dalszego od złącza GPIO**, podłącz HDMI i LAN, włącz zasilanie.

## Co powinno być widać na telewizorze

| Kolejność | Na ekranie | Znaczenie |
|---|---|---|
| 1 | logo i napisy U-Boota | bootloader w SPI działa |
| 2 | `=== tvhbox 0.2 ===`, `suma kontrolna OK`, `Start jadra...` | pendrive odczytany |
| 3 | przewijające się komunikaty jądra (etap 1 i 2) | jądro działa, obraz przejęty po U-Boocie |
| 4 | panel z adresem i `http://tvhbox.local/` | sieć działa, trwa szukanie serwera |
| | ten sam panel z adresem MAC zamiast IP | kabel albo DHCP nie działa, wpisz stały adres |
| 5 | pierwszy kanał | |

Napisz, na którym kroku się zatrzymało, a najlepiej zrób zdjęcie ekranu.
Jeśli na ekranie nie ma nic, sprawdź pendrive w komputerze: plik `raport.txt` oznacza, że U-Boot uruchomił skrypt (krok 2).

## Adres w sieci

* Adres jest na ekranie, dopóki klient nie połączy się z serwerem, a potem po naciśnięciu czerwonego przycisku (tam też MAC).
* Strona ustawień: `http://tvhbox.local/` albo `http://<adres>/`. Dziennik z komunikatami jądra: `/log`.
* W routerze urządzenie przedstawia się jako `tvhbox`.
* Przy `siec=static` z błędnym adresem system wraca do DHCP.

## Etapy (`etap=` w tvhbox.txt)

* **1**: start z pendrive'a, SPI bez zmian.
* **2**: kopia całego SPI do `kopia-spi.bin` na pendrivie, zapis tvhbox od 2 MB, sprawdzenie odczytem, start. Pierwsze 2 MB (bootloader) nigdy nie są zapisywane.
* **3**: start wersji z SPI. Na pendrivie wystarczą `boot.scr` i `tvhbox.txt`, bo sam U-Boot Libre Computer nie umie wystartować niczego z SPI.

Etap 2 włącz dopiero, gdy etap 1 pokaże obraz i dźwięk. Ustawienia ze strony www zapisują się na stałe od etapu 2.

## Obraz

* Wyjście HDMI: 1080p50, a gdy telewizor go nie podaje, 1080p60 lub 720p. Inny tryb: `tryb=1080p60`.
* S805X jest przewidziany do 1080p60, więc na kanały 4K nie licz.
* 1080i i 576i: każde pole jest pokazywane osobno (bob, 50 na sekundę). Ruch jest płynny, ale drobne poziome linie mogą lekko drgać. Układ S805X nie ma w mainline sprzętowego usuwania przeplotu.
* Pamięć dla dekodera to 38 % RAM: 194 MB na płytce 512 MB i 389 MB na 1 GB.
* Gdy dekoder w układzie odmówi, klient przechodzi na dekodowanie procesorem (wystarcza na SD). Stan pokazuje wiersz „Dekoder obrazu” na stronie www.

## Pilot telewizora (CEC)

Góra/dół lub P+/P-: kanał, OK: lista, prawo: program, lewo: poprzedni kanał, cyfry, czerwony: diagnostyka, żółty: dźwięk, niebieski: napisy.
Działa też klawiatura USB. Wyłączenie telewizora usypia klienta, a włączenie go budzi.

Strona www nie ma hasła, więc trzymaj urządzenie tylko w sieci domowej.

## Przywracanie SPI

Z konsoli U-Boota (port szeregowy albo klawiatura USB i Esc przy starcie), bez ruszania bootloadera:

    load usb 0:1 0x0a000000 kopia-spi.bin
    sf probe
    sf update 0x0a200000 0x200000 0xe00000

## Co sprawdzone bez płytki, a co nie

Sprawdzone: pełny start w QEMU z 512 MB i 1 GB (U-Boot ze źródeł Libre Computer, pendrive USB, skrypt, jądro, klient) z DHCP i stałym adresem;
droga obrazu od interfejsu dekodera V4L2 przez DRM do złożonego ekranu, na sterownikach testowych jądra; CEC z udawanym telewizorem;
wyłączanie i włączanie TV; H.264, HEVC 8 i 10 bit, MPEG-2 i dźwięk z prawdziwego serwera TVHeadend; zapis ustawień na emulowanej kości NOR;
skrypt startowy w 25 sytuacjach, w tym z uszkodzonym plikiem i przerwanym zapisem.

Nie sprawdzone, bo wymaga La Frite: sterowniki samego układu (HDMI, dekoder amvdec, dźwięk, CEC, Ethernet, SPI) i zgodność z konkretnym telewizorem.

## Budowanie i testy

`./zbuduj.sh` w paczce źródeł pobiera przypięte wersje i składa ten sam zestaw. W `testy/` są sprawdziany: skrypt startowy w U-Boot sandbox,
pełny start w QEMU (U-Boot, USB, jądro, klient) i udawany telewizor CEC.

Licencje: jądro, U-Boot, BusyBox GPL-2.0; FFmpeg LGPL-2.1+; tinyalsa BSD; stb_truetype MIT/domena publiczna; czcionka DejaVu; mikrokod dekodera (c) Amlogic.
