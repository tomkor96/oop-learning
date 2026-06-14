# Lekcja 1.4: `__repr__` i `__str__`

**Czas**: ~10 min teorii + ~15 min ćwiczenie | **Plik ćwiczenia**: `day1_lekcja4.py`

---

## Cele lekcji
- Zrozumieć po co implementujemy `__repr__` i `__str__`
- Znać różnicę między nimi
- Implementować oba w swoich klasach

---

## 1. Problem – brzydki domyślny output

Bez `__repr__` obiekty wyglądają tak:

```python
danie = Danie("Pierogi ruskie", 18.50, "danie główne")
print(danie)  # <__main__.Danie object at 0x000002A1B3C4D5E6>
```

Ta informacja jest bezużyteczna. Nie wiemy nic o daniu.

---

## 2. `__repr__` – reprezentacja dla programisty

`__repr__` zwraca string używany gdy:
- wpisujemy obiekt w konsoli interaktywnej / REPL
- wywołujemy `repr(obiekt)`
- obiekt jest wyświetlany wewnątrz kolekcji (np. w liście)

**Zasada**: `__repr__` powinien zwracać string, z którego można odtworzyć obiekt. Format: `NazwaKlasy(arg1, arg2, ...)`.

```python
class Danie:
    def __init__(self, nazwa, cena, kategoria):
        self.nazwa = nazwa
        self.cena = cena
        self.kategoria = kategoria

    def __repr__(self):
        return f"Danie({self.nazwa!r}, {self.cena}, {self.kategoria!r})"


danie = Danie("Pierogi ruskie", 18.50, "danie główne")
print(repr(danie))  # Danie('Pierogi ruskie', 18.5, 'danie główne')
```

Uwaga: `{self.nazwa!r}` dodaje cudzysłowy wokół stringa – `'Pierogi ruskie'` zamiast `Pierogi ruskie`.

---

## 3. `__str__` – reprezentacja dla użytkownika

`__str__` zwraca string używany gdy:
- wywołujemy `print(obiekt)`
- wywołujemy `str(obiekt)`
- używamy f-stringa: `f"{obiekt}"`

**Zasada**: `__str__` ma być czytelny dla człowieka – zwięzły i przyjazny.

```python
    def __str__(self):
        return f"{self.nazwa} – {self.cena:.2f} zł"


danie = Danie("Pierogi ruskie", 18.50, "danie główne")
print(danie)          # Pierogi ruskie – 18.50 zł
print(str(danie))     # Pierogi ruskie – 18.50 zł
print(f"{danie}")     # Pierogi ruskie – 18.50 zł
```

---

## 4. Różnica i priorytety

| Metoda | Kiedy | Cel | Przykład |
|--------|-------|-----|---------|
| `__repr__` | REPL, debugowanie, listy | Odtworzenie obiektu | `Danie('Pierogi', 18.5, 'danie główne')` |
| `__str__` | `print()`, f-stringi | Czytelność dla użytkownika | `Pierogi ruskie – 18.50 zł` |

**Jeśli zdefiniujesz tylko `__repr__`**, Python użyje go też jako `__str__`. Dlatego zawsze zacznij od `__repr__`.

```python
# Tylko __repr__ → print też działa
danie = Danie("Pierogi", 18.50, "danie główne")
print(danie)   # Danie('Pierogi', 18.5, 'danie główne')  ← używa __repr__
```

---

## 5. `__repr__` w kolekcjach

```python
d1 = Danie("Pierogi", 18.50, "danie główne")
d2 = Danie("Żurek", 14.00, "zupa")
lista = [d1, d2]
print(lista)
# [Danie('Pierogi', 18.5, 'danie główne'), Danie('Żurek', 14.0, 'zupa')]
# ↑ Python używa __repr__ dla elementów kolekcji
```

---

## Ćwiczenie: `day1_lekcja4.py`

### Zadania

1. Weź klasy `Danie` i `Klient` z poprzednich lekcji (możesz je przepisać)
2. Dodaj `__repr__` do `Danie`:
   - format: `Danie('nazwa', cena, 'kategoria')`
3. Dodaj `__str__` do `Danie`:
   - format: `[KATEGORIA] nazwa – cena zł` (kategoria wielimi literami)
   - przykład: `[DANIE GŁÓWNE] Pierogi ruskie – 18.50 zł`
4. Dodaj `__repr__` do `Klient`:
   - format: `Klient('imie', 'nazwisko', wiek)`
5. Dodaj `__str__` do `Klient`:
   - format: `Klient: imie nazwisko (wiek lat)`
6. Stwórz listę 3 dań i wypisz ją przez `print()` – zobaczysz `__repr__` każdego
7. Wypisz każde danie przez `print(danie)` – zobaczysz `__str__`
8. Sprawdź `repr(danie)` i `str(danie)` – wypisz oba

### Oczekiwany output (przykład)
```
--- repr vs str ---
repr: Danie('Pierogi ruskie', 18.5, 'danie główne')
str:  [DANIE GŁÓWNE] Pierogi ruskie – 18.50 zł

--- lista dań (używa __repr__) ---
[Danie('Pierogi ruskie', 18.5, 'danie główne'), Danie('Żurek', 14.0, 'zupa'), Danie('Lody', 9.0, 'deser')]

--- print każdego dania (używa __str__) ---
[DANIE GŁÓWNE] Pierogi ruskie – 18.50 zł
[ZUPA] Żurek – 14.00 zł
[DESER] Lody – 9.00 zł
```

---

## Wskazówki
- `{self.nazwa!r}` doda cudzysłowy: `'Pierogi ruskie'` – przydatne w `__repr__`
- `{self.cena:.2f}` formatuje float do 2 miejsc po przecinku: `18.50`
- `self.kategoria.upper()` zamienia na wielkie litery
- Zacznij od `__repr__` – to ważniejsze z dwóch

## Podsumowanie Dnia 1
Gratulacje! Umiesz już:
- Definiować klasy z `__init__`
- Odróżniać atrybuty klasowe od instancji
- Dawać obiektom czytelną reprezentację

**Dzień 2** przyniesie metody: jak klasy mogą "umieć coś robić" i integrować się z Pythonem.
