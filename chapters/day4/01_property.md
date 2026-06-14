# Lekcja 4.1: `@property`

**Czas**: ~25 min teorii + ~30 min ćwiczenie | **Plik ćwiczenia**: `day4_lekcja1.py`

---

## Cele lekcji
- Chronić atrybuty przed nieprawidłowymi wartościami
- Używać `@property` dla read-only atrybutów i computed values
- Dodawać walidację w setterze bez zmiany publicznego API

---

## 1. Problem – brak ochrony atrybutów

```python
class Danie:
    def __init__(self, nazwa, cena):
        self.nazwa = nazwa
        self.cena = cena

danie = Danie("Pierogi", 18.50)
danie.cena = -5       # ❌ ujemna cena – nikt tego nie sprawdza!
danie.cena = "dużo"   # ❌ string zamiast liczby – też przejdzie!
```

Jak zapobiec nieprawidłowym wartościom bez zmiany `danie.cena = X` na `danie.set_cena(X)`?

---

## 2. `@property` – getter

`@property` pozwala wywołać metodę jak atrybut:

```python
class Danie:
    def __init__(self, nazwa, cena):
        self.nazwa = nazwa
        self._cena = cena   # prywatny atrybut (konwencja: _)

    @property
    def cena(self):           # getter – wywoływany przez danie.cena
        return self._cena


danie = Danie("Pierogi", 18.50)
print(danie.cena)    # 18.5  ← wywołuje metodę, wygląda jak atrybut
danie.cena = 20      # AttributeError: can't set attribute  ← read-only!
```

---

## 3. `@property.setter` – setter z walidacją

```python
class Danie:
    def __init__(self, nazwa, cena):
        self.nazwa = nazwa
        self._cena = None      # inicjalizuj przed setterem
        self.cena = cena       # używa settera – walidacja od razu!

    @property
    def cena(self):
        return self._cena

    @cena.setter
    def cena(self, wartosc):
        if not isinstance(wartosc, (int, float)):
            raise TypeError(f"Cena musi być liczbą, podano: {type(wartosc)}")
        if wartosc < 0:
            raise ValueError(f"Cena nie może być ujemna, podano: {wartosc}")
        self._cena = wartosc


danie = Danie("Pierogi", 18.50)
danie.cena = 20.00    # OK
danie.cena = -5       # ValueError: Cena nie może być ujemna
danie.cena = "dużo"   # TypeError: Cena musi być liczbą
```

**Kluczowe**: w `__init__` używamy `self.cena = cena` (setter) – walidacja działa od razu przy tworzeniu obiektu.

---

## 4. Computed property – wartość obliczana

`@property` może obliczać wartość na żądanie:

```python
class Danie:
    VAT = 0.08

    def __init__(self, nazwa, cena_netto):
        self.nazwa = nazwa
        self.cena_netto = cena_netto

    @property
    def cena_brutto(self):          # computed – obliczana, nie przechowywana
        return self.cena_netto * (1 + self.VAT)

    @property
    def vat_kwota(self):
        return self.cena_netto * self.VAT


danie = Danie("Pierogi", 17.13)
print(danie.cena_brutto)   # 18.5004  ← obliczone
print(danie.vat_kwota)     # 1.3704

# Zmieniamy cenę netto – brutto aktualizuje się automatycznie:
danie.cena_netto = 20.00
print(danie.cena_brutto)   # 21.6
```

---

## 5. `@property` dla kategorii z walidacją

```python
class Danie:
    KATEGORIE = {"zupa", "danie główne", "deser", "napój", "inne"}

    def __init__(self, nazwa, cena, kategoria):
        self.nazwa = nazwa
        self._cena = None
        self._kategoria = None
        self.cena = cena
        self.kategoria = kategoria

    @property
    def cena(self):
        return self._cena

    @cena.setter
    def cena(self, wartosc):
        if not isinstance(wartosc, (int, float)) or wartosc < 0:
            raise ValueError(f"Nieprawidłowa cena: {wartosc}")
        self._cena = float(wartosc)

    @property
    def kategoria(self):
        return self._kategoria

    @kategoria.setter
    def kategoria(self, wartosc):
        if wartosc not in self.KATEGORIE:
            raise ValueError(f"Nieznana kategoria: {wartosc!r}. Dozwolone: {self.KATEGORIE}")
        self._kategoria = wartosc
```

---

## Ćwiczenie: `day4_lekcja1.py`

### Zadania

1. Napisz klasę `Danie` z `@property` i setterami dla:
   - `cena` – musi być liczbą nieujemną (float)
   - `kategoria` – musi być jedną z: `"zupa"`, `"danie główne"`, `"deser"`, `"napój"`, `"inne"`
   - `nazwa` – musi być niepustym stringiem
2. Dodaj computed property `cena_z_vat` (VAT = 8%, atrybut klasowy)
3. Dodaj `__repr__` i `__str__`
4. Sprawdź że walidacja działa – stwórz danie z poprawnymi danymi
5. Spróbuj ustawić ujemną cenę (użyj `try/except ValueError` i wypisz błąd)
6. Spróbuj ustawić złą kategorię (użyj `try/except`)
7. Spróbuj ustawić pusty string jako nazwę (użyj `try/except`)
8. Zmień cenę przez setter po stworzeniu obiektu i sprawdź `cena_z_vat`

### Oczekiwany output (przykład)
```
Pierogi ruskie – 18.50 zł + VAT = 19.98 zł
Błąd ceny: Nieprawidłowa cena: -5
Błąd kategorii: Nieznana kategoria: 'fast food'. Dozwolone: ...
Błąd nazwy: Nazwa nie może być pusta
Po zmianie ceny na 20.00: cena z VAT = 21.60 zł
```

---

## Wskazówki
- `@property` to getter – metoda bez parametrów (poza `self`)
- `@nazwa_property.setter` to setter – przyjmuje `self` i jedną wartość
- W `__init__` używaj `self.cena = cena` (przez setter), nie `self._cena = cena` (z pominięciem)
- Prywatny atrybut `_cena` inicjalizuj na `None` **przed** pierwszym użyciem settera
- `float(wartosc)` konwertuje int na float – wygodne w setterze ceny

## Co dalej?
Lekcja 4.2: `@dataclass` – kiedy klasa ma same dane, dekorator pisze za nas `__init__`, `__repr__`, `__eq__` i więcej.
