# MorseOSLAB Interface

<img src="MorseOSLAB-sch_V1.png" alt="Schemat interfejsu MorseOSLAB" width="400">

[Polski](#polski) · [English](#english) · [Deutsch](#deutsch)

## Polski

**Zalecana płytka to Waveshare RP2350-Zero.** RP2040 może mieć problemy z bezpośrednią komunikacją USB z niektórymi urządzeniami. W takim przypadku podłącz moduł przez hub USB z transmisją danych.

Użyj płytki z wyprowadzonymi **GPIO 4 i GPIO 5**, portem USB z transmisją danych i trybem **BOOTSEL**. Dla RP2040 wybierz obraz CircuitPython przeznaczony dla swojej płytki i sprawdź nazwy pinów w kodzie.

Moduł pozwala podłączyć fizyczny klucz telegraficzny do iPhone’a z aplikacją MorseOSLAB na iOS. Dzięki temu możesz ćwiczyć nadawanie alfabetem Morse’a na własnym kluczu, korzystając z ćwiczeń i dekodowania w aplikacji.

Mam dostępne płytki PCB do tego projektu. Jeśli wolisz wykonać moduł samodzielnie, w repozytorium znajdziesz schemat, pliki produkcyjne i gotowe oprogramowanie. Przy przygotowanych elementach sam montaż zajmuje kilka minut, a koszt modułu jest niewielki.

### Pliki projektu

| Plik | Zawartość |
| --- | --- |
| [MorseOSLAB-sch_V1.png](MorseOSLAB-sch_V1.png) | Schemat połączeń interfejsu w wersji V1. |
| [MorseOSLAB-board-V1.png](MorseOSLAB-board-V1.png) | Podgląd projektu płytki PCB. |
| [MorseOSLAB_GERBERS_V1.zip](MorseOSLAB_GERBERS_V1.zip) | Pliki Gerber i pliki wierceń potrzebne do zamówienia płytki. |
| [MorseOSLAB-RP2350-V2.uf2](MorseOSLAB-RP2350-V2.uf2) | Gotowy firmware dla Waveshare RP2350-Zero. |
| [CircuitPython-RP2040-Zero-10.3.2.uf2](CircuitPython-RP2040-Zero-10.3.2.uf2) | Obraz CircuitPython dla RP2040-Zero. |
| [MorseOSLAB-RP2350-V1.uf2](MorseOSLAB-RP2350-V1.uf2), [VBAND-RP2040-CircuitPython_V1.zip](VBAND-RP2040-CircuitPython_V1.zip) | Poprzednie wersje. |
| [VBAND-RP2040-Zero_V2.uf2](VBAND-RP2040-Zero_V2.uf2) | Natywny firmware VBAND dla RP2040-Zero. |
| [VBAND-RP2040-CircuitPython_V2.zip](VBAND-RP2040-CircuitPython_V2.zip) | Pliki VBAND dla CircuitPython. |
| [modul1.jpg](modul1.jpg), [modul2.jpg](modul2.jpg), [modul3.jpg](modul3.jpg), [modul4.jpg](modul4.jpg), [modul5.jpg](modul5.jpg) | Zdjęcia modułu. |
| [case.jpg](case.jpg), [MorseOSLAB-case-1.stl](MorseOSLAB-case-1.stl), [MorseOSLAB-case-2.stl](MorseOSLAB-case-2.stl) | Zdjęcie obudowy i dwa pliki STL do druku 3D. |

### Montaż i uruchomienie

1. Przygotuj elementy i połącz je zgodnie ze schematem. Jeśli zamawiasz PCB, użyj plików produkcyjnych z archiwum ZIP.
2. **RP2350-Zero.** Przytrzymaj BOOTSEL podczas podłączania płytki do komputera. Skopiuj `MorseOSLAB-RP2350-V2.uf2` na dysk **RP2350**. Płytka uruchomi się ponownie.
3. Podłącz klucz do modułu, a moduł przewodem USB z transmisją danych do iPhone’a z MorseOSLAB. W aplikacji wybierz interfejs w **Settings → General → Key input** i uruchom ćwiczenie **Free keying**, żeby sprawdzić nadawanie.

### RP2040-Zero jako klawiatura VBAND

Wybierz ten wariant, jeśli aplikacja ma odbierać łopatki jako lewy i prawy Ctrl. **Tip → GP5 (DIT), Ring → GP4 (DAH), Sleeve → GND.**

1. Pobierz i rozpakuj [`VBAND-RP2040-CircuitPython_V2.zip`](VBAND-RP2040-CircuitPython_V2.zip).
2. Jeśli płytka nie ma jeszcze CircuitPython, przytrzymaj BOOTSEL podczas podłączania i skopiuj obraz na dysk **RPI-RP2**. Po restarcie pojawi się **CIRCUITPY**. [`CircuitPython-RP2040-Zero-10.3.2.uf2`](CircuitPython-RP2040-Zero-10.3.2.uf2)
3. Zrób kopię obecnych plików na **CIRCUITPY**. Skopiuj `boot.py` i `code.py` z archiwum V2 do głównego katalogu tego dysku, wysuń go i podłącz moduł ponownie.
4. W MorseOSLAB wybierz **VBAND Keyboard** i sprawdź obie łopatki w **Free keying**.

**Natywny UF2**

[VBAND-RP2040-Zero_V2.uf2](VBAND-RP2040-Zero_V2.uf2)

Zrób kopię plików z **CIRCUITPY**, jeśli płytka go używa. Przytrzymaj **BOOTSEL** podczas podłączania i skopiuj plik UF2 na dysk **RPI-RP2**. Po restarcie wybierz **VBAND Keyboard** i sprawdź łopatki w **Free keying**.

### Inny mikrokontroler jako źródło MIDI

Możesz użyć innego mikrokontrolera, który zgłasza się do iPhone’a jako standardowe urządzenie **USB MIDI 1.0**. Wysyłaj komunikaty na **kanale 1**. W profilu MorseOSLAB **GP5 → nuta 69 (A4)**, a **GP4 → nuta 70 (A♯4/B♭4)**. Przy zwarciu styku do GND wyślij raz **Note On** z velocity **100**, a po zwolnieniu **Note Off** z velocity **0**. Aplikacja akceptuje też Note On z velocity 0 jako zwolnienie. Obsługuj oba styki niezależnie i eliminuj drgania styków. Wybierz urządzenie w **Settings → General → Key input**. Możesz dopasować numery nut dla obsługiwanego wejścia, jeśli aplikacja udostępnia dla niego ustawienia nut.

### Aktualizacja firmware’u RP2350-Zero

<img src="modul_boot.jpg" alt="Przycisk BOOTSEL zaznaczony na czerwono" width="400">

1. Pobierz plik [MorseOSLAB-RP2350-V2.uf2](https://github.com/hamhobbypl/morseoslab/blob/main/MorseOSLAB-RP2350-V2.uf2).
2. Odłącz moduł od USB. Przytrzymaj zaznaczony na zdjęciu przycisk **BOOTSEL** i podłącz moduł do komputera przewodem USB z transmisją danych.
3. Gdy pojawi się dysk **RP2350**, puść przycisk i skopiuj na dysk pobrany plik UF2. Moduł uruchomi się ponownie, a dysk zniknie.

## English

**Waveshare RP2350-Zero is the recommended board.** The RP2040 may have trouble communicating directly over USB with some devices. If this happens, connect the module through a USB data hub.

Use a board with exposed **GPIO 4 and GPIO 5**, a USB data port and **BOOTSEL** mode. For an RP2040 board, choose its matching CircuitPython image and check the pin names in the code.

This interface connects a physical Morse key to an iPhone running the MorseOSLAB app for iOS. Use your own key to practise sending Morse code and see what the app decodes.

You can build the interface yourself at low cost using the schematic, manufacturing files and ready-to-flash firmware in this repository. Once you have the parts ready, assembly takes just a few minutes.

### Project files

| File | Contents |
| --- | --- |
| [MorseOSLAB-sch_V1.png](MorseOSLAB-sch_V1.png) | V1 wiring schematic. |
| [MorseOSLAB-board-V1.png](MorseOSLAB-board-V1.png) | Preview of the PCB layout. |
| [MorseOSLAB_GERBERS_V1.zip](MorseOSLAB_GERBERS_V1.zip) | Gerber and drill files for PCB fabrication. |
| [MorseOSLAB-RP2350-V2.uf2](MorseOSLAB-RP2350-V2.uf2) | Ready-to-flash firmware for Waveshare RP2350-Zero. |
| [CircuitPython-RP2040-Zero-10.3.2.uf2](CircuitPython-RP2040-Zero-10.3.2.uf2) | CircuitPython image for RP2040-Zero. |
| [MorseOSLAB-RP2350-V1.uf2](MorseOSLAB-RP2350-V1.uf2), [VBAND-RP2040-CircuitPython_V1.zip](VBAND-RP2040-CircuitPython_V1.zip) | Previous versions. |
| [VBAND-RP2040-Zero_V2.uf2](VBAND-RP2040-Zero_V2.uf2) | Native VBAND firmware for RP2040-Zero. |
| [VBAND-RP2040-CircuitPython_V2.zip](VBAND-RP2040-CircuitPython_V2.zip) | VBAND files for CircuitPython. |
| [modul1.jpg](modul1.jpg), [modul2.jpg](modul2.jpg), [modul3.jpg](modul3.jpg), [modul4.jpg](modul4.jpg), [modul5.jpg](modul5.jpg) | Photos of the module. |
| [case.jpg](case.jpg), [MorseOSLAB-case-1.stl](MorseOSLAB-case-1.stl), [MorseOSLAB-case-2.stl](MorseOSLAB-case-2.stl) | Enclosure photo and two STL files for 3D printing. |

### Assembly and setup

1. Gather the parts and connect them as shown in the schematic. If ordering a PCB, use the manufacturing files from the ZIP archive.
2. **RP2350-Zero.** Hold BOOTSEL while connecting the board to your computer. Copy `MorseOSLAB-RP2350-V2.uf2` to the **RP2350** drive. The board will restart.
3. Connect the Morse key to the module, then connect the module to your iPhone with a USB data cable. Select the interface in **Settings → General → Key input** and open **Free keying** to test sending.

### RP2040-Zero as a VBAND keyboard

Choose this option to report the paddles as Left and Right Ctrl. **Tip → GP5 (DIT), Ring → GP4 (DAH), Sleeve → GND.**

1. Download and extract [`VBAND-RP2040-CircuitPython_V2.zip`](VBAND-RP2040-CircuitPython_V2.zip).
2. If CircuitPython is not installed, hold BOOTSEL while connecting the board and copy the image to **RPI-RP2**. **CIRCUITPY** appears after reboot. [`CircuitPython-RP2040-Zero-10.3.2.uf2`](CircuitPython-RP2040-Zero-10.3.2.uf2)
3. Back up the existing files on **CIRCUITPY**. Copy `boot.py` and `code.py` from the V2 archive to the root of that drive, eject it and reconnect the module.
4. Select **VBAND Keyboard** in MorseOSLAB and test both paddles in **Free keying**.

**Native UF2**

[VBAND-RP2040-Zero_V2.uf2](VBAND-RP2040-Zero_V2.uf2)

Back up the files on **CIRCUITPY** if the board uses it. Hold **BOOTSEL** while connecting the board and copy the UF2 to **RPI-RP2**. After reboot, select **VBAND Keyboard** and test the paddles in **Free keying**.

### Using another microcontroller as a MIDI source

You can use another microcontroller that presents itself to the iPhone as a standard **USB MIDI 1.0** device. Send messages on **channel 1**. The MorseOSLAB profile uses **GP5 → note 69 (A4)** and **GP4 → note 70 (A♯4/B♭4)**. When a contact closes to GND, send one **Note On** with velocity **100**. On release, send **Note Off** with velocity **0**. The app also accepts a velocity-zero Note On as a release. Debounce each contact and handle both independently. Select the device under **Settings → General → Key input**. You can adjust note numbers for compatible inputs when the app shows note settings.

### Updating RP2350-Zero firmware

<img src="modul_boot.jpg" alt="BOOTSEL button circled in red" width="400">

1. Download [MorseOSLAB-RP2350-V2.uf2](https://github.com/hamhobbypl/morseoslab/blob/main/MorseOSLAB-RP2350-V2.uf2).
2. Unplug the module. Hold the **BOOTSEL** button shown in the photo while connecting the module to your computer with a USB data cable.
3. When the **RP2350** drive appears, release the button and copy the downloaded UF2 file to the drive. The module will restart and the drive will disappear.

## Deutsch

**Empfohlen wird der Waveshare RP2350-Zero.** Beim RP2040 kann es mit manchen Geräten bei direkter USB-Verbindung zu Kommunikationsproblemen kommen. Schließe das Interface in diesem Fall über einen USB-Hub mit Datenübertragung an.

Verwende eine Platine mit zugänglichen **GPIO 4 und GPIO 5**, einem USB-Datenanschluss und **BOOTSEL**-Modus. Wähle für eine RP2040-Platine das passende CircuitPython-Image und prüfe die Pinnamen im Code.

Mit diesem Interface kannst du eine Morsetaste an ein iPhone mit der iOS-App MorseOSLAB anschließen. Damit kannst du das Geben von Morsezeichen mit deiner eigenen Taste üben und sehen, welche Zeichen die App dekodiert.

Du kannst das Interface mit geringem Kostenaufwand selbst bauen. Schaltplan, Fertigungsdateien und die fertige Firmware findest du in diesem Repository. Wenn alle Bauteile bereitliegen, dauert der Zusammenbau nur wenige Minuten.

### Projektdateien

| Datei | Inhalt |
| --- | --- |
| [MorseOSLAB-sch_V1.png](MorseOSLAB-sch_V1.png) | Schaltplan des Interfaces in Version V1. |
| [MorseOSLAB-board-V1.png](MorseOSLAB-board-V1.png) | Vorschau des Platinenlayouts. |
| [MorseOSLAB_GERBERS_V1.zip](MorseOSLAB_GERBERS_V1.zip) | Gerber- und Bohrdateien für die Platinenfertigung. |
| [MorseOSLAB-RP2350-V2.uf2](MorseOSLAB-RP2350-V2.uf2) | Fertige Firmware für den Waveshare RP2350-Zero. |
| [CircuitPython-RP2040-Zero-10.3.2.uf2](CircuitPython-RP2040-Zero-10.3.2.uf2) | CircuitPython-Image für RP2040-Zero. |
| [MorseOSLAB-RP2350-V1.uf2](MorseOSLAB-RP2350-V1.uf2), [VBAND-RP2040-CircuitPython_V1.zip](VBAND-RP2040-CircuitPython_V1.zip) | Frühere Versionen. |
| [VBAND-RP2040-Zero_V2.uf2](VBAND-RP2040-Zero_V2.uf2) | Native VBAND-Firmware für RP2040-Zero. |
| [VBAND-RP2040-CircuitPython_V2.zip](VBAND-RP2040-CircuitPython_V2.zip) | VBAND-Dateien für CircuitPython. |
| [modul1.jpg](modul1.jpg), [modul2.jpg](modul2.jpg), [modul3.jpg](modul3.jpg), [modul4.jpg](modul4.jpg), [modul5.jpg](modul5.jpg) | Fotos des Moduls. |
| [case.jpg](case.jpg), [MorseOSLAB-case-1.stl](MorseOSLAB-case-1.stl), [MorseOSLAB-case-2.stl](MorseOSLAB-case-2.stl) | Gehäusefoto und zwei STL-Dateien für den 3D-Druck. |

### Aufbau und Inbetriebnahme

1. Lege die Bauteile bereit und verbinde sie gemäß dem Schaltplan. Wenn du eine Platine bestellst, verwende die Fertigungsdateien aus dem ZIP-Archiv.
2. **RP2350-Zero.** Halte BOOTSEL gedrückt, während du die Platine mit dem Computer verbindest. Kopiere `MorseOSLAB-RP2350-V2.uf2` auf das Laufwerk **RP2350**. Die Platine startet neu.
3. Schließe die Morsetaste an das Modul an und verbinde das Modul per USB-Datenkabel mit deinem iPhone. Wähle das Interface unter **Settings → General → Key input** und teste das Geben in **Free keying**.

### RP2040-Zero als VBAND-Tastatur

In diesem Modus meldet das Modul die Hebel als linke und rechte Strg-Taste. **Tip → GP5 (DIT), Ring → GP4 (DAH), Sleeve → GND.**

1. Lade das Archiv herunter und entpacke es. [`VBAND-RP2040-CircuitPython_V2.zip`](VBAND-RP2040-CircuitPython_V2.zip).
2. Falls CircuitPython noch fehlt, halte beim Anschließen BOOTSEL gedrückt und kopiere das Image auf **RPI-RP2**. Nach dem Neustart erscheint **CIRCUITPY**. [`CircuitPython-RP2040-Zero-10.3.2.uf2`](CircuitPython-RP2040-Zero-10.3.2.uf2)
3. Sichere die vorhandenen Dateien auf **CIRCUITPY**. Kopiere `boot.py` und `code.py` aus dem V2-Archiv in das Hauptverzeichnis, wirf das Laufwerk aus und schließe das Modul erneut an.
4. Wähle in MorseOSLAB **VBAND Keyboard** und prüfe beide Hebel in **Free keying**.

**Native UF2-Datei**

[VBAND-RP2040-Zero_V2.uf2](VBAND-RP2040-Zero_V2.uf2)

Sichere die Dateien auf **CIRCUITPY**, falls die Platine CircuitPython verwendet. Halte beim Anschließen **BOOTSEL** gedrückt und kopiere die UF2-Datei auf **RPI-RP2**. Wähle nach dem Neustart **VBAND Keyboard** und prüfe die Hebel in **Free keying**.

### Anderen Mikrocontroller als MIDI-Quelle verwenden

Du kannst einen anderen Mikrocontroller verwenden, der sich beim iPhone als Standardgerät für **USB MIDI 1.0** anmeldet. Sende die Nachrichten auf **Kanal 1**. Das MorseOSLAB-Profil verwendet **GP5 → Note 69 (A4)** und **GP4 → Note 70 (A♯4/B♭4)**. Sende beim Schließen eines Kontakts gegen GND einmal **Note On** mit Velocity **100**. Sende beim Loslassen **Note Off** mit Velocity **0**. Die App erkennt auch Note On mit Velocity 0 als Loslassen. Entprelle beide Kontakte und verarbeite sie unabhängig voneinander. Wähle das Gerät unter **Settings → General → Key input**. Bei kompatiblen Eingängen kannst du die Notennummern ändern, wenn die App die entsprechenden Einstellungen anzeigt.

### Firmware-Update für RP2350-Zero

<img src="modul_boot.jpg" alt="Rot markierte BOOTSEL-Taste" width="400">

1. Lade die Firmware herunter. [MorseOSLAB-RP2350-V2.uf2](https://github.com/hamhobbypl/morseoslab/blob/main/MorseOSLAB-RP2350-V2.uf2).
2. Trenne das Modul vom USB-Anschluss. Halte die auf dem Foto markierte **BOOTSEL**-Taste gedrückt und verbinde das Modul mit einem USB-Datenkabel mit dem Computer.
3. Sobald das Laufwerk **RP2350** angezeigt wird, lass die Taste los und kopiere die heruntergeladene UF2-Datei auf das Laufwerk. Das Modul startet neu und das Laufwerk verschwindet.
