# Lekcja 1.3: Atrybuty klasowe vs. atrybuty instancji

**Czas**: ~15 min teorii + ~20 min ćwiczenie | **Plik ćwiczenia**: `day1_lekcja3.py`

---

## Cele lekcji
- Odróżnić atrybuty klasowe od atrybutów instancji
- Wiedzieć kiedy używać atrybutów klasowych
- Unikać klasycznej pułapki z mutowalnym atrybutem klasowym

---

## 1. Atrybuty instancji – przypomnienie

Atrybuty instancji definiujemy w `__init__` przez `self.atrybut`. Każdy obiekt ma **własną kopię**:

```python
class Danie:
    def __init__(self, nazwa, cena):
        self.nazwa = nazwa   # atrybut instancji – każde danie ma swoje
        self.cena = cena

d1 = Danie("Pierogi", 18.50)
d2 = Danie("Żurek", 14.00)

print(d1.nazwa)  # Pierogi
print(d2.nazwa)  # Żurek  ← niezależne od d1
```

---

## 2. Atrybuty klasowe – wspólne dla wszystkich

Atrybuty klasowe definiujemy **poza `__init__`**, bezpośrednio w ciele klasy. Są **wspólne dla wszystkich instancji**.

```python
class Danie:
    nazwa_restauracji = "Restauracja Pod Lipą"  # atrybut klasowy
    vat = 0.08                                   # atrybut klasowy

    def __init__(self, nazwa, cena):
        self.nazwa = nazwa   # atrybut instancji
        self.cena = cena

d1 = Danie("Pierogi", 18.50)
d2 = Danie("Żurek", 14.00)

print(d1.nazwa_restauracji)  # Restauracja Pod Lipą
print(d2.nazwa_restauracji)  # Restauracja Pod Lipą  ← te same!
print(Danie.nazwa_restauracji)  # możemy też przez klasę
```

Analogia: `nazwa_restauracji` to szyld nad restauracją – wszystkie dania z tego menu mają tę samą restaurację.

---

## 3. Zmiana atrybutu klasowego

Zmiana przez klasę → zmienia się dla WSZYSTKICH:
```python
Danie.nazwa_restauracji = "Nowa Restauracja"
print(d1.nazwa_restauracji)  # Nowa Restauracja
print(d2.nazwa_restauracji)  # Nowa Restauracja
```

Zmiana przez instancję → tworzy **nowy atrybut instancji**, klasowy niezmieniony:
```python
d1.nazwa_restauracji = "Inna Restauracja"  # tworzy ATRYBUT INSTANCJI dla d1!
print(d1.nazwa_restauracji)  # Inna Restauracja (instancja zasłania klasowy)
print(d2.nazwa_restauracji)  # Nowa Restauracja (klasowy – niezmieniony)
```

---

## 4. Pułapka: mutowalny atrybut klasowy

To **bardzo częsty błąd** dla początkujących:

```python
class Restauracja:
    menu = []  # ⚠️ BŁĄD: lista jest mutowalna i wspólna dla wszystkich!

    def dodaj_danie(self, danie):
        self.menu.append(danie)  # modyfikuje TĘ SAMĄ listę we wszystkich instancjach!

r1 = Restauracja()
r2 = Restauracja()
r1.dodaj_danie("Pierogi")

print(r1.menu)  # ['Pierogi']
print(r2.menu)  # ['Pierogi'] ← r2 też to widzi! BUG!
```

**Poprawne rozwiązanie** – lista jako atrybut instancji:
```python
class Restauracja:
    def __init__(self):
        self.menu = []  # ✅ każda restauracja ma SWOJĄ listę

    def dodaj_danie(self, danie):
        self.menu.append(danie)
```

**Zasada**: dla atrybutów mutowalnych (lista, słownik, zbiór) – zawsze używaj `self.atrybut = []` w `__init__`.

---

## 5. Kiedy używać atrybutów klasowych?

```python
class Danie:
    DOZWOLONE_KATEGORIE = ["zupa", "danie główne", "deser", "napój"]  # stała
    vat = 0.08                                                          # wspólna wartość
    liczba_dan = 0                                                      # licznik (ostrożnie!)

    def __init__(self, nazwa, cena, kategoria):
        Danie.liczba_dan += 1
        self.nazwa = nazwa
        self.cena = cena
        self.kategoria = kategoria
```

Dobre zastosowania:
- Stałe konfiguracyjne (`VAT`, `WALUTA`, `MAX_CENA`)
- Liczniki instancji
- Wspólne metadane (np. wersja API)

---

## Ćwiczenie: `day1_lekcja3.py`

### Zadania

1. Napisz klasę `Restauracja` z:
   - atrybutem klasowym `nazwa` = `"Restauracja Pod Lipą"`
   - atrybutem klasowym `waluta` = `"PLN"`
   - atrybutem klasowym `liczba_restauracji = 0` (licznik)
   - w `__init__`: zwiększ `Restauracja.liczba_restauracji` o 1
   - w `__init__`: atrybut instancji `adres` (podawany jako parametr)
   - w `__init__`: atrybut instancji `dania = []` (pusta lista – atrybut instancji!)
   - metodę `dodaj_danie(self, nazwa_dania)` dopisującą do `self.dania`

2. Stwórz 2 instancje `Restauracja` z różnymi adresami
3. Do `r1` dodaj 2 dania, do `r2` dodaj 1 inne danie
4. Sprawdź że listy dań są niezależne (wypisz obie)
5. Wypisz `Restauracja.liczba_restauracji` – powinno być 2
6. Wypisz `r1.nazwa` i `Restauracja.nazwa` – powinny być takie same
7. Zmień `Restauracja.nazwa` na `"Bistro Centrum"` i sprawdź że zmiana widoczna przez obie instancje

### Oczekiwany output (przykład)
```
r1.dania: ['Pierogi ruskie', 'Żurek']
r2.dania: ['Pizza Margherita']
Liczba restauracji: 2
r1.nazwa == Restauracja.nazwa: True
Po zmianie: r1.nazwa = Bistro Centrum, r2.nazwa = Bistro Centrum
```

---

## Wskazówki
- Atrybut klasowy: piszemy go w ciele klasy, poza `__init__`
- Atrybut instancji: piszemy go przez `self.x = ...` w `__init__`
- Dostęp do klasowego z metody: `NazwaKlasy.atrybut` lub `self.atrybut` (ale uważaj na zasłanianie)
- Lista jako atrybut klasowy = proszenie się o kłopoty

## Co dalej?
Lekcja 1.4: `__repr__` i `__str__` – jak sprawić żeby nasze obiekty ładnie wyświetlały się w konsoli.
