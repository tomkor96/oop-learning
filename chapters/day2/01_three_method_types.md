# Lekcja 2.1: Trzy rodzaje metod

**Czas**: ~20 min teorii + ~25 min ćwiczenie | **Plik ćwiczenia**: `day2_lekcja1.py`

---

## Cele lekcji
- Znać trzy rodzaje metod: instancji, klasowe, statyczne
- Wiedzieć kiedy używać każdego rodzaju
- Poprawnie stosować `@classmethod` i `@staticmethod`

---

## 1. Metody instancji – domyślny typ

Metody instancji to te, które już znasz. Przyjmują `self` jako pierwszy parametr i mają dostęp do atrybutów konkretnego obiektu.

```python
class Danie:
    def __init__(self, nazwa, cena):
        self.nazwa = nazwa
        self.cena = cena

    def cena_z_vat(self):           # metoda instancji
        return self.cena * 1.08     # używa self.cena – danych TEGO obiektu

    def podwyz_cene(self, procent):  # metoda instancji zmieniająca stan
        self.cena *= (1 + procent / 100)


danie = Danie("Pierogi", 18.50)
print(danie.cena_z_vat())  # 19.98
danie.podwyz_cene(10)
print(danie.cena)          # 20.35
```

**Kiedy**: gdy metoda potrzebuje danych konkretnego obiektu (`self`).

---

## 2. Metody klasowe (`@classmethod`)

Metody klasowe przyjmują `cls` (klasa) zamiast `self`. Mają dostęp do klasy, ale **nie do konkretnego obiektu**.

```python
class Danie:
    vat = 0.08

    def __init__(self, nazwa, cena):
        self.nazwa = nazwa
        self.cena = cena

    @classmethod
    def zmien_vat(cls, nowy_vat):     # działa na klasie
        cls.vat = nowy_vat

    @classmethod
    def info_klasy(cls):
        return f"Klasa {cls.__name__}, VAT: {cls.vat}"


Danie.zmien_vat(0.05)              # wywołanie przez klasę
print(Danie.info_klasy())          # Klasa Danie, VAT: 0.05
```

**Główne zastosowanie `@classmethod`**: alternatywne konstruktory (lekcja 2.2).

**Kiedy**: gdy metoda potrzebuje dostępu do klasy (nie obiektu), lub tworzy nowe instancje.

---

## 3. Metody statyczne (`@staticmethod`)

Metody statyczne nie przyjmują ani `self` ani `cls`. Są jak zwykłe funkcje, ale logicznie należą do klasy.

```python
class Danie:
    def __init__(self, nazwa, cena, kategoria):
        self.nazwa = nazwa
        self.cena = cena
        self.kategoria = kategoria

    @staticmethod
    def czy_cena_poprawna(cena):    # nie potrzebuje self ani cls
        return isinstance(cena, (int, float)) and cena > 0

    @staticmethod
    def formatuj_cene(cena):
        return f"{cena:.2f} zł"


print(Danie.czy_cena_poprawna(18.50))  # True
print(Danie.czy_cena_poprawna(-5))     # False
print(Danie.formatuj_cene(18.5))       # 18.50 zł
```

**Kiedy**: gdy funkcja logicznie należy do klasy, ale nie potrzebuje danych obiektu ani klasy.

---

## 4. Podsumowanie – kiedy co?

| Rodzaj | Dekorator | Pierwszy parametr | Dostęp do | Kiedy używać |
|--------|-----------|-------------------|-----------|--------------|
| Instancji | (brak) | `self` | danych obiektu | operacje na konkretnym obiekcie |
| Klasowa | `@classmethod` | `cls` | klasy, atrybutów klasowych | fabryki, operacje na klasie |
| Statyczna | `@staticmethod` | (brak) | niczego z klasy | narzędzia pomocnicze, walidacja |

---

## Ćwiczenie: `day2_lekcja1.py`

### Zadania

1. Napisz klasę `Danie` z atrybutem klasowym `vat = 0.08` i `__init__(self, nazwa, cena, kategoria)`
2. Dodaj **metodę instancji** `cena_brutto(self)` → zwraca `self.cena * (1 + Danie.vat)`
3. Dodaj **metodę instancji** `opis(self)` → `"[kategoria] nazwa – cena_brutto zł"`
4. Dodaj **metodę klasową** `@classmethod zmien_vat(cls, nowy_vat)` → ustawia `cls.vat`
5. Dodaj **metodę statyczną** `@staticmethod czy_kategoria_poprawna(kategoria)` → zwraca `True` jeśli kategoria jest w liście `["zupa", "danie główne", "deser", "napój", "inne"]`
6. Dodaj **metodę statyczną** `@staticmethod formatuj_cene(cena)` → zwraca `f"{cena:.2f} zł"`
7. Stwórz 2 dania i wypisz ich `opis()`
8. Sprawdź `Danie.czy_kategoria_poprawna("zupa")` i `Danie.czy_kategoria_poprawna("fast food")`
9. Zmień VAT na `0.05` i sprawdź jak zmienia się `cena_brutto()` tego samego dania

### Oczekiwany output (przykład)
```
[DANIE GŁÓWNE] Pierogi ruskie – 19.98 zł
[ZUPA] Żurek – 15.12 zł
czy_kategoria_poprawna('zupa'): True
czy_kategoria_poprawna('fast food'): False
Pierogi po zmianie VAT: 19.43 zł
```

---

## Wskazówki
- `@classmethod` i `@staticmethod` to **dekoratory** – piszesz je w linii przed `def`
- Dla `@classmethod` konwencja to `cls` (jak `self` dla metod instancji)
- Metodę statyczną możesz wywołać zarówno przez klasę (`Danie.formatuj_cene(...)`) jak i przez instancję (`danie.formatuj_cene(...)`) – ale zazwyczaj używamy jej przez klasę

## Co dalej?
Lekcja 2.2: alternatywne konstruktory – jak `@classmethod` pozwala tworzyć obiekty z różnych źródeł danych (słownik, string, plik).
