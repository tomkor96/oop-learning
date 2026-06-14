# Lekcja 4.3: Zasady SOLID

**Czas**: ~30 min teorii + ~40 min ćwiczenie | **Plik ćwiczenia**: `day4_lekcja3.py`

---

## Cele lekcji
- Rozumieć i stosować 5 zasad SOLID
- Refaktoryzować kod naruszający SOLID
- Pisać klasy łatwe do rozszerzania i testowania

---

## Wprowadzenie

SOLID to 5 zasad dobrego projektowania obiektowego. Nie są regułami technicznymi – to wytyczne jak pisać kod, który:
- Łatwo rozszerzać bez psucia istniejącego kodu
- Łatwo testować
- Łatwo rozumieć i utrzymywać

---

## 1. S – Single Responsibility Principle (SRP)
**Klasa powinna mieć jeden powód do zmiany.**

```python
# ❌ ZŁE: klasa robi za dużo
class Zamowienie:
    def dodaj_pozycje(self, pozycja): ...
    def oblicz_sume(self): ...
    def zapisz_do_bazy(self): ...        # to nie należy tu!
    def wyslij_email_potwierdzenie(self): ...  # to też!
    def drukuj_paragon(self): ...       # i to!

# ✅ DOBRE: każda klasa ma jeden obowiązek
class Zamowienie:
    def dodaj_pozycje(self, pozycja): ...
    def oblicz_sume(self): ...

class BazaDanych:
    def zapisz_zamowienie(self, zamowienie): ...

class EmailSerwis:
    def wyslij_potwierdzenie(self, zamowienie): ...

class Drukarka:
    def drukuj_paragon(self, zamowienie): ...
```

**Test SRP**: ile powodów masz żeby zmienić tę klasę? Jeśli więcej niż 1 – naruszasz SRP.

---

## 2. O – Open/Closed Principle (OCP)
**Klasy powinny być otwarte na rozszerzanie, zamknięte na modyfikacje.**

```python
# ❌ ZŁE: dodanie nowej metody płatności wymaga modyfikacji istniejącej klasy
class ProcessorPlatnosci:
    def przetworz(self, zamowienie, metoda):
        if metoda == "gotowka":
            print("Płatność gotówką")
        elif metoda == "karta":
            print("Płatność kartą")
        # Chcesz dodać BLIK? Musisz modyfikować tę klasę! ❌

# ✅ DOBRE: nowa metoda płatności = nowa klasa (bez modyfikacji istniejących)
from abc import ABC, abstractmethod

class MetodaPlatnosci(ABC):
    @abstractmethod
    def przetworz(self, kwota): pass

class Gotowka(MetodaPlatnosci):
    def przetworz(self, kwota):
        print(f"Gotówka: {kwota:.2f} zł")

class Karta(MetodaPlatnosci):
    def przetworz(self, kwota):
        print(f"Karta: {kwota:.2f} zł")

class Blik(MetodaPlatnosci):   # ← nowa klasa, nic nie modyfikujemy!
    def przetworz(self, kwota):
        print(f"BLIK: {kwota:.2f} zł")

class ProcessorPlatnosci:
    def przetworz(self, zamowienie, metoda: MetodaPlatnosci):
        metoda.przetworz(zamowienie.oblicz_sume())
```

---

## 3. L – Liskov Substitution Principle (LSP)
**Podklasa powinna działać wszędzie tam gdzie działa klasa bazowa.**

```python
# ❌ ZŁE: podklasa zmienia kontrakt metody
class Danie:
    def cena(self):
        return self._cena   # zawsze zwraca liczbę

class DarmoweDanie(Danie):
    def cena(self):
        return "gratis"     # ❌ zwraca string zamiast liczby – łamie kontrakt!

# ✅ DOBRE: podklasa respektuje kontrakt
class DarmoweDanie(Danie):
    def cena(self):
        return 0.0          # ✅ nadal liczba


# Zasada: jeśli kod działa z Danie, musi działać z DarmoweDanie
def wypisz_cene(danie: Danie):
    print(f"Cena: {danie.cena():.2f} zł")   # zakłada że cena() zwraca float

wypisz_cene(Danie("Pierogi", 18.50))          # OK
wypisz_cene(DarmoweDanie("Próbka", 0.0))      # OK (LSP spełnione)
```

---

## 4. I – Interface Segregation Principle (ISP)
**Klient nie powinien być zmuszany do implementowania metod których nie używa.**

```python
# ❌ ZŁE: jeden duży interfejs
class IRestauracja(ABC):
    @abstractmethod
    def gotuj(self): pass
    @abstractmethod
    def serwuj(self): pass
    @abstractmethod
    def plac(self): pass
    @abstractmethod
    def zarzadzaj_personelem(self): pass
    # Kucharz musi też implementować zarzadzaj_personelem? Bez sensu.

# ✅ DOBRE: małe, wyspecjalizowane interfejsy
class IGotuje(ABC):
    @abstractmethod
    def gotuj(self, danie): pass

class ISerwuje(ABC):
    @abstractmethod
    def serwuj(self, zamowienie): pass

class IZarzadza(ABC):
    @abstractmethod
    def zatrudnij(self, pracownik): pass

class Kucharz(IGotuje):        # tylko to co potrzebuje
    def gotuj(self, danie): ...

class Kierownik(IZarzadza):    # tylko to co potrzebuje
    def zatrudnij(self, pracownik): ...
```

---

## 5. D – Dependency Inversion Principle (DIP)
**Moduły wysokiego poziomu nie powinny zależeć od modułów niskiego poziomu. Oba powinny zależeć od abstrakcji.**

```python
# ❌ ZŁE: Restauracja zależy od konkretnej bazy danych
class MySQLBaza:
    def zapisz(self, zamowienie): ...

class Restauracja:
    def __init__(self):
        self.baza = MySQLBaza()   # ← zależność od KONKRETNEJ implementacji

# ✅ DOBRE: Restauracja zależy od abstrakcji (interfejsu)
class IBazaDanych(ABC):
    @abstractmethod
    def zapisz(self, zamowienie): pass

class MySQLBaza(IBazaDanych):
    def zapisz(self, zamowienie):
        print(f"Zapisuję do MySQL: {zamowienie}")

class PlikTekstowy(IBazaDanych):
    def zapisz(self, zamowienie):
        print(f"Zapisuję do pliku: {zamowienie}")

class Restauracja:
    def __init__(self, baza: IBazaDanych):   # ← zależy od abstrakcji
        self.baza = baza                      # wstrzykiwanie zależności!

# Teraz możemy łatwo zmienić bazę:
r1 = Restauracja(MySQLBaza())
r2 = Restauracja(PlikTekstowy())
```

---

## Ćwiczenie: `day4_lekcja3.py`

Zrefaktoryzuj poniższy kod zgodnie z zasadami SOLID:

```python
# Kod naruszający SOLID – przepisz to!
class RestauracjaWszystko:
    def __init__(self):
        self.dania = []
        self.zamowienia = []

    def dodaj_danie(self, nazwa, cena):
        self.dania.append({"nazwa": nazwa, "cena": cena})

    def zloz_zamowienie(self, klient, dania):
        suma = sum(d["cena"] for d in dania)
        self.zamowienia.append({"klient": klient, "dania": dania, "suma": suma})
        # zapis do "bazy danych"
        with open("zamowienia.txt", "a") as f:
            f.write(f"{klient}: {suma}\n")
        # wysyłanie emaila
        print(f"Email do {klient}: Twoje zamówienie na {suma:.2f} zł przyjęte!")
        # drukowanie paragonu
        print(f"=== PARAGON ===\nKlient: {klient}\nSuma: {suma:.2f} zł")

    def przetworz_platnosc(self, suma, metoda):
        if metoda == "gotowka":
            print(f"Gotówka: {suma:.2f} zł")
        elif metoda == "karta":
            print(f"Karta: {suma:.2f} zł")
```

### Zadania – refaktoryzacja

1. **SRP**: rozbij `RestauracjaWszystko` na osobne klasy:
   - `Menu` – zarządza listą dań
   - `Zamowienie` (użyj `@dataclass`) – przechowuje dane zamówienia
   - `Restauracja` – logika biznesowa (składanie zamówień)
   - `Powiadomienia` – wysyłanie emaili/wydruków
   - `Repozytorium` – abstrakcja zapisu

2. **OCP + DIP**: stwórz ABC `IRepozytorium` z `zapisz(self, zamowienie)`. Stwórz `RepozyPlikowe(IRepozytorium)`. Wstrzyknij do `Restauracja`.

3. **OCP**: stwórz ABC `MetodaPlatnosci` (jeśli nie masz z lekcji 3.3). Stwórz `Gotowka` i `Karta`. Klasa `Restauracja` przyjmuje `metoda: MetodaPlatnosci`.

4. Zademonstruj działanie: stwórz restaurację, złóż zamówienie, zapłać.

### Oczekiwany output (przykład)
```
=== Zamówienie #1 ===
Klient: Anna Kowalska
Pozycje: Pierogi ruskie (18.50 zł), Żurek (14.00 zł)
Suma: 32.50 zł
---
Zapis do pliku: zamowienie_1.txt
Email: Zamówienie #1 przyjęte, suma 32.50 zł
Płatność kartą: 32.50 zł ✅
```

---

## Wskazówki
- Nie musisz stosować wszystkich 5 zasad naraz – zacznij od SRP i DIP
- ABC z `@abstractmethod` to naturalny sposób na interfejsy w Pythonie
- "Wstrzykiwanie zależności" = przekazywanie obiektu przez `__init__` zamiast tworzenia go wewnątrz klasy
- ISP: jeśli implementujesz metodę która robi `pass` lub `raise NotImplementedError` – to znak że interfejs jest za duży

## Podsumowanie Kursu 🎉

Ukończyłeś kurs Python OOP! Potrafisz teraz:

| Temat | Umiejętność |
|-------|------------|
| **Dzień 1** | Klasy, `__init__`, atrybuty, `__repr__`/`__str__` |
| **Dzień 2** | Trzy rodzaje metod, alternatywne konstruktory, dunder methods, protokół sekwencji |
| **Dzień 3** | Dziedziczenie (is-a), kompozycja (has-a), ABC |
| **Dzień 4** | `@property`, `@dataclass`, zasady SOLID |

**Co dalej?**
- Wzorce projektowe (Factory, Observer, Strategy)
- Typing i mypy
- Testowanie klas (pytest)
- Protokoły (typing.Protocol) zamiast ABC
