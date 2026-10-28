# Motywy i tokeny

## Motyw poddrzewa

Wspólne komponenty korzystają z atrybutów `data-platform` oraz `data-theme`. Ustawiaj je na wspólnym rodzicu:

```tsx
import { Button } from '@mdesign/react';
import '@mdesign/react/styles.css';

export function DarkPanel() {
  return (
    <section data-platform="web" data-theme="dark">
      <Button>Kontynuuj</Button>
    </section>
  );
}
```

`data-theme="light"` i `"dark"` są jawnym wyborem. Jeśli chcesz wybierać motyw zgodnie z preferencją systemu lub ustawieniem konta, aplikacja powinna ustawić odpowiedni atrybut. Sam przełącznik powłoki Storybooka nie jest częścią biblioteki.

| Powierzchnia         | Typografia i geometria            | Motywy                                                      |
| -------------------- | --------------------------------- | ----------------------------------------------------------- |
| Wspólne web i portal | Open Sans, role webowe            | Jasny i ciemny; ciemny portal jest rozszerzeniem biblioteki |
| Mobile               | Font systemowy, geometria mobilna | Jasny i ciemny                                              |
| Landing              | Lato, własne odstępy i role       | Jasna paleta wewnątrz `LandingProvider`                     |

## Własne kolory w aplikacji

Nadpisuj zmienne w ograniczonym obszarze. Nie zmieniaj globalnie wszystkich przycisków, jeżeli dotyczy to tylko jednej sekcji. Przykład dla wspólnego przycisku w jasnym mobile:

```tsx
import { Button } from '@mdesign/react';
import '@mdesign/react/styles.css';
import './application-theme.css';

export function BrandedAction() {
  return (
    <section className="application-theme" data-platform="mobile" data-theme="light">
      <Button>Kontynuuj</Button>
    </section>
  );
}
```

```css
.application-theme[data-platform='mobile'][data-theme='light'] {
  --m-brand: #0f6b5a;
  --m-brand-hover: #0b5749;
  --m-brand-pressed: #084437;
  --m-on-brand: #ffffff;
}
```

Sprawdź kontrast etykiety oraz stany hover, focus, pressed, disabled i loading. Role używane przez webowe warianty przycisków mogą być inne, np. `--m-prime-brand`. Przed nadpisaniem sprawdź [bindings i CSS komponentu](https://github.com/slominskiwiktor/mdesign-react/blob/main/docs/TOKENS.md). Zmiana jednej zmiennej nie oznacza zmiany wszystkich trzech systemów wizualnych.

## Tokeny w źródłach biblioteki

Źródłem typowanych tokenów oraz ich powiązań CSS jest [`src/kit/tokens.json`](https://github.com/slominskiwiktor/mdesign-react/blob/main/src/kit/tokens.json). Wartości używają `$type` i `$value`; sekcja `css.files` wskazuje selektory i zmienne, do których trafiają.

Po zmianie tokenów:

```sh
bun run tokens:generate
bun run tokens:check
bun run test:tokens
```

Do zmiany dołącz źródło i wygenerowane pliki. `tokens:check` porównuje wynik bez zapisu i zgłasza różnicę. Nie edytuj ręcznie `src/kit/generated/`.

## Eksport do narzędzi projektowych

Pakiet udostępnia `@mdesign/react/tokens.dtcg.json` oraz `@mdesign/react/tokens.json`. Pierwszy eksport zawiera typowane grupy i aliasy w formacie DTCG. Drugi zachowuje także starsze dane i metryki; nie wszystkie jego pola sterują CSS.

Generator obsługuje typy używane przez mDesign, a nie dowolną konfigurację dokumentu DTCG. Kolory mobile, web i landing mają różne role. Dokładny kontrakt i pliki wynikowe opisuje [TOKENS.md](https://github.com/slominskiwiktor/mdesign-react/blob/main/docs/TOKENS.md).
