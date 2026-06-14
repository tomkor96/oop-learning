# Lekcja 2.4: Protokół sekwencji

**Czas**: ~20 min teorii + ~25 min ćwiczenie | **Plik ćwiczenia**: `day2_lekcja4.py`

---

## Cele lekcji
- Implementować `__len__`, `__getitem__`, `__iter__`, `__contains__`
- Sprawić żeby własna klasa zachowywała się jak lista
- Rozumieć czym jest protokół w Pythonie

---

## 1. Czym jest protokół?

W Pythonie **protokół** to zestaw metod, które obiekt musi implementować żeby zachowywać się jak określony typ. Python nie wymaga dziedziczenia – wystarczy że klasa ma odpowiednie metody.

Protokół sekwencji wymaga: `__len__` i `__getitem__`.  
Gdy je masz, automatycznie działają: pętla `for`, `in`, `reversed()`, `sorted()`, i więcej.

---

## 2. `__len__` – długość kolekcji

```python
class Menu:
    def __init__(self, nazwa):
        self.nazwa = nazwa
        self._dania = []

    def dodaj(self, danie):
        self._dania.append(danie)

    def __len__(self):
        return len(self._dania)


menu = Menu("Menu śniadaniowe")
menu.dodaj(Danie("Jajecznica", 12.00, "inne"))
menu.dodaj(Danie("Owsianka", 9.50, "inne"))

print(len(menu))       # 2
print(bool(menu))      # True  ← Python używa __len__ dla bool()
```

---

## 3. `__getitem__` – indeksowanie i pętle

```python
    def __getitem__(self, index):
        return self._dania[index]


menu = Menu("Obiadowe")
# ... dodaj dania ...

print(menu[0])          # pierwsze danie
print(menu[-1])         # ostatnie danie
print(menu[1:3])        # slice – zwraca listę

for danie in menu:      # pętla for działa dzięki __getitem__!
    print(danie)
```

Gdy klasa ma `__getitem__`, Python automatycznie umożliwia iterację przez nią.

---

## 4. `__iter__` – jawna iteracja

`__iter__` jest bardziej eleganckim sposobem na iterację niż poleganie na `__getitem__`:

```python
    def __iter__(self):
        return iter(self._dania)   # delegujemy do wbudowanej listy


for danie in menu:
    print(danie)

# Działa też:
posortowane = sorted(menu)     # wymaga __lt__ w Danie (lekcja 2.3)
lista = list(menu)
```

**Zasada**: implementuj `__iter__` gdy klasa jest iterowalna (przeglądalny zbiór).

---

## 5. `__contains__` – operator `in`

```python
    def __contains__(self, danie):
        return danie in self._dania   # delegujemy


d1 = Danie("Pierogi", 18.50, "danie główne")
menu.dodaj(d1)

print(d1 in menu)                    # True
print(Danie("Żurek", 14.0, "zupa") in menu)  # False (wymaga __eq__ w Danie)
```

Bez `__contains__` Python i tak działa (iteruje przez `__iter__`), ale własna implementacja może być wydajniejsza.

---

## 6. Pełna klasa `Menu`

```python
class Menu:
    def __init__(self, nazwa):
        self.nazwa = nazwa
        self._dania = []

    def dodaj(self, danie):
        self._dania.append(danie)

    def usun(self, danie):
        self._dania.remove(danie)

    def __len__(self):
        return len(self._dania)

    def __getitem__(self, index):
        return self._dania[index]

    def __iter__(self):
        return iter(self._dania)

    def __contains__(self, danie):
        return danie in self._dania

    def __repr__(self):
        return f"Menu({self.nazwa!r}, {len(self)} dań)"
```

---

## Ćwiczenie: `day2_lekcja4.py`

### Zadania

1. Napisz klasę `Danie` z `__init__`, `__repr__`, `__str__`, `__eq__`, `__lt__`, `__hash__` (z poprzednich lekcji)
2. Napisz klasę `Menu` z:
   - `__init__(self, nazwa)` – nazwa menu, pusta lista `_dania`
   - metodą `dodaj(self, danie)`
   - metodą `usun(self, danie)`
   - `__len__` → liczba dań
   - `__getitem__` → dostęp przez indeks i slice
   - `__iter__` → iteracja
   - `__contains__` → operator `in`
   - `__repr__` → `Menu('nazwa', N dań)`
3. Stwórz `Menu` i dodaj 4 dania
4. Sprawdź i wypisz `len(menu)`
5. Wypisz pierwsze i ostatnie danie przez indeks
6. Wypisz slice `menu[1:3]`
7. Przejdź przez menu pętlą `for` i wypisz każde danie
8. Sprawdź czy konkretne danie jest `in menu` (dodane i nie dodane)
9. Wypisz menu posortowane przez `sorted(menu)` (korzysta z `__lt__` w `Danie`)
10. Usuń jedno danie i sprawdź `len(menu)` ponownie

### Oczekiwany output (przykład)
```
Długość menu: 4
Pierwsze: [DANIE GŁÓWNE] Pierogi ruskie – 18.50 zł
Ostatnie: [NAPÓJ] Woda mineralna – 4.50 zł
Slice [1:3]: [[ZUPA] Żurek – 14.00 zł, [DESER] Lody – 9.00 zł]
--- Wszystkie dania ---
[DANIE GŁÓWNE] Pierogi ruskie – 18.50 zł
[ZUPA] Żurek – 14.00 zł
[DESER] Lody – 9.00 zł
[NAPÓJ] Woda mineralna – 4.50 zł
Pierogi w menu: True
Stek w menu: False
--- Posortowane ---
Woda mineralna (4.50 zł)
Lody (9.00 zł)
Żurek (14.00 zł)
Pierogi ruskie (18.50 zł)
Po usunięciu: 3
```

---

## Wskazówki
- `_dania` (z podkreśleniem) to konwencja "prywatny atrybut" – nie rób `menu._dania` z zewnątrz
- `iter(self._dania)` deleguje do iteratora listy – to najprostszy sposób
- Slice (`menu[1:3]`) działa automatycznie gdy `__getitem__` przyjmuje `index` – Python przekazuje obiekt `slice`

## Podsumowanie Dnia 2
Teraz Twoje obiekty:
- Mają różne rodzaje metod (instancji, klasowe, statyczne)
- Mogą być tworzone z różnych formatów danych
- Porównują się i sortują jak wbudowane typy
- Zachowują się jak kolekcje

**Dzień 3**: dziedziczenie i kompozycja – budujemy hierarchię klas restauracji.
