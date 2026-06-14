# Lekcja 3.1: Dziedziczenie

**Czas**: ~25 min teorii + ~30 min ćwiczenie | **Plik ćwiczenia**: `day3_lekcja1.py`

---

## Cele lekcji
- Rozumieć relację is-a i kiedy stosować dziedziczenie
- Używać `super()` do wywoływania kodu klasy bazowej
- Nadpisywać metody w klasach pochodnych
- Wiedzieć kiedy dziedziczenie jest złym wyborem

---

## 1. Relacja is-a

Dziedziczenie modeluje relację **"jest czymś"** (is-a):
- `DanieGlowne` **jest** `Danie` ✅
- `Deser` **jest** `Danie` ✅
- `Restauracja` **jest** `Danie` ❌ → nie stosuj dziedziczenia!

Test: jeśli możesz powiedzieć `"X jest Y"` i to ma sens – dziedziczenie jest ok.

---

## 2. Podstawowe dziedziczenie

```python
class Danie:
    def __init__(self, nazwa, cena, kategoria):
        self.nazwa = nazwa
        self.cena = cena
        self.kategoria = kategoria

    def opis(self):
        return f"{self.nazwa} – {self.cena:.2f} zł"

    def __repr__(self):
        return f"Danie({self.nazwa!r}, {self.cena})"


class DanieGlowne(Danie):   # DanieGlowne dziedziczy po Danie
    pass                     # na razie nic nie dodajemy
```

`DanieGlowne` automatycznie dziedziczy WSZYSTKIE metody i atrybuty `Danie`:

```python
d = DanieGlowne("Pierogi ruskie", 18.50, "danie główne")
print(d.opis())      # Pierogi ruskie – 18.50 zł  ← odziedziczone!
print(d.cena)        # 18.5
```

---

## 3. `super()` – wywołanie klasy bazowej

Gdy podklasa chce **rozszerzyć** `__init__` klasy bazowej:

```python
class Deser(Danie):
    def __init__(self, nazwa, cena, czy_weganskie=False):
        super().__init__(nazwa, cena, "deser")  # wywołuje Danie.__init__
        self.czy_weganskie = czy_weganskie      # dodaje własny atrybut


d = Deser("Lody waniliowe", 9.00)
print(d.kategoria)       # deser  ← ustawione przez super()
print(d.czy_weganskie)   # False

d2 = Deser("Sorbet owocowy", 11.00, czy_weganskie=True)
print(d2.czy_weganskie)  # True
```

**Zasada**: zawsze wywołuj `super().__init__(...)` gdy nadpisujesz `__init__`.

---

## 4. Nadpisywanie (override) metod

Podklasa może dostarczyć własną implementację metody:

```python
class DanieGlowne(Danie):
    def __init__(self, nazwa, cena, porcja_g=350):
        super().__init__(nazwa, cena, "danie główne")
        self.porcja_g = porcja_g

    def opis(self):  # nadpisuje Danie.opis()
        bazowy = super().opis()   # wywołanie oryginalnej metody
        return f"{bazowy} (porcja {self.porcja_g}g)"


d = DanieGlowne("Stek wołowy", 45.00, porcja_g=250)
print(d.opis())  # Stek wołowy – 45.00 zł (porcja 250g)
```

---

## 5. `isinstance` i `issubclass`

```python
d = DanieGlowne("Stek", 45.00)
print(isinstance(d, DanieGlowne))  # True
print(isinstance(d, Danie))        # True  ← DanieGlowne IS-A Danie
print(isinstance(d, Deser))        # False

print(issubclass(DanieGlowne, Danie))  # True
```

---

## 6. Kiedy NIE używać dziedziczenia

Dziedziczenie jest kuszące ale bywa nadużywane:

```python
# ❌ ZŁE – Napoj nie jest Danie w sensie IS-A wystarczającym by to modelować tak samo
class Napoj(Danie):
    def __init__(self, nazwa, cena, ml):
        super().__init__(nazwa, cena, "napój")
        self.ml = ml
    # OK gdy mają naprawdę wspólne zachowanie

# ❌ ZŁE – Manager nie jest Pracownikiem który nie jest Człowiekiem
class Czlowiek: ...
class Pracownik(Czlowiek): ...
class Manager(Pracownik): ...  # głęboka hierarchia = problemy
```

Zasada: **max 2 poziomy dziedziczenia** dla kodu użytkowego. Głębsze hierarchie lepiej modelować kompozycją (lekcja 3.2).

---

## Ćwiczenie: `day3_lekcja1.py`

### Zadania

1. Napisz klasę bazową `Danie` z `__init__(nazwa, cena, kategoria)`, `opis()`, `__repr__`
2. Napisz `DanieGlowne(Danie)`:
   - `__init__`: przyjmuje `nazwa`, `cena`, `porcja_g=300` – kategoria zawsze `"danie główne"`
   - `opis()`: nadpisuje bazową, dodaje `(porcja Xg)`
3. Napisz `Deser(Danie)`:
   - `__init__`: przyjmuje `nazwa`, `cena`, `czy_weganskie=False` – kategoria zawsze `"deser"`
   - `opis()`: nadpisuje, dodaje `[WEGAN]` jeśli `czy_weganskie`
4. Napisz `Napoj(Danie)`:
   - `__init__`: przyjmuje `nazwa`, `cena`, `objetosc_ml` – kategoria zawsze `"napój"`
   - `opis()`: nadpisuje, dodaje `(X ml)`
5. Stwórz po 2 instancje każdej podklasy
6. Wypisz `opis()` dla każdego
7. Sprawdź `isinstance(deser, Danie)` – powinno być `True`
8. Zrób listę wszystkich dań (mieszana) i wypisz przez pętlę `for` – każde wywołuje swoje `opis()`
9. Posortuj listę po cenie i wypisz (jeśli masz `__lt__` w `Danie`)

### Oczekiwany output (przykład)
```
Stek wołowy – 45.00 zł (porcja 250g)
Pierogi ruskie – 18.50 zł (porcja 350g)
Lody waniliowe – 9.00 zł
Sorbet owocowy – 11.00 zł [WEGAN]
Sok pomarańczowy – 7.00 zł (250 ml)
Woda mineralna – 4.50 zł (500 ml)
isinstance(deser, Danie): True
--- Posortowane ---
Woda mineralna – 4.50 zł (500 ml)
...
```

---

## Wskazówki
- `super().__init__(...)` – zawsze wywołuj w `__init__` podklasy
- `super().metoda()` – wywołuje metodę klasy bazowej (przydatne przy nadpisywaniu)
- Pamiętaj: w `DanieGlowne.__init__` nie przyjmujesz `kategoria` – jest ona zawsze `"danie główne"`
- `isinstance(obj, KlasaBazowa)` zwraca `True` dla instancji każdej podklasy

## Co dalej?
Lekcja 3.2: kompozycja – alternatywa dla dziedziczenia, gdy relacja to "ma" (has-a), a nie "jest" (is-a).
