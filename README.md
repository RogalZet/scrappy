# Monitoring cen i asortymentu konkurencji

Wewnętrzna aplikacja webowa, która codziennie zbiera publicznie dostępne ceny i dostępność produktów ze sklepów internetowych, łączy oferty tego samego produktu i zamienia je w pulpity, alerty oraz raporty. Rozwijałem ją podczas praktyk.

> **To repozytorium zawiera tylko opis.** Kod, dane i konfiguracja należą do firmy, w której odbywałem praktyki, dlatego ich tu nie ma. Z tego samego powodu pomijam nazwę firmy, marek i monitorowanych sklepów.

**Stack:** Python · FastAPI · PostgreSQL · Jinja2 · JavaScript (bez frameworka) · Playwright · httpx · BeautifulSoup · pytest · systemd

## Problem

Osoby odpowiedzialne za sprzedaż i produkt chcą wiedzieć, jak ich oferta wypada na tle rynku: kto zmienił cenę, co zniknęło ze sklepów i jakie pojawiły się nowości. Ręczne przeglądanie kilku sklepów i tysięcy ofert jest wolne i nie zostawia historii. Aplikacja zbiera te dane automatycznie i pokazuje, co wymaga uwagi.

## Mój wkład

Dołączyłem do projektu, który miał już działający skaner, schemat bazy i podstawowy panel. Pracowałem głównie nad warstwą analityczną, raportami i interfejsem:

- **Widoki analityczne:** przegląd rynku ze wskaźnikami i indeksem cenowym, analiza cenowa, karta produktu z historią cen, asortyment (nowości i wycofania).
- **Strumień alertów:** zmiany cen, dostępności i asortymentu na jednej liście, uporządkowanej według ważności i filtrowanej bez przeładowania strony.
- **Moduł raportów:** konfigurator z podglądem, własne szablony z bloków, historia, harmonogramy, alerty zdarzeniowe i wysyłka e-mailem. Domyślny układ mieści się na jednej stronie A4.
- **Kontrola jakości danych:** po każdym skanie system ocenia spadki liczby ofert, braki cen i podejrzane skoki cen, zanim ktoś wyciągnie z nich wnioski.
- **Zdrowie systemu:** skuteczność pobierania dla każdego źródła, rodzaje błędów i historia skanów.
- **Wspólny interfejs:** jeden układ aplikacji, motyw jasny i granatowy, wykresy SVG bez zewnętrznych bibliotek.
- **Prototyp analizy opinii klientów:** działa na wygenerowanych danych i jest tak oznaczony w aplikacji. Służył do oceny pomysłu, a nie do analizy prawdziwych opinii.

W pracy korzystałem z asystenta AI do programowania (Claude Code).

## Jak to działa

```mermaid
flowchart LR
    A["Sklepy internetowe"] --> B["Skaner<br/>httpx / Playwright"]
    B --> C["Ekstrakcja i normalizacja<br/>JSON-LD, HTML"]
    C --> D["Identyfikacja wariantu<br/>EAN lub klucz zastępczy"]
    D --> E[("PostgreSQL")]
    E --> F["Kontrola jakości skanu"]
    E --> G["Panel WWW<br/>FastAPI + Jinja2"]
    E --> H["Raporty i alerty<br/>zadania cykliczne"]
```

Nocny skan działa poza procesem panelu, więc długie pobieranie danych nie blokuje użytkowników. Każdy skan dopisuje nowe obserwacje zamiast nadpisywać stare, dzięki czemu powstaje historia cen.

## Ciekawsze problemy techniczne

**Ten sam produkt, różne nazwy.** Sklepy opisują produkty po swojemu, a część nie podaje kodu EAN. Tożsamość wariantu wyznacza więc EAN, a gdy go brakuje, klucz złożony z marki, rodziny produktu, koloru i rodzaju łączności. Jeśli dopasowanie jest niejednoznaczne, system nie zgaduje i tworzy osobny wariant.

**Niepełny skan wygląda jak zmiana na rynku.** Gdy jedno źródło zawiedzie, brakujące oferty przypominają masowe wycofanie produktów. Do analiz trafiają dlatego tylko kompletne skany, a osobna kontrola ostrzega o nietypowych różnicach względem poprzedniego.

**Pojedynczy skok ceny a błąd parsowania.** Duża zmiana ceny jednej oferty może być zwykłą promocją, ale wiele takich zmian naraz w jednym sklepie zwykle oznacza błąd odczytu. Ocena zależy więc od udziału podejrzanych zmian, a nie od pojedynczego przypadku.

**Półki cenowe bez sztywnych progów.** Granice segmentów wynikają z rozkładu cen w kategorii (jednowymiarowy k-means). Punkty startowe są stałe, więc te same dane zawsze dają ten sam podział, a wartości skrajne nie przesuwają progów.

**Raport na ekranie i na papierze.** Szeroką tabelę można na ekranie przewinąć, ale w druku nachodziła na sąsiednią sekcję. Przed wydrukiem skrypt mierzy zawartość i w razie potrzeby poszerza sekcję lub zagęszcza tabelę.

## Jakość i bezpieczeństwo

- Ponad 200 testów w pytest. Testy parserów działają offline na zapisanych próbkach stron, a testy bazodanowe na osobnej bazie PostgreSQL.
- Hasła haszowane algorytmem scrypt, sesje zapisane w bazie z możliwością unieważnienia, role użytkowników i dziennik zdarzeń.
- Przerwy między żądaniami i ponawianie z rosnącym odstępem, z uwzględnieniem nagłówka `Retry-After`.
- Zadania cykliczne i kopie zapasowe obsługiwane przez systemd.

## Czego się nauczyłem

- Wiarygodność danych trzeba sprawdzać, zanim trafią na wykres. Błędny odczyt potrafi wyglądać jak ciekawy wniosek.
- Dane demonstracyjne i krótki okres historii muszą być wyraźnie oznaczone w interfejsie, bo użytkownik nie zna ograniczeń źródła.
- Rozwijanie istniejącego systemu wymaga najpierw zrozumienia, dlaczego działa tak, a nie inaczej.
