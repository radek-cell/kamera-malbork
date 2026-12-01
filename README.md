# Kamera Malbork — wersja na iPhone'a (aplikacja webowa)

Ta sama aplikacja co na Androidzie, jako strona, którą dodaje się do ekranu początkowego iPhone'a/iPada.
Safari odtwarza strumień HLS sam (bez dodatkowych bibliotek). W innych przeglądarkach
(Chrome/Firefox na komputerze) używana jest biblioteka `hls.js` z tego folderu.

## Pliki

`index.html` (cała aplikacja), `manifest.webmanifest`, ikony `apple-touch-icon.png`, `icon-192.png`,
`icon-512.png`, `hls.min.js`. Wszystkie muszą leżeć razem w jednym folderze na serwerze.

## Wrzucenie do internetu (raz)

iPhone potrzebuje adresu https, więc folder trzeba gdzieś opublikować, np.:

- **Netlify Drop** — https://app.netlify.com/drop → przeciągnij folder `iphone` → załóż darmowe konto,
  żeby strona nie zniknęła (Netlify da adres w stylu `https://kamera-malbork.netlify.app`).
- **GitHub Pages** — nowe repozytorium, wgraj pliki, Settings → Pages → gałąź `main`.

## Instalacja na iPhonie

1. Otwórz adres strony w **Safari** (nie w Chrome — tylko Safari umie dodać aplikację).
2. Udostępnij (kwadrat ze strzałką) → **Do ekranu początkowego** → Dodaj.
3. Ikona **Kamera Malbork** otwiera obraz na pełnym ekranie, bez paska przeglądarki.

## Obsługa

| Działanie                   | Jak                                                     |
|-----------------------------|---------------------------------------------------------|
| Pasek z przyciskami         | dotknij obrazu (znika po 3 s)                           |
| Przybliżenie                | rozsuń dwa palce (zsuń — oddal)                         |
| Przesuwanie obrazu          | przeciągnij palcem, gdy obraz jest przybliżony          |
| Kawiarnia Puchatek          | przycisk „Puchatek” (drugi raz — cały obraz)            |
| Wypełnij ekran / cały obraz | podwójne dotknięcie lub przycisk na pasku               |
| Połącz ponownie             | przycisk na pasku                                       |
| Adres strumienia, pogoda    | przycisk „Ustawienia”                                   |

Na komputerze: kółko myszy (zoom wokół kursora), przeciąganie myszą, klawisze + − 0 P R i strzałki.

Jak w pozostałych wersjach: przy zerwaniu połączenia „Kamera niedostępna” i ponawianie
(3, 5, 10, 20, 30 s); obraz stojący dłużej niż 12 s = zerwanie. Godzina w Malborku i pogoda
z Open-Meteo co 10 minut. Po przejściu do innej aplikacji lub zablokowaniu ekranu transmisja
się zatrzymuje (nie zużywa danych w tle) i wraca po powrocie.
Strumień ma ok. 2,6 Mb/s, czyli **ok. 1,2 GB na godzinę** na danych komórkowych.

Ustawienia (adres strumienia, widok) są zapisywane w telefonie. Gdy operator zmieni adres:
Ustawienia → wklej nowy `index.m3u8` → Zapisz.
