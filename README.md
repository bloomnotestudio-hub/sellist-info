# Sellist — Dokumentacja integracji z Allegro REST API

**Nazwa aplikacji:** Sellist  
**Nazwa aplikacji testowej:** Sellist-Sandbox  
**Kategoria:** Integrator sprzedaży  
**Status:** W fazie rozwoju i testów  
**Ostatnia aktualizacja:** 11.12.2026

## 1. Informacje o aplikacji

Sellist to niezależna aplikacja internetowa typu SaaS, przeznaczona dla przedsiębiorców prowadzących sprzedaż na platformie Allegro.

Celem aplikacji jest usprawnienie codziennej obsługi sprzedaży poprzez integrację kont sprzedawców oraz centralizację procesów związanych z obsługą zamówień.

Integracja realizowana jest za pośrednictwem oficjalnego Allegro REST API, na podstawie uprawnień udzielonych przez użytkownika.

## 2. Funkcjonalności aplikacji

### Funkcjonalności zaimplementowane i znajdujące się w fazie testów

- Podłączanie i autoryzacja kont sprzedawców Allegro.
- Pobieranie i synchronizacja zamówień.
- Wyświetlanie szczegółów zamówień.
- Wyszukiwanie i filtrowanie zamówień.
- Prezentacja informacji o zakupionych produktach.
- Obsługa wielu kont sprzedażowych.
- Automatyczna i ręczna synchronizacja danych.

### Planowane funkcjonalności

- Obsługa przesyłek i etykiet wysyłkowych.
- Obsługa dokumentów sprzedażowych.

Kolejne funkcjonalności będą udostępniane stopniowo, po przeprowadzeniu odpowiednich testów i dostosowaniu zakresu uprawnień.

## 3. Autoryzacja i połączenie z Allegro

Sellist wykorzystuje OAuth 2.0 Authorization Code Flow z mechanizmem PKCE (S256).

Procedura podłączenia konta:

1. Użytkownik loguje się do aplikacji Sellist.
2. Przechodzi do sekcji integracji.
3. Wybiera opcję podłączenia konta Allegro.
4. Zostaje przekierowany na oficjalną stronę logowania Allegro.
5. Loguje się i udziela wymaganych uprawnień.
6. Po zakończeniu autoryzacji zostaje przekierowany do Sellist.
7. Po poprawnej weryfikacji połączenia aplikacja rozpoczyna synchronizację danych.

Sellist nie wymaga przekazywania hasła do konta Allegro bezpośrednio w aplikacji.

## 4. Wykorzystanie Allegro REST API i zakres uprawnień

Aktualny zakres integracji obejmuje następujące uprawnienia:

| Scope | Funkcjonalność | Zastosowanie |
|---|---|---|
| `allegro:api:profile:read` | Identyfikacja sprzedawcy | Odczyt danych autoryzowanego konta oraz weryfikacja jego tożsamości. |
| `allegro:api:orders:read` | Obsługa zamówień | Pobieranie zamówień, ich szczegółów, informacji o płatnościach, dostawie oraz zdarzeniach związanych z zamówieniami. |
| `allegro:api:sale:offers:read` | Informacje o produktach | Pobieranie danych ofert powiązanych z zamówieniami w celu prezentacji informacji o zakupionych produktach. |

Obecny zakres integracji obejmuje wyłącznie odczyt danych biznesowych z Allegro.

Aplikacja nie wykonuje na tym etapie operacji modyfikujących oferty, ceny, stany magazynowe ani zamówienia w serwisie Allegro.

## 5. Bezpieczeństwo i ochrona danych

Sellist wykorzystuje mechanizmy zabezpieczające dostęp do aplikacji oraz przetwarzanych danych, w szczególności:

- Szyfrowaną komunikację HTTPS.
- Uwierzytelnianie użytkowników.
- Uwierzytelnianie wieloskładnikowe (MFA).
- Kontrolę uprawnień użytkowników.
- Szyfrowane przechowywanie tokenów OAuth.
- Separację danych oraz autoryzacji poszczególnych sprzedawców.
- Rejestrowanie istotnych zdarzeń związanych z bezpieczeństwem.

Dane pozyskiwane z Allegro są wykorzystywane w zakresie niezbędnym do realizacji funkcjonalności na rzecz autoryzowanego sprzedawcy.

Komunikacja z Allegro REST API uwzględnia obowiązujące limity zapytań, obsługę błędów oraz identyfikację aplikacji za pomocą dedykowanego nagłówka User-Agent.

## 6. Aktualny status i ograniczenia

Sellist znajduje się obecnie w fazie rozwoju oraz testów technicznych.

Podstawowe funkcjonalności integracji zostały zaimplementowane i poddane testom lokalnym. Aktualnie przygotowywana jest ich weryfikacja w środowisku Allegro Sandbox.

Aplikacja nie została jeszcze udostępniona komercyjnie.

Funkcjonalności wymagające dodatkowych uprawnień lub wykonywania operacji zapisu za pośrednictwem Allegro REST API nie są dostępne w obecnym zakresie testowym.

## 7. Uzyskanie dostępu do aplikacji

Aplikacja działa w przeglądarce internetowej i nie wymaga instalacji dodatkowego oprogramowania.

Publiczna rejestracja użytkowników nie jest obecnie dostępna.

Po zakończeniu przygotowania środowiska testowego dostęp na potrzeby weryfikacji integracji przez zespół Allegro może zostać udostępniony indywidualnie, po kontakcie z osobą odpowiedzialną za aplikację.

## 8. Scenariusze weryfikacji integracji

Po udostępnieniu środowiska testowego możliwe będzie przeprowadzenie następujących scenariuszy.

### Autoryzacja konta

1. Zalogować się do Sellist.
2. Przejść do sekcji integracji.
3. Podłączyć konto sprzedawcy Allegro Sandbox.
4. Udzielić wymaganych uprawnień.
5. Zweryfikować poprawność połączenia i identyfikacji konta.

### Synchronizacja zamówień

1. Podłączyć konto zawierające zamówienia testowe.
2. Przejść do sekcji „Zamówienia”.
3. Uruchomić synchronizację.
4. Zweryfikować listę zamówień i ich szczegóły.
5. Sprawdzić informacje o produktach powiązanych z zamówieniami.

### Aktualizacja danych

1. Utworzyć nowe zamówienie testowe w Allegro Sandbox.
2. Zweryfikować jego pojawienie się w Sellist.
3. Zmienić status zamówienia w Allegro Sandbox.
4. Zweryfikować aktualizację danych w aplikacji.

### Obsługa wielu kont

1. Podłączyć dodatkowe konto sprzedawcy Allegro Sandbox należące do tej samej organizacji.
2. Zweryfikować dostępność zamówień z podłączonych kont.
3. Sprawdzić poprawność filtrowania zamówień według konta sprzedażowego.

## 9. Warunki przeprowadzenia testów

Do przeprowadzenia weryfikacji wymagane są:

- Dostęp do środowiska testowego Sellist.
- Konto sprzedawcy Allegro Sandbox.
- Udzielenie wymaganych uprawnień OAuth.
- Testowe oferty i zamówienia na podłączonym koncie.
- Dodatkowe konto sprzedawcy w przypadku weryfikacji obsługi wielu kont.

Testy przeprowadzane są z wykorzystaniem danych testowych.

## 10. Kontakt

**Nazwa produktu:** Sellist  
**Kontakt techniczny:** [UZUPEŁNIJ ADRES E-MAIL]

W sprawach dotyczących integracji, weryfikacji aplikacji, bezpieczeństwa oraz współpracy z Allegro REST API prosimy o kontakt drogą elektroniczną.

---

© 2026 Sellist. Wszelkie prawa zastrzeżone.

Sellist jest niezależnym oprogramowaniem integrującym się z platformą Allegro za pośrednictwem oficjalnego Allegro REST API.
