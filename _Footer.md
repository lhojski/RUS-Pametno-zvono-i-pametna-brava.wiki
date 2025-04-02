# Sustav za upravljanje prekidima - Zadatak 1

## 📖 Sadržaj
1. [Opis zadatka](#1-opis-zadatka)
2. [Korištene komponente](#2-korištene-komponente)
3. [Shema spojeva](#3-shema-spojeva)
4. [Opis rješenja](#4-opis-rješenja)
5. [Zaključak](#5-zaključak)

## 1. Opis zadatka
Sustav demonstrira upravljanje prekidima s različitim prioritetima koristeći:

- 3 tipkala za eksterne prekide (INT0, INT1, INT5)
- LED diodu na pinu 13 za vizualizaciju
- Potenciometar na A0 za simulaciju senzora
- Arduino Mega 2560 mikrokontroler

## 2. Korištene komponente

| Komponenta       | Količina | Pin na Arduino Mega |
|------------------|----------|---------------------|
| Arduino Mega 2560| 1        | -                   |
| Tipkalo          | 3        | 2 (INT0), 3 (INT1), 18 (INT5) |
| LED dioda        | 1        | 13                  |
| Potenciometar    | 1        | A0                  |
| Otpornik 220Ω    | 1        | -                   |

## 3. Shema spojeva
![Shema spojeva](https://example.com/vas-dijagram-spojeva.png)

## 4. Opis rješenja

### Funkcionalnosti:
1. **INT0 (pin 2)** - najviši prioritet
   - Pritisak tipkala odmah pali LED
   - Serial ispis: "INT0 prekid"

2. **INT1 (pin 3)** - srednji prioritet
   - Pritisak tipkala pali LED
   - Serial ispis: "INT1 prekid"

3. **INT5 (pin 18)** - najniži prioritet
   - Pritisak tipkala pali LED i uzrokuje 3x treptanje
   - Serial ispis: "INT5 prekid"

4. **Timer1** 
   - Očitava potenciometar svakih 500ms
   - Serial ispis: "Vrijednost senzora: X"

### Testni scenariji:
1. Pojedinačni pritisci tipkala - provjera odgovora LED i Serial ispisa
2. Istovremeni pritisci - provjera prioriteta (INT0 > INT1 > INT5)
3. Promjena potenciometra - provjera očitanja svakih 500ms

## 5. Zaključak
Projekt uspješno demonstrira:
- Upravljanje prekidima s različitim prioritetima
- Ispravnu obradu višestrukih prekida
- Vizualnu povratnu informaciju kroz LED diodu
- Rad s analognim ulazom (potenciometar)

[Povezava na Wokwi simulaciju](https://wokwi.com/projects/vas-link)