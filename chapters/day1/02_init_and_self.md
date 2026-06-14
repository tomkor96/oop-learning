# Lekcja 1.2: `__init__` i `self`

**Czas**: ~20 min teorii + ~25 min ćwiczenie | **Plik ćwiczenia**: `day1_lekcja2.py`

---

## Cele lekcji
- Zrozumieć rolę metody `__init__` (konstruktora)
- Wiedzieć czym jest `self` i dlaczego jest potrzebny
- Inicjalizować atrybuty instancji w konstruktorze
- Tworzyć obiekty z argumentami

---

## 1. Problem z ręcznym przypisywaniem atrybutów

Z lekcji 1.1 pamiętasz, że możemy robić tak:
```python
danie1 = Danie()
danie1.nazwa = "Pierogi ruskie"
danie1.cena = 18.50
```

To jest kruche – nic nie zmusza nas do podania wszystkich wymaganych danych. Możemy zapomnieć o `cena` i dopiero podczas działania programu pojawi się błąd.

**`__init__` rozwiązuje ten problem** – wymusza podanie danych przy tworzeniu obiektu.

---

## 2. Metoda `__init__` – konstruktor

`__init__` to specjalna metoda wywoływana **automatycznie** gdy tworzysz obiekt. To jak lista kontrolna przy tworzeniu nowego dania.

```python
class Danie:
    def __init__(self, nazwa, cena, kategoria):
        self.nazwa = nazwa
        self.cena = cena
        self.kategoria = kategoria
```

Teraz tworzenie obiektu wymaga podania wszystkich danych:
```python
danie1 = Danie("Pierogi ruskie", 18.50, "danie główne")
danie2 = Danie("Żurek", 14.00, "zupa")

print(danie1.nazwa)     # Pierogi ruskie
print(danie2.cena)      # 14.0
```

---

## 3. Czym jest `self`?

`self` to referencja do **konkretnego obiektu**, na którym wywołujemy metodę. Python przekazuje go automatycznie – Ty go **deklarujesz w definicji, ale nie podajesz przy wywołaniu**.

```python
# Definicja: self jest PIERWSZYM parametrem
def __init__(self, nazwa, cena, kategoria):
    self.nazwa = nazwa     # przypisz wartość DO TEGO KONKRETNEGO obiektu

# Wywołanie: NIE podajesz self
danie1 = Danie("Pierogi ruskie", 18.50, "danie główne")
#              ↑ nazwa             ↑ cena   ↑ kategoria
# self = danie1 (Python sam to wstawia)
```

Analogia: `self` to jak zaimek „ten" – „ten obiekt ma nazwę...", „ten obiekt ma cenę..."

---

## 4. `self.atrybut` vs parametr `atrybut`

```python
def __init__(self, nazwa, cena):
    # 'nazwa' to PARAMETR (lokalna zmienna metody)
    # 'self.nazwa' to ATRYBUT instancji (zapisany w obiekcie na stałe)
    self.nazwa = nazwa   # kopiujemy wartość parametru do atrybutu
```

Bez `self.` wartość zginęłaby po zakończeniu `__init__`. Dzięki `self.` jest zapisana w obiekcie.

---

## 5. Wartości domyślne parametrów

Możesz podać wartości domyślne – wtedy parametr staje się opcjonalny:

```python
class Danie:
    def __init__(self, nazwa, cena, kategoria="inne"):
        self.nazwa = nazwa
        self.cena = cena
        self.kategoria = kategoria  # domyślnie "inne"

danie = Danie("Deser lodowy", 12.00)  # kategoria = "inne"
```

---

## 6. Dodatkowe metody

Klasa to nie tylko `__init__` – możesz dodać dowolne metody:

```python
class Danie:
    def __init__(self, nazwa, cena, kategoria):
        self.nazwa = nazwa
        self.cena = cena
        self.kategoria = kategoria

    def cena_z_rabatem(self, procent):
        return self.cena * (1 - procent / 100)

    def opis(self):
        return f"{self.nazwa} ({self.kategoria}) – {self.cena:.2f} zł"


danie = Danie("Pierogi ruskie", 18.50, "danie główne")
print(danie.opis())                   # Pierogi ruskie (danie główne) – 18.50 zł
print(danie.cena_z_rabatem(10))       # 16.65
```

---

## Ćwiczenie: `day1_lekcja2.py`

### Zadania

1. Napisz klasę `Danie` z metodą `__init__` przyjmującą: `nazwa`, `cena`, `kategoria` (domyślna: `"inne"`)
2. Napisz klasę `Klient` z metodą `__init__` przyjmującą: `imie`, `nazwisko`, `wiek`
3. Dodaj metodę `opis()` do `Danie` zwracającą string: `"[nazwa] – [cena] zł ([kategoria])"`
4. Dodaj metodę `pelne_imie()` do `Klient` zwracającą `"[imie] [nazwisko]"`
5. Dodaj metodę `czy_pelnoletni()` do `Klient` zwracającą `True`/`False` (wiek >= 18)
6. Stwórz 3 różne dania (jedno bez podawania kategorii – użyj domyślnej)
7. Stwórz 2 klientów (jeden niepełnoletni – wiek < 18)
8. Wypisz opisy wszystkich dań i pełne imiona klientów
9. Wypisz dla każdego klienta czy jest pełnoletni

### Oczekiwany output (przykład)
```
Pierogi ruskie – 18.5 zł (danie główne)
Żurek – 14.0 zł (zupa)
Lody waniliowe – 9.0 zł (inne)
Anna Kowalska – pełnoletnia: True
Marek Nowak – pełnoletni: True
Zosia Wiśniewska – pełnoletnia: False
```

---

## Wskazówki
- Pamiętaj: `self` zawsze jest **pierwszym** parametrem metody (każdej, nie tylko `__init__`)
- `self.nazwa = nazwa` – lewa strona to atrybut (zostaje), prawa to parametr (znika po metodzie)
- Wartości domyślne piszemy po `=` w nagłówku metody: `def __init__(self, x, y=0)`

## Co dalej?
Lekcja 1.3: atrybuty klasowe vs. atrybuty instancji – co jest wspólne dla wszystkich obiektów klasy, a co indywidualne.
