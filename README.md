# Cadeaukaart-activatie — De Beren Den Bosch × Spoorzone Connect

Activatiepagina voor De Beren-cadeaukaarten, live op
**https://cadeaukaartspoorzone.raaf.app** (GitHub Pages).

De ontvanger scant de QR op de kaart, scant of typt daarna de streepjescode,
en de aanmelding wordt via een Google Apps Script-API opgeslagen in een
Google Sheet + per e-mail gemeld. Activatie en facturatie gebeuren daarna
handmatig door het restaurant.

| Bestand | Functie |
|---|---|
| `index.html` | De activatiepagina (scanner + formulier) |
| `zxing.min.js` | Barcode-scanbibliotheek (lokaal, geen CDN) |
| `CNAME` | Koppelt het domein `cadeaukaartspoorzone.raaf.app` aan GitHub Pages |

Het backend (Google Apps Script + Sheet) staat níet in deze repo; zie de
projectmap met `SETUP.md` voor de volledige installatie.
