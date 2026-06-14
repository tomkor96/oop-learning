# Lekcja 2.2: Alternatywne konstruktory

**Czas**: ~15 min teorii + ~20 min ćwiczenie | **Plik ćwiczenia**: `day2_lekcja2.py`

---

## Cele lekcji
- Tworzyć alternatywne konstruktory za pomocą `@classmethod`
- Rozumieć wzorzec Named Constructor
- Tworzyć obiekty z różnych formatów danych (słownik, string)

---

## 1. Problem – jeden `__init__` nie wystarczy

Dane mogą przychodzić z różnych źródeł:

```python
# z bazy danych jako słownik
{"nazwa": "Pierogi", "cena": 18.50, "kategoria": "danie główne"}

# z pliku CSV jako string
"Pierogi ruskie,18.50,danie główne"

# z API jako JSON
# ...
```

Python pozwala tylko na jeden `__init__`. Jak obsłużyć wiele formatów?

---

## 2. Alternatywny konstruktor z `@classmethod`

```python
class Danie:
    def __init__(self, nazwa, cena, kategoria):
        self.nazwa = nazwa
        self.cena = cena
        self.kategoria = kategoria

    @classmethod
    def from_dict(cls, dane: dict):
        return cls(
            dane["nazwa"],
            dane["cena"],
            dane["kategoria"]
        )

    @classmethod
    def from_string(cls, tekst: str):
        # format: "nazwa,cena,kategoria"
        nazwa, cena, kategoria = tekst.split(",")
        return cls(nazwa, float(cena), kategoria)
```

Użycie:
```python
# Normalny konstruktor
d1 = Danie("Pierogi", 18.50, "danie główne")

# Z słownika
slownik = {"nazwa": "Żurek", "cena": 14.00, "kategoria": "zupa"}
d2 = Danie.from_dict(slownik)

# Z stringa
d3 = Danie.from_string("Lody waniliowe,9.00,deser")

print(d1.nazwa)  # Pierogi
print(d2.cena)   # 14.0
print(d3.kategoria)  # deser
```

---

## 3. Dlaczego `cls(...)` a nie `Danie(...)`?

```python
@classmethod
def from_dict(cls, dane):
    return cls(dane["nazwa"], dane["cena"], dane["kategoria"])
    # NIE: return Danie(...)
```

Używamy `cls` zamiast nazwy klasy, bo jeśli ktoś **dziedziczy** po `Danie`, `cls` automatycznie stworzy obiekt tej podklasy. To ważne przy dziedziczeniu (lekcja 3.1).

---

## 4. Standardowe przykłady z Pythona

Python sam używa tego wzorca:

```python
# datetime.date ma alternatywne konstruktory:
from datetime import date

d1 = date(2024, 1, 15)          # normalny
d2 = date.today()                # @classmethod
d3 = date.fromtimestamp(1705276800)  # @classmethod
d4 = date.fromisoformat("2024-01-15")  # @classmethod
```

---

## 5. Walidacja w konstruktorze

Możesz walidować dane w `__init__` lub w alternatywnym konstruktorze:

```python
class Danie:
    def __init__(self, nazwa, cena, kategoria):
        if cena <= 0:
            raise ValueError(f"Cena musi być dodatnia, podano: {cena}")
        self.nazwa = nazwa
        self.cena = cena
        self.kategoria = kategoria

    @classmethod
    def from_string(cls, tekst):
        czesci = tekst.split(",")
        if len(czesci) != 3:
            raise ValueError(f"Oczekiwano 3 pól, podano: {len(czesci)}")
        nazwa, cena, kategoria = czesci
        return cls(nazwa.strip(), float(cena.strip()), kategoria.strip())
```

---

## Ćwiczenie: `day2_lekcja2.py`

### Zadania

1. Napisz klasę `Danie` z `__init__(self, nazwa, cena, kategoria)` i `__repr__`
2. Dodaj `@classmethod from_dict(cls, dane)` – tworzy `Danie` ze słownika z kluczami `"nazwa"`, `"cena"`, `"kategoria"`
3. Dodaj `@classmethod from_string(cls, tekst)` – tworzy `Danie` z stringa `"nazwa,cena,kategoria"`
4. Dodaj `@classmethod darmowe(cls, nazwa, kategoria)` – tworzy `Danie` z ceną `0.0` (np. do testów, próbki)
5. Stwórz danie normalnym konstruktorem
6. Stwórz danie przez `from_dict` z gotowego słownika
7. Stwórz danie przez `from_string` z stringa `"Barszcz czerwony,12.50,zupa"`
8. Stwórz danie próbne przez `darmowe`
9. Wypisz wszystkie 4 dania przez `print()` – dodaj `__repr__` żeby wyglądały czytelnie
10. **Bonus**: dodaj obsługę błędów w `from_string` (try/except) gdy format jest nieprawidłowy

### Oczekiwany output (przykład)
```
Danie('Pierogi ruskie', 18.5, 'danie główne')
Danie('Żurek', 14.0, 'zupa')
Danie('Barszcz czerwony', 12.5, 'zupa')
Danie('Próbka deseru', 0.0, 'deser')
```

---

## Wskazówki
- Nazwa alternatywnych konstruktorów zaczyna się od `from_` (konwencja Pythona)
- Zawsze używaj `cls(...)` zamiast `NazwaKlasy(...)` w klasowych metodach
- `str.split(",")` zwraca listę stringów – pamiętaj o `float()` dla ceny
- `str.strip()` usuwa spacje z początku i końca – przydatne przy parsowaniu

## Co dalej?
Lekcja 2.3: dunder methods do porównywania i operacji – jak sprawić żeby `danie1 < danie2` i `danie1 + danie2` działały naturalnie.
