# Instalacja i pierwszy komponent

## Użycie gotowego wydania

Pakiet jest udostępniany jako archiwum TGZ w [GitHub Releases](https://github.com/slominskiwiktor/mdesign-react/releases). Nie jest obecnie publikowany w rejestrze npm.

1. Pobierz archiwum `mdesign-react-1.0.0.tgz` oraz `SHA256SUMS` z [wydania 1.0.0](https://github.com/slominskiwiktor/mdesign-react/releases/tag/v1.0.0).
2. Umieść oba pliki w tym samym katalogu i sprawdź archiwum:

   ```sh
   shasum -a 256 -c SHA256SUMS
   ```

3. W swojej aplikacji React zainstaluj pobrany plik. Dostosuj ścieżkę do miejsca, w którym go zapisałeś:

   ```sh
   npm install ./vendor/mdesign-react-1.0.0.tgz
   ```

Możesz użyć menedżera pakietów aplikacji, np. `bun add ./vendor/mdesign-react-1.0.0.tgz`. React i React DOM są zależnościami peer; wspierany zakres to React 18.3.1 oraz 19.x. Używaj zgodnych wersji obu pakietów.

## Pierwszy widok

Importuj publiczne style raz, np. w pliku wejściowym aplikacji:

```tsx
import { Button, Card, TextField } from '@mdesign/react';
import '@mdesign/react/styles.css';

export function ContactForm() {
  return (
    <div data-platform="web" data-theme="light">
      <Card title="Dane kontaktowe">
        <form onSubmit={(event) => event.preventDefault()}>
          <TextField label="Adres e-mail" name="email" type="email" autoComplete="email" required />
          <Button type="submit">Zapisz</Button>
        </form>
      </Card>
    </div>
  );
}
```

Ten przykład zatrzymuje wysłanie formularza i nie zapisuje danych. W aplikacji zastąp `onSubmit` własną obsługą. `Button` domyślnie ma `type="button"`; dla wysłania formularza podaj `type="submit"`.

Nie importuj plików z `src/kit` ani `dist/lib` bezpośrednio. Korzystaj z punktów wejścia `@mdesign/react`, `/mobile`, `/portal`, `/landing` i `/icons` oraz eksportu stylów. [Dobór kontekstu](https://github.com/slominskiwiktor/mdesign-react/wiki/Komponenty-i-platformy) wpływa na geometrię i kolory.

## Uruchomienie źródeł

Do pracy nad biblioteką użyj Node 22.23.3 z `.nvmrc` i Bun 1.4.4 z `package.json`:

```sh
git clone https://github.com/slominskiwiktor/mdesign-react.git
cd mdesign-react
bun install --frozen-lockfile
bun run dev
```

Storybook będzie dostępny na `http://localhost:5173`. Nie potrzebuje konta ani klucza API.

Aby utworzyć własne TGZ z bieżącego checkoutu:

```sh
bun run pack:lib
```

Archiwum trafi do `artifacts/current/`. Numer wersji i nazwę pliku określa `package.json`. Przed przekazaniem własnego builda sprawdź `bun run verify:package`.

## Gdy coś nie działa

| Objaw                                            | Sprawdź                                                                             |
| ------------------------------------------------ | ----------------------------------------------------------------------------------- |
| Kontrolki nie mają stylów                        | Czy aplikacja importuje `@mdesign/react/styles.css`?                                |
| Wygląd mobilny przypomina web                    | Czy wspólne komponenty są wewnątrz `data-platform="mobile"`?                        |
| Landing nie ma właściwej typografii              | Czy otacza go `LandingProvider`?                                                    |
| TypeScript nie widzi eksportu                    | Czy używasz punktu wejścia i wersji opisanych w dokumentacji wydania?               |
| Zainstalowana paczka nie zawiera ostatnich zmian | Zbuduj nowe TGZ i ponownie zainstaluj ten plik; stary plik nie aktualizuje się sam. |

Pełne wymagania builda i weryfikacji: [DEVELOPMENT.md](https://github.com/slominskiwiktor/mdesign-react/blob/main/docs/DEVELOPMENT.md).
