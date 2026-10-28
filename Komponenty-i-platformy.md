# Komponenty i platformy

Wybierz powierzchnię przed składaniem widoku. Wspólne komponenty dostosowują się do kontekstu web/mobile, a elementy portalu i landingu mają osobne API oraz style.

| Punkt wejścia            | Zastosowanie                                             | Kontekst                             |
| ------------------------ | -------------------------------------------------------- | ------------------------------------ |
| `@mdesign/react`         | Wspólne kontrolki, karty, nawigacja, eksporty biblioteki | `data-platform="web"` lub `"mobile"` |
| `@mdesign/react/mobile`  | Mobilne pola, treści, nakładki, daty i kody              | Mobilne poddrzewo aplikacji          |
| `@mdesign/react/portal`  | Formularze, tabele, kalendarze, shell i dialogi portalu  | Web i odpowiedni motyw               |
| `@mdesign/react/landing` | Publiczna strona informacyjna                            | `LandingProvider`                    |
| `@mdesign/react/icons`   | Katalog `OfficialIcon` i nazwy ikon                      | Własny kolor i rozmiar               |

W każdym przypadku importuj `@mdesign/react/styles.css` w aplikacji. [Spis komponentów](https://github.com/slominskiwiktor/mdesign-react/blob/main/docs/COMPONENT-COVERAGE.md) zawiera 186 pozycji publicznego API, a Storybook pokazuje ich stany i kompozycje.

## Wspólne komponenty w mobile

```tsx
import { Button, TextField } from '@mdesign/react';
import '@mdesign/react/styles.css';

export function MobileSearch() {
  return (
    <section data-platform="mobile" data-theme="light">
      <TextField label="Szukaj usługi" name="service" />
      <Button variant="secondary">Wyszukaj</Button>
    </section>
  );
}
```

Kontekst zmienia m.in. font, promienie i role kolorów. Nie dodaje automatycznie routingu ani logiki wyszukiwania. Dla wyspecjalizowanych wzorców mobilnych wybierz komponenty z działu Mobile.

## Portal

```tsx
import { PortalHeader, PortalPanel } from '@mdesign/react/portal';
import '@mdesign/react/styles.css';

export function AccountPage() {
  return (
    <div data-platform="web" data-theme="light">
      <PortalHeader brand="Moja aplikacja" brandHref="/" />
      <main>
        <PortalPanel heading={<h1>Dane kontaktowe</h1>}>
          <p>Treść strony korzystającej z komponentów portalu.</p>
        </PortalPanel>
      </main>
    </div>
  );
}
```

`PortalHeader` przyjmuje własną markę i akcje. `PortalPanel` może być także zwijany. W rozbudowanych widokach sprawdź `PortalShell`, nawigację oraz ich przykłady w dziale Desktop. Odpowiednią hierarchię nagłówków ustala aplikacja.

## Landing

```tsx
import { LandingLink, LandingProvider } from '@mdesign/react/landing';
import '@mdesign/react/styles.css';

export function InformationPage() {
  return (
    <LandingProvider>
      <h1>Informacje o projekcie</h1>
      <p>Opis własnej aplikacji i jej funkcji.</p>
      <LandingLink href="/kontakt">Kontakt</LandingLink>
    </LandingProvider>
  );
}
```

Provider ustawia jasny kontekst, font Lato i kontrolę ruchu. Do nawigacji używaj linku z prawidłowym adresem; do działania, które nie zmienia strony, przycisku i callbacku.

## Stan i elementy złożone

Jeśli przekazujesz wartość controlled, aktualizuj ją w odpowiadającym callbacku. Dla pola tekstowego to np. `value` i `onChange`; dla dialogu lub panelu sprawdź `open` i `onOpenChange`. Nie przekazuj stałego `value`, oczekując lokalnej edycji.

Części dialogu, tabów czy formularza mogą wymagać rodzica i sąsiednich elementów. Skopiuj całą kompozycję ze Storybooka, zamiast renderować sam nagłówek lub akcje bez kontekstu. Właściwości konkretnego komponentu opisuje jego tabela API.

Aplikacja dostarcza dane, reguły biznesowe, routing i integracje. Kontrolki plików oraz formularzy nie zastępują walidacji po stronie serwera ani kontroli uprawnień.
