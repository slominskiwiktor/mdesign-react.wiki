# Jakość, dostępność i współpraca

## Sprawdzenie własnej aplikacji

Zacznij od działającego przykładu w Storybooku, a następnie sprawdź pełny widok z własnymi danymi. Połączenie poprawnych komponentów może nadal tworzyć nieczytelny formularz, błędną kolejność fokusu lub niepoprawną hierarchię nagłówków.

Przed wdrożeniem widoku sprawdź:

- obsługę przez Tab, Shift+Tab, Enter, Spację i Escape tam, gdzie przewiduje je kontrolka;
- widoczny fokus, wejście do dialogu i powrót fokusu po zamknięciu;
- etykiety pól, informacje o błędzie i komunikaty zmiany stanu;
- długie teksty, pustą listę, loading, disabled i błąd pobierania danych;
- wąski ekran, powiększenie tekstu oraz jasny i ciemny motyw;
- czytnik ekranu w docelowej przeglądarce i systemie.

Automatyczna kontrola a11y uruchamia skonfigurowane reguły. Jej pozytywny wynik nie jest certyfikatem WCAG ani pełnym testem technologii asystujących. Przegląd ręczny dotyczy całej aplikacji, nie tylko pojedynczego przycisku.

## Praca nad biblioteką

Po zainstalowaniu zależności uruchom podstawową kontrolę:

```sh
bun run verify
```

Obejmuje lint, formatowanie, typy, tokeny, narzędzia, mapy API, generowane historie i testy jednostkowe. Testy renderowania w Chromium są oddzielne:

```sh
bun run -- playwright install chromium
bun run test:browser
bun run test:stories
```

Na Linuxie może być potrzebna instalacja zależności systemowych przez `bun run -- playwright install --with-deps chromium`.

| Zmiana                                  | Dodatkowe sprawdzenie                                                    |
| --------------------------------------- | ------------------------------------------------------------------------ |
| Zachowanie komponentu                   | Regresja odtwarzająca błąd oraz odpowiednie testy browser/stories        |
| Wygląd lub układ                        | Przegląd wizualny i porównanie właściwych zatwierdzonych baseline        |
| Eksporty, typy, style lub zasoby paczki | `bun run pack:lib` i `bun run verify:package`                            |
| Showcase lub dokumentacja explorer      | Build showcase przed Storybookiem; test produkcyjnego explorer           |
| Tokeny                                  | Generowanie, `tokens:check`, `test:tokens` i przegląd właściwych motywów |

## Build i lokalny podgląd

```sh
bun run build
bun run preview
```

Podgląd statycznego Storybooka działa na `http://localhost:4173`. `bun run test:explorer` wymaga gotowego builda i działającego serwera. Showcase z HMR uruchomisz osobno przez `bun run dev:showcase` na porcie 5174; zmiana jego źródeł nie przebudowuje automatycznie statycznej kopii w Storybooku.

## Obrazy referencyjne i CI

CI sprawdza źródła, coverage jednostkowe, produkcyjne buildy, paczkę w niezależnych konsumentach React 18/19, testy Chromium, historie i zatwierdzone porównania obrazu. Wynik konkretnej zmiany znajdziesz w [Actions](https://github.com/slominskiwiktor/mdesign-react/actions).

`bun run test:visual:retained` porównuje 108 zatwierdzonych obrazów oraz sprawdza czułość comparatora. Baseline wymagają środowiska Darwin Intel. Pełne `test:visual` obejmuje również przypadki oczekujące na zatwierdzone obrazy. Nie aktualizuj wzorców zbiorczo tylko dlatego, że test jest czerwony; obejrzyj poprzedni obraz, actual i diff oraz przyczynę zmiany.

## Zgłoszenie błędu i poprawki

W [Issue](https://github.com/slominskiwiktor/mdesign-react/issues/new/choose) podaj wersję, przeglądarkę, motyw, viewport, kroki odtworzenia oraz oczekiwany wynik. Dołącz minimalną kompozycję z danymi testowymi. Przed większą zmianą uzgodnij zakres w Issue.

Pull request powinien opisywać problem, wynik zmiany i wykonane sprawdzenia. Zmianę publicznego API uzupełnij o działający przykład, opisy i wynik właściwego generatora. Zasady udziału i licencjonowania wkładu opisuje [CONTRIBUTING.md](https://github.com/slominskiwiktor/mdesign-react/blob/main/CONTRIBUTING.md).

Podatności zgłaszaj przez [prywatny formularz](https://github.com/slominskiwiktor/mdesign-react/security/advisories/new), zgodnie z [SECURITY.md](https://github.com/slominskiwiktor/mdesign-react/blob/main/SECURITY.md). Nie dołączaj tokenów, haseł ani danych osobowych do publicznych zgłoszeń.
