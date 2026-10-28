# Ikony i zasoby

## Wybór API ikony

| API            | Kiedy użyć                                                                                |
| -------------- | ----------------------------------------------------------------------------------------- |
| `NativeIcon`   | Krótkie, typowane nazwy wspólnych symboli, np. `search`, `check`, `close`                 |
| `OfficialIcon` | Konkretny identyfikator z katalogu ikon i jawne sterowanie rozmiarem/monochromatycznością |
| `PortalIcon`   | Aliasy używane przez komponenty portalu                                                   |
| `LandingIcon`  | Symbole używane przez landing                                                             |

Nazwy są typami TypeScript. Listę dla danego API znajdziesz w jego Controls i eksportach, np. `officialIconNames`. [Metryki ikon](https://github.com/slominskiwiktor/mdesign-react/blob/main/src/kit/official-icons/provenance.json) wskazują źródła, licencje i oznaczenia adaptacji.

## Ikona dekoracyjna

```tsx
import { Button, NativeIcon } from '@mdesign/react';
import '@mdesign/react/styles.css';

export function SearchAction() {
  return <Button icon={<NativeIcon name="search" />}>Szukaj</Button>;
}
```

Tekst przycisku opisuje działanie, więc ikona nie potrzebuje osobnego opisu. Ikony są domyślnie dekoracyjne. Gdy obraz sam niesie znaczenie, podaj `title`, np. `<NativeIcon name="check" title="Zakończone" />`.

W przycisku bez tekstu użyj `IconButton` i jego wymaganego `label`; sam `title` ikony nie zastępuje czytelnej nazwy kontrolki.

```tsx
import { IconButton, NativeIcon } from '@mdesign/react';
import '@mdesign/react/styles.css';

export function CloseAction() {
  return (
    <IconButton label="Zamknij">
      <NativeIcon name="close" />
    </IconButton>
  );
}
```

## Kolor i rozmiar

`NativeIcon` przyjmuje `size` w pikselach. Symbole monochromatyczne korzystają z `currentColor`, więc dziedziczą kolor tekstu. Wielokolorowe grafiki zachowują własną paletę. Nie wymuszaj monochromatyczności na każdej ilustracji.

`OfficialIcon` przyjmuje `size` jako liczbę lub wartość CSS oraz opcjonalne `monochrome`. Katalog nazw eksportuje `@mdesign/react/icons`. Dobierz symbol w Storybooku i użyj dokładnej typowanej nazwy, zamiast budować adres pliku na podstawie numeru.

## Własne ilustracje

Komponenty, które przyjmują obraz, opisują jego strukturę w tabeli API. Dla obiektów `LandingImage` podaj `src` i `alt`; puste `alt` służy dekoracji. Używaj własnego hostingu lub plików aplikacji, z poprawną bazową ścieżką po wdrożeniu.

Biblioteka zawiera neutralne grafiki demonstracyjne. Przed użyciem materiału w produkcie sprawdź jego metrykę i prawa do redystrybucji.

## Pochodzenie i licencje

Własny kod jest udostępniony na MIT; materiały osób trzecich zachowują własne licencje i informacje o autorach. Nie usuwaj tych not z redystrybucji. Praktyczne zestawienie zawierają [Licencje i pytania](https://github.com/slominskiwiktor/mdesign-react/wiki/Licencje-i-pytania), a dokładne pliki źródłowe i przypisania: [REFERENCES.md](https://github.com/slominskiwiktor/mdesign-react/blob/main/docs/REFERENCES.md) oraz [THIRD_PARTY_NOTICES.md](https://github.com/slominskiwiktor/mdesign-react/blob/main/THIRD_PARTY_NOTICES.md).
