# Lekcja 3.3: Abstrakcyjne Klasy Bazowe (ABC)

**Czas**: ~25 min teorii + ~30 min ćwiczenie | **Plik ćwiczenia**: `day3_lekcja3.py`

---

## Cele lekcji
- Rozumieć czym jest abstrakcyjna klasa bazowa
- Używać `ABC` i `@abstractmethod`
- Wymuszać na podklasach implementację konkretnych metod

---

## 1. Problem – "zapomniałem" zaimplementować metodę

```python
class MetodaPlatnosci:
    def przetworz(self, kwota):
        pass   # nic nie robi... ktoś mógł zapomnieć!


class Gotowka(MetodaPlatnosci):
    def przetworz(self, kwota):
        print(f"Płatność gotówką: {kwota:.2f} zł")


class Karta(MetodaPlatnosci):
    pass   # ZAPOMNIAŁEM zaimplementować przetworz()!


karta = Karta()
karta.przetworz(50.00)  # nic się nie dzieje – bug odkryty dopiero w runtime!
```

ABC pozwala wykryć ten błąd już **przy tworzeniu obiektu**.

---

## 2. Abstrakcyjna Klasa Bazowa

```python
from abc import ABC, abstractmethod


class MetodaPlatnosci(ABC):          # dziedziczy po ABC
    
    @abstractmethod
    def przetworz(self, kwota):      # metoda abstrakcyjna – MUSI być zaimplementowana
        pass

    @abstractmethod
    def nazwa(self):                 # właściwość abstrakcyjna też możliwa
        pass
```

Teraz:
```python
# Próba stworzenia instancji klasy abstrakcyjnej:
m = MetodaPlatnosci()
# TypeError: Can't instantiate abstract class MetodaPlatnosci
# with abstract methods nazwa, przetworz

# Podklasa bez implementacji:
class Karta(MetodaPlatnosci):
    pass

k = Karta()
# TypeError: Can't instantiate abstract class Karta
# with abstract methods nazwa, przetworz  ← błąd już przy tworzeniu!
```

---

## 3. Implementacja podklas

```python
class Gotowka(MetodaPlatnosci):
    def przetworz(self, kwota):
        print(f"Przyjęto gotówkę: {kwota:.2f} zł")
        return True

    def nazwa(self):
        return "Gotówka"


class Karta(MetodaPlatnosci):
    def __init__(self, nr_karty):
        self.nr_karty = nr_karty

    def przetworz(self, kwota):
        print(f"Obciążono kartę ***{self.nr_karty[-4:]}: {kwota:.2f} zł")
        return True

    def nazwa(self):
        return f"Karta ({self.nr_karty[-4:]})"


class Przelew(MetodaPlatnosci):
    def przetworz(self, kwota):
        print(f"Inicjuję przelew: {kwota:.2f} zł")
        return True

    def nazwa(self):
        return "Przelew bankowy"
```

Teraz działają:
```python
g = Gotowka()
k = Karta("1234567890123456")

for platnosc in [g, k]:
    print(f"Metoda: {platnosc.nazwa()}")
    platnosc.przetworz(85.50)
```

---

## 4. Polimorfizm – jeden interfejs, różne zachowania

ABC umożliwia polimorfizm – każda płatność ma `przetworz()`, ale działają inaczej:

```python
def zaplac(kwota, metoda: MetodaPlatnosci):
    print(f"Realizuję płatność {kwota:.2f} zł przez: {metoda.nazwa()}")
    sukces = metoda.przetworz(kwota)
    if sukces:
        print("✅ Płatność zakończona sukcesem")


zaplac(85.50, Gotowka())
zaplac(85.50, Karta("1234567890123456"))
```

Funkcja `zaplac` nie wie jaka jest konkretna metoda płatności – wie tylko że ma `przetworz()` i `nazwa()`. To jest siła ABC.

---

## 5. Metody nieabstrakcyjne w ABC

ABC może mieć też zwykłe metody (z implementacją):

```python
class MetodaPlatnosci(ABC):

    @abstractmethod
    def przetworz(self, kwota):
        pass

    @abstractmethod
    def nazwa(self):
        pass

    def potwierdzenie(self, kwota):    # zwykła metoda – MOŻE mieć implementację
        return f"Płatność {self.nazwa()}: {kwota:.2f} zł – zatwierdzona"
```

Wszystkie podklasy dziedziczą `potwierdzenie()`, ale muszą zaimplementować `przetworz()` i `nazwa()`.

---

## 6. `isinstance` z ABC

```python
g = Gotowka()
print(isinstance(g, MetodaPlatnosci))  # True
print(isinstance(g, ABC))              # True
```

---

## Ćwiczenie: `day3_lekcja3.py`

### Zadania

1. Zaimportuj `ABC` i `abstractmethod`
2. Stwórz abstrakcyjną klasę `MetodaPlatnosci(ABC)` z metodami abstrakcyjnymi:
   - `przetworz(self, kwota) -> bool`
   - `nazwa(self) -> str`
   - oraz zwykłą metodą `potwierdzenie(self, kwota)` zwracającą sformatowany string
3. Stwórz 3 konkretne klasy:
   - `Gotowka(MetodaPlatnosci)` – przetworz wypisuje "Przyjęto gotówkę: X zł"
   - `Karta(MetodaPlatnosci)` – `__init__` przyjmuje `nr_karty`, przetworz wypisuje "Obciążono kartę ***XXXX"
   - `Bon(MetodaPlatnosci)` – `__init__` przyjmuje `kod` i `wartosc`, przetworz sprawdza czy `kwota <= self.wartosc`
4. Napisz funkcję `zaplac(kwota, metoda)` która wywołuje `przetworz` i wypisuje `potwierdzenie`
5. Sprawdź że próba stworzenia `MetodaPlatnosci()` rzuca `TypeError` (użyj `try/except`)
6. Stwórz instancje wszystkich 3 metod i wywołaj `zaplac` z każdą
7. Sprawdź `isinstance` dla każdej instancji

### Oczekiwany output (przykład)
```
Próba stworzenia MetodaPlatnosci(): TypeError – OK, zgodnie z oczekiwaniami
---
Realizuję płatność przez: Gotówka
Przyjęto gotówkę: 85.50 zł
Płatność Gotówka: 85.50 zł – zatwierdzona
---
Realizuję płatność przez: Karta (3456)
Obciążono kartę ***3456: 85.50 zł
Płatność Karta (3456): 85.50 zł – zatwierdzona
---
isinstance(gotowka, MetodaPlatnosci): True
isinstance(karta, MetodaPlatnosci): True
isinstance(bon, MetodaPlatnosci): True
```

---

## Wskazówki
- `from abc import ABC, abstractmethod` – importuj na początku pliku
- `@abstractmethod` piszemy **tuż przed** `def`
- Podklasa musi zaimplementować **WSZYSTKIE** metody abstrakcyjne
- Klasa abstrakcyjna nie musi mieć tylko metod abstrakcyjnych – może mieć też zwykłe

## Podsumowanie Dnia 3
Potrafisz już:
- Modelować relacje is-a (dziedziczenie) i has-a (kompozycja)
- Wymuszać interfejsy przez ABC
- Budować złożone struktury klas

**Dzień 4**: `@property`, `@dataclass` i zasady SOLID – finalna wersja restauracji.
