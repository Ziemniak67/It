# IT HUB — Android

Natywny starter aplikacji Android w Kotlinie + Jetpack Compose.

## Funkcje w tym projekcie
- lokalna baza Room na artykuły i źródła;
- pobieranie kanałów RSS/Atom bezpośrednio na telefon;
- cykliczna synchronizacja przez WorkManager (domyślnie co 6 godzin);
- pobieranie strony artykułu i próba wyodrębnienia pełnej treści oraz obrazu przez Jsoup;
- zakładki: Wszystkie, Ważne, Zapisane, Źródła, Ustawienia;
- motyw jasny/ciemny;
- otwieranie oryginalnego artykułu w przeglądarce, gdy ekstrakcja treści się nie powiedzie.

## Uruchomienie
1. Otwórz folder projektu w Android Studio (wersja obsługująca AGP 8.7.3).
2. Poczekaj na synchronizację Gradle.
3. Uruchom na urządzeniu lub emulatorze z Androidem 8.0+.

## Ważne ograniczenia
- Projekt nie zawiera jeszcze 2000 zweryfikowanych kanałów. Lista startowa jest mała i można ją rozszerzać przez `FeedRepository.seedFeeds()`.
- Nie wszystkie wydawnictwa udostępniają pełny tekst w RSS ani pozwalają na jego automatyczne pobranie. Ekstrakcja strony jest próbą best-effort; w takim przypadku aplikacja zachowuje link do oryginału.
- WorkManager wykonuje zadania okresowe z ograniczeniami Androida; interwał 6 godzin jest minimalnym interwałem okresowym, ale system może przesunąć wykonanie.
- Tłumaczenie nie jest jeszcze podłączone. Tłumaczenie wysokiej jakości wymaga silnika/API lub modelu lokalnego; ten starter nie wysyła treści do zewnętrznej usługi.
- Zdjęcia są pokazywane w artykule przez URL źródła. Trwałe pobieranie wszystkich obrazów do offline należy dodać z kontrolą limitu pamięci i praw wydawców.
- Pełne pobieranie treści powinno respektować regulaminy, prawa autorskie, robots.txt i ograniczenia wydawców. Aplikacja zapisuje treści dostępne publicznie, nie omija paywalli ani logowania.

## Dodawanie źródeł
W `FeedRepository.kt`, w funkcji `seedFeeds()`, dodaj element `FeedEntity(name, url, category, enabled = true)`. Przed masowym dodaniem 2000 kanałów należy sprawdzić poprawność i unikalność adresów.


## Limity pamięci i automatyczne usuwanie
- Artykuły są automatycznie usuwane po 14 dniach od pobrania na telefon (liczone od `fetchedAt`).
- Baza ma dodatkowy limit 3000 artykułów; po przekroczeniu usuwa najstarsze wpisy.
- Pamięć podręczna zdjęć Coil ma limit 100 MiB; Android może ją również samodzielnie wyczyścić.
- Sprzątanie uruchamia się po synchronizacji, również przy automatycznej synchronizacji w tle.
- W tej wersji retencja 14 dni obejmuje także artykuły zapisane w zakładce „Zapisane”.
