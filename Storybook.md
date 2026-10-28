# Storybook i przykłady

**[Storybook online](https://slominskiwiktor.github.io/mdesign-react/)** działa w przeglądarce bez instalacji i konta. Lokalne uruchomienie opisuje [Instalacja](https://github.com/slominskiwiktor/mdesign-react/wiki/Instalacja).

![Komponenty w Storybooku](https://raw.githubusercontent.com/slominskiwiktor/mdesign-react/main/docs/images/components.webp)

## Znajdź i sprawdź komponent

1. Wybierz dział **Wspólne**, **Mobile**, **Desktop** lub **Landing**, albo wyszukaj nazwę komponentu.
2. Otwórz historię **Default**. To działający przykład komponentu.
3. W panelu **Controls** zmień etykietę, wariant, rozmiar lub stan. Dostępne opcje zależą od API komponentu.
4. Sprawdź powiązane historie: np. warianty, stan błędu, ładowanie lub disabled.
5. Otwórz dokumentację i skopiuj kod przykładu razem z importami oraz wymaganym rodzicem lub providerem.

Możesz zacząć od [Button](https://slominskiwiktor.github.io/mdesign-react/?path=/docs/core-button--docs) lub [TextField](https://slominskiwiktor.github.io/mdesign-react/?path=/docs/core-text-field--docs).

## Controls, API i zdarzenia

**Controls** opisują aktualne ustawienia przykładu. Kolumna wartości domyślnych w tabeli API opisuje wartości wynikające z implementacji komponentu. Wartość widoczna w Controls może celowo różnić się od domyślnej.

Pola i kontrolki z własnym stanem mają w przykładach obsługę callbacków. Obserwowane wywołania można zobaczyć w **Actions**. Skopiowany kod służy do zbudowania kompozycji we własnej aplikacji; podłącz do niego własny stan, zdarzenia i źródło danych.

Właściwość obrazu, jeśli jest dostępna w Controls, przyjmuje obiekt:

```json
{ "src": "/images/example.webp", "alt": "Opis ilustracji" }
```

Pusty `alt` oznacza obraz dekoracyjny. Adres obrazu musi być dostępny dla przeglądarki, w której działa podgląd.

## Dwa niezależne motywy

Motyw powłoki dokumentacji przełączysz przyciskiem słońca/księżyca. **Motyw komponentu** w toolbarze zmienia renderowany przykład. Zmiana wyglądu menu Storybooka nie oznacza zmiany motywu samego komponentu.

Mobile i portal mają jasne oraz ciemne warianty. Landing korzysta z własnej jasnej palety i zachowuje ją wewnątrz `LandingProvider`. [Motywy i tokeny](https://github.com/slominskiwiktor/mdesign-react/wiki/Motywy-i-tokeny) opisują ustawienia aplikacji.

## Szerokość i podgląd całego ekranu

Viewport w toolbarze zmienia wymiary iframe przykładu. Sprawdź wąski oraz szeroki wariant, długie etykiety i powiększenie tekstu. Samo obrócenie viewportu nie zastępuje testu responsywności w aplikacji.

[Showcase](https://slominskiwiktor.github.io/mdesign-react/showcase/#screens) pokazuje komponenty w pełnych kompozycjach ekranów. To przykłady UI, a nie połączona usługa administracji publicznej.

## Udostępnianie i aktualność

Skopiuj adres wybranej historii z paska przeglądarki, aby wskazać konkretny komponent. Przy zgłoszeniu błędu dołącz ten adres, ustawienia Controls, motyw, viewport i kroki odtworzenia.

Publiczny Storybook jest publikowany z `main` po pomyślnym CI. Może zawierać nowsze zmiany niż pobrane wydanie TGZ. Przy analizie różnicy podaj wersję paczki; [kod dla danego tagu](https://github.com/slominskiwiktor/mdesign-react/tags) jest odniesieniem do tego wydania.
