# 💤 Sustav za upravljanje potrošnjom energije na Arduino Mega 2560
![Arduino Mega Compatible](https://img.shields.io/badge/Platform-Arduino_Mega_2560-blue)
![LED Visualization](<https://img.shields.io/badge/Visualization-1_LEDs_(RGB)-yellowgreen>)

## 📖 Sadržaj
1. [Opis zadatka](#1-opis-zadatka)  
2. [Hardverske komponente](#2-hardverske-komponente)  
3. [Shema spojeva](#3-shema-spojeva)  
4. [Princip rada](#4-princip-rada)  
5. [Sleep modovi mikrokontrolera](#5-sleep-modovi-mikrokontrolera)  
6. [Zaključak](#6-zaključak)  

---

## 1. Opis zadatka
Sustav demonstrira napredne tehnike upravljanja potrošnjom energije kroz ciklički radni režim s periodičnim ulaskom u sleep mode. Glavne karakteristike uključuju:

- **Dvofazni radni ciklus**:
  - Aktivna faza (5s) s LED indikacijom
  - Sleep faza s minimalnom potrošnjom
- **Višestruki mehanizmi buđenja**:
  - Eksterni prekidi (tipkalo)
  - Watchdog timer (~8s)
  - Promjena stanja pina
- **Optimizirana potrošnja**:
  - Automatsko isključivanje nepotrebnih periferija
  - Dinamička konfiguracija sleep modova

---

## 2. Hardverske komponente

| Komponenta          | Količina | Pin na Arduino Mega | Funkcija                  |
|---------------------|----------|---------------------|---------------------------|
| Arduino Mega 2560   | 1        | -                   | Glavni mikrokontroler     |
| LED dioda           | 1        | 13                  | Vizualna indikacija stanja|
| Tipkalo             | 1        | 2 (INT0)            | Eksterni prekid za buđenje|
| Otpornik 220Ω       | 1        | -                   | Zaštita LED diode         |

---

## 3. Shema spojeva
![Shema spoja](https://github.com/lhojski/RUS-Pametno-zvono-i-pametna-brava/blob/main/Zad_2_Jurak/Shema_2.png)

**Spojni detalji**:
1. **LED krug**:
   - Anoda → Digitalni pin 13
   - Katoda → GND preko 220Ω otpornika
2. **Prekidni krug**:
   - Tipkalo → INT0 (pin 2) i GND
   - Aktivacija padajućom ivicom
3. **Dodatni senzori** (opcionalno):
   - Analogni senzori → A0-A15
   - Digitalni ulazi → Pinovi 0-53

---

## 4. Princip rada

### Radni ciklus:
1. **Aktivna faza** (5 sekundi):
   - LED periodički treperi
   - Mikrokontroler obavlja osnovne zadatke
   - Serijska komunikacija aktivna

2. **Prijelaz u sleep mode**:
   - Postupno gašenje periferija
   - Konfiguracija izvora buđenja
   - Postavljanje SLEEP_MODE_PWR_DOWN

3. **Sleep faza**:
   - Potrošnja < 0.5mA
   - Čuvanje stanja registara
   - Reagiranje na definirane prekide

4. **Buđenje sustava**:
   - Detekcija izvora buđenja
   - Ponovna inicijalizacija periferija
   - Nastavak radnog ciklusa

### Mehanizmi buđenja:
1. **Eksterni prekid** (tipkalo):
   - Niska latencija (~100μs)
   - Direktna reakcija na korisnički input

2. **Watchdog timer**:
   - Periodično buđenje (~8s)
   - Idealno za autonomne uređaje

3. **Promjena stanja pina**:
   - Detekcija senzorskih promjena
   - Podrška za multipleksirane ulaze

---

## 5. Sleep modovi mikrokontrolera

### Usporedba karakteristika:

| Karakteristika       | Idle Mode       | Power-down      | Standby         |
|----------------------|----------------|----------------|----------------|
| **Potrošnja**        | ~15mA          | ~0.5mA         | ~1.2mA         |
| **Vrijeme buđenja**  | ~6μs           | ~6ms           | ~6μs           |
| **Aktivni moduli**   | Periferije     | WDT+INT        | WDT+INT        |
| **Primjena**         | Komunikacijski | Senzorski      | Bežični        |

### Preporučeni scenariji primjene:
1. **Power-down mode**:
   - Senzorske stanice s dugim intervalima mjerenja
   - Baterijski napajani uređaji s dugim vijekom trajanja

2. **Standby mode**:
   - Uređaji s periodičkom komunikacijom
   - Sustavi gdje je potrebna ravnoteža između uštede i brzine

3. **Idle mode**:
   - Aplikacije s kontinuiranim procesiranjem
   - Uređaji gdje je brzina odgovora kritična

---

## 6. Zaključak

### Ključne prednosti implementacije:
- **Energetska efikasnost**:
  - Smanjenje potrošnje >95% u odnosu na kontinuirani rad
  - Dinamička adaptacija prema zahtjevima aplikacije

- **Operativna fleksibilnost**:
  - Podrška za više izvora buđenja
  - Kompatibilnost s različitim vrstama senzora

- **Praktična primjenjivost**:
  - Jednostavna integracija u postojeće projekte
  - Minimalni hardverski zahtjevi

### Potencijalne primjene:
1. **Pametna poljoprivreda**:
   - Senzorske stanice za praćenje uvjeta okoline
   - Sustavi za navodnjavanje na bazi senzora

2. **IoT uređaji**:
   - Bežični senzorski čvorovi
   - Pametni uređaji na baterije

3. **Industrijska automatizacija**:
   - Udaljeni monitoring opreme
   - Sustavi za uštedu energije u postrojenjima

# Tablica funkcionalnosti - Upravljanje potrošnjom energije

## 📋 Specifikacija zahtjeva

| ID     | Opis funkcionalnosti | Tehnička implementacija | Način provjere |
|--------|----------------------|-------------------------|----------------|
| **FR-1** | Sustav mora ući u sleep mode nakon 5 sekundi treptanja LED diode | `activePhase()` s 5 iteracija po 500ms | Vizualna provjera LED + Serial monitor |
| **FR-2** | Buđenje sustava isključivo eksternim prekidom (tipkalo na INT0) | `attachInterrupt()` na pin 2 (FALLING edge) | Test pritiskom tipkala u sleep modu |
| **FR-3** | Korištenje POWER_DOWN moda za maksimalnu uštedu energije | `set_sleep_mode(SLEEP_MODE_PWR_DOWN)` | Mjerenje struje u sleep stanju |
| **FR-4** | Deaktivacija nepotrebnih periferija tijekom sleepa | `power_adc/spi/twi_disable()` | Serial ispis prije ulaska u sleep |
| **FR-5** | Brzo buđenje (<100ms) nakon detekcije prekida | Optimizirana ISR rutina (`wakeUp()`) | Mjerenje vremena odziva |
| **FR-6** | Stabilan rad kroz više ciklusa spavanja/buđenja | Upravljanje stanjima `sleepMode` i `interrupted` | Dugi test (10+ ciklusa) |
| **FR-7** | Jasna indikacija stanja putem serijske komunikacije | Serial poruke u svim prijelazima stanja | Promatranje Serial Monitora |
| **FR-8** | Vizualna potvrda aktivnog stanja (5 treptaja LED) | Precizno timing kontrola u `activePhase()` | Stoperica + vizualna inspekcija |
| **FR-9** | Korištenje neblokirajućih vremenskih funkcija | `millis()` umjesto `delay()` gdje je moguće | Analiza koda |
| **FR-10** | Sigurno upravljanje prekidima | `detachInterrupt()` nakon buđenja | Test višestrukog buđenja |


[🛠️ Wokwi Simulator](https://wokwi.com/projects/427682038534259713)