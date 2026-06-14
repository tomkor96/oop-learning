# Lekcja 3.2: Kompozycja

**Czas**: ~20 min teorii + ~25 min ćwiczenie | **Plik ćwiczenia**: `day3_lekcja2.py`

---

## Cele lekcji
- Rozumieć relację has-a i kompozycję
- Wiedzieć kiedy wybrać kompozycję zamiast dziedziczenia
- Budować obiekty złożone z innych obiektów

---

## 1. Relacja has-a

Kompozycja modeluje relację **"ma coś"** (has-a):
- `Restauracja` **ma** `Menu` ✅ → kompozycja
- `Restauracja` **ma** listę `Pracownik` ✅ → kompozycja
- `Zamowienie` **ma** `Klient` ✅ → kompozycja

Porównanie:
```
Dziedziczenie (is-a):  DanieGlowne jest Danie
Kompozycja (has-a):    Restauracja ma Menu
```

---

## 2. Przykład: Restauracja ma Menu

```python
class Menu:
    def __init__(self, nazwa):
        self.nazwa = nazwa
        self._dania = []

    def dodaj(self, danie):
        self._dania.append(danie)

    def __len__(self):
        return len(self._dania)

    def __iter__(self):
        return iter(self._dania)


class Restauracja:
    def __init__(self, nazwa, adres):
        self.nazwa = nazwa
        self.adres = adres
        self.menu = Menu(f"Menu – {nazwa}")    # kompozycja: atrybut = inny obiekt
        self.pracownicy = []                    # kompozycja kolekcyjna

    def zatrudnij(self, pracownik):
        self.pracownicy.append(pracownik)

    def dodaj_do_menu(self, danie):
        self.menu.dodaj(danie)

    def __repr__(self):
        return f"Restauracja({self.nazwa!r}, dań: {len(self.menu)})"
```

```python
r = Restauracja("Pod Lipą", "ul. Kwiatowa 5")
r.dodaj_do_menu(Danie("Pierogi", 18.50, "danie główne"))
r.dodaj_do_menu(Danie("Żurek", 14.00, "zupa"))

print(r)              # Restauracja('Pod Lipą', dań: 2)
print(r.menu.nazwa)   # Menu – Pod Lipą

for danie in r.menu:   # iterujemy przez menu restauracji
    print(danie)
```

---

## 3. Kompozycja vs dziedziczenie – kiedy co?

| Sytuacja | Wybór | Powód |
|----------|-------|-------|
| `DanieGlowne` – `Danie` | **Dziedziczenie** | DanieGlowne IS-A Danie |
| `Restauracja` – `Menu` | **Kompozycja** | Restauracja HAS-A Menu |
| `Zamowienie` – `Klient` | **Kompozycja** | Zamowienie HAS-A Klient |
| `Kucharz` – `Czlowiek` | **Dziedziczenie** | Kucharz IS-A Czlowiek (ale tylko jeśli potrzebujemy tę hierarchię) |

**Wskazówka praktyczna**: gdy nie jesteś pewien – wybierz kompozycję. Kompozycję łatwiej zmienić później.

---

## 4. Delegowanie metod

Kompozycja często wymaga "delegowania" – przekazywania wywołań do wewnętrznego obiektu:

```python
class Restauracja:
    def __init__(self, nazwa, adres):
        self.nazwa = nazwa
        self.adres = adres
        self.menu = Menu(f"Menu – {nazwa}")

    # Delegowanie do self.menu:
    def dodaj_danie(self, danie):
        self.menu.dodaj(danie)         # deleguje do Menu.dodaj()

    def znajdz_danie(self, nazwa):
        for d in self.menu:            # deleguje iterację do Menu
            if d.nazwa == nazwa:
                return d
        return None

    def najtansze_danie(self):
        return min(self.menu, key=lambda d: d.cena)
```

---

## 5. Kompozycja kolekcyjna – lista obiektów

```python
class Pracownik:
    def __init__(self, imie, stanowisko):
        self.imie = imie
        self.stanowisko = stanowisko

    def __repr__(self):
        return f"Pracownik({self.imie!r}, {self.stanowisko!r})"


class Restauracja:
    def __init__(self, nazwa, adres):
        self.nazwa = nazwa
        self.adres = adres
        self.menu = Menu(f"Menu – {nazwa}")
        self.personel = []             # kolekcja Pracownik

    def zatrudnij(self, pracownik):
        self.personel.append(pracownik)

    def kierownicy(self):
        return [p for p in self.personel if p.stanowisko == "kierownik"]
```

---

## Ćwiczenie: `day3_lekcja2.py`

### Zadania

1. Napisz klasy `Danie` (z `__init__`, `__repr__`, `__iter__` dla menu) i `Menu` (z `__init__`, `dodaj`, `__len__`, `__iter__`, `__repr__`)
2. Napisz klasę `Pracownik` z `__init__(imie, stanowisko)` i `__repr__`
3. Napisz klasę `Restauracja` z:
   - `__init__(nazwa, adres)` – tworzy `self.menu = Menu(...)` i `self.personel = []`
   - `dodaj_danie(self, danie)` – dodaje do menu
   - `zatrudnij(self, pracownik)` – dodaje do personelu
   - `najtansze_danie(self)` – zwraca najtańsze danie z menu
   - `najdrozsze_danie(self)` – zwraca najdroższe danie
   - `dania_w_kategorii(self, kategoria)` – zwraca listę dań z danej kategorii
   - `__repr__` → `Restauracja('nazwa', dań: N, pracowników: M)`
4. Stwórz restaurację, dodaj 4 dania różnych kategorii i 3 pracowników
5. Wypisz repr restauracji
6. Wypisz najtańsze i najdroższe danie
7. Wypisz wszystkie dania z jednej wybranej kategorii
8. Wypisz imiona i stanowiska wszystkich pracowników

### Oczekiwany output (przykład)
```
Restauracja('Pod Lipą', dań: 4, pracowników: 3)
Najtańsze: Woda mineralna – 4.50 zł
Najdroższe: Stek wołowy – 45.00 zł
Dania w kategorii 'zupa': [Danie('Żurek', 14.0, 'zupa')]
Personel:
  Anna Kowalska – kucharz
  Marek Wiśniewski – kelner
  Zofia Nowak – kierownik
```

---

## Wskazówki
- Kompozycja: atrybut instancji = obiekt innej klasy (`self.menu = Menu(...)`)
- Delegowanie: metoda klasy zewnętrznej wywołuje metodę klasy wewnętrznej
- `min(iterable, key=lambda x: x.cena)` – szuka minimum po wartości atrybutu
- Nie musisz implementować `__len__`/`__iter__` w `Restauracja` – wystarczy delegować do `self.menu`

## Co dalej?
Lekcja 3.3: Abstrakcyjne Klasy Bazowe (ABC) – jak zmusić podklasy do implementowania konkretnych metod.
