# Licencje i pytania

## Czy to oficjalna biblioteka mObywatela?

Nie. mDesign React jest niezależnym projektem inspirowanym interfejsami mObywatela. Nie jest powiązany z Ministerstwem Cyfryzacji ani Centralnym Ośrodkiem Informatyki. Podobieństwo interfejsu nie oznacza integracji z usługami państwowymi ani zatwierdzenia aplikacji.

## Czy biblioteka udostępnia logowanie, dokumenty lub weryfikację tożsamości?

Dostarcza komponenty interfejsu. Nie uwierzytelnia użytkowników, nie wydaje dokumentów i nie sprawdza ich ważności. Karty oraz przykładowe ekrany korzystają z treści demonstracyjnych. Aplikacja konsumenta odpowiada za dane, serwer, routing, uprawnienia i zabezpieczenia.

## Na jakiej licencji jest kod?

Własny kod mDesign jest na [MIT](https://github.com/slominskiwiktor/mdesign-react/blob/main/LICENSE), © 2026 Wiktor Słomiński. Licencja pozwala korzystać z kodu, zmieniać go i redystrybuować, również w zastosowaniach komercyjnych, z zachowaniem wymaganej noty. Przeczytaj tekst licencji, w tym warunki i wyłączenie gwarancji.

Materiały osób trzecich zachowują swoje licencje. MIT własnego kodu nie zastępuje not dostarczonych z fontami, ikonami lub zależnościami.

| Materiał                               | Gdzie sprawdzić przypisanie                                                                                                                     |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Natywne ikony COI i ich adaptacje      | [Licencja COI](https://github.com/slominskiwiktor/mdesign-react/blob/main/src/kit/native-icons/LICENSE-COI-MIT-PL.txt) i metryki katalogów ikon |
| Open Sans i Lato                       | Teksty OFL oraz [THIRD_PARTY_NOTICES.md](https://github.com/slominskiwiktor/mdesign-react/blob/main/THIRD_PARTY_NOTICES.md)                     |
| Lucide i odziedziczone symbole Feather | Zachowane informacje ISC/MIT w zestawieniu licencji                                                                                             |
| Pozostałe adaptacje i zależności       | [Zestawienie autorów, zakresów i licencji](https://github.com/slominskiwiktor/mdesign-react/blob/main/THIRD_PARTY_NOTICES.md)                   |
| Ilustracje i grafiki demonstracyjne    | Metryki przy odpowiednich katalogach zasobów                                                                                                    |

Dokładne pochodzenie materiałów i przypięte rewizje opisuje [REFERENCES.md](https://github.com/slominskiwiktor/mdesign-react/blob/main/docs/REFERENCES.md). Nie zakładaj licencji na podstawie samego adresu strony lub nazwy pliku.

## Czy mogę dodać własną markę i grafiki?

Takie właściwości udostępniają odpowiednie komponenty, np. `brand` w `PortalHeader` oraz obiekty obrazów w komponentach landingu. Używaj materiałów, do których masz odpowiednie prawa. Nazwa i logo projektu nie potwierdzają oficjalnego statusu własnej aplikacji.

Zasady przyjmowania zmian w tym repozytorium wykluczają podszywanie się pod administrację publiczną, fałszowanie dokumentów i wyłudzanie danych. Są opisane w [CONTRIBUTING.md](https://github.com/slominskiwiktor/mdesign-react/blob/main/CONTRIBUTING.md) i nie zmieniają tekstu MIT.

## Czy potrzebuję płatnego hostingu lub klucza API, żeby zobaczyć bibliotekę?

Publiczny [Storybook](https://slominskiwiktor.github.io/mdesign-react/) nie wymaga konta, instalacji ani klucza API. Lokalny Storybook również nie korzysta z klucza API. Własna aplikacja może mieć osobne wymagania wynikające z jej usług i integracji.

## Czy mogę zainstalować pakiet z npm?

Obecnie projekt dystrybuuje TGZ w [GitHub Releases](https://github.com/slominskiwiktor/mdesign-react/releases), a nie pakiet w rejestrze npm. [Instrukcja instalacji](https://github.com/slominskiwiktor/mdesign-react/wiki/Instalacja) pokazuje użycie archiwum oraz budowanie go ze źródeł.

## Dlaczego dokumentacja jest również w katalogu docs?

Pliki w repozytorium są wersjonowane razem z implementacją i trafiają do odpowiednich wydań. Wiki pomaga znaleźć temat i rozpocząć pracę; `docs` opisuje szczegóły konkretnej wersji. Usunięcie `docs` pozbawiłoby użytkowników starszych wydań pasującej dokumentacji.

## Gdzie zgłaszać błędy i podatności?

Błędy i propozycje: [Issues](https://github.com/slominskiwiktor/mdesign-react/issues/new/choose). Potencjalne podatności: [prywatne zgłoszenie](https://github.com/slominskiwiktor/mdesign-react/security/advisories/new). Szczegóły niezałatanej podatności powinny pozostać w prywatnym kanale zgodnie z [SECURITY.md](https://github.com/slominskiwiktor/mdesign-react/blob/main/SECURITY.md).
