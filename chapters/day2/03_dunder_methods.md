# Lekcja 2.3: Dunder methods – porównywanie i operacje

**Czas**: ~20 min teorii + ~25 min ćwiczenie | **Plik ćwiczenia**: `day2_lekcja3.py`

---

## Cele lekcji
- Implementować `__eq__`, `__lt__`, `__hash__` do porównywania obiektów
- Implementować `__add__` do operacji arytmetycznych
- Rozumieć dlaczego `__hash__` i `__eq__` idą razem

---

## 1. Czym są dunder methods?

Dunder (double underscore) methods to specjalne metody z podwójnym podkreśleniem. Python wywołuje je automatycznie gdy używasz operatorów lub wbudowanych funkcji.

```
danie1 == danie2    →   danie1.__eq__(danie2)
danie1 < danie2     →   danie1.__lt__(danie2)
danie1 + danie2     →   danie1.__add__(danie2)
len(menu)           →   menu.__len__()
```

---

## 2. `__eq__` – porównywanie równości

Domyślnie `==` sprawdza czy to **ten sam obiekt** (identity). Rzadko o to chodzi:

```python
d1 = Danie("Pierogi", 18.50)
d2 = Danie("Pierogi", 18.50)
print(d1 == d2)  # False (!)  ← domyślne zachowanie, porównuje id()
```

Implementujemy `__eq__` żeby porównywać **wartości**:

```python
class Danie:
    def __init__(self, nazwa, cena, kategoria):
        self.nazwa = nazwa
        self.cena = cena
        self.kategoria = kategoria

    def __eq__(self, other):
        if not isinstance(other, Danie):
            return NotImplemented
        return self.nazwa == other.nazwa and self.cena == other.cena

d1 = Danie("Pierogi", 18.50, "danie główne")
d2 = Danie("Pierogi", 18.50, "zupa")   # inna kategoria
d3 = Danie("Żurek", 14.00, "zupa")

print(d1 == d2)  # True (nazwa i cena takie same)
print(d1 == d3)  # False
```

**Ważne**: zawsze sprawdzaj typ przez `isinstance`. Zwracaj `NotImplemented` (nie `False`) gdy typ jest nieznany – pozwala Pythonowi spróbować odwrotnego porównania.

---

## 3. `__lt__` – porównywanie kolejności

```python
    def __lt__(self, other):
        if not isinstance(other, Danie):
            return NotImplemented
        return self.cena < other.cena   # sortujemy po cenie


d1 = Danie("Pierogi", 18.50, "danie główne")
d2 = Danie("Żurek", 14.00, "zupa")
d3 = Danie("Lody", 9.00, "deser")

print(d1 < d2)   # False
print(d2 < d1)   # True

lista = [d1, d2, d3]
print(sorted(lista))  # posortowane po cenie – od najtańszego
```

Wskazówka: `from functools import total_ordering` – jeśli zdefiniujesz `__eq__` i jeden z (`__lt__`, `__le__`, `__gt__`, `__ge__`), dekorator automatycznie wygeneruje pozostałe.

---

## 4. `__hash__` – używanie w zbiorach i słownikach

**Zasada Pythona**: jeśli definiujesz `__eq__`, Python automatycznie ustawia `__hash__ = None` (obiekt staje się niehaszowany). Musisz wtedy ręcznie zdefiniować `__hash__` jeśli chcesz używać obiektów w `set` lub jako klucze `dict`.

```python
    def __hash__(self):
        return hash(self.nazwa)   # hash na podstawie nazwy


dania = {d1, d2, d3}   # set wymaga __hash__
print(len(dania))       # 3
```

---

## 5. `__add__` – dodawanie

```python
    def __add__(self, other):
        if isinstance(other, Danie):
            return self.cena + other.cena   # suma cen
        if isinstance(other, (int, float)):
            return Danie(self.nazwa, self.cena + other, self.kategoria)
        return NotImplemented


d1 = Danie("Pierogi", 18.50, "danie główne")
d2 = Danie("Żurek", 14.00, "zupa")

print(d1 + d2)          # 32.5 (suma cen)
droższe = d1 + 5        # nowe Danie z ceną 23.50
print(droższe.cena)     # 23.5
```

---

## Ćwiczenie: `day2_lekcja3.py`

### Zadania

1. Napisz klasę `Danie` z `__init__`, `__repr__`, `__str__`
2. Dodaj `__eq__` – dwa dania są równe gdy mają tę samą `nazwę` i `cenę`
3. Dodaj `__lt__` – porównuje po `cenie` (tańsze < droższe)
4. Dodaj `__hash__` – na podstawie `self.nazwa`
5. Dodaj `__add__`:
   - `Danie + Danie` → zwraca sumę cen (float)
   - `Danie + liczba` → zwraca **nowe** `Danie` z ceną zwiększoną o `liczba`
6. Utwórz 4 dania z różnymi cenami
7. Porównaj 2 pary dań przez `==` i przez `<`
8. Posortuj listę 4 dań przez `sorted()` i wypisz
9. Dodaj wszystkie 4 dania do `set()` i sprawdź rozmiar
10. Dodaj dwa dania `+` i wypisz wynik; dodaj stałą `+ 5` do jednego dania

### Oczekiwany output (przykład)
```
d1 == d2: False
d1 == d1_kopia: True
d2 < d1: True
Posortowane: Lody (9.0), Żurek (14.0), Pierogi (18.5), Stek (45.0)
Unikalnych dań w secie: 4
d1 + d2 (suma cen): 32.5
Pierogi + 5 zł: Danie('Pierogi ruskie', 23.5, 'danie główne')
```

---

## Wskazówki
- `NotImplemented` to wartość (nie wyjątek!) – zwróć ją gdy nie wiesz co porównujesz
- `isinstance(other, Danie)` chroni przed porównaniem z innym typem
- `hash()` na string jest deterministyczne – dobre jako podstawa `__hash__`
- Pamiętaj: jeśli `__eq__` → musisz też zaimplementować `__hash__`

## Co dalej?
Lekcja 2.4: protokół sekwencji – `__len__`, `__iter__`, `__getitem__` – jak sprawić żeby nasza klasa `Menu` zachowywała się jak lista.
