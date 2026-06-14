# Lekcja 4.2: `@dataclass`

**Czas**: ~20 min teorii + ~25 min ćwiczenie | **Plik ćwiczenia**: `day4_lekcja2.py`

---

## Cele lekcji
- Używać `@dataclass` do eliminacji boilerplate
- Znać parametry `@dataclass`: `frozen`, `order`, `eq`
- Używać `field()` dla wartości domyślnych
- Wiedzieć kiedy `@dataclass` zastępuje ręczną klasę

---

## 1. Problem – powtarzalny kod (boilerplate)

```python
class Zamowienie:
    def __init__(self, numer, klient, dania, kwota):
        self.numer = numer
        self.klient = klient
        self.dania = dania
        self.kwota = kwota

    def __repr__(self):
        return f"Zamowienie({self.numer!r}, {self.klient!r}, ...)"

    def __eq__(self, other):
        if not isinstance(other, Zamowienie):
            return NotImplemented
        return self.numer == other.numer
```

To jest dużo kodu dla klasy, która głównie przechowuje dane. `@dataclass` to generuje automatycznie.

---

## 2. Podstawowy `@dataclass`

```python
from dataclasses import dataclass


@dataclass
class Zamowienie:
    numer: int
    klient: str
    kwota: float


z = Zamowienie(1, "Anna Kowalska", 85.50)
print(z)          # Zamowienie(numer=1, klient='Anna Kowalska', kwota=85.5)
print(z.numer)    # 1

z2 = Zamowienie(1, "Anna Kowalska", 85.50)
print(z == z2)    # True  ← __eq__ wygenerowane automatycznie!
```

`@dataclass` automatycznie generuje: `__init__`, `__repr__`, `__eq__`.

---

## 3. Wartości domyślne

```python
from dataclasses import dataclass, field


@dataclass
class Zamowienie:
    numer: int
    klient: str
    kwota: float = 0.0                          # prosta wartość domyślna
    status: str = "nowe"
    dania: list = field(default_factory=list)   # lista: ZAWSZE używaj field()!
    notatka: str = field(default="", repr=False)  # repr=False: ukryj w repr


z = Zamowienie(1, "Anna")
print(z)
# Zamowienie(numer=1, klient='Anna', kwota=0.0, status='nowe', dania=[])

z.dania.append("Pierogi")
z2 = Zamowienie(2, "Marek")
print(z2.dania)  # []  ← niezależna lista, nie współdzielona!
```

**Ważne**: dla mutowalnych wartości domyślnych (lista, słownik, zbiór) ZAWSZE używaj `field(default_factory=...)`. Nigdy `dania: list = []`.

---

## 4. `frozen=True` – niemutowalne obiekty

```python
@dataclass(frozen=True)
class PozycjaMenu:
    nazwa: str
    cena: float
    kategoria: str


p = PozycjaMenu("Pierogi", 18.50, "danie główne")
print(p.cena)      # 18.5
p.cena = 20        # FrozenInstanceError: cannot assign to field 'cena'
```

Frozen dataclass:
- Nie można zmieniać atrybutów po stworzeniu
- Automatycznie haszowalna (można używać w `set` i jako klucz `dict`)
- Dobra dla danych konfiguracyjnych i stałych wartości

---

## 5. `order=True` – sortowanie

```python
@dataclass(order=True)
class PozycjaMenu:
    cena: float           # sortowanie po pierwszym polu
    nazwa: str
    kategoria: str


p1 = PozycjaMenu(18.50, "Pierogi", "danie główne")
p2 = PozycjaMenu(9.00, "Lody", "deser")
p3 = PozycjaMenu(14.00, "Żurek", "zupa")

posortowane = sorted([p1, p2, p3])
for p in posortowane:
    print(p.nazwa, p.cena)
# Lody 9.0
# Żurek 14.0
# Pierogi 18.5
```

---

## 6. Kiedy `@dataclass`, kiedy ręczna klasa?

| Użyj `@dataclass` gdy... | Użyj ręcznej klasy gdy... |
|--------------------------|--------------------------|
| Głównie przechowujesz dane | Potrzebujesz `@property` z logiką |
| Chcesz `__init__`/`__repr__`/`__eq__` za darmo | Masz złożoną logikę w metodach |
| Dane są niezmienne (`frozen=True`) | Potrzebujesz alternatywnych konstruktorów z logiką |
| Prosty transfer danych (DTO) | Klasa ma skomplikowane zachowanie |

---

## Ćwiczenie: `day4_lekcja2.py`

### Zadania

1. Napisz `@dataclass` `Adres` z polami: `ulica: str`, `miasto: str`, `kod_pocztowy: str`
2. Napisz `@dataclass` `Klient` z polami:
   - `imie: str`, `nazwisko: str`
   - `wiek: int`
   - `adres: Adres`
   - `historia_zamowien: list = field(default_factory=list)`
3. Napisz `@dataclass(frozen=True)` `PozycjaZamowienia` z polami: `nazwa: str`, `cena: float`, `ilosc: int = 1`
4. Napisz `@dataclass(order=True)` `Zamowienie` z polami:
   - `kwota: float` (pierwsze pole – po nim sortowanie)
   - `numer: int`
   - `klient_imie: str`
   - `pozycje: list = field(default_factory=list, compare=False)`
   - `status: str = field(default="nowe", compare=False)`
5. Stwórz 2 klientów z adresami
6. Stwórz 3 zamówienia z pozycjami
7. Sprawdź `__repr__` i `__eq__` (2 zamówienia z tym samym numerem/kwotą)
8. Posortuj zamówienia przez `sorted()` i wypisz
9. Spróbuj zmienić atrybut `PozycjaZamowienia` (powinien być `FrozenInstanceError`)

### Oczekiwany output (przykład)
```
Klient: Klient(imie='Anna', nazwisko='Kowalska', wiek=32, adres=Adres(...), historia_zamowien=[])
Zamowienie: Zamowienie(kwota=85.5, numer=1, klient_imie='Anna Kowalska', ...)
z1 == z2: False
Posortowane zamówienia (po kwocie):
  Zamowienie 3: 32.00 zł
  Zamowienie 1: 85.50 zł
  Zamowienie 2: 120.00 zł
FrozenInstanceError: OK, zgodnie z oczekiwaniami
```

---

## Wskazówki
- Annotacje typów (`nazwa: str`) są wymagane przez `@dataclass` – bez nich pole nie jest rozpoznane
- Pola z wartościami domyślnymi muszą być po polach bez wartości domyślnych
- `field(default_factory=list)` dla list, `field(default_factory=dict)` dla słowników
- `field(compare=False)` wyklucza pole z `__eq__` i `__lt__`
- `field(repr=False)` wyklucza pole z `__repr__`

## Co dalej?
Lekcja 4.3: Zasady SOLID – jak projektować klasy żeby kod był łatwy do rozszerzania i testowania.
