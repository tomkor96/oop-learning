# Plan Kursu: Python OOP

**Łączny czas**: ~6 godzin | **Motyw**: Symulator restauracji | **Język**: Polski

---

## Postęp kursu

| Dzień | Nr | Lekcja | Tematy | Czas | Status |
|-------|----|--------|--------|------|--------|
| **Dzień 1** | 1.1 | Czym są klasy? | OOP vs. proceduralny, klasa jako szablon, tworzenie instancji, PascalCase | 15 min | ⏳ Nie zrealizowana |
| **Dzień 1** | 1.2 | `__init__` i `self` | Konstruktor, parametr `self`, inicjalizacja atrybutów instancji | 20 min | ⏳ Nie zrealizowana |
| **Dzień 1** | 1.3 | Atrybuty klasowe vs. instancji | Różnice, pułapki z mutowalnymi, kiedy stosować klasowe | 15 min | ⏳ Nie zrealizowana |
| **Dzień 1** | 1.4 | `__repr__` i `__str__` | Reprezentacja obiektów, różnica repr vs str | 10 min | ⏳ Nie zrealizowana |
| **Dzień 2** | 2.1 | Trzy rodzaje metod | Metody instancji, `@classmethod`, `@staticmethod` | 20 min | ⏳ Nie zrealizowana |
| **Dzień 2** | 2.2 | Alternatywne konstruktory | `@classmethod` jako fabryka, `from_dict`, `from_string` | 15 min | ⏳ Nie zrealizowana |
| **Dzień 2** | 2.3 | Dunder methods | `__eq__`, `__lt__`, `__hash__`, `__add__` | 20 min | ⏳ Nie zrealizowana |
| **Dzień 2** | 2.4 | Protokół sekwencji | `__len__`, `__iter__`, `__getitem__`, `__contains__` | 20 min | ⏳ Nie zrealizowana |
| **Dzień 3** | 3.1 | Dziedziczenie | Relacja is-a, `super()`, nadpisywanie metod | 25 min | ⏳ Nie zrealizowana |
| **Dzień 3** | 3.2 | Kompozycja | Relacja has-a, kiedy NIE dziedziczyć | 20 min | ⏳ Nie zrealizowana |
| **Dzień 3** | 3.3 | Abstrakcyjne Klasy Bazowe | `ABC`, `@abstractmethod`, kontrakty między klasami | 25 min | ⏳ Nie zrealizowana |
| **Dzień 4** | 4.1 | `@property` | Read-only, walidacja w setterze, computed values | 25 min | ⏳ Nie zrealizowana |
| **Dzień 4** | 4.2 | `@dataclass` | `@dataclass`, `field()`, `frozen=True`, bez boilerplate | 20 min | ⏳ Nie zrealizowana |
| **Dzień 4** | 4.3 | Zasady SOLID | SRP, OCP, LSP, ISP, DIP w praktyce | 30 min | ⏳ Nie zrealizowana |

---

## Pliki ćwiczeń

| Lekcja | Plik | Co tworzy uczeń |
|--------|------|-----------------|
| 1.1 | `day1_lesson1.py` | Klasy `Danie` i `Klient`, pierwsze instancje |
| 1.2 | `day1_lesson2.py` | `__init__` z atrybutami `nazwa`, `cena`, `kategoria` |
| 1.3 | `day1_lesson3.py` | Atrybut klasowy `nazwa_restauracji` |
| 1.4 | `day1_lesson4.py` | `__repr__` i `__str__` dla `Danie` |
| 2.1 | `day2_lesson1.py` | Trzy rodzaje metod w `Danie` |
| 2.2 | `day2_lesson2.py` | `Danie.from_dict()` i `Danie.from_string()` |
| 2.3 | `day2_lesson3.py` | Porównywanie i sumowanie dań |
| 2.4 | `day2_lesson4.py` | `Menu` jako sekwencja |
| 3.1 | `day3_lesson1.py` | Hierarchia: `DanieGlowne`, `Deser`, `Napoj` |
| 3.2 | `day3_lesson2.py` | `Restauracja` z `Menu` i kucharzami |
| 3.3 | `day3_lesson3.py` | ABC `MetodaPlatnosci` z `Gotowka` i `Karta` |
| 4.1 | `day4_lesson1.py` | `@property` z walidacją ceny |
| 4.2 | `day4_lesson2.py` | `@dataclass` dla `Zamowienie` |
| 4.3 | `day4_lesson3.py` | Refaktoryzacja projektu wg SOLID |
