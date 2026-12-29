# Todo — poza kodem

## Google Analytics 4 (GA4)

Na stronie wciąż jest **Universal Analytics** (`UA-161527395-1`) — Google już nie zbiera nowych danych z UA. Żeby znów mieć raporty:

1. Wejdź na [Google Analytics](https://analytics.google.com/) na konto powiązane z Samopałem.
2. **Admin** → utwórz **właściwość GA4** (lub użyj kreatora „Upgrade to GA4”, jeśli Google jeszcze go pokazuje przy starym UA).
3. W właściwości GA4: **Strumienie danych** → Web → URL `https://samopal.pl` → skopiuj **Measurement ID** (`G-XXXXXXXX`).
4. W kodzie podmień w `src/layouts/BaseLayout.astro`:
   - `gtag/js?id=UA-161527395-1` → `gtag/js?id=G-XXXXXXXX`
   - `gtag('config', 'UA-161527395-1')` → `gtag('config', 'G-XXXXXXXX')`
5. Zbuduj / wdróż stronę i sprawdź **Reports → Realtime** (otwórz samopal.pl w drugiej karcie).
6. Opcjonalnie: powiąż **Search Console**, włącz enhanced measurement, oznacz konwersje (np. klik w `mailto:` / „Impreza dla firmy”).
7. Zaktualizuj wzmiankę o identyfikatorze UA w `/rodo`, gdy przejdziesz na GA4.

## Galeria

Komponent `src/components/Gallery.astro` czyta pliki z `public/gallery/` i pokazuje je na `/imprezy-firmowe`.

1. Wrzuć zdjęcia do `public/gallery/` (`.jpg` / `.jpeg` / `.png` / `.webp` / `.gif`).
2. Nazwy plików sortuj sensownie (`01-….jpg`, `02-….jpg`…) — kolejność = sort alfabetyczny PL.
3. Bez plików widać placeholder „Tu będą zdjęcia…”.
4. Docelowo: lepsze `alt` per zdjęcie (dziś wspólny tekst „Impreza Samopał”) — np. mapa nazw → opis w komponencie.
5. Unikaj ogromnych oryginałów z aparatu; webp/jpeg ~1600–2000 px szerokości wystarczy.
