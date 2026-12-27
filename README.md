# Zadanie-Z-Zajec-21-12

## Opis projektu

Projekt powstał w ramach zadania UX z dnia 21.12. Zadanie polegało na zaprojektowaniu w Figmie formularza według wytycznych WCAG na poziomie AA i na opisaniu, jakie wytyczne spełnia. Zrobiłem formularz rejestracji konta.

## 1. Formularz rejestracji

Formularz ma cztery pola (imię i nazwisko, e-mail, hasło, powtórz hasło), zgodę na regulamin i przycisk „Zarejestruj się”.

![Formularz rejestracji](01-rejestracja-default.png)

## 2. Stan błędu i fokus

Tutaj ktoś wpisał zły e-mail i za krótkie hasło:

- Na górze jest lista błędów
- Pod polem jest napisane, co trzeba poprawić
- Na pierwszym polu widać fokus, czyli wygląd pola przy przechodzeniu klawiszem Tab

![Stan błędu, fokus i walidacja](02-stany-blad-focus-walidacja.png)

## 3. Jakie wytyczne spełnia

- Kontrast tekstu (1.4.3): główny tekst ma 17,8:1, szary 7,5:1, a minimum to 4,5:1
- Ramki pól (1.4.11): mają 4,7:1, a minimum to 3:1
- Nie tylko kolor (1.4.1): przy błędzie jest też ikona i tekst
- Fokus (2.4.7): aktywne pole ma grubą niebieską ramkę
- Duże pola i przyciski (2.5.8): mają 48 px wysokości, a minimum to 24 px
- Nazwy pól (3.3.2): są zawsze nad polem i nie znikają podczas pisania
- Błędy (3.3.1, 3.3.3): widać, gdzie jest błąd i jak go poprawić

## 4. Dokumentacja

Osobna strona z dokładnym opisem: kolory, kolejność Tab i wskazówki do kodu (HTML / ARIA).

![Dokumentacja WCAG 2.2 AA](03-dokumentacja-wcag.png)

## Użyte narzędzia

- Figma – projekt formularza i dokumentacji
- Google Antigravity – pomoc AI przy pracy

## Pliki projektu

- `Zadanie-UX-21.pdf` – cały projekt z Figmy (3 strony)
- `01-rejestracja-default.png` – formularz przed wypełnieniem
- `02-stany-blad-focus-walidacja.png` – stan błędu, fokus i walidacja hasła
- `03-dokumentacja-wcag.png` – opis wytycznych WCAG 2.2 AA
