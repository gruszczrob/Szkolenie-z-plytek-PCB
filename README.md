# Scenariusz Szkolenia: Projektowanie 4-warstwowych płytek PCB w KiCad 10.0 (Formula Student / Automotive)

> **Projekt praktyczny:** Moduł węzła CAN z dwoma wejściami analogowymi (**FS CAN Sensor Node**)  
> **Oprogramowanie:** KiCad 10.0 (interfejs polski z podanymi odpowiednikami angielskimi)  
> **Format:** Intensywny warsztat 2-dniowy (2 × ~4,5–5 h) z wariantem kompresji do 1 dnia (~8 h)  
> **Docelowa grupa:** Nowi członkowie zespołu Formula Student (początkujący — od zera do pełnej samodzielności projektowej)

---

## Spis treści

1. [Założenia szkolenia, cele i logistyka](#1-założenia-szkolenia-cele-i-logistyka)
2. [Specyfikacja techniczna płytki szkoleniowej (FS CAN Sensor Node)](#2-specyfikacja-techniczna-płytki-szkoleniowej-fs-can-sensor-node)
3. [Harmonogram szkolenia (wariant 2-dniowy i 1-dniowy)](#3-harmonogram-szkolenia-wariant-2-dniowy-i-1-dniowy)
4. [DZIEŃ 1 — Od założeń i obliczeń do zweryfikowanego schematu i modeli 3D](#4-dzień-1--od-założeń-i-obliczeń-do-zweryfikowanego-schematu-i-modeli-3d)
   - [Moduł 1: Po co projektujemy własne PCB? (PCB vs Arduino)](#moduł-1-po-co-projektujemy-własne-pcb-pcb-vs-arduino)
   - [Moduł 2: Proces przed otwarciem KiCada i kalkulacje inżynierskie](#moduł-2-proces-przed-otwarciem-kicada-i-kalkulacje-inżynierskie)
   - [Moduł 3: Start w KiCad 10 — projekt, biblioteki i architektura hierarchiczna](#moduł-3-start-w-kicad-10--projekt-biblioteki-i-architektura-hierarchiczna)
   - [Moduł 4: Tworzenie schematu elektrycznego krok po kroku + ERC](#moduł-4-tworzenie-schematu-elektrycznego-krok-po-kroku--erc)
   - [Moduł 5: Biblioteki footprintów, dobór obudów i przypisywanie modeli 3D](#moduł-5-biblioteki-footprintów-dobór-obudów-i-przypisywanie-modeli-3d)
5. [DZIEŃ 2 — Layout 4-warstwowy, routing, weryfikacja i zamknięcie projektu](#5-dzień-2--layout-4-warstwowy-routing-weryfikacja-i-zamknięcie-projektu)
   - [Moduł 6: Konfiguracja PCB pod JLCPCB, 4 warstwy i zarys mechaniczny płytki](#moduł-6-konfiguracja-pcb-pod-jlcpcb-4-warstwy-i-zarys-mechaniczny-płytki)
   - [Moduł 7: Strategia rozmieszczania elementów (Placement / Floorplanning)](#moduł-7-strategia-rozmieszczania-elementów-placement--floorplanning)
   - [Moduł 8: Wylewki miedzi, klasy sieci i profesjonalny routing (CAN, zasilanie, via stitching)](#moduł-8-wylewki-miedzi-klasy-sieci-i-profesjonalny-routing-can-zasilanie-via-stitching)
   - [Moduł 9: Weryfikacja DRC, porządkowanie sitodruku (Silkscreen) i kontrola 3D](#moduł-9-weryfikacja-drc-porządkowanie-sitodruku-silkscreen-i-kontrola-3d)
   - [Moduł 10: Zamknięcie projektu — pliki pod JLCPCB, STEP, SVN i Design Review](#moduł-10-zamknięcie-projektu--pliki-pod-jlcpcb-step-svn-i-design-review)
6. [Załącznik A: Checklista przed personalnym Design Review](#6-załącznik-a-checklista-przed-personalnym-design-review)
7. [Załącznik B: Ściągawka skrótów klawiszowych KiCad 10.0](#7-załącznik-b-ściągawka-skrótów-klawiszowych-kicad-100)
8. [Załącznik C: Szkielet do przyszłej prezentacji (mapa slajdów)](#8-załącznik-c-szkielet-do-przyszłej-prezentacji-mapa-slajdów)

---

## 1. Założenia szkolenia, cele i logistyka

### 1.1. Cel główny szkolenia
Po ukończeniu warsztatu początkujący członek zespołu Formula Student potrafi samodzielnie przejść **cały cykl projektowy 4-warstwowej płytki PCB w KiCad 10.0**: od analizy wymagań i czytania not katalogowych, przez obliczenia inżynierskie i czysty schemat hierarchiczny bez błędów ERC, aż po poprawnie zaprojektowany, zweryfikowany (DRC + 3D) layout PCB oraz przygotowanie kompletnej paczki plików produkcyjnych (JLCPCB), modelu 3D (STEP) dla działu mechanicznego i wrzucenie projektu na SVN do personalnego Design Review.

### 1.2. Formuła dydaktyczna
- **Blok teoretyczno-inżynierski (wykład na start Dnia 1 i krótkie wprowadzenia przed każdym etapem):** wyjaśniamy *dlaczego* podejmujemy dane decyzje (kluczowe pod pytania sędziów w konkurencji **Engineering Design**).
- **Warsztat synchroniczny („klikamy razem”):** prowadzący projektuje płytkę na rzutniku krok po kroku, a uczestnicy wykonują te same operacje na swoich laptopach.
- **Checkpointy ratunkowe:** co ~60–90 minut warto mieć na dysku/SVN gotowy stan projektu z danego etapu — jeśli ktoś zostanie w tyle lub uszkodzi plik, może dociągnąć checkpoint i iść dalej z grupą.
- **Warianty trudności dla wejść analogowych:**
  - **Wariant A (prostszy, 0–3,3 V):** szybki filtr RC + zabezpieczenie wejścia (gdy grupa potrzebuje więcej czasu na opanowanie obsługi KiCada).
  - **Wariant B (docelowy / ambitniejszy, 0–5 V automotive):** pełny tor kondycjonowania sygnału z czujników samochodowych 0–5 V (dzielnik napięcia + filtr dolnoprzepustowy RC + diody zabezpieczające Schottky/Zenera).

### 1.3. Przygotowanie przed szkoleniem (Paczka startowa dla uczestników)
Przed warsztatem prowadzący rozsyła (lub udostępnia na SVN) paczkę `Szkolenie_KiCad_Start.zip` zawierającą:
1. Instrukcję instalacji **KiCad 10.0** (z ustawieniem języka polskiego i standardowych bibliotek KiCad) oraz **myszki komputerowej** (praca na touchpadzie drastycznie spowalnia warsztat!).
2. **Noty katalogowe ([PDF](https://github.com/gruszczrob/Szkolenie-z-plytek-PCB/tree/main/Datasheety)):**
   - `DS_stm32g431c6.pdf` (STM32G431x6/x8/xB — w tym wariant `STM32G431KBU3`)
   - `tlv767.pdf` (stabilizator liniowy LDO `TLV76733DRVR`)
   - `MAX33040E-MAX33041E.pdf` (transceiver CAN `MAX33040EAKA+T`)
3. **Pobrane z Mousera (ECAD Models / SamacSys / Ultra Librarian) biblioteki startowe** dla 3 układów głównych:
   - pliki symboli (`.kicad_sym`),
   - pliki footprintów (`.kicad_mod`),
   - modele 3D (`.step` / `.stp`).
   *(Warto jeden symbol zostawić celowo z drobnym defektem albo pokazać import jednego układu „na żywo”, aby uczestnicy nauczyli się zarówno importu, jak i krytycznej weryfikacji gotowca z datasheetem).*
4. **Dostęp do SVN i zespołowa biblioteka `KiCAD Repo`:** uczestnicy pobierają (`SVN Checkout`) z repozytorium SVN folder **`KiCAD Repo`**, znajdujący się w katalogu nadrzędnym (ponad folderem `WUT 8`), do stałej lokalizacji na dysku (np. `C:\WUT_Racing\KiCAD Repo`), skąd zostanie podpięta globalnie w KiCadzie (zawiera m.in. złącze Molex `CONN04_2157601044_MOL`).
5. **Zestaw reguł projektowych JLCPCB (4 warstwy)** lub ściągawkę z wartościami do wpisania ręcznie w *Ustawieniach płytki*.

---

## 2. Specyfikacja techniczna płytki szkoleniowej (FS CAN Sensor Node)

Projektujemy realistyczny, funkcjonalny moduł elektroniczny klasy Formula Student: **węzeł pomiarowy CAN (2 kanały analogowe + komunikacja CAN + zasilanie 12 V → 3,3 V + interfejs debugowania SWD)**.

### 2.1. Architektura funkcjonalna

```mermaid
flowchart LR
    PWR_IN["Złącze J1: Molex 1x4\n(CONN04_2157601044_MOL)\n+12V LV / GND / CANH / CANL"] --> PROT["Zabezpieczenia 12V\n(PTC + Schottky + TVS)"]
    PROT --> LDO["TLV76733DRVR\nLDO 12V -> 3.3V\n(WSON-6 + EP)"]
    LDO -->|"+3V3"| MCU["STM32G431KBU3\nCortex-M4 170 MHz\n(UFQFPN32 + EP)"]
    LDO -->|"+3V3"| CAN_IC["MAX33040EAKA+T\nCAN Transceiver\n(SOT23-8)"]
    LDO -->|"+3V3A (filtr)"| MCU
    SWD["Złącze J2: SWD\n(Goldpin 1x5)"] <--> MCU
    SENS["Złącze J3: 2x ADC\n(Goldpin 1x4)"] --> COND["Kondycjonowanie ADC\nWariant A: 0-3.3V\nWariant B: 0-5V"]
    COND -->|"PA0, PA1"| MCU
    MCU <-->|"PA11/PA12\nFDCAN1"| CAN_IC
    CAN_IC <-->|"CAN_H+ / CAN_L-\n+ Switch 120 Ohm"| PWR_IN
    UI["LED statusowa\n+ Przycisk RESET\n+ TestPointy"] <--> MCU
```

### 2.2. Zestawienie 3 głównych układów scalonych (zweryfikowane z notami katalogowymi)

| Rola | Oznaczenie (MPN) | Obudowa | Kluczowe parametry z datasheetu | Krytyczne pułapki projektowe |
| :--- | :--- | :--- | :--- | :--- |
| **Mikrokontroler (MCU)** | **`STM32G431KBU3`** | **UFQFPN32** (5 × 5 mm, raster 0,5 mm, z padem termicznym) | Cortex-M4 170 MHz, 128 KB Flash, 32 KB SRAM, 1× FDCAN, 2× ADC 12-bit, zakres temp. **-40°C do +125°C** (sufiks `3`) | • Pad termiczny (Pin 33) **musi** być połączony z GND.<br>• Brak pinu `VBAT`; `VDDA/VREF+` są wspólne na pinie 15.<br>• Piny `PA0`/`PA1` są typu **TT_a (NIE są 5 V-tolerant! Maks. $V_{DD}+0,3\text{ V}$)**.<br>• `PB8-BOOT0` wymaga pull-down 10 kΩ.<br>• `PG10-NRST` ma wbudowany pull-up 40 kΩ — dajemy tylko 100 nF do GND + przycisk. |
| **Stabilizator napięcia (LDO)** | **`TLV76733DRVR`** | **WSON-6 (DRV)** (2 × 2 mm, raster 0,65 mm, z padem termicznym) | Stałe wyjście **3,3 V**, $V_{IN} = 2,5\text{–}16\text{ V}$ (Abs Max **18 V**), $I_{OUT\max} = 1\text{ A}$, $R_{\theta JA} = 77,7\text{ }^\circ\text{C/W}$, $T_{J\max} = 125\text{ }^\circ\text{C}$ | • **Pin 2 (`SNS`) MUSI być połączony z Pin 1 (`OUT`)** — nie wolno go zostawić wiszącego!<br>• Pad termiczny (Pin 7) do masy z przelotkami termicznymi.<br>• Przy 12 V → 3,3 V realny prąd limituje **moc strat (ciepło)**, a nie katalogowe 1 A!<br>• Ochrona przed prądem wstecznym (dioda Schottky'ego OUT → IN przy zasilaniu z programatora). |
| **Transceiver CAN** | **`MAX33040EAKA+T`** | **SOT23-8** | Zasilanie **+3,3 V**, do 5 Mbps, ochrona zwarciowa **±40 V**, CMR **±25 V**, ESD **±40 kV HBM**, temp. -40°C do +125°C | • **Pin 8 (`STBY`) ma wewnętrzny pull-up do VDD (100–250 kΩ)!** Pozostawiony niepodłączony usypia układ i blokuje nadawanie — w trybie normalnym **musi** być zwarty do GND!<br>• Pin 5 (`SHDN`) do GND.<br>• Kondensator 100 nF tuż przy Pin 3 (`VDD`). |

### 2.3. Mapa połączeń (Pinout) dla `STM32G431KBU3` (UFQFPN32)

| Pin STM32 | Nazwa w datasheecie | Sygnał w projekcie | Podłączenie / Uwagi |
| :---: | :--- | :--- | :--- |
| **1, 17** | `VDD` | `+3V3` | Po jednym kondensatorze **100 nF (0402)** tuż przy każdym pinie + jeden zbiorczy **4,7 µF (0603)** |
| **16, 32** | `VSS` | `GND` | Bezpośrednio do płaszczyzny masy (`In1.Cu`) |
| **33 (EP)** | `Exposed pad` | `GND` | Pad termiczny pod układem + matryca przelotek termicznych do GND |
| **14** | `VSSA` | `GND` | Masa analogowa (do wspólnej płaszczyzny GND przy pinie 14) |
| **15** | `VDDA/VREF+` | `+3V3A` | Z `+3V3` przez koralik ferrytowy (lub 0 Ω/bridge) + kondensatory **10 nF (0402)** i **1 µF (0402/0603)** tuż przy pinie |
| **2, 3** | `PF0-OSC_IN`, `PF1-OSC_OUT` | `NC` | Nieużywane (brak zewnętrznego kwarcu — taktowanie z wewnętrznego HSI16; omówić ograniczenie!) |
| **4** | `PG10-NRST` | `NRST` | Kondensator **100 nF** do GND + przycisk Reset (SW1) do GND + pin na złączu SWD + TestPoint |
| **5** | `PA0` (`ADC12_IN1`) | `ADC_IN1` | Wejście analogowe nr 1 (szybki kanał ADC; uwaga: max 3,3 V / TT_a) |
| **6** | `PA1` (`ADC12_IN2`) | `ADC_IN2` | Wejście analogowe nr 2 (szybki kanał ADC; uwaga: max 3,3 V / TT_a) |
| **18** | `PA8` | `LED_STAT` | Dioda LED statusowa (zielona) przez rezystor ograniczający prąd (np. 680 Ω lub 1 kΩ) |
| **21** | `PA11` (`FDCAN1_RX`, AF9) | `CAN_RX` | Do `MAX33040E` Pin 4 (`RXD`) |
| **22** | `PA12` (`FDCAN1_TX`, AF9) | `CAN_TX` | Do `MAX33040E` Pin 1 (`TXD`) |
| **23** | `PA13` (`SWDIO`) | `SWDIO` | Złącze programatora SWD (J2) |
| **24** | `PA14` (`SWCLK`) | `SWCLK` | Złącze programatora SWD (J2) |
| **26** | `PB3` (`TRACESWO`) | `SWO` (opcj.) | Złącze programatora SWD (J2) lub `NC` |
| **31** | `PB8-BOOT0` | `BOOT0` | Rezystor pull-down **10 kΩ** do GND (+ opcjonalny solder bridge do `+3V3`) |
| **Pozostałe** | `PA2–PA7`, `PA9–10`, `PA15`, `PB0`, `PB4–7` | `NC` | Oznaczone flagą *Brak połączenia* (`Q`) |

### 2.4. Złącza (Molex Micro-Fit+ dla zasilania/CAN + Goldpiny dla SWD i ADC)
- **`J1` (Zasilanie + CAN — Molex Micro-Fit+ 1×4 kątowe THT, `CONN04_2157601044_MOL` z zespołowej biblioteki `KiCAD Repo`):** `1: +12V_IN`, `2: GND`, `3: CAN_H+`, `4: CAN_L-`
- **`J2` (SWD Debug — Goldpin 1×5):** `1: +3V3`, `2: SWDIO`, `3: GND`, `4: SWCLK`, `5: NRST` *(opcjonalnie 1×6 z `SWO`)*
- **`J3` (Wejścia analogowe — Goldpin 1×4):** `1: SENS_IN1`, `2: GND`, `3: SENS_IN2`, `4: GND` *(zwrócić uwagę, dlaczego dajemy masę obok sygnałów analogowych — ścieżka powrotna i ekranowanie!)*

---

## 3. Harmonogram szkolenia (wariant 2-dniowy i 1-dniowy)

### Wariant docelowy: 2 dni warsztatowe (2 × ok. 4,5–5 h)

| Dzień | Blok | Czas | Zakres tematyczny |
| :---: | :--- | :---: | :--- |
| **Dzień 1** | **Moduł 1** | 25 min | Wprowadzenie: po co własne PCB zamiast Arduino? (koszt, rozmiar, automotive, FS) |
| **Dzień 1** | **Moduł 2** | 50 min | Proces przed KiCadem + czytanie datasheetów + **kalkulacje inżynierskie** (LDO vs Buck, moc strat, dzielnik ADC, LED) |
| **Dzień 1** | *Przerwa* | 15 min | — |
| **Dzień 1** | **Moduł 3** | 40 min | Konfiguracja KiCad 10, globalna biblioteka zespołu (`KiCAD Repo` z SVN) + lokalna z Mousera, arkusze hierarchiczne |
| **Dzień 1** | **Moduł 4** | 105 min | Rysowanie schematu (4 arkusze + zabezpieczenia + wariant ADC A/B + TestPointy/MH/Bridges) + **ERC** |
| **Dzień 1** | *Przerwa* | 15 min | — |
| **Dzień 1** | **Moduł 5** | 45 min | Biblioteki footprintów, decyzja SMD 0402 vs większe, przypisywanie footprintów i **modeli 3D** |
| **Dzień 2** | **Moduł 6** | 45 min | Import do PCB (`F8`), reguły JLCPCB, stos **4 warstw**, klasy sieci, kształt płytki i zaokrąglenie narożników |
| **Dzień 2** | **Moduł 7** | 45 min | Floorplanning i rozmieszczanie elementów (Placement) — priorytety, kondensatory blisko pinów, kontrola 3D |
| **Dzień 2** | *Przerwa* | 15 min | — |
| **Dzień 2** | **Moduł 8** | 105 min | Wylewki miedzi (GND na 3 warstwach + `+3V3` na 3. warstwie), routing bez 90°/przekoszeń, **pary różnicowe CAN**, **via stitching** |
| **Dzień 2** | *Przerwa* | 15 min | — |
| **Dzień 2** | **Moduł 9** | 40 min | Sprawdzenie **DRC**, porządkowanie sitodruku (Silkscreen), ostateczna weryfikacja 3D |
| **Dzień 2** | **Moduł 10** | 40 min | Eksport pod **JLCPCB** (Gerber/Drill/BOM/CPL) + podgląd GerbView, eksport **3D STEP**, porządek na **SVN** i **personalny Design Review** |

### Wariant kompresji do 1 intensywnego dnia (~7,5–8 h)
Jeśli szkolenie musi zmieścić się w jednym dniu:
- Zrób **Wariant A** wejść analogowych (0–3,3 V), a Wariant B (0–5 V) omów na slajdzie i zostaw jako zadanie domowe.
- Udostępnij uczestnikom gotową, już podpiętą bibliotekę symboli + footprintów + modeli 3D (w Modułach 3 i 5 pokaż ręczny import tylko dla 1 elementu, np. `MAX33040EAKA+T`, zamiast dla wszystkich 3).
- Skróć Moduł 2 do 30 min (gotowy arkusz kalkulacyjny z wyliczeniami do omówienia na ekranie).

---

## 4. DZIEŃ 1 — Od założeń i obliczeń do zweryfikowanego schematu i modeli 3D

---

### Moduł 1: Po co projektujemy własne PCB? (PCB vs Arduino)
- **Czas:** 25 min (wykład wprowadzający)
- **Cel:** Zbudowanie odpowiedniego nastawienia inżynierskiego — uczestnicy rozumieją, że płytka PCB to nie „sztuka dla sztuki”, lecz realna przewaga w inżynierii i na zawodach Formula Student.

#### Co omawiamy krok po kroku:
1. **Arduino / płytki stykowe vs dedykowane PCB:**
   - **Rozmiar i masa:** w bolidzie Formula Student każdy gram i każdy centymetr sześcienny w obudowie ma znaczenie. Gotowe moduły (Arduino + shield CAN + osobna przetwornica + kabelki) zajmują wielokrotnie więcej miejsca.
   - **Koszt:** własne PCB z JLCPCB (5 sztuk 4-warstwowych za kilkanaście–kilkadziesiąt dolarów) + gołe układy kosztują często mniej niż zestaw gotowych modułów/shieldów, szczególnie przy produkcji kilku egzemplarzy (zapas na zawody!).
   - **Niezawodność w środowisku automotive/FS:** wibracje bolidu, wilgoć, kurz i zakłócenia EMI od falownika/silnika błyskawicznie niszczą połączenia na goldpinach z kabelkami typu Dupont. Lutowane PCB ze złączami z zatrzaskiem daje powtarzalność i bezpieczeństwo.
   - **Możliwości techniczne — nie wszystko da się na Arduino:** mikrokontroler `STM32G431` (170 MHz, FPU, sprzętowy FDCAN, precyzyjne ADC, zaawansowane timery), dedykowane zabezpieczenia ±40 V na CAN (`MAX33040E`), wielowarstwowa masa i kontrola zakłóceń EMI są nieosiągalne na typowym zestawie hobbystycznym.
   - **Jakość i serwisowalność:** punkty pomiarowe (testpointy), opisane złącza, powtarzalna dokumentacja, łatwa wymiana całego modułu w paddocku w 2 minuty.

#### Dlaczego tak robimy / Pod Engineering Design:
- Sędziowie Engineering Design w Formula Student bardzo źle oceniają „pająki” z gotowych płytek rozwojowych — pytają o **niezawodność (reliability)**, **masę**, **odporność na wibracje** i **uzasadnienie wyboru architektury**. Własne, przemyślane PCB to fundament wysokiej punktacji w dziale elektroniki.

#### Najczęstsze błędy i pułapki:
- Przekonanie początkujących, że „skoro działa na biurku na Arduino, to w bolidzie też zadziała”.
- Projektowanie własnej płytki „na ślepo” bez wcześniejszej analizy (do czego przechodzimy w Module 2).

---

### Moduł 2: Proces przed otwarciem KiCada i kalkulacje inżynierskie
- **Czas:** 50 min (wykład + wspólne obliczenia na tablicy/ekranie)
- **Cel:** Wpojenie zasady **„80% błędów PCB powstaje zanim jeszcze otworzysz program CAD”**. Nauka czytania not katalogowych i wykonywania podstawowych obliczeń inżynierskich.

#### Co omawiamy krok po kroku:

1. **Przemyślenie projektu i solidny research (Architektura blokowa):**
   - Zanim narysujesz pierwszą kreskę, rozpisz na kartce/schemacie blokowym: *jakie są wejścia, wyjścia, komunikacja, zasilanie, środowisko pracy (temperatura, napięcia, zakłócenia) i wymagania mechaniczne (obudowa, złącza)*.
   - Dobry research potrafi skrócić projektowanie o połowę (np. wybór `MAX33040E` z wbudowaną ochroną ±40 V i ±40 kV ESD upraszcza obwód wejściowy CAN!).
2. **Sprawdzenie sprawdzonych elementów w zespole (Reuse):**
   - Zawsze najpierw sprawdzamy dokumentację z poprzednich sezonów na SVN oraz magazyn zespołu: czy używaliśmy już tego STM32, tego LDO, tego transceivera CAN?
   - Zalety: sprawdzone footprinty, gotowy kod/biblioteki w software, znane pułapki uruchomieniowe, części dostępne „od ręki” w szufladzie, mniejsze koszty wysyłek.
3. **Analiza zasilania i napięć w systemie (Bilans energetyczny):**
   - Sprawdzamy wymagane napięcia wszystkich układów:
     - `STM32G431KBU3`: $V_{DD} = 1,71\text{–}3,6\text{ V}$ → zasilamy **3,3 V**.
     - `MAX33040EAKA+T`: $V_{DD} = 3,0\text{–}3,6\text{ V}$ → zasilamy **3,3 V** *(uwaga: wiele starszych transceiverów CAN wymaga 5 V — sprawdzenie tego na starcie oszczędza dodawania drugiej przetwornicy i konwerterów poziomów!)*.
     - Czy czujniki zewnętrzne potrzebują 5 V? Jeśli tak, trzeba zdecydować, czy 5 V przychodzi z głównej wiązki LV, czy potrzebujemy drugiej przetwornicy na płytce.
   - **LDO vs Przetwornica impulsowa (Step-Down / Buck) — kluczowa różnica:**
     - **Stabilizator liniowy (LDO — nasz `TLV76733`):** działa jak „inteligentny rezystor szeregowy”. Nadmiar napięcia $(V_{IN} - V_{OUT})$ zamienia w **ciepło**.
       - *Zalety:* bardzo mały rozmiar, tylko 2 kondensatory (brak cewki!), brak szumów przełączania (świetne dla ADC!), niska cena, prosty layout.
       - *Wady:* niska sprawność przy dużym spadku napięcia ($\eta \approx \frac{V_{OUT}}{V_{IN}} = \frac{3,3}{12} \approx 27,5\%$ — aż 72,5% energii idzie w ciepło!) i **silne grzanie się** przy większych prądach.
     - **Przetwornica impulsowa (Step-Down / Buck):** kluczuje tranzystor z wysoką częstotliwością i magazynuje energię w cewce.
       - *Zalety:* wysoka sprawność (85–95%), małe straty ciepła nawet przy 1–3 A z 12 V / 24 V.
       - *Wady:* większa powierzchnia (cewka, dioda/tranzystory, kompensacja), trudniejszy layout PCB (pętle prądowe EMI!), wyższe tętnienia na wyjściu.
4. **Konsultacja z zespołem (Pre-design Review):**
   - Rozmowa: jakie piny ADC/CAN/timery preferowane, jak programujemy, wymiary, otwory montażowe, kierunek wyjścia złączy, czy nie dublujemy funkcji, czy nie ma lepszego/prostszego rozwiązania.
5. **Zbieranie dokumentacji (Datasheety i schematy referencyjne):**
   - Pobieramy oficjalne noty katalogowe producentów (ST, TI, Analog Devices) i zaznaczamy kluczowe sekcje: *Absolute Maximum Ratings*, *Recommended Operating Conditions*, *Pin Configuration*, *Typical Application Circuit*, *Thermal Information*, *Layout Guidelines*.
   - **Przykłady „wyłapane” z naszych 3 datasheetów na żywo (pokazujemy na rzutniku!):**
     - `TLV767` str. 4: pin `SNS` musi być zwarty do `OUT`!
     - `MAX33040E` str. 4 i 14: pin `STBY` ma wewnętrzny pull-up — zostawienie go w powietrzu zablokuje nadawanie CAN!
     - `STM32G431` str. 68: schemat zasilania `VDD` (n×100 nF + 4,7 µF) i `VDDA` (10 nF + 1 µF); str. 117: obwód `NRST` bez zewnętrznego pull-upu; str. 124 przypis 3: zalecenie diody Schottky'ego na wejściach ADC!
     - **Uwaga o braku zewnętrznego kwarcu (HSE):** na szkoleniu upraszczamy schemat i używamy wewnętrznego oscylatora `HSI16` (±1% w 0–85°C, -2%..+1,5% w -40..125°C). Wyjaśniamy wyraźnie: *do prostego CAN w warunkach pokojowych zadziała, ale na prawdziwej płytce bolidu przy wysokich prędkościach CAN / FDCAN i wysokich temperaturach należy dodać zewnętrzny rezonator kwarcowy (np. 8/16 MHz), aby zachować tolerancję zegara wymaganą przez ISO 11898*.

6. **Kalkulacje inżynierskie (pod Engineering Design):**
   - **Kalkulacja 1 — Budżet prądowy i termika LDO `TLV76733DRVR`:**
     - Szacowany pobór prądu płytki:
       - `STM32G431KBU3` (Run 170 MHz, datasheet str. 76): max ~44 mA (@ 125°C), typ. ~26 mA + peryferia ~10 mA → przyjmijmy **~40 mA**.
       - `MAX33040EAKA+T` (stan dominujący przy obciążeniu 60 Ω, datasheet str. 4): typ. 36 mA, max **50 mA**.
       - Dioda LED statusowa + dzielniki: **~5–10 mA**.
       - **Razem (worst-case):** $I_{OUT} \approx 100\text{ mA}$ (typowo ok. 60–80 mA).
     - Spadek napięcia na diodzie Schottky'ego na wejściu 12 V: ok. 0,4 V → $V_{IN\_LDO} \approx 11,6\text{ V}$ (dla bezpieczeństwa liczymy też dla pełnego napięcia akumulatora LV ~13,8 V!).
     - Moc wydzielana jako ciepło w `TLV76733DRVR`:
       $$P_D = (V_{IN} - V_{OUT}) \cdot I_{OUT} = (11,6\text{ V} - 3,3\text{ V}) \cdot 0,1\text{ A} = 0,83\text{ W}$$
     - Z tabeli *Thermal Information* (str. 6 datasheeta TLV767) dla obudowy **WSON-6 (DRV)**: $R_{\theta JA} = 77,7\text{ }^\circ\text{C/W}$.
     - Przyrost temperatury złącza:
       $$\Delta T = P_D \cdot R_{\theta JA} = 0,83\text{ W} \cdot 77,7\text{ }^\circ\text{C/W} \approx 64,5\text{ }^\circ\text{C}$$
     - Temperatura złącza $T_J = T_A + \Delta T$:
       - W warsztacie ($T_A = 25\text{ }^\circ\text{C}$): $T_J \approx 89,5\text{ }^\circ\text{C}$ (OK, poniżej limitu $125\text{ }^\circ\text{C}$).
       - W zamkniętej skrzynce w bolidzie w upał ($T_A = 60\text{ }^\circ\text{C}$): $T_J \approx 124,5\text{ }^\circ\text{C}$ (**na granicy!** — stąd krytyczna rola dużej wylewki miedzi GND i przelotek termicznych pod padem termicznym DRV, które realnie obniżają $R_{\theta JA}$ poniżej wartości JEDEC!).
     - **Kontrprzykład:** *„Ale w datasheecie na 1. stronie napisali 1 A!”* — sprawdźmy: przy $I_{OUT} = 500\text{ mA}$ i $12\text{ V} \to 3,3\text{ V}$ mamy $P_D = 4,35\text{ W} \implies \Delta T > 330\text{ }^\circ\text{C}$ → natychmiastowe zadziałanie zabezpieczenia termicznego (*Thermal Shutdown* przy $180\text{ }^\circ\text{C}$). **Wniosek:** przy prądach > 100–150 mA z 12 V na 3,3 V **musimy** użyć przetwornicy Step-Down (Buck)!
   - **Kalkulacja 2 — Dobór rezystora dla diody LED (na 3,3 V):**
     - Dioda zielona SMD 0402 ($V_F \approx 2,0\text{ V}$, docelowy prąd $I_F \approx 2\text{ mA}$ — nowoczesne LED SMD przy 2 mA świecą już bardzo jasno, a nie obciążają LDO i pinu MCU!):
       $$R_{LED} = \frac{V_{CC} - V_F}{I_F} = \frac{3,3\text{ V} - 2,0\text{ V}}{0,002\text{ A}} = 650\text{ }\Omega \implies \text{dobieramy standardowe } 680\text{ }\Omega\text{ (lub } 1\text{ k}\Omega\text{)}$$
   - **Kalkulacja 3 — Dzielnik napięcia i filtr RC dla Wariantu B (ADC 0–5 V → 0–3,3 V):**
     - Piny `PA0`/`PA1` są typu `TT_a` — maksymalne bezpieczne napięcie to $3,3\text{ V}$. Skalujemy $5\text{ V} \to \approx 3,2\text{ V}$ (z zapasem na tolerancję rezystorów 1% i stabilizatora):
       - Wybieramy $R_1 = 2,2\text{ k}\Omega$ (1%), $R_2 = 3,9\text{ k}\Omega$ (1%):
         $$V_{ADC} = 5\text{ V} \cdot \frac{R_2}{R_1 + R_2} = 5\text{ V} \cdot \frac{3,9}{2,2 + 3,9} = 3,197\text{ V}$$
       - Sprawdzamy impedancję zastępczą dzielnika (dla ADC w STM32 — Tabela 61, str. 121):
         $$R_{eq} = R_1 \parallel R_2 = \frac{2,2 \cdot 3,9}{2,2 + 3,9} \approx 1,41\text{ k}\Omega$$
         *(Z Tabeli 61 dla 12-bit fast channel przy czasie próbkowania 47,5 cykla $R_{AIN\max} = 2,2\text{ k}\Omega$ — dzielnik ma odpowiednią, niską impedancję i nie zafałszuje pomiaru ADC!)*
       - Filtr dolnoprzepustowy RC (z kondensatorem $C_f = 100\text{ nF}$ równolegle do $R_2$):
         $$f_c = \frac{1}{2\pi \cdot R_{eq} \cdot C_f} = \frac{1}{2\pi \cdot 1407\text{ }\Omega \cdot 100\text{ nF}} \approx 1,13\text{ kHz}$$
         *(Skutecznie tłumi zakłócenia wysokoczęstotliwościowe z układu napędowego, przepuszczając sygnały z czujników).*
   - **Kalkulacja 4 — Zapas napięciowy wejścia 12 V (uwaga automotive!):**
     - `TLV767` ma max napięcie pracy $16\text{ V}$ i *Absolute Maximum* $18\text{ V}$. W pełni naładowany akumulator LV (np. 4S LiFePO4 = 14,4 V) jest bezpieczny, ale szpilki napięcia w bolidzie potrafią przekroczyć 18 V — dlatego stosujemy **diodę TVS** (np. `SMBJ14A` lub `SMAJ15A`) oraz bezpiecznik polimerowy PTC.

#### Dlaczego tak robimy / Pod Engineering Design:
- Sędziowie na zawodach uwielbiają pytania: *„Skąd wziąłeś te wartości rezystorów?”*, *„Czy ten LDO się nie przegrzeje w 50°C w obudowie?”*, *„Dlaczego LDO, a nie Buck?”*, *„Czy sprawdziłeś impedancję wejściową ADC?”*. Zapisanie tych 4 prostych obliczeń w dokumentacji (i w komentarzu na schemacie!) daje natychmiastowe punkty.

#### Najczęstsze błędy i pułapki:
- Patrzenie wyłącznie na prąd maksymalny LDO z 1. strony datasheeta („1 A”) bez policzenia mocy strat $P_D$.
- Stosowanie w dzielniku ADC zbyt dużych rezystorów (np. 100 kΩ / 200 kΩ), co powoduje błędy próbkowania ADC.
- Mylenie oznaczeń obudów przy pobieraniu dokumentacji (np. `STM32G431KBU3` to 32-pin UFQFPN32, a `CBT3` to 48-pin LQFP48 — zawsze sprawdzamy tabelę *Ordering Information* na końcu datasheeta!).

---

### Moduł 3: Start w KiCad 10 — projekt, biblioteki i architektura hierarchiczna
- **Czas:** 40 min (warsztat krok po kroku)
- **Cel:** Utworzenie uporządkowanego projektu KiCad 10, podpięcie **globalnej biblioteki zespołowej (`KiCAD Repo` z SVN)** dla całego KiCada, skonfigurowanie lokalnej biblioteki projektu (przyjaznej dla SVN) oraz rozplanowanie arkuszy hierarchicznych.

#### Instrukcja krok po kroku w KiCad 10.0:
1. **Utworzenie projektu:**
   - `Plik → Nowy projekt...` (*File → New Project...*) → tworzymy folder `FS_CAN_Sensor_Node`.
   - Omawiamy strukturę plików KiCad: `.kicad_pro` (ustawienia projektu), `.kicad_sch` (schematy), `.kicad_pcb` (płytka), `sym-lib-table` i `fp-lib-table` (lokalne tabele bibliotek projektu!).
2. **Pobranie i globalne podpięcie zespołowej biblioteki `KiCAD Repo` (dla całego KiCada):**
   - **Pobranie z SVN:** każdy uczestnik wchodzi na repozytorium SVN do katalogu nadrzędnego **ponad folderem `WUT 8`**, odnajduje folder **`KiCAD Repo`** i pobiera go (`SVN Checkout`) w stałe, niezmienne miejsce na dysku (np. `C:\WUT_Racing\KiCAD Repo` — **ważne:** nie przenosimy go później, bo KiCad zapamiętuje tę ścieżkę!).
   - **Dlaczego dodajemy ją GLOBALNIE (do całego KiCada), a nie tylko do tego jednego projektu?** Bo ze sprawdzonych elementów zespołowych (np. złączy Molex takich jak `CONN04_2157601044_MOL`) będziemy korzystać w **każdym kolejnym projekcie PCB** dla bolidu — konfigurujemy ją raz i jest dostępna we wszystkich projektach (wystarczy regularnie robić `SVN Update` na folderze `KiCAD Repo`).
   - **Dodanie symboli globalnie:**
     - W oknie głównym KiCad (lub Edytorze schematów): `Ustawienia → Zarządzaj bibliotekami symboli...` (*Preferences → Manage Symbol Libraries...*).
     - Wybieramy zakładkę **Biblioteki globalne** (*Global Libraries*).
     - Klikamy ikonę folderu (*Dodaj istniejącą bibliotekę do tabeli*), wskazujemy pliki `.kicad_sym` wewnątrz pobranego folderu `KiCAD Repo` i zatwierdzamy **OK**.
   - **Dodanie footprintów globalnie:**
     - `Ustawienia → Zarządzaj bibliotekami footprintów...` (*Preferences → Manage Footprint Libraries...*).
     - Zakładka **Biblioteki globalne** (*Global Libraries*) → ikona folderu → wskazujemy foldery `.pretty` z `KiCAD Repo` → **OK**.
   - *(Opcjonalnie — jeśli footprinty w `KiCAD Repo` korzystają ze zmiennej ścieżki modeli 3D):* `Ustawienia → Konfiguruj ścieżki...` (*Preferences → Configure Paths...*) → dodajemy zmienną wskazującą folder modeli 3D wewnątrz `KiCAD Repo`.
   - **Weryfikacja:** wciskamy `A` na schemacie i wyszukujemy **`CONN04_2157601044_MOL`** — symbol złącza Molex 1×4 z biblioteki zespołowej powinien pojawić się od razu na liście!
3. **Organizacja lokalnej biblioteki projektu (kluczowe pod SVN!):**
   - Wewnątrz folderu projektu tworzymy podfoldery:
     - `libs/` (na własny plik symboli `FS_Training.kicad_sym`),
     - `libs/FS_Training.pretty/` (na footprinty `.kicad_mod`),
     - `libs/3dmodels/` (na modele 3D `.step`),
     - `docs/` (na 3 noty katalogowe PDF — dokumentacja zawsze razem z projektem!).
   - **Konfiguracja biblioteki symboli:**
     - Otwieramy *Edytor symboli* (*Symbol Editor*) lub z poziomu schematu: `Ustawienia → Zarządzaj bibliotekami symboli...` (*Preferences → Manage Symbol Libraries...*).
     - Wybieramy zakładkę **Biblioteki specyficzne dla projektu** (*Project Specific Libraries*) — w przeciwieństwie do wspólnej biblioteki zespołowej `KiCAD Repo`, nowe/jednorazowe elementy z Mousera trzymamy lokalnie przy projekcie!
     - Dodajemy naszą bibliotekę z użyciem zmiennej ścieżki względnej: `${KIPRJMOD}/libs/FS_Training.kicad_sym`.
     - **Dlaczego `${KIPRJMOD}`?** Bo po pobraniu projektu z **SVN** na komputer innego członka zespołu (inna nazwa użytkownika Windows, inny dysk) biblioteki będą działać od razu bez błędów „brak symbolu”!
4. **Import symboli pobranych z Mousera i kontrola z datasheetem:**
   - Pokazujemy proces dodania symboli z paczki startowej (pobranej z Mousera) do naszej biblioteki `FS_Training.kicad_sym`:
     - W Edytorze symboli: `Plik → Importuj → Symbol...` (*File → Import → Symbol...*) lub skopiowanie symbolu do biblioteki projektu.
     - Importujemy kolejno: `STM32G431KBU3`, `TLV76733DRVR`, `MAX33040EAKA+T`.
   - **Obowiązkowy rytuał weryfikacji symbolu (5 minut, które ratują płytkę!):**
     - Sprawdzamy dla `TLV76733DRVR`: czy Pin 1 = `OUT`, Pin 2 = `SNS`, Pin 3 = `GND`, Pin 4 = `EN`, Pin 5 = `GND`, Pin 6 = `IN`, Pin 7 = `EP/PAD`?
     - Sprawdzamy dla `MAX33040EAKA+T`: czy Pin 1 = `TXD`, Pin 2 = `GND`, Pin 3 = `VDD`, Pin 4 = `RXD`, Pin 5 = `SHDN`, Pin 6 = `CANL`, Pin 7 = `CANH`, Pin 8 = `STBY`?
     - Sprawdzamy dla `STM32G431KBU3`: czy są wszystkie 32 piny + Pin 33 (`EP/VSS`), czy numery pinów zgadzają się z Figure 5 (str. 44 datasheeta)?
     - Zwracamy uwagę na **typ elektryczny pinów** (*Wejście*, *Wyjście*, *Wejście zasilania*, *Pasywny*) — to od nich zależy działanie późniejszego ERC!
5. **Ustawienia strony arkusza (*Ustawienia strony* / *Page Settings*) — wypełnianie tabelki rysunkowej:**
   - W Edytorze schematów klikamy ikonę *Ustawienia strony* (`Plik → Ustawienia strony...`).
   - Wypełniamy spójnie wszystkie pola tabelki (pojawią się w prawym dolnym rogu schematu i na wydrukach PDF):
     - **Rozmiar papieru:** `A4` (poziomo),
     - **Data wydania (*Issue Date*):** klikamy `<<<` (bieżąca data),
     - **Rewizja (*Revision*):** `v1.0`,
     - **Tytuł (*Title*):** `FS CAN Sensor Node`,
     - **Firma / Zespół (*Company*):** `WUT Racing`,
     - **Komentarz 1 (*Comment 1*):** `Autor: Imię i Nazwisko` (np. `Autor: Jan Kowalski`).
   - Zaznaczamy pole **Eksportuj do innych arkuszy** (*Export to other sheets*), aby te same dane (WUT Racing, autor, tytuł, rewizja) skopiowały się automatycznie na wszystkie 4 podarkusze! *(W KiCad 10 można też używać zmiennych tekstowych `${TITLE}`, `${REV}`, `${COMPANY}`).*
6. **Podział schematu na arkusze hierarchiczne (Arkusz główny `Root`):**
   - Tłumaczymy zalety podziału hierarchicznego: porządek, czytelność na Design Review i Engineering Design, możliwość ponownego użycia gotowych bloków (np. arkusza `CAN.kicad_sch` na kolejnej płytce bolidu!), możliwość podziału pracy między osoby w zespole.
   - Na arkuszu głównym (`FS_CAN_Sensor_Node.kicad_sch`) dodajemy narzędziem **Dodaj arkusz hierarchiczny** (`S`) cztery bloki:
     1. `Power` → plik `Power.kicad_sch` (Zasilanie 12 V, zabezpieczenia, LDO 3,3 V, otwory montażowe)
     2. `MCU` → plik `MCU.kicad_sch` (STM32G431KBU3, zasilanie + filtracja, Reset, BOOT0, SWD, LED)
     3. `CAN` → plik `CAN.kicad_sch` (MAX33040EAKA+T, switch terminacji 120 Ω, ochrona ESD)
     4. `Analog_IO` → plik `Analog_IO.kicad_sch` (Złącze czujników, 2 tory ADC — Wariant A lub B)
   - Na arkuszu głównym (lub w `Power`/`CAN`) możemy też umieścić główne złącze `J1` (Zasilanie + CAN) i połączyć arkusze na poziomie `Root` tak, aby pierwsza strona schematu działała jak **czytelny schemat blokowy całej płytki**!

#### Dlaczego tak robimy / Pod Engineering Design:
- Pierwsza strona schematu w PDF to pierwsze, co widzi sędzia. Jeśli widzi 4 czytelne bloki połączone magistralami/etykietami hierarchicznymi zamiast „makaronu” 100 linii na jednej stronie, od razu ocenia projekt jako profesjonalny.

#### Najczęstsze błędy i pułapki:
- Zapisywanie symboli w ścieżce bezwzględnej `C:\Users\Kowalski\Downloads\...` (projekt nie otworzy się u nikogo innego po ściągnięciu z SVN!).
- Ślepa wiara w symbol pobrany z internetu bez sprawdzenia numeracji pinów z PDF-em producenta.
- Mylenie etykiet lokalnych (`L`), globalnych (`Ctrl+L`) i hierarchicznych (`H`):
  - **Lokalna (`L`):** łączy tylko w obrębie jednego arkusza.
  - **Hierarchiczna (`H`):** tworzy interfejs wejścia/wyjścia arkusza widoczny jako pin na bloku w arkuszu nadrzędnym (idealna do sygnałów takich jak `CAN_TX`, `CAN_RX`, `ADC_IN1`, `ADC_IN2`).
  - **Symbole zasilania (`P` — np. `+3V3`, `+12V`, `GND`):** działają globalnie w całym projekcie (nie trzeba ich wyprowadzać pinami hierarchicznymi, choć dla przejrzystości można!).

---

### Moduł 4: Tworzenie schematu elektrycznego krok po kroku + ERC
- **Czas:** 105 min (główna część warsztatowa Dnia 1)
- **Cel:** Narysowanie kompletnego, elektrycznie poprawnego i wzorcowo opisanego schematu wszystkich 4 podarkuszy oraz przejście testu ERC z **0 błędami i 0 nieuzasadnionymi ostrzeżeniami**.

#### Podstawowe narzędzia, klasy sieci na schemacie i dobre praktyki:
- Dodawanie symboli (`A`), symboli zasilania (`P`), przewodów (`W`), etykiet lokalnych (`L`), etykiet hierarchicznych (`H`), flag `NC` (`Q`), obracanie (`R`), odbijanie (`X`/`Y`), przenoszenie (`M`) vs ciągnięcie z przewodami (`G`), duplikowanie (`Ctrl+D`).
- **Klasy sieci już na etapie schematu (KiCad 10 — kolory i automatyczne przenoszenie do PCB!):**
  - Zamiast kolorować przewody ręcznie pojedynczo, otwieramy `Plik → Ustawienia schematu → Projekt → Klasy sieci` (*Schematic Setup → Project → Net Classes*) i definiujemy klasy `Default`, `Power` oraz `CAN_DIFF`.
  - Każdej klasie przypisujemy **kolor i grubość przewodu na schemacie** (np. `+12V` czerwony, `+3V3` pomarańczowy, `GND` czarny/granatowy, `CAN_DIFF` fioletowy) — wszystkie przewody danej sieci kolorują się automatycznie!
  - Sieci przypisujemy przez wzorce nazw (np. `*12V*`, `*3V3*`, `GND`, `CAN_*`) **LUB** bezpośrednio na przewodzie za pomocą narzędzia **Dodaj dyrektywę klasy sieci** (*Add Netclass Directive*).
  - **Ogromna zaleta:** przy `F8` (*Uaktualnij PCB ze schematu*) te klasy sieci przenoszą się automatycznie do Edytora PCB!
- **Złote dobre praktyki rysowania schematu:**
  - **Konwencja nazewnictwa sieci:** bez polskich znaków i spacji (np. `CAN_TX`, `ADC_IN1`, `+3V3` zamiast `+3,3 V`), sygnały aktywne stanem niskim zapisujemy z negacją **`~{NRST}`** (KiCad automatycznie rysuje kreskę nad nazwą!), a pary różnicowe z sufiksami `+`/`-` lub `_P`/`_N` (`CAN_H+`, `CAN_L-`).
  - **NIE obracamy znaczników zasilania (`+3V3`, `+12V`) ani masy (`GND`)!** Zasilanie kierujemy **ZAWSZE do góry**, a masę `GND` **ZAWSZE w dół** (nigdy bokiem ani „do góry nogami” — schemat czyta się intuicyjnie z góry na dół).
  - **Zakaz skrzyżowań 4-drożnych „+”:** nigdy nie łączymy 4 przewodów w jednym punkcie (łatwo przeoczyć brak kropki węzłowej *junction*) — zawsze robimy dwa przesunięte połączenia typu **„T”**.
- **Grupowanie wizualne:** otaczamy logiczne sekcje **prostokątami przerywanymi** (*Dodaj prostokąt*) i opisujemy nagłówkami tekstowymi (`T`) — np. „Zabezpieczenie wejścia 12V”, „SWD Debug Connector”, „Terminacja CAN 120 Ω”, „Odsprzęganie VDD”.

---

#### Podarkusz 1: `Power.kicad_sch` (Zasilanie, zabezpieczenia automotive, LDO, otwory montażowe)
1. **Złącze główne `J1` (`CONN04_2157601044_MOL` — Molex Micro-Fit+ 1×4 z globalnej biblioteki `KiCAD Repo`):**
   - Piny: `1: +12V_RAW`, `2: GND`, `3: CAN_H+`, `4: CAN_L-`.
   - Wyprowadzamy `CAN_H+` i `CAN_L-` etykietami hierarchicznymi (`H`) na zewnątrz arkusza (do połączenia z blokiem `CAN`).
2. **Tor zabezpieczeń wejścia 12 V (Automotive / FS):**
   - **Bezpiecznik polimerowy PTC (`F1`, np. 500 mA / 16–24 V):** szeregowo za pinem 1 złącza `J1` — chroni wiązkę przed zwarciem na płytce.
   - **Dioda Schottky'ego (`D1`, np. SS14 / B140 — 40 V, 1 A):** szeregowo za bezpiecznikiem — **ochrona przed odwrotną polaryzacją** (jeśli ktoś podepnie +12 V i GND odwrotnie w paddocku, płytka przeżyje!). *(Krótka wzmianka pro: przy dużych prądach zamiast diody stosujemy tranzystor P-MOSFET, żeby uniknąć strat mocy na spadku napięcia $V_F$).*
   - **Dioda TVS (`D2`, np. SMBJ14A lub SMAJ15A, jednokierunkowa):** między zabezpieczoną linią `+12V` a `GND` — tłumi przepięcia i impulsy ESD z instalacji bolidu.
3. **Stabilizator LDO `U1` (`TLV76733DRVR`) i „czyszczenie zasilania”:**
   - Pin 6 (`IN`) oraz Pin 4 (`EN`) → do linii `+12V` (wyjaśniamy, dlaczego zwieramy `EN` do `IN`).
   - **Czyszczenie wejścia 12 V:** kondensatory między `+12V` a `GND` jak najbliżej pinu `IN`: **4,7 µF / 25 V (X7R, 0603)** + **100 nF / 25 V (0402)**.
   - Pin 3 (`GND`), Pin 5 (`GND`), Pin 7 (`EP`) → wszystkie do `GND`!
   - Pin 1 (`OUT`) oraz **Pin 2 (`SNS`)** → połączone razem do wyjścia `+3V3_LDO`! *(Przypominamy o krytycznym wymogu z datasheeta: nie wolno zostawić `SNS` wiszącego!).*
   - **Dioda Schottky'ego ochrony wstecznej (`D3`, np. BAT54 lub SS14):** anoda do `+3V3_LDO`, katoda do `+12V` (zgodnie z Figure 9-1 datasheeta TLV767 str. 20 — chroni LDO, gdy zasilimy płytkę z programatora ST-Link 3,3 V bez podłączonego 12 V!).
   - **Czyszczenie wyjścia 3,3 V:** kondensatory między `+3V3_LDO` a `GND`: **4,7 µF / 10 V (X7R, 0603)** + **100 nF (0402)**.
   - **Mostek lutowniczy (*Solder Bridge* `JP1`, domyślnie zwarty — `SolderJumper_2_Bridged`):** między `+3V3_LDO` a główną szyną `+3V3` — rewelacyjny patent inżynierski! Przy pierwszym uruchomieniu nowej płytki można rozlutować mostek (lub zmierzyć przez niego prąd), sprawdzić samo LDO, czy daje równe 3,3 V, zanim podamy napięcie na STM32!
   - **Dioda LED zasilania (`D4`, np. czerwona + rezystor `R1 = 1 kΩ`):** od `+3V3` do `GND` — natychmiastowa informacja wizualna, że stabilizator działa.
4. **Flagi `PWR_FLAG`:**
   - Dodajemy `PWR_FLAG` na linii `+12V_RAW` (za złączem J1) i na `GND` — tłumaczymy, dlaczego ERC zgłasza błąd „Pin zasilania nie jest sterowany”, gdy zasilanie wchodzi przez pasywne złącze (Molex / goldpin)!
5. **TestPointy zasilania:**
   - Dodajemy punkty pomiarowe (`TP1: +12V`, `TP2: +3V3`, `TP3: GND` — symbol `TestPoint`).
6. **Otwory montażowe z połączeniem (`MountingHole_Pad`):**
   - Dodajemy 4 otwory montażowe `H1–H4` (np. pod śruby M3) z padem elektrycznym podłączonym do `GND` *(omawiamy też, kiedy otwory zostawia się niepodłączone/izolowane, a kiedy łączy się je przez kondensator/rezystor 0 Ω — „chassis ground” vs „signal ground”)*.

---

#### Podarkusz 2: `MCU.kicad_sch` (`STM32G431KBU3`, zasilanie, Reset, BOOT0, SWD, LED)
1. **Umieszczenie `U2` (`STM32G431KBU3`)** pośrodku arkusza.
2. **Zasilanie cyfrowe i odsprzęganie (wg Figure 16 datasheeta str. 68):**
   - Piny 1, 17 (`VDD`) → `+3V3`; Piny 16, 32, 33 (`VSS` + `EP`) → `GND`.
   - Rysujemy w osobnej ramce „Decoupling VDD”: **2× 100 nF (0402)** (po jednym na każdy pin `VDD`) + **1× 4,7 µF (0603)** między `+3V3` a `GND`. *(Uczulamy: na schemacie wyglądają na połączone równolegle, ale na PCB każdy 100 nF MUSI trafić fizycznie tuż przy osobnym pinie `VDD`!).*
3. **Zasilanie analogowe (`VDDA/VREF+`):**
   - Z `+3V3` przez koralik ferrytowy (`FB1`, np. 600 Ω @ 100 MHz, 0603/0402 — lub rezystor 0 Ω) tworzymy oczyszczoną sieć `+3V3A` i podłączamy do Pin 15 (`VDDA/VREF+`).
   - Pin 14 (`VSSA`) → `GND`.
   - Dodajemy kondensatory filtrujące jak w datasheecie: **10 nF (0402)** + **1 µF (0402/0603)** między `+3V3A` a `GND`.
4. **Obwód Reset (`PG10-NRST`, Pin 4 — wg Figure 27 str. 117):**
   - Kondensator **100 nF (0402)** między `NRST` a `GND` (ochrona przed pasożytniczymi resetami).
   - **Przycisk Reset (`SW1`, Tact Switch SMD)** zwierający `NRST` do `GND`.
   - Etykieta `NRST` poprowadzona również do złącza debugowania SWD + TestPoint `TP4`.
   - *Uwaga z datasheeta:* nie dodajemy zewnętrznego rezystora pull-up — wewnętrzny 40 kΩ jest aktywny na stałe!
5. **Obwód `BOOT0` (`PB8-BOOT0`, Pin 31):**
   - Rezystor pull-down **10 kΩ (0402)** do `GND` (gwarantuje start z pamięci Flash).
   - Opcjonalnie otwarty mostek lutowniczy (`JP2`, `SolderJumper_2_Open`) do `+3V3` — na wypadek konieczności uruchomienia wbudowanego bootloadera systemowego.
6. **Złącze programatora / debuggera SWD (`J2`, Goldpin 1×5) — w osobnej ramce „SWD Debug”:**
   - Pin 1: `+3V3`, Pin 2: `SWDIO` (→ `PA13`, Pin 23), Pin 3: `GND`, Pin 4: `SWCLK` (→ `PA14`, Pin 24), Pin 5: `NRST` (→ Pin 4).
   - *Wskazówka praktyczna:* ułożenie pinów w logicznej kolejności + opis na sitodruku zapobiega odwrotnemu wpięciu programatora ST-Link.
7. **Dioda statusowa LED (`D5`, zielona 0402) + rezystor `R2 = 680 Ω`:**
   - Z `PA8` (Pin 18) przez `R2` i `D5` do `GND` (sygnalizacja „heartbeat” / błędów CAN w kodzie).
8. **Wyprowadzenie interfejsów przez etykiety hierarchiczne (`H`):**
   - `CAN_TX` (Pin 22, `PA12`), `CAN_RX` (Pin 21, `PA11`).
   - `ADC_IN1` (Pin 5, `PA0`), `ADC_IN2` (Pin 6, `PA1`).
9. **Oznaczenie nieużywanych pinów flagą `NC` (`Q`):**
   - Wszystkie nieużywane piny (`PF0`, `PF1`, wolne GPIO) oznaczamy krzyżykiem `NC` — tłumaczymy, dlaczego nie zostawiamy pinów „wiszących bez deklaracji” (ERC natychmiast wyłapie przypadkowo niepodłączony pin, jeśli wszystkie celowo wolne są jawnie oznaczone `NC`!).

---

#### Podarkusz 3: `CAN.kicad_sch` (`MAX33040EAKA+T` + terminacja + ochrona)
1. **Umieszczenie `U3` (`MAX33040EAKA+T`)** i podłączenie wg datasheeta (str. 14 i 18):
   - Pin 1 (`TXD`) → etykieta hierarchiczna `CAN_TX` (+ TestPoint `TP5`).
   - Pin 4 (`RXD`) → etykieta hierarchiczna `CAN_RX` (+ TestPoint `TP6`).
   - Pin 3 (`VDD`) → `+3V3` + kondensator odsprzęgający **100 nF (0402)** tuż przy pinie.
   - Pin 2 (`GND`) → `GND`.
   - Pin 5 (`SHDN`) → `GND` (tryb normalny).
   - **Pin 8 (`STBY`) → `GND`** (tryb normalny wysokiej prędkości! Przypominamy głośno o wewnętrznym pull-upie!).
   - Pin 7 (`CANH`) → etykieta hierarchiczna **`CAN_H+`** (+ TestPoint `TP7`).
   - Pin 6 (`CANL`) → etykieta hierarchiczna **`CAN_L-`** (+ TestPoint `TP8`).
   - *Wskazówka KiCad 10:* sufiks `+` / `-` (lub `_P` / `_N`) w nazwach sieci jest **kluczowy**, bo dzięki niemu Edytor PCB automatycznie rozpozna `CAN_H+` i `CAN_L-` jako **parę różnicową**!
2. **Przełączana terminacja magistrali CAN (120 Ω):**
   - Między `CAN_H+` a `CAN_L-` wpinamy szeregowo: **rezystor `R_TERM = 120 Ω` (0402/0603, 1%)** oraz **przełącznik `SW2` (miniaturowy przełącznik suwakowy / DIP-switch 1-poz.)**.
   - Tłumaczymy topologię magistrali CAN: rezystor 120 Ω włącza się **tylko na dwóch krańcach magistrali** (wypadkowa rezystancja między CANH i CANL mierzona multimetrem bez zasilania musi wynosić **60 Ω**!).
   - *Wzmianka pro (z datasheeta str. 18):* przy trudnym EMC stosuje się tzw. *split termination* (2 × 60 Ω + kondensator 47 nF do GND pomiędzy nimi), która filtruje zakłócenia współbieżne.
3. **Dodatkowa ochrona ESD/EMI (omówienie + opcjonalny element):**
   - Mimo że `MAX33040E` ma wbudowane ±40 kV ESD i ±40 V fault protection, na płytkach FS warto znać dedykowaną diodę TVS do CAN (np. `PESD1CAN` / `NUP2105L`, SOT-23) i dławik składowej wspólnej (CMC) umieszczane przy samym złączu — pokazujemy, jak taki układ wpiąć na schemacie.

---

#### Podarkusz 4: `Analog_IO.kicad_sch` (2 wejścia analogowe — DWA WARIANTY)
Złącze `J3` (Goldpin 1×4: `SENS_IN1`, `GND`, `SENS_IN2`, `GND`) + TestPointy `TP9` (`ADC_IN1`) i `TP10` (`ADC_IN2`).

- **WARIANT A (Prostszy — czujniki 0–3,3 V, gdy grupa idzie wolniej):**
  - Na każdym z 2 kanałów:
    - Rezystor szeregowy `R = 1 kΩ` (0402) — ogranicza prąd wejściowy w razie przepięcia i tworzy z kondensatorem filtr RC.
    - Kondensator filtrujący `C = 10 nF` lub `100 nF` (0402) do `GND`.
    - Podwójna dioda Schottky'ego `BAT54S` (SOT-23) podłączona do `GND` i `+3V3` (chroni pin przed napięciem ujemnym oraz przepięciem powyżej ~3,6 V) — wprost wg zalecenia ST ze str. 124 datasheeta!
  - Wyjścia kierujemy na etykiety hierarchiczne `ADC_IN1` i `ADC_IN2`.

- **WARIANT B (Docelowy / Ambitniejszy — czujniki automotive 0–5 V, np. TPS / ciśnienie):**
  - Na każdym z 2 kanałów:
    - **Dzielnik napięcia 5 V → 3,2 V:** `R_top = 2,2 kΩ` (0402, 1%) i `R_bot = 3,9 kΩ` (0402, 1%) do `GND`.
    - **Filtr dolnoprzepustowy RC:** `C_f = 100 nF` (0402) równolegle do `R_bot` ($f_c \approx 1,13\text{ kHz}$).
    - **Zabezpieczenie pinu ADC:**
      - Podwójna dioda Schottky'ego **`BAT54S`** (dioda dolna do `GND`, górna do `+3V3`) **LUB** dioda Zenera **3,3 V** równolegle do `R_bot` (pokazujemy schematycznie i omawiamy porównanie inżynierskie: *dlaczego dioda Zenera 3,3 V ma „miękkie kolano” i zaczyna przewodzić prąd upływu już przy ~2,7–3,0 V zafałszowując górny zakres ADC, podczas gdy BAT54S odcina ostro i chroni też przed ujemnym prądem wstrzykiwanym!*).
  - Wyjścia kierujemy na etykiety hierarchiczne `ADC_IN1` i `ADC_IN2`.

---

#### Łączenie arkusza głównego (`Root`) i sprawdzenie poprawności elektrycznej (ERC)
1. Wracamy na arkusz główny (`Root`).
2. Używamy narzędzia **Importuj pin arkusza** (*Import Sheet Pin*) dla każdego z 4 bloków i łączymy je przewodami (`CAN_H+`, `CAN_L-`, `CAN_TX`, `CAN_RX`, `ADC_IN1`, `ADC_IN2`).
3. **Adnotacja schematu:** `Narzędzia → Opisz schemat...` (*Tools → Annotate Schematic...*) — KiCad nadaje automatycznie numery `R1..Rn`, `C1..Cn`, `U1..U3` (w KiCad 10 dzieje się to domyślnie na bieżąco, ale sprawdzamy brak znaków `?`).
4. **Sprawdzenie Poprawności Elektrycznej (ERC):**
   - `Inspekcja → Sprawdzenie poprawności elektrycznej` (*Inspect → Electrical Rules Checker*) → klikamy **Uruchom ERC**.
   - **Cel warsztatu:** uczymy uczestników **czytać komunikaty ERC**, a nie je ignorować!
     - Pokazujemy też w `Ustawienia schematu → Reguły elektryczne → Ważność naruszeń` (*Violation Severity*), jak kontrolować, które sprawdzenia mają status **Błąd (*Error*)**, a które **Ostrzeżenie (*Warning*)** (zasada: reguł elektrycznych jak brak sterowania zasilaniem czy konflikt wyjść nie wyłączamy!).
     - Pokazujemy celowo 2 typowe błędy (np. brak `PWR_FLAG`, niepodłączony pin bez `NC`, literówka w nazwie etykiety `CAN_RX` vs `CAN_RXD` — klasyczny błąd początkujących!) i wspólnie je naprawiamy aż do **0 Błędów / 0 Ostrzeżeń**.

#### Najczęstsze błędy i pułapki w Module 4:
- Przewód dociągnięty „obok” pinu (niezgodna siatka! **Złota zasada schematu: siatka ZAWSZE 1,27 mm / 50 mil!**).
- Literówka w nazwie etykiety (`+3V3` vs `+3.3V` — dwie różne sieci, układ nie ma zasilania!).
- Brak kropki węzłowej (*junction*) przy skrzyżowaniu 4 przewodów (nigdy nie robimy skrzyżowań 4-drożnych — zawsze przesunięte „T”!).
- Odwrotnie wpięta dioda Zenera / TVS / LED.

---

### Moduł 5: Biblioteki footprintów, dobór obudów i przypisywanie modeli 3D
- **Czas:** 45 min (warsztat krok po kroku — koniec Dnia 1)
- **Cel:** Zrozumienie relacji Symbol ↔ Footprint ↔ Model 3D, świadomy dobór rozmiarów obudów oraz poprawne przypisanie footprintów i modeli 3D ze ścieżkami względnymi.

#### Instrukcja krok po kroku w KiCad 10.0:
1. **Konfiguracja lokalnej biblioteki footprintów:**
   - `Ustawienia → Zarządzaj bibliotekami footprintów...` (*Preferences → Manage Footprint Libraries...*).
   - Zakładka **Specyficzne dla projektu** → dodajemy folder `${KIPRJMOD}/libs/FS_Training.pretty` pod nazwą `FS_Training`.
   - *(Przypomnienie: footprinty z zespołowej biblioteki `KiCAD Repo` zostały już dodane globalnie w Module 3, więc są dostępne z automatu).*
2. **Import footprintów z Mousera i weryfikacja z datasheetem:**
   - Kopiujemy pliki `.kicad_mod` (dla `STM32G431KBU3`, `TLV76733DRVR`, `MAX33040EAKA+T`) do `libs/FS_Training.pretty` (lub importujemy w *Edytorze footprintów*).
   - Otwieramy każdy z 3 footprintów w **Edytorze footprintów** i mierzymy kluczowe wymiary (`Ctrl+Shift+M` — linijka!) porównując z rysunkami *Recommended Footprint / Land Pattern* w datasheetach:
     - `STM32G431KBU3` (str. 162): raster **0,50 mm**, pad termiczny **3,45 × 3,45 mm**, oznaczenie Pinu 1.
     - `TLV76733DRVR` (str. 42): raster **0,65 mm**, pad termiczny **1,0 × 1,6 mm**, miejsce na 2 przelotki termiczne Ø0,2 mm.
     - `MAX33040EAKA+T` (SOT23-8, Land Pattern 90-0176): 8 padów, rozstaw rzędów i pozycja Pinu 1.
3. **Przypisywanie modeli 3D do footprintów (NOWY, kluczowy krok!):**
   - Wrzucamy pliki `.step` / `.stp` z Mousera do folderu `${KIPRJMOD}/libs/3dmodels/`.
   - W **Edytorze footprintów** otwieramy nasz footprint → `Właściwości footprintu` (`E` lub ikonka na górnym pasku) → zakładka **Modele 3D** (*3D Models*).
   - Klikamy ikonę folderu, wskazujemy plik `.step` i **upewniamy się, że ścieżka używa zmiennej względnej** `${KIPRJMOD}/libs/3dmodels/nazwa_pliku.step` (nie `C:\Users\...`!).
   - **Dopasowanie orientacji i pozycji:** w podglądzie 3D korygujemy obrót osi Z (np. 90°/180° — **sprawdzamy, czy kropka/ścięcie Pinu 1 na modelu 3D pokrywa się z Pinem 1 na padach!**) oraz przesunięcie w osi Z (czy układ leży na płytce, a nie wisi w powietrzu albo nie jest wtopiony w laminat).
   - Zapisujemy footprint (`Ctrl+S`).
   - *Uwaga:* standardowe footprinty z wbudowanej biblioteki KiCada (0402, 0603, goldpiny, SOT-23) mają już przypisane modele 3D z `${KICAD10_3DMODEL_DIR}` — pokazujemy, jak sprawdzić, czy model się ładuje.
4. **Decyzja o obudowach — THT vs SMD oraz 0402 vs 0603/0805:**
   - **THT (przewlekane):** używamy tam, gdzie występują duże siły mechaniczne (złącza goldpin/Molex, otwory montażowe). Zajmują miejsce na wszystkich warstwach!
   - **SMD (powierzchniowe):** mniejsze, lżejsze, lepsze przy wysokich częstotliwościach (mniejsza indukcyjność pasożytnicza), tańszy montaż automatyczny (PCBA).
   - **Dlaczego na tym szkoleniu wybieramy 0402 (1,0 × 0,5 mm):** to świetny kompromis gęstości upakowania w nowoczesnej elektronice automotive/FS (szczególnie przy montażu w piecu reflow lub PCBA w JLCPCB).
   - **Ważny wyjątek inżynierski (DC Bias Derating & Moc!):**
     - Rezystory 0402 mają typową moc **1/16 W (62,5 mW)** — dla naszych dzielników i LED to w zupełności wystarczy (sprawdzamy: dla $R_{TERM} = 120\text{ }\Omega$ przy $2\text{ V}$ różnicowym $P = 2^2/120 = 33\text{ mW}$, ale przy zwarciu CAN do wyższego napięcia lepiej dać `0603` lub `0805` 0,25 W!).
     - Kondensatory ceramiczne (MLCC) w obudowie 0402 tracą przy napięciu 12 V nawet 60–80% pojemności (*DC bias effect*) — dlatego **100 nF i 10 nF dajemy w 0402**, ale większe kondensatory zbiorcze **4,7 µF / 25 V** (na wejściu 12 V i wyjściu 3,3 V) dajemy w **0603 lub 0805**!
5. **Przypisywanie footprintów wszystkim elementom:**
   - Otwieramy **Narzędzie przypisywania footprintów** (*Assign Footprints*) ze schematu.
   - Przypisujemy:
     - Rezystory: `Resistor_SMD:R_0402_1005Metric` (a `R_TERM` opcjonalnie `0603`)
     - Kondensatory 10 nF / 100 nF / 1 µF: `Capacitor_SMD:C_0402_1005Metric`
     - Kondensatory 4,7 µF (bulk): `Capacitor_SMD:C_0603_1608Metric`
     - Diody LED: `LED_SMD:LED_0402_1005Metric`
     - `BAT54S`: `Package_TO_SOT_SMD:SOT-23`
     - `SS14` / `SMAJ15A`: `Diode_SMD:D_SMA`
     - Bezpiecznik PTC: `Fuse:Fuse_1206_3216Metric`
     - Złącze główne `J1` (Zasilanie + CAN): footprint z globalnej biblioteki zespołowej `KiCAD Repo` dla **`CONN04_2157601044_MOL`** (Molex Micro-Fit+ 1×4 kątowe THT, raster 3,00 mm — sprawdzamy, czy symbol ma go już domyślnie przypisanego wraz z modelem 3D!)
     - Złącza `J2` (SWD) i `J3` (ADC): `Connector_PinHeader_2.54mm:PinHeader_1x05_P2.54mm_Vertical` oraz `PinHeader_1x04_P2.54mm_Vertical`
     - TestPointy: `TestPoint:TestPoint_Pad_D1.0mm`
     - Otwory montażowe: `MountingHole:MountingHole_3.2mm_M3_Pad_Via`
     - Mostki lutownicze: `Jumper:SolderJumper-2_P1.3mm_Bridged_Pad1.0x1.5mm`
     - Przycisk Reset / Switch 120 Ω: dobrane SMD z biblioteki `Button_Switch_SMD`
     - 3 główne układy: z naszej biblioteki `FS_Training:...`
   - Klikamy **Zastosuj, zapisz schemat i kontynuuj**.
6. **Przełączenie do Edytora PCB** (`Narzędzia → Przełącz do edytora PCB`) — zapowiedź Dnia 2 i zapisanie **Checkpointu Dnia 1**!

#### Dlaczego tak robimy / Pod Engineering Design:
- Poprawne modele 3D pozwalają wyeksportować realistyczną bryłę STEP do działu mechanicznego (SolidWorks/Catia) i wykryć kolizje z obudową **zanim wydacie pieniądze na produkcję płytki i obudowy**.

---

## 5. DZIEŃ 2 — Layout 4-warstwowy, routing, weryfikacja i zamknięcie projektu

---

### Moduł 6: Konfiguracja PCB pod JLCPCB, 4 warstwy i zarys mechaniczny płytki
- **Czas:** 45 min (wykład wprowadzający + warsztat)
- **Cel:** Poprawne wczytanie schematu do PCB, skonfigurowanie 4-warstwowego stosu i reguł pod możliwości produkcyjne JLCPCB oraz wyrysowanie kształtu płytki.

#### Instrukcja krok po kroku w KiCad 10.0:
1. **Uaktualnij PCB na podstawie schematu (`F8`) i Ustawienia strony PCB:**
   - `Narzędzia → Uaktualnij PCB na podstawie schematu...` (*Update PCB from Schematic*).
   - Zaznaczamy opcje *Ponownie powiąż footprinty...*, *Usuń brakujące...* → klikamy **Uaktualnij PCB** → sprawdzamy brak błędów (czerwonych wpisów) → kładziemy grupę elementów na obszarze roboczym.
   - **Wypełnienie tabelki rysunkowej PCB (`Plik → Ustawienia strony...`):** pamiętamy, że w KiCadzie tabelka strony PCB jest **osobna** od schematu! Wpisujemy te same dane projektowe: **Firma/Zespół:** `WUT Racing`, **Tytuł:** `FS CAN Sensor Node`, **Rewizja:** `v1.0`, **Data wydania:** `<<<`, **Komentarz 1:** `Autor: Imię i Nazwisko` — porządek na wydrukach dokumentacyjnych i rysunkach złożeniowych!
2. **Konfiguracja 4 warstw (zamiast domyślnych 2):**
   - Wchodzimy w `Plik → Ustawienia płytki...` (*Board Setup...*) → **Stos warstw fizycznych → Konfiguracja płytki** (*Physical Stackup*).
   - Zmieniamy *Warstwy miedzi* (*Copper layers*) z `2` na **`4`**.
   - **Dlaczego 4 warstwy zamiast 2? (Kluczowe pod FS / Automotive!):**
     - Ciągła, nieprzerwana płaszczyzna masy (`In1.Cu`) tuż pod warstwą sygnałową (`F.Cu`) zapewnia najkrótszą **ścieżkę powrotną prądu (return path)** → drastycznie mniejsza emisja EMI i wyższa odporność na zakłócenia z falownika!
     - Osobna warstwa zasilania (`In2.Cu`) ułatwia routing i obniża impedancję zasilania.
     - Różnica w cenie w JLCPCB dla małej płytki (< 100 × 100 mm) jest dziś minimalna, a jakość projektu skacze o dwie klasy wyżej!
   - **Nasz stos warstw (Stackup — wg standardu JLCPCB `JLC04161H-7628`, grubość 1,6 mm):**
     - **Warstwa 1 (`F.Cu` — Górna):** Sygnały + elementy + wylewka `GND`
     - **Warstwa 2 (`In1.Cu` — Wewnętrzna 1):** **Pełna płaszczyzna `GND`** (nie rozcinamy jej ścieżkami!)
     - **Warstwa 3 (`In2.Cu` — Wewnętrzna 2):** **Wylewka zasilania `+3V3`** (+ ewentualnie lokalna strefa `+12V` lub gruba ścieżka na `F.Cu`)
     - **Warstwa 4 (`B.Cu` — Dolna):** Sygnały pomocnicze (jak najmniej!) + wylewka `GND`
   - W *Ustawieniach płytki → Stos warstw* wpisujemy orientacyjne grubości dielektryka ze strony JLCPCB (`JLC04161H-7628`: miedź zewn. 0,035 mm / 1 oz, prepreg 0,21 mm, miedź wewn. 0,0152 mm / 0,5 oz, rdzeń 1,065 mm) — to pozwoli dokładnie przeliczyć parę różnicową CAN!
3. **Reguły projektowe (Ograniczenia) pod JLCPCB 4-warstwowe:**
   - W `Ustawienia płytki → Reguły projektowe → Ograniczenia` (*Constraints*) wpisujemy bezpieczne limity z marginesem ponad absolutne minimum JLCPCB (minimum JLC dla 4L to 0,09 mm ścieżka / 0,15 mm otwór, my trzymamy bezpieczny, darmowy standard):
     - Minimalny prześwit (*Minimum clearance*): **0,15 mm** (lub 0,127 mm)
     - Minimalna szerokość ścieżki (*Minimum track width*): **0,15 mm**
     - Minimalna średnica przelotki (*Minimum via diameter*): **0,45 mm** (używać będziemy **0,6 mm**)
     - Minimalny otwór przelotki (*Minimum via hole*): **0,30 mm** (darmowy standard JLCPCB bez dopłat za małe wiertła!)
     - Minimalny pierścień lutowniczy (*Minimum annular width*): **0,13 mm**
     - Odległość miedzi od krawędzi płytki (*Copper to edge clearance*): **0,30–0,50 mm** (bardzo ważne — frez w fabryce nie może przeciąć wylewki!).
   - **Ustalanie, które reguły projektowe są dla nas ważne (`Ważność naruszeń` / *Violation Severity*):**
     - Wchodzimy w `Ustawienia płytki → Reguły projektowe → Ważność naruszeń` (*Violation Severity*) — omawiamy, że dla każdej reguły możemy ustawić poziom **Błąd (*Error*)**, **Ostrzeżenie (*Warning*)** lub **Ignoruj (*Ignore*)**:
       - **ZAWSZE jako Błąd (*Error* — zero kompromisów!):** zwarcia (*Shorting items*), naruszenia prześwitów (*Clearance*), za wąskie ścieżki/pierścienie lutownicze, niepodłączone sieci (*Unconnected items*), naruszenia stref wykluczeń (*Rule area*), miedź za blisko `Edge.Cuts`, otwory nakładające się na siebie.
       - **Można świadomie zostawić jako Ostrzeżenie (*Warning*):** np. nakładanie się obrysu montażowego (`Courtyard overlap` — np. przy specjalnym złączu) albo sitodruk przycięty przez maskę lutowniczą (*Silkscreen clipped by solder mask* — poprawiamy ręcznie, a nie wyłączamy!).
       - **Złota zasada:** NIGDY nie ustawiamy krytycznych reguł elektrycznych na *Ignoruj* tylko po to, żeby „zniknęły czerwone błędy” — pojedyncze świadome wyjątki oznaczamy jako *Wykluczenie* z komentarzem!
4. **Uzupełnienie Klas Sieci (*Net Classes*) — przeniesionych ze schematu:**
   - W `Ustawienia płytki → Reguły projektowe → Klasy sieci` widzimy już klasy (`Default`, `Power`, `CAN_DIFF`) i przypisania utworzone wcześniej na schemacie! Uzupełniamy ich parametry fizyczne PCB:
     - **`Default` (sygnały cyfrowe/analogowe):** szerokość ścieżki **0,20 mm**, prześwit **0,20 mm**, przelotka **0,60 mm / otwór 0,30 mm**.
     - **`Power` (`+12V_RAW`, `+12V`, `+3V3_LDO`, `+3V3`, `+3V3A`, `GND`):** szerokość ścieżki **0,50 mm**, prześwit **0,25 mm**, przelotka **0,60 mm / otwór 0,30 mm** (lub 0,8/0,4 mm dla głównych przejść zasilania).
       - *Sprawdzenie z kalkulatorem KiCad (IPC-2152):* otwieramy `Narzędzia → Kalkulator → Szerokość ścieżki` — pokazujemy, że ścieżka 0,5 mm (1 oz) bez problemu przenosi > 1 A przy przyroście temperatury < 10°C (nasza płytka pobiera ~0,1 A, więc mamy 10-krotny zapas bezpieczeństwa!).
     - **`CAN_DIFF` (`CAN_H+`, `CAN_L-`):** para różnicowa — szerokość i odstęp dla docelowej impedancji różnicowej **120 Ω** na stackupie `JLC04161H-7628` (wyliczamy na żywo w Kalkulatorze KiCad → *Linie transmisyjne → Sprzężona mikropaskowa*, np. ok. szerokość **0,20 mm**, odstęp **0,15–0,20 mm** — zależy od dokładnego $\varepsilon_r = 4,6$ i $h = 0,21\text{ mm}$; w praktyce przy długości ścieżki 2–3 cm na PCB najważniejsze jest ciasne, symetryczne sprzężenie i ciągła masa na `In1.Cu`!).
   - Przypisujemy sieci do klas w dolnej tabeli (można użyć wzorców, np. `*12V*`, `*3V3*`, `GND`, `CAN_*`).
5. **Kształt płytki i zaokrąglenie narożników (`Edge.Cuts`):**
   - Wybieramy warstwę **`Edge.Cuts`** w prawym panelu warstw.
   - Ustalamy kompaktowy, ergonomiczny wymiar płytki dla naszej elektroniki — np. **50 mm × 35 mm** (siatka **1 mm**).
   - Rysujemy prostokąt narzędziem *Dodaj prostokąt* (lub 4 linie).
   - **Zaokrąglanie narożników:** zaznaczamy obrys (jeśli był prostokątem: klik PPM → *Utwórz z zaznaczenia → Konwertuj na linie* lub używamy narzędzia zaokrąglania wierzchołków), następnie PPM → **Zaokrąglij linie** (*Fillet Lines*) o promieniu np. **R = 3 mm**!
   - Ustawiamy punkt odniesienia siatki/wierceń (opcjonalnie *Punkt bazowy siatki* w lewym dolnym rogu płytki, żeby współrzędne elementów były czytelne).

#### Dlaczego tak robimy / Pod Engineering Design:
- Zaokrąglone narożniki eliminują ostre krawędzie (bezpieczeństwo mechaników przy montażu, mniejsze ryzyko wyszczerbienia laminatu FR-4 i uszkodzenia sąsiednich wiązek przewodów).
- Wczesne ustawienie reguł pod konkretną fabrykę (JLCPCB) gwarantuje, że płytka nie zostanie odrzucona w produkcji i nie narazi zespołu na ukryte dopłaty technologiczne.

---

### Moduł 7: Strategia rozmieszczania elementów (Placement / Floorplanning)
- **Czas:** 45 min (warsztat krok po kroku)
- **Cel:** Nauczenie, że **„dobry placement to 80% sukcesu routingu”**. Układanie elementów nie jest przypadkowe — wynika z mechaniki, przepływu sygnałów i fizyki pola EM.

#### Instrukcja krok po kroku (kolejność układania):
1. **Krok 1 — Elementy mechaniczne i interfejsy (pozycja narzucona):**
   - **4 otwory montażowe `H1–H4` (M3) + Strefy wykluczeń (*Rule Areas / Keepout*):** w 4 narożnikach płytki, np. 4 mm od obu krawędzi. Dodajemy wokół każdego otworu okrągłą/wielokątną **strefę wykluczeń (`Ctrl+Shift+K`, *Dodaj strefę reguł / wykluczeń*)** pod łeb śruby / podkładkę (Ø ok. 6–6,5 mm) z zakazem ścieżek, przelotek i wylewek (na warstwach zewnętrznych `F.Cu`/`B.Cu`) — dzięki temu dokręcana śruba nie przetrze soldermaski i nie zrobi zwarcia! *(Omawiamy też użycie stref wykluczeń pod złączami z metalową obudową, pod antenami oraz do zachowania bezpiecznych odstępów przy wysokim napięciu HV w bolidzie elektrycznym!).*
   - **Złącze główne `J1` (`CONN04_2157601044_MOL` — Molex Micro-Fit+ 1×4 kątowe):** przy lewej krawędzi płytki, skierowane **wylotem na zewnątrz krawędzi `Edge.Cuts`** (pilnujemy mechanicznego położenia względem krawędzi i miejsca na zatrzask wtyczki — sprawdzamy w widoku 3D `Alt+3`!).
   - **Złącze analogowe `J3` (2× ADC):** na prawej (lub dolnej) krawędzi płytki — z dala od sekcji zasilania 12 V.
   - **Złącze SWD `J2`:** w wygodnym miejscu blisko STM32, z dostępem do wpięcia wtyczki.
   - **Przełącznik terminacji `SW2` (120 Ω), przycisk Reset `SW1` i diody LED (`D4`, `D5`):** przy krawędzi lub w łatwo widocznym/dostępnym miejscu.
2. **Krok 2 — Układy główne i podział płytki na strefy (Partitioning):**
   - **Strefa Zasilania (lewa góra, tuż za `J1`):** `F1` (PTC) → `D1` (Schottky) → `D2` (TVS) → `U1` (`TLV76733DRVR`) → `JP1` (mostek lutowniczy). Zostawiamy miejsce wokół `TLV767` na rozpraszanie ciepła!
   - **Strefa CAN (lewy dół, tuż za `J1`):** `U3` (`MAX33040EAKA+T`) ustawiony tak, aby piny `CANH`/`CANL` patrzyły w stronę `J1` (jak najkrótsze ścieżki magistrali!), a `TXD`/`RXD` w stronę `STM32`. Tuż przy linii między `U3` a `J1` stawiamy `R_TERM` i `SW2`.
   - **Strefa Cyfrowa / MCU (środek):** `U2` (`STM32G431KBU3`) obrócony tak (`R`), aby:
     - `PA11`/`PA12` (CAN) patrzyły w stronę `MAX33040E`,
     - `PA0`/`PA1` (ADC) patrzyły w stronę strefy analogowej `J3`,
     - `PA13`/`PA14` (SWD) patrzyły w stronę złącza `J2`.
     - *Trik w KiCadzie:* obserwujemy białe linie połączeń (*ratsnest* / gniazdo połączeń) podczas obracania układu — im mniej się krzyżują, tym lepszy obrót!
   - **Strefa Analogowa (prawa strona, między `J3` a `PA0`/`PA1`):** dzielniki, filtry RC i diody `BAT54S` ułożone symetrycznie dla obu kanałów, jak najbliżej wejścia i pinów ADC, z dala od zasilania 12 V i linii CAN.
3. **Krok 3 — Kondensatory odsprzęgające i elementy pasywne (ZŁOTA ZASADA):**
   - **Kondensatory odsprzęgające (`100 nF`, `10 nF`, `1 µF`) kładziemy JAK NAJBLIŻEJ odpowiednich pinów zasilających układów!**
     - `C_IN` i `C_OUT` tuż przy pinach `IN` i `OUT` stabilizatora `TLV76733DRVR` (zgodnie z Figure 11-2 datasheeta str. 24!).
     - Po jednym `100 nF` tuż przy Pin 1 (`VDD`) i Pin 17 (`VDD`) STM32.
     - `10 nF` + `1 µF` tuż przy Pin 15 (`VDDA/VREF+`) i Pin 14 (`VSSA`).
     - `100 nF` tuż przy Pin 4 (`NRST`) STM32.
     - `100 nF` tuż przy Pin 3 (`VDD`) `MAX33040E`.
   - Rezystory (np. `BOOT0` 10 kΩ, `R_LED`, dzielniki ADC) układamy blisko pinów, z którymi współpracują, dbając o **jednolitą orientację elementów SMD**:
     - Elementy spolaryzowane (diody `D1–D5`, LED-y, kondensatory spolaryzowane) obracamy konsekwentnie w **jednym kierunku** (np. wszystkie katody w prawo lub w dół), a układy scalone staramy się orientować ze spójnym położeniem **Pinu 1** (np. lewy górny róg). Drastycznie zmniejsza to ryzyko odwrotnego wlutowania elementu i przyspiesza inspekcję wzrokową po montażu!
   - **TestPointy (`TP1–TP10`):** rozmieszczamy w dostępnych miejscach z dala od wysokich złączy (tak, żeby dało się przyłożyć sondę oscyloskopu bez robienia zwarcia!).
4. **Krok 4 — Pierwszy podgląd 3D (`Alt+3`):**
   - Otwieramy Przeglądarkę 3D i sprawdzamy na żywo: czy złącza nie kolidują z elementami, czy przełącznik da się wygodnie przesunąć palcem/śrubokrętem, czy otwory M3 mają czyste pole wokół siebie.

#### Najczęstsze błędy i pułapki w Module 7:
- Kładzenie kondensatorów odsprzęgających „w jednym rządku w rogu płytki” — wtedy przestają pełnić swoją funkcję (duża indukcyjność ścieżki!).
- Stawianie małych elementów 0402 pod otworami montażowymi lub zbyt blisko złączy THT.
- Brak obracania głównego układu przed routingiem (prowadzi do niepotrzebnej plątaniny ścieżek i dziesiątek przelotek).

---

### Moduł 8: Wylewki miedzi, klasy sieci i profesjonalny routing (CAN, zasilanie, via stitching)
- **Czas:** 105 min (główny blok praktyczny Dnia 2)
- **Cel:** Poprawne skonfigurowanie wylewek 4-warstwowych oraz estetyczne, elektrycznie poprawne poprowadzenie wszystkich połączeń zgodnie ze sztuką inżynierską.

#### Krok 1 — Tworzenie wylewek miedzi (*Dodaj wypełnioną strefę* / `Ctrl+Shift+Z`):
1. **Wylewka `GND` na warstwach: Górnej (`F.Cu`), Wewnętrznej 1 (`In1.Cu`) i Dolnej (`B.Cu`):**
   - Rysujemy strefę wzdłuż obrysu płytki (KiCad automatycznie odsunie miedź od krawędzi `Edge.Cuts` wg reguły *Copper to edge clearance*).
   - W oknie *Właściwości strefy miedzi* zaznaczamy jednocześnie warstwy `F.Cu`, `In1.Cu`, `B.Cu`, sieć **`GND`** i wpisujemy dokładnie ustalone parametry:
     - **Prześwit (*Clearance*):** `0.25 mm`
     - **Szerokość minimalna (*Minimum width*):** `0.25 mm`
     - **Połączenie pól lutowniczych (*Pad connections*):** **Połączenia termiczne** (*Thermal reliefs*)
     - **Dystans połączeń termicznych (*Thermal relief gap*):** `0.25 mm`
     - **Szerokość połączeń termicznych (*Thermal relief spoke width*):** `0.30 mm`
     - **Usuń wyspy (*Remove islands*):** **Zawsze** (*Always*) — usuwa pływające, niepodłączone kawałki miedzi działające jak anteny!
   - *Dlaczego połączenia termiczne?* Gdy pad jest podłączony „na pełno” do dużej płaszczyzny miedzi, miedź działa jak radiator i ucieka ciepło przy lutowaniu (zimne luty, a w SMD 0402 efekt „nagrobkowania” / *tombstoning*, bo jeden pad grzeje się szybciej niż drugi). Połączenia termiczne (4 mostki po 0,3 mm) dają dobre połączenie elektryczne przy zachowaniu komfortu lutowania!
   - *Wyjątek:* dla padów termicznych pod układami (`TLV767` Pin 7, `STM32` Pin 33) w ich właściwościach lub przez przelotki termiczne zapewniamy skuteczne odprowadzanie ciepła wprost do `In1.Cu` i `B.Cu`.
2. **Wylewka najczęściej używanego zasilania (`+3V3`) na Warstwie 3 (`In2.Cu`):**
   - Dodajemy strefę na warstwie **`In2.Cu`**, sieć **`+3V3`**, z tymi samymi parametrami prześwitu (`0.25 mm`) i połączeń termicznych.
   - *Uwaga:* `+12V` występuje tylko na krótkim odcinku wejściowym (od `J1` przez `F1`, `D1`, `D2` do `U1`), więc prowadzimy je grubą ścieżką/poligonem (0,5–1,0 mm) na `F.Cu`, zostawiając całą `In2.Cu` czystą dla `+3V3`!
3. Skrót do przeliczania/wypełniania wylewek: **`B`** (oraz **`Ctrl+B`** do ukrycia wypełnienia w trakcie routingu, żeby nie przeszkadzało w oczach!).

#### Krok 2 — Złote zasady prowadzenia ścieżek (Routing):
Omawiamy przed kliknięciem pierwszej ścieżki (`X`):
1. **Unikamy kątów 90°:** prowadzimy ścieżki pod kątem **45°** (domyślny tryb w KiCadzie). Powody: krótsza trasa, estetyka, brak tzw. pułapek trawiennych (*acid traps*) i gwałtownych zmian szerokości ścieżki.
2. **Jak najmniej zakrętów i jak najmniej przejść między warstwami (przelotek):** większość sygnałów staramy się poprowadzić na warstwie `F.Cu` (nad nieprzerwaną płaszczyzną masy `In1.Cu`!). Warstwy `B.Cu` używamy oszczędnie, tylko gdy trzeba „przeskoczyć” inną ścieżkę.
3. **Nigdy nie rozcinamy warstwy `In1.Cu` (GND) ścieżkami sygnałowymi!**
4. **Czyste, proste prowadzenie bez „udziwnień” i bez przekoszeń:**
   - Jeśli dwie ścieżki lub pad i przelotka są prawie w jednej osi — **wyrównujemy je** (albo dopasowujemy siatkę / położenie elementu), żeby linia była idealnie prosta, bez dziwnego, minimalnego „uskoku” (przekoszenia) w połowie drogi!
   - Włączamy w pasku opcji tryb **Odepchnij przeszkody** (*Shove*) lub **Omiń przeszkody** (*Walk around*) — pokazujemy, jak elegancko KiCad 10 pomaga układać równe wiązki ścieżek.
5. **Zasada prowadzenia zasilania i kondensatorów (Fanout):**
   - Najpierw łączymy pady `GND` każdego układu i kondensatora krótką, grubą ścieżką (0,3–0,5 mm) do przelotki schodzącej prosto do płaszczyzny `In1.Cu` (`GND`).
   - Podobnie pady `+3V3`: najpierw ścieżka z przelotki (`In2.Cu`) → **przez pad kondensatora odsprzęgającego** → dopiero potem do pinu `VDD` układu! *(Nigdy nie robimy „ślepej odnogi” do kondensatora na boku!).*

#### Krok 3 — Kolejność routingu na naszej płytce:
1. **Fanout i przelotki termiczne pod `STM32G431KBU3` i `TLV76733DRVR`:**
   - Pod padem termicznym `TLV76733DRVR` (Pin 7): umieszczamy **2 przelotki termiczne** (0,6 / 0,3 mm, lub zgodnie z datasheetem 0,2 mm jeśli pozwala budżet — w darmowym JLCPCB 0,3 mm otwór / 0,55–0,6 mm średnica, ustawione tak, by nie wystawały poza pad) oraz dodatkowe przelotki GND dookoła układu (wg Figure 11-2 str. 24!).
   - Pod padem termicznym `STM32G431KBU3` (Pin 33): siatka **4 lub 5 przelotek termicznych** (0,6 / 0,3 mm) łączących pad z `In1.Cu` i `B.Cu`.
2. **Para różnicowa CAN (`CAN_H+` i `CAN_L-`):**
   - Wybieramy narzędzie **Prowadź parę różnicową** (`6`, *Route → Route Differential Pair*).
   - Prowadzimy `CAN_H+` i `CAN_L-` razem, równolegle i symetrycznie od Pin 7 i 6 `MAX33040E` do złącza `J1`, po drodze zahaczając jak najkrótszymi odgałęzieniami (*stubs*) o rezystor terminujący 120 Ω i przełącznik `SW2`.
   - Pokazujemy narzędzie *Dopasuj długość pary różnicowej* (`8` / `9`) — choć przy tak krótkiej ścieżce (2 cm) różnica fazowa jest minimalna, uczestnicy zobaczą, jak w KiCadzie kontroluje się długość i skośność (*skew*) pary!
3. **Tor zasilania 12 V i wyjście LDO 3,3 V:**
   - Grube ścieżki **0,5 mm** (lub 0,8–1,0 mm na głównym 12 V) od `J1` → `F1` → `D1` → `D2` → `C_IN` → `U1` → `C_OUT` → `JP1` → przelotki (minimum 2–3 przelotki równolegle dla mniejszej rezystancji i niezawodności!) do płaszczyzny `+3V3` na `In2.Cu`.
   - Zasilanie analogowe `+3V3A`: z `In2.Cu` przez koralik ferrytowy `FB1` → `1 µF` → `10 nF` → Pin 15 `VDDA/VREF+`.
4. **Sygnały analogowe (`ADC_IN1`, `ADC_IN2`):**
   - Krótkie, proste ścieżki **0,2 mm** od `J3` przez obwód wejściowy (Wariant A lub B) do `PA0` i `PA1`, z dala od CAN i 12 V.
5. **Pozostałe sygnały cyfrowe (`CAN_TX`, `CAN_RX`, `SWDIO`, `SWCLK`, `NRST`, `BOOT0`, `LED_STAT`):**
   - Szerokość **0,2 mm**, minimalna liczba zakrętów i przelotek.
6. **Wypełnienie wylewek (`B`) i Via Stitching (przelotki szyjące masę):**
   - Wciskamy `B` i oglądamy uważnie warstwy `F.Cu` oraz `B.Cu`.
   - Szukamy **stref bez wypełnienia** (gdzie wylewka GND nie mogła „wpłynąć” między ścieżkami) oraz wolnych obszarów wylewek na `F.Cu` i `B.Cu`.
   - Stawiamy **przelotki szyjące masę (Via Stitching)** (przelotki sieci `GND`, 0,6 / 0,3 mm):
     - wzdłuż obrzeży płytki (co ok. 3–5 mm — tzw. *via fence*, klatka ekranująca EMI),
     - w pobliżu każdej przelotki sygnałowej zmieniającej warstwę (zapewnia drogę powrotną prądu między `F.Cu` a `B.Cu`!),
     - w każdej odciętej kieszeni, żeby wylewka ją ładnie zalała i nie powstawały „martwe” lub pływające obszary miedzi.
   - Ponownie wciskamy `B` i sprawdzamy, czy zniknęły puste „kieszenie”.
7. **Łezki (*Teardrops*) na padach i przelotkach — kiedy warto, a kiedy NIE (`Edycja → Edytuj łezki...`):**
   - Łezki to łagodne, kroplowe poszerzenie ścieżki w miejscu jej wejścia do padu lub przelotki (w KiCad 10 dodajemy je globalnie przez `Edycja → Edytuj łezki...` / *Edit → Edit Teardrops...* lub we właściwościach wybranych padów/przelotek).
   - **Plusy (kiedy WARTO stosować):**
     - **Odporność mechaniczna na wibracje i serwis:** wzmacniają najsłabszy punkt połączenia (szyjkę ścieżki przy padzie) — mniejsze ryzyko pęknięcia miedzi przy wibracjach bolidu Formula Student lub przy wielokrotnym ręcznym lutowaniu/odlutowywaniu!
     - **Tolerancja wiercenia w fabryce (*drill breakout*):** jeśli wiertło w przelotce/padzie THT przesunie się o ułamek milimetra, łezka chroni przed rozerwaniem połączenia ze ścieżką.
     - **Najlepsze zastosowanie:** **przelotki (vias)** oraz **pady THT** (złącza `J1`, `J2`, `J3`).
   - **Minusy (kiedy NIE warto / na co uważać):**
     - **Gęste pady SMD (0,5 mm UFQFPN32, WSON-6, 0402):** łezki zmniejszają prześwit między sąsiednimi padami, potrafią wywoływać błędy DRC lub sprzyjać powstawaniu mostków cynowych przy lutowaniu.
     - **Linie o kontrolowanej impedancji (szybkie RF / bardzo szybkie magistrale):** zmiana szerokości ścieżki na wejściu do padu minimalnie zmienia impedancję lokalną (dla CAN na 2 cm nie ma to znaczenia, ale w RF/USB3/Ethernet trzeba uważać).
   - **Złota zasada praktyczna:** włączamy łezki dla **przelotek (Vias) i padów THT**, a przy gęstych układach SMD (QFN/WSON/0402) wyłączamy je lub weryfikujemy dokładnie pod kątem DRC!

#### Najczęstsze błędy i pułapki w Module 8:
- Zapomnienie o wciśnięciu `B` po przesunięciu ścieżek (wylewki stają się nieaktualne!).
- Zbyt cienkie ścieżki zasilające (prowadzenie 12 V ścieżką 0,2 mm zamiast 0,5+ mm).
- Brak przelotki GND w pobliżu przelotki sygnałowej lub brak połączenia wylewek GND z `F.Cu` i `B.Cu` z główną płaszczyzną `In1.Cu`.
- Wyprowadzenie ścieżek z padu pod dziwnym kątem (np. z rogu małego padu 0402 zamiast prosto ze środka krawędzi).

---

### Moduł 9: Weryfikacja DRC, porządkowanie sitodruku (Silkscreen) i kontrola 3D
- **Czas:** 40 min (warsztat krok po kroku)
- **Cel:** Doprowadzenie płytki do stanu w 100% wolnego od błędów projektowych oraz czytelnego przy ręcznym lutowaniu i debugowaniu.

#### Instrukcja krok po kroku w KiCad 10.0:
1. **Sprawdzenie Reguł Projektu (DRC — *Design Rules Checker*):**
   - `Inspekcja → Sprawdzenie reguł projektu` → zaznaczamy *Przelicz wszystkie strefy przed uruchomieniem DRC* → klikamy **Uruchom DRC**.
   - Analizujemy 3 zakładki:
     - **Naruszenia (Błędy / Ostrzeżenia):** prześwity, za wąskie ścieżki, miedź za blisko krawędzi, nakładający się sitodruk na pady (*Silkscreen clipped by solder mask*), zwarcia.
     - **Niepodłączone elementy (Unconnected items):** musi być **0**! (Częsty winowajca: zapomniany pin `GND` lub odcięty pad termiczny!).
     - **Wykluczenia:** uczymy, że wykluczać wolno tylko świadomie przeanalizowane, nieszkodliwe ostrzeżenia (np. celowy nadruk wewnątrz złącza), nigdy błędy elektryczne!
2. **Porządkowanie sitodruku (`F.Silkscreen` / `B.Silkscreen`) — pomoc przy lutowaniu i serwisie:**
   - Włączamy widoczność głównie `F.Silkscreen`, `F.Mask`, `F.Fab` i `Edge.Cuts`, żeby nic nas nie rozpraszało.
   - **Zasady czystego sitodruku:**
     - Żaden napis (`R1`, `C5`, `U2`) **nie może nachodzić na pady lutownicze ani odkryte otwory przelotek** (fabryka go obetnie i będzie nieczytelny!).
     - Ujednolicamy rozmiar czcionki: np. wysokość **0,8 mm**, szerokość **0,8 mm**, grubość linii **0,15 mm** (czytelne w JLCPCB! Zbyt cienka czcionka < 0,12 mm wyjdzie rozmazana).
     - Napisy obracamy konsekwentnie tylko w **dwóch kierunkach** (czytelne od dołu i od prawej — nigdy „do góry nogami”!).
     - Każdy opis stoi jednoznacznie przy swoim elemencie (pomaga przy lutowaniu i diagnostyce!).
   - **Obowiązkowe opisy funkcjonalne dla użytkownika/mechanika:**
     - **Pin 1** wyraźnie oznaczony kropką/strzałką przy każdym układzie scalonym (`U1`, `U2`, `U3`) i złączu (`J1`, `J2`, `J3`).
     - **Polaryzacja diod** (katoda `K` lub kreska przy `D1–D5`) — widoczna nawet po wlutowaniu elementu!
     - **Opisy pinów wszystkich złączy** (`+12V`, `GND`, `CANH`, `CANL`, `SWDIO`, `SWCLK`, `NRST`, `ADC1`, `ADC2`) — bez tego w paddocku trzeba za każdym razem otwierać laptopa ze schematem!
     - **Opis pozycji switcha terminacji:** `120R: ON / OFF`.
     - **Opis TestPointów:** `+12V`, `+3V3`, `GND`, `CANH`, `CANL`, itd.
     - **Metryczka płytki (na `F.Silkscreen` lub `B.Silkscreen`):** nazwa projektu (`FS CAN Sensor Node`), rewizja (`Rev 1.0`), data, inicjały autora (`WUT Racing`), logo zespołu.
   - **Jak dodać własny obrazek / logo (np. logo WUT Racing) na płytkę PCB krok po kroku:**
     1. W oknie głównym KiCad 10 otwieramy narzędzie **Konwerter obrazów** (*Image Converter*).
     2. Wczytujemy plik graficzny PNG/JPG (najlepiej czarno-białe logo o wysokim kontraście!).
     3. Ustawiamy docelowy **rozmiar fizyczny w milimetrach** (np. szerokość `12–15 mm` — sprawdzamy, czy zmieści się w wolnym miejscu na płytce!) oraz regulujemy **próg czerni/bieli** (*Black/White threshold*; w razie potrzeby zaznaczamy *Negatyw*).
     4. Wybieramy format wyjściowy: **Footprint (`.kicad_mod`)** oraz warstwę docelową: **`F.Silkscreen`** lub **`B.Silkscreen`** *(pro-tip: dla efektownego „złotego/cynowego” logo można wyeksportować na `F.Cu` i odsłonić w tym miejscu soldermaskę `F.Mask` — ale wtedy trzeba bardzo pilnować prześwitów od ścieżek i padów!)*.
     5. Zapisujemy gotowy footprint w lokalnej bibliotece projektu `${KIPRJMOD}/libs/FS_Training.pretty/Logo_WUT_Racing.kicad_mod`.
     6. W Edytorze PCB wciskamy **`A`** (*Dodaj footprint*), wybieramy `FS_Training:Logo_WUT_Racing`, stawiamy w czystym miejscu płytki i sprawdzamy efekt w podglądzie 3D (`Alt+3`)!
3. **Ponowne uruchomienie DRC** (po przesunięciu napisów!) → **0 błędów, 0 niepodłączonych sieci**.
4. **Ostateczny przegląd 3D (`Alt+3`):**
   - Włączamy widok z góry, z dołu, pod kątem (można zmienić kolor soldermaski w ustawieniach podglądu 3D, np. na kolor zespołu!).
   - Sprawdzamy: czy wszystkie modele 3D siedzą poprawnie na padach, czy Pin 1 modelu zgadza się z kropką na sitodruku, czy wszystkie opisy są czytelne po zamontowaniu komponentów!

---

### Moduł 10: Zamknięcie projektu — pliki pod JLCPCB, STEP, SVN i Design Review
- **Czas:** 40 min (warsztat + omówienie procedur zespołowych)
- **Cel:** Nauczenie pełnego „domknięcia” projektu tak, aby płytka była gotowa do produkcji w JLCPCB, przekazania działowi mechanicznemu, wrzucenia na SVN oraz przeprowadzenia personalnego Design Review.

#### Krok 1 — Generowanie paczki produkcyjnej pod JLCPCB (bez składania zamówienia):
1. Tworzymy w folderze projektu katalog `fabrication/` (lub `outputs/`).
2. **Pliki Gerber:** `Plik → Wykreśl...` (*File → Plot...*):
   - Format: **Gerber**, katalog wyjściowy: `fabrication/gerbers/`.
   - Zaznaczamy warstwy: `F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu`, `F.Paste`, `B.Paste`, `F.Silkscreen`, `B.Silkscreen`, `F.Mask`, `B.Mask`, `Edge.Cuts`.
   - Opcje: *Wykreśl wartości/oznaczenia*, *Użyj rozszerzeń Protel* (zalecane pod JLCPCB), *Odejmij maskę lutowniczą od sitodruku*.
   - Klikamy **Wykreśl** (*Plot*).
3. **Pliki wierceń (Drill):** w tym samym oknie klikamy **Generuj pliki wierceń...** (*Generate Drill Files...*):
   - Format: **Excellon**, jednostki: **Milimetry**, otwory PTH i NPTH w osobnych plikach, format zer dziesiętnych.
   - Klikamy **Generuj plik wierceń**.
4. **Weryfikacja Gerberów (Krytyczny nawyk!):**
   - Otwieramy wbudowany w KiCad **GerbView** (Przeglądarka Gerberów), wczytujemy wszystkie wygenerowane pliki Gerber + pliki wierceń i oglądamy płytkę „oczami maszyny w fabryce” (czy obrys jest zamknięty, czy są wszystkie 4 warstwy, czy otwory trafiają w środki padów!).
   - Pakujemy folder `gerbers/` do pliku `.zip` (gotowego do wrzucenia na stronę JLCPCB).
5. **Pliki pod montaż (PCBA — BOM i CPL / Pick & Place):**
   - **BOM (Lista materiałów):** z Edytora schematów (`Narzędzia → Generuj BOM...`) lub z PCB (`Plik → Wyjścia produkcyjne → Lista materiałów...`) — omawiamy pola `Designator`, `Value`, `Footprint`, `MPN` / `LCSC Part #`.
   - **CPL (Pozycje elementów):** z Edytora PCB: `Plik → Wyjścia produkcyjne → Plik pozycji komponentów (.pos)` (format CSV, milimetry, osobne lub wspólne pliki Top/Bottom).
   - *(Wskazówka pro: warto wspomnieć o wtyczce KiCad `Fabrication Toolkit`, która generuje kompletną paczkę ZIP + BOM + CPL pod JLCPCB jednym kliknięciem!).*
6. **Eksport dokumentacji dla zespołu i mechaników:**
   - **Model 3D (STEP):** z Edytora PCB: `Plik → Eksportuj → STEP...` → zapisujemy `fabrication/FS_CAN_Sensor_Node_v1.0.step` (przekazujemy działowi mechanicznemu do złożenia w CAD!).
   - **Schemat PDF:** z Edytora schematów: `Plik → Wykreśl...` → format **PDF** → zapisujemy `docs/FS_CAN_Sensor_Node_Schematic_v1.0.pdf` (idealny do przeglądania podczas personalnego Design Review i do teczki **Engineering Design**!).

#### Krok 2 — Praca z repozytorium SVN w zespole:
- **Co COMMITUJEMY na SVN:**
  - `*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb`, `sym-lib-table`, `fp-lib-table`
  - `libs/` (nasze symbole, footprinty, modele 3D ze ścieżkami `${KIPRJMOD}`)
  - `docs/` (datasheety, PDF schematu, obliczenia)
  - `fabrication/` (wygenerowana paczka dla zatwierdzonej rewizji: Gerbery ZIP, BOM, STEP)
- **Czego NIE commitujemy na SVN (dodajemy do `svn:ignore`!):**
  - `*-backups/` (automatyczne kopie zapasowe KiCada — zaśmiecają repozytorium!)
  - `*.kicad_prl` (lokalne ustawienia okna/widoku użytkownika — powodują niepotrzebne konflikty!)
  - `*.lck` / `~*` (pliki blokady otwartego projektu)
  - `*.bak` / `fp-info-cache`
- **Zasady higieny pracy na SVN:**
  - Zawsze rób `SVN Update` przed rozpoczęciem pracy nad projektem.
  - Pisz sensowne opisy commitów (np. *„Dodano zabezpieczenie wejścia 12V (PTC + Schottky + TVS) i poprawiono ERC”*, a nie *„poprawki”* czy *„asd”*).
  - Przy plikach binarnych/PCB nie edytuj tej samej płytki w dwie osoby jednocześnie (w SVN można użyć `svn lock` przy pracy zespołowej).

#### Krok 3 — Personalny Design Review (zanim płytka kiedykolwiek trafi do produkcji):
- **Zasada w zespole:** żadna płytka nie jest zamawiana bez przejścia **osobistego (personalnego) przeglądu** z bardziej doświadczonym członkiem zespołu!
- **Jak przygotować się do spotkania z recenzentem:**
  1. Przejdź samodzielnie **Checklistę z Załącznika A** (nie przychodź na review z błędami ERC/DRC!).
  2. Przygotuj PDF schematu, otwarty projekt w KiCadzie (z podglądem 3D) oraz krótkie notatki z obliczeń (moc LDO, dzielnik ADC, prądy).
  3. Podczas review wytłumacz *swoje decyzje projektowe* („dlaczego ten układ”, „dlaczego taka szerokość ścieżki”, „jak płynie prąd powrotny”) — to najlepszy trening przed **Engineering Design** na zawodach!
  4. Zapisz wszystkie uwagi recenzenta, popraw je, zrób nowy commit na SVN i potwierdź poprawki.

---

## 6. Załącznik A: Checklista przed personalnym Design Review

*(Do wydrukowania lub rozesłania uczestnikom jako stały standard zespołu)*

### A. Schemat elektryczny
- [ ] Wszystkie symbole zweryfikowane pin-po-pinie z oficjalnymi notami katalogowymi (szczególnie piny `EP/Thermal Pad`, `SNS`, `STBY`, `NRST`, `BOOT0`).
- [ ] Sprawdzone napięcia zasilania i tolerancja napięciowa pinów I/O (czy na pin `TT_a` 3,3 V nie wejdzie 5 V!).
- [ ] Policzone straty mocy (szczególnie na LDO!) i dobrany zapas temperaturowy.
- [ ] Zabezpieczenia na wejściu zasilania (bezpiecznik PTC, odwrotna polaryzacja, TVS) i na wejściach zewnętrznych.
- [ ] Kondensatory odsprzęgające przy **każdym** pinie zasilania (`VDD`, `VDDA`, `VDD` transceivera, `IN`/`OUT` LDO).
- [ ] Dodane TestPointy na wszystkich kluczowych liniach (`+12V`, `+3V3`, `GND`, `CANH`, `CANL`, `ADC`, `NRST`).
- [ ] Dodane otwory montażowe i mostki lutownicze (*solder bridges*) ułatwiające uruchomienie.
- [ ] Nieużywane piny oznaczone flagą `NC`, dodane `PWR_FLAG`.
- [ ] **ERC = 0 błędów, 0 nieuzasadnionych ostrzeżeń.**
- [ ] Schemat czytelny, pogrupowany w ramki, spójne nazewnictwo sieci (bez polskich znaków, `~{NRST}`, `CAN_H+`/`CAN_L-`), klasy sieci na schemacie, brak skrzyżowań 4-drożnych „+”, znaczniki zasilania zawsze do góry i `GND` zawsze w dół, uzupełniona tabelka strony (`WUT Racing`, autor, tytuł, rewizja).

### B. Layout PCB i 3D
- [ ] Uzupełniona tabelka strony PCB (`WUT Racing`, autor, tytuł, rewizja), poprawne wymiary płytki, zaokrąglone narożniki, otwory montażowe M3 ze **strefami wykluczeń (Keepout)** pod łby śrub oraz sprawdzone położenie złącza kątowego `J1` (Molex) względem krawędzi płytki.
- [ ] Ustawiony stos **4 warstw** (`F.Cu`, `In1.Cu = GND`, `In2.Cu = +3V3`, `B.Cu`), reguły zgodne z JLCPCB i zweryfikowana **ważność naruszeń** (wszystkie krytyczne reguły jako *Błąd*).
- [ ] Płaszczyzna masy `In1.Cu` ciągła i nierozcięta ścieżkami.
- [ ] Kondensatory odsprzęgające stoją fizycznie jak najbliżej pinów układów scalonych, zachowana **jednolita orientacja elementów SMD** (diody, LED, Pin 1).
- [ ] Przelotki termiczne pod padami `EP` (`TLV76733DRVR`, `STM32G431KBU3`), świadomie dobrane **łezki (*Teardrops*)** na przelotkach i padach THT.
- [ ] Para różnicowa `CAN_H+`/`CAN_L-` poprowadzona razem, symetrycznie, z krótkimi odgałęzieniami do terminacji 120 Ω.
- [ ] Szerokości ścieżek zgodne z klasami sieci (sygnały 0,2 mm, zasilanie ≥ 0,5 mm), brak kątów 90°, brak zbędnych przekoszeń.
- [ ] Wylewki przeliczone (`B`), ustawione połączenia termiczne (0,25 / 0,30 mm), brak pływających wysp miedzi, dodany **via stitching**.
- [ ] **DRC = 0 błędów, 0 niepodłączonych sieci.**
- [ ] Sitodruk czytelny, nie nachodzi na pady/otwory; opisane wszystkie złącza, Pin 1, polaryzacja diod, pozycje switcha oraz nazwa/rewizja płytki.
- [ ] Wszystkie footprinty mają przypisane **modele 3D ze ścieżkami względnymi** `${KIPRJMOD}` i poprawną orientację (Pin 1!).
- [ ] Zweryfikowano w widoku 3D (`Alt+3`), w **GerbView** oraz wyeksportowano STEP + PDF schematu.
- [ ] Porządek na **SVN** (brak plików `*-backups`, `*.lck`, `*.kicad_prl`).

---

## 7. Załącznik B: Ściągawka skrótów klawiszowych KiCad 10.0

| Skrót | Edytor schematów (Eeschema) | Edytor PCB (Pcbnew) |
| :---: | :--- | :--- |
| **`A`** | Dodaj symbol | Dodaj footprint |
| **`P`** | Dodaj symbol zasilania (`+3V3`, `GND`) | — |
| **`W`** | Rysuj przewód (*Wire*) | — |
| **`X`** | Odbij poziomo (przy przenoszeniu) | Prowadź ścieżkę (*Route track*) |
| **`6`** | — | Prowadź parę różnicową (*Differential pair*) |
| **`V`** | Edytuj wartość (*Value*) | Wstaw przelotkę (*Via*) i zmień warstwę podczas routingu |
| **`L`** / **`H`** | Etykieta lokalna / Etykieta hierarchiczna | — |
| **`Q`** | Flaga `NC` (*Brak połączenia*) | — |
| **`M`** / **`G`** | Przesuń / Przesuń z przewodami (*Drag*) | Przesuń / Przesuń ze ścieżkami (*Drag*) |
| **`R`** | Obróć o 90° | Obróć o 90° |
| **`F`** | — | Przerzuć element na drugą stronę płytki (*Flip*) |
| **`E`** | Właściwości elementu | Właściwości elementu |
| **`B`** / **`Ctrl+B`** | — | Wypełnij wszystkie strefy / Wyczyść widok wypełnienia stref |
| **`F8`** | Uaktualnij PCB ze schematu | Uaktualnij PCB ze schematu |
| **`Alt+3`** | — | Otwórz Przeglądarkę 3D |
| **`Ctrl+Shift+M`** | — | Narzędzie pomiarowe (linijka) |
| **`Esc`** | Anuluj bieżące narzędzie | Anuluj bieżące narzędzie |

---

## 8. Załącznik C: Szkielet do przyszłej prezentacji (mapa slajdów)

Poniższy podział ułatwi późniejsze przygotowanie slajdów spójnych 1:1 ze scenariuszem:

1. **Slajd 1:** Tytuł szkolenia + Cel warsztatu (zdjęcie/render 3D gotowej płytki `FS CAN Sensor Node`).
2. **Slajd 2–3:** Dlaczego własne PCB zamiast Arduino? (tabela porównawcza: cena, rozmiar, masa, wibracje, EMI, możliwości STM32/CAN).
3. **Slajd 4–5:** Proces PRZED otwarciem KiCada (schemat blokowy procesu: Research → Reuse → Zasilanie → Konsultacja → Datasheety → SVN).
4. **Slajd 6–7:** LDO vs Step-Down (Buck) + **Kalkulacja termiczna `TLV76733DRVR`** przy 12 V → 3,3 V (dlaczego „1 A” z datasheeta nie oznacza 1 A z 12 V!).
5. **Slajd 8:** Nasza płytka szkoleniowa — schemat blokowy i przegląd 3 układów (`STM32G431KBU3`, `TLV76733DRVR`, `MAX33040EAKA+T`) wraz z ich „pułapkami z datasheetów”.
6. **Slajd 9:** Struktura projektu KiCad 10, globalna biblioteka zespołu (`KiCAD Repo` z SVN) i biblioteki lokalne (`${KIPRJMOD}`).
7. **Slajd 10:** Arkusze hierarchiczne i typy etykiet (Lokalna vs Hierarchiczna vs Zasilanie).
8. **Slajd 11:** Sekcja Zasilania i zabezpieczeń automotive (PTC, Schottky, TVS, ochrona wsteczna LDO, Solder Bridge).
9. **Slajd 12:** Sekcja MCU (`STM32G431KBU3`: odsprzęganie `VDD`/`VDDA`, `NRST`, `BOOT0`, SWD, dlaczego brak HSE jest OK tylko na warsztacie).
10. **Slajd 13:** Sekcja CAN (`MAX33040E`: pułapka `STBY`, terminacja 120 Ω na switchu, nazewnictwo par różnicowych `CAN_H+`/`CAN_L-`).
11. **Slajd 14:** Sekcja Analogowa — porównanie Wariantu A (0–3,3 V) i Wariantu B (0–5 V: dzielnik + RC + BAT54S vs Zener 3,3 V).
12. **Slajd 15:** ERC, dobór obudów (THT vs SMD, 0402 vs 0603 i DC bias derating) oraz przypisywanie modeli 3D.
13. **Slajd 16:** Dlaczego 4 warstwy? (przekrój stackupu JLCPCB `JLC04161H-7628`, ścieżka powrotna prądu, reguły DRC i klasy sieci).
14. **Slajd 17:** Zasady Floorplanningu i Placementu (podział na strefy, kondensatory blisko pinów, strefy wokół otworów M3).
15. **Slajd 18:** Wylewki miedzi i parametry połączeń termicznych (0,25 mm / 0,30 mm) + Via Stitching.
16. **Slajd 19:** Zasady dobrego routingu (45° zamiast 90°, brak przekoszeń, pary różnicowe CAN, przelotki termiczne — przykłady DOBRZE vs ŹLE).
17. **Slajd 20:** DRC, czytelny Sitodruk (Silkscreen) i podgląd 3D.
18. **Slajd 21:** Eksport pod JLCPCB (Gerber/Drill/BOM/CPL), GerbView i eksport STEP dla mechaników.
19. **Slajd 22:** Praca z SVN (co wrzucać / co ignorować) + Checklista do personalnego Design Review.
