# Kurs Python OOP z AI

Interaktywny kurs programowania obiektowego w Pythonie prowadzony przez asystenta AI.
Wzorowany na warsztacie [Real Python "Object-Oriented Python"](https://realpython.com/workshops/python-oop/).

**Czas trwania:** ~6 godzin | **Poziom:** podstawy Pythona → OOP | **Język:** polski

---

## Co zbudujesz

Przez cały kurs budujesz jeden projekt – symulator restauracji:

```
Danie  →  Menu  →  Restauracja  →  Zamowienie
```

Każda lekcja dodaje nowy element, korzystając z poznanego materiału.

---

## Wymagania wstępne

- Python 3.8+
- Podstawy Pythona: zmienne, funkcje, listy, słowniki, pętle
- Dowolny edytor kodu (VS Code, PyCharm, Notepad++)
- Asystent AI (Claude, ChatGPT, Gemini lub inny)

Nie masz jeszcze asystenta AI? Zarejestruj się na [claude.ai](https://claude.ai) lub skorzystaj z [ChatGPT](https://chatgpt.com) – oba działają świetnie.

---

## Jak zacząć

### 1. Pobierz materiały

```bash
git clone https://github.com/twoj-login/python-oop-course
cd python-oop-course
```

Lub pobierz ZIP z GitHub i rozpakuj.

### 2. Skonfiguruj asystenta AI

Otwórz plik `AGENTS.md` i przekopiuj jego zawartość jako **pierwszy komunikat** do swojego asystenta AI. To skonfiguruje go w roli nauczyciela.

### 3. Zacznij kurs

Napisz do asystenta:

```
Zacznijmy lekcję 1.1
```

Asystent przeprowadzi Cię przez teorię, przykłady i ćwiczenie.

### 4. Rozwiązuj zadania

Po każdej lekcji stwórz plik z rozwiązaniem w folderze `solutions/`:

```
solutions/
├── day1_lesson1.py   ← lekcja 1.1
├── day1_lesson2.py   ← lekcja 1.2
└── ...
```

### 5. Prześlij do oceny

Gdy skończysz plik, napisz do asystenta:

```
Gotowe, sprawdź solutions/day1_lesson1.py
```

Asystent oceni Twój kod i powie co poprawić lub zaliczy lekcję.

---

## Struktura kursu

| Dzień | Temat | Lekcje |
|-------|-------|--------|
| **Dzień 1** | Klasy i instancje | 1.1 Czym są klasy · 1.2 `__init__` i `self` · 1.3 Atrybuty · 1.4 `__repr__` i `__str__` |
| **Dzień 2** | Metody i model danych | 2.1 Trzy rodzaje metod · 2.2 Alternatywne konstruktory · 2.3 Dunder methods · 2.4 Protokół sekwencji |
| **Dzień 3** | Dziedziczenie i kompozycja | 3.1 Dziedziczenie · 3.2 Kompozycja · 3.3 Abstrakcyjne klasy bazowe |
| **Dzień 4** | Wzorce i dobre praktyki | 4.1 `@property` · 4.2 `@dataclass` · 4.3 Zasady SOLID |

Szczegółowy plan z postępem: [`chapters/lessons.md`](chapters/lessons.md)

---

## Struktura plików

```
python-oop-course/
├── README.md               ← ten plik
├── AGENTS.md               ← instrukcje dla asystenta AI
├── CLAUDE.md               ← konfiguracja dla Claude Code
├── chapters/
│   ├── lessons.md          ← plan i postęp kursu
│   ├── day1/               ← materiały Dnia 1
│   ├── day2/               ← materiały Dnia 2
│   ├── day3/               ← materiały Dnia 3
│   └── day4/               ← materiały Dnia 4
└── solutions/              ← tu zapisujesz swoje rozwiązania
```

---

## Wskazówki

- **Nie pędź.** Każda lekcja to ~20–30 minut. Lepiej zrozumieć jedną lekcję dobrze niż przebiec przez cztery powierzchownie.
- **Pisz kod samodzielnie.** Kopiowanie rozwiązań mija się z celem – OOP trzeba przepisać ręcznie kilka razy żeby wejść w krew.
- **Pytaj asystenta.** Jeśli coś jest niejasne, powiedz: *„Nie rozumiem X, wyjaśnij inaczej"*. Asystent dostosuje wytłumaczenie.
- **Wracaj po poprawki.** Asystent nie zalicza za cenę – jeśli coś nie gra, wróć i popraw.

---

## Licencja

MIT – możesz używać, modyfikować i udostępniać materiały.
