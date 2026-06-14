# Lekcja 1.1: Czym są klasy?

**Czas**: ~15 min teorii + ~20 min ćwiczenie | **Plik ćwiczenia**: `day1_lekcja1.py`

---

## Cele lekcji
- Wyjaśnić czym jest programowanie obiektowe i po co nam klasy
- Zdefiniować prostą klasę w Pythonie
- Tworzyć instancje (obiekty) z klasy
- Stosować konwencję PascalCase

---

## 1. Problem, który rozwiązują klasy

Wyobraź sobie restaurację. Chcesz opisać danie w menu. Możesz użyć słownika:

```python
danie = {"nazwa": "Pierogi ruskie", "cena": 18.50, "kategoria": "danie główne"}
```

To działa dla jednego dania. Ale gdy masz 50 dań, potrzebujesz też funkcji do liczenia cen z rabatem, sprawdzania kategorii, formatowania wydruku… Słowniki stają się nieporęczne.

**Klasa rozwiązuje ten problem** – łączy dane i zachowania (funkcje) w jednym miejscu.

---

## 2. Klasa to szablon, obiekt to egzemplarz

Analogia: klasa jest jak **formularz zamówienia** w restauracji – definiuje pola (nazwa, cena, kategoria). Obiekt to **wypełniony formularz** – konkretne danie z konkretnymi wartościami.

```
Klasa Danie  →  danie1 = Danie(...)   (obiekt/instancja)
               danie2 = Danie(...)   (inny obiekt, inny egzemplarz)
               danie3 = Danie(...)
```

Z jednej klasy możesz stworzyć nieskończoną liczbę obiektów. Każdy jest niezależny.

---

## 3. Pierwsza klasa w Pythonie

```python
class Danie:
    pass
```

`pass` znaczy „nic tu nie rób" – klasa jest celowo pusta (na razie). Konwencja: nazwa klasy **PascalCase** (każde słowo wielką literą).

Tworzenie instancji:

```python
danie1 = Danie()   # tworzy obiekt, przypisuje do zmiennej
danie2 = Danie()   # drugi, niezależny obiekt

print(type(danie1))       # <class '__main__.Danie'>
print(danie1 is danie2)   # False – to są RÓŻNE obiekty w pamięci
```

---

## 4. Kiedy klasa, kiedy słownik?

| Użyj słownika gdy... | Użyj klasy gdy... |
|----------------------|-------------------|
| Dane są jednorazowe | Ta sama struktura powtarza się |
| Tylko dane, zero logiki | Dane + zachowania (metody) |
| Struktura jest dynamiczna | Chcesz sprawdzać typ (`isinstance`) |

---

## 5. Konwencje nazewnictwa

```python
class Danie:         # ✅ PascalCase – tak nazywamy klasy
class MenuRestauracji:  # ✅ wielosłowna klasa

danie = Danie()     # zmienna: snake_case (małe litery, podkreślenia)
nazwa_dania = "..."  # ✅ snake_case dla zmiennych i funkcji
```

---

## Ćwiczenie: `day1_lekcja1.py`

Stwórz plik `day1_lekcja1.py` w głównym katalogu projektu.

### Zadania

1. Zdefiniuj klasę `Danie` (pustą, z `pass`)
2. Zdefiniuj klasę `Klient` (pustą, z `pass`)
3. Stwórz 3 instancje `Danie`: `danie1`, `danie2`, `danie3`
4. Stwórz 2 instancje `Klient`: `klient1`, `klient2`
5. Wypisz `type(danie1)` i `type(klient1)`
6. Sprawdź i wypisz czy `danie1 is danie2` (czy to ten sam obiekt?)
7. Dodaj atrybuty **ręcznie** po stworzeniu obiektów (bez `__init__`!):
   ```python
   danie1.nazwa = "Pierogi ruskie"
   danie1.cena = 18.50
   danie2.nazwa = "Żurek"
   danie2.cena = 14.00
   klient1.imie = "Anna"
   ```
8. Wypisz `danie1.nazwa`, `danie2.cena`, `klient1.imie`
9. Dodaj komentarz w kodzie: czym różni się klasa od instancji (1–2 zdania)

### Oczekiwany output
```
<class '__main__.Danie'>
<class '__main__.Klient'>
danie1 is danie2: False
Pierogi ruskie
14.0
Anna
```

---

## Wskazówki
- Ręczne dodawanie atrybutów (`danie1.nazwa = ...`) **nie jest dobrą praktyką** – uczymy się tego tylko żeby zrozumieć mechanizm. W lekcji 1.2 zrobimy to elegancko przez `__init__`.
- `pass` to puste ciało – Python wymaga żeby coś było w bloku klasy/funkcji

## Co dalej?
Lekcja 1.2: metoda `__init__` – konstruktor, który inicjalizuje atrybuty przy tworzeniu obiektu.
