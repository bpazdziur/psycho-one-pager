# Spec: widoczność nazwiska Paździur w Google

Data: 2026-12-30

## Problem i cel

Strona `https://psychoterapia.pazdziur.pl/` powinna być jednoznacznie powiązana z Martą Paździur, także gdy użytkownik wpisuje nazwisko bez znaków diakrytycznych. Ograniczone dane Search Console nie pozwalają ustalić przyczyny różnicy pozycji. Brak zapytań z nazwiskiem w raporcie nie dowodzi ich braku: Google pomija m.in. rzadkie zapytania ze względu na prywatność. Dotychczasowy HTML ma poprawne kodowanie UTF-8.

## Zakres zmian

- W `public/index.html` zastąpić niezdefiniowany typ Schema.org `Psychologist` grafem `Person`, `WebSite` i `Service`. Zachować poprawną, widoczną na stronie pisownię imienia i nazwiska, a wariant bez znaków diakrytycznych przekazać w `alternateName`.
- Rozdzielić dane osoby od danych usługi; zachować prawdziwe kwalifikacje (psychoterapeuta w trakcie certyfikacji), zweryfikowane odnośniki do istniejących profili oraz faktyczny zasięg usług online. Nie dodawać niepotwierdzonych tytułów, adresów ani opinii.
- Powiązać wydawcę witryny i usługodawcę z jednym stabilnym identyfikatorem `#marta-pazdziur`.
- Ustawić `og:site_name` zgodnie z nazwą `WebSite`. Usunąć zbędny `meta keywords`.
- Zachować UTF-8, `lang="pl"`, title, H1, canonical, meta description, robots.txt, CNAME i dotychczasowe adresy URL. Zaktualizować w sitemap.xml datę modyfikacji strony głównej; nie zmieniać polityki prywatności.
- Brak zmian w widocznej treści, układzie, CSS, JS, widżecie ZnanyLekarz i konfiguracji wdrożenia.

## Kryteria akceptacji

- JSON-LD można odczytać jako poprawny JSON, bez typu `Psychologist`; użyte typy i właściwości odpowiadają słownikowi Schema.org.
- `Person.name`, `familyName` oraz `alternateName` zachowują oba warianty pisowni. `sameAs` zawiera zgodny z istniejącą stroną link ZnanyLekarz oraz dotychczasowe profile.
- Nazwa `WebSite` jest spójna z `og:site_name`; referencje `@id` wskazują właściwą osobę.
- Strona główna zachowuje dotychczasowy tytuł, H1, canonical i zawartość `body`; sitemap wskazuje adres kanoniczny, a robots.txt pozwala na indeksowanie.
- Po wdrożeniu zweryfikować stronę w [Schema Markup Validator](https://validator.schema.org/) (nie ograniczać weryfikacji do obsługiwanych przez Google wyników rozszerzonych) i sprawdzić aktualną wersję URL w Search Console.

## Po wdrożeniu

1. W Search Console sprawdzić adres kanoniczny wybrany przez Google, indeksowalność i datę ostatniego skanowania. Wykonać test opublikowanego URL i poprosić o ponowne indeksowanie.
2. Ujednolicić nazwisko i linki do strony na ZnanyLekarz, Instagramie, Facebooku oraz na stronach rzeczywistych placówek. Jeżeli domena główna ma własną stronę, dodać z niej widoczny, opisowy link do subdomeny.
3. Po 30 dniach porównać dane Search Console z punktem odniesienia; sprawdzić zapytania zawierające `paździur` i `pazdziur`, ale nie traktować ukrytych zapytań jako zera. Sprawdzić również wyniki dla pełnego imienia i nazwiska oraz samego nazwiska.

## Poza zakresem

Migracja domeny, nowe strony i artykuły SEO, zakup linków, reklamy, zmiany zewnętrznych kont, dodatkowe zależności i automatyzacje. Dane strukturalne ułatwiają interpretację treści, ale nie gwarantują wyższej pozycji.

## Źródła

- https://schema.org/docs/full.html
- https://schema.org/Person
- https://schema.org/WebSite
- https://schema.org/Service
- https://developers.google.com/search/docs/appearance/site-names
- https://developers.google.com/search/docs/crawling-indexing/special-tags
- https://support.google.com/webmasters/answer/17011259
