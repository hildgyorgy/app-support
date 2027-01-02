# App Support

Statikus, GitHub Pages-kompatibilis support site György Hild alkalmazásaihoz. Az oldalak közös, rendszerbetűtípusokra és automatikus világos/sötét megjelenésre épülő arculatot használnak.

## Helyi előnézet

Nyisd meg az `index.html` fájlt egy böngészőben, vagy indíts egy egyszerű helyi webszervert a projekt mappájában.

## Közzététel GitHub Pages-en

A repository **Settings → Pages** oldalán válaszd a **Deploy from a branch** lehetőséget, majd a `main` branch `/ (root)` mappáját.

## Tartalom szerkesztése

- A főoldal: `index.html`
- Az alkalmazások oldalai: az alkalmazás nevével azonos mappákban lévő `index.html` fájlok
- Közös megjelenés: `assets/css/style.css`
- Appikonok: `assets/images/`

A kapcsolat hivatkozások a support e-mail-címre vezetnek.

## MusiCards Sync letöltés frissítése

A `musicards-sync/` mappában tartsd az aktuális, Apple által notarizált és a
notarizációs jeggyel ellátott DMG-t. A fájlnév és az oldal letöltési linkje
ugyanazt a verziót jelölje. Közzététel után töltsd le a fájlt a nyilvános
oldalról, és ellenőrizd, hogy a SHA-256 összege egyezik a kiadott DMG-ével.
