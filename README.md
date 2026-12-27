# Repertoire harmonie 3e divisie

Doorzoekbare lijst met stukken voor harmonieorkest (3e divisie), met luisterlinks en verhalen.
Bronnen: Musidesk en het Repertoire Informatie Centrum (RIC).

Website: https://mcanic.github.io/repertoire/

## Bestanden

- `index.html`: de pagina zelf (opmaak, zoeken, filters, videovenster).
- `stukken.json`: alle stukken, één per regel.

Pas deze twee bestanden direct aan. Er is geen bouwstap.
Na een push naar `main` is de website meestal binnen een paar minuten bijgewerkt.

## Velden in stukken.json

Altijd aanwezig (leeg = `""`, `null` of `[]`):

- `t`: titel
- `c`: componist
- `a`: arrangeur
- `cs`: achternaam van de componist, kleine letters zonder accenten en leestekens. Voor sorteren op componist.
- `dt`: duur als tekst, bijvoorbeeld `"9:08"`
- `d`: dezelfde duur in seconden, bijvoorbeeld `548`
- `y`: jaar als getal. Voor het filter.
- `gr`: grades als lijst van getallen 1 t/m 6, bijvoorbeeld `[3,4]`. Voor het filter.
- `s`: bronnen, als lijst van `[naam, url]`. De naam begint met `Musidesk` of `RIC`.
- `l`: luisterlinks, als lijst van:
  - `p`: `yt`, `ytm`, `spotify`, `apple` of `audio`
  - `u`: de url
  - `x`: de tekst van de link
  - `id`: alleen bij `yt`: de video-ID van 11 tekens. Zonder `id` speelt de video niet in de pagina.

Alleen als het bekend is: `year`, `grade`, `genre`, `theme`, `instrumentation`, `publisher`, `score_preview` (url), `story`.

- `story_src`: lijst van urls waar het verhaal op gebaseerd is. Staat op de pagina als "Bron verhaal".
- `story_links`: lijst van urls met informatie over een stuk zonder verhaal. Staat op de pagina als "Meer lezen".

## Regels bij het bijwerken (ook voor AI)

- Houd één stuk per regel en geldige JSON. Sla op als UTF-8.
- Zet een nieuw stuk op de goede plek in het alfabet. De volgorde in het bestand is de sortering "Titel A–Z". Accenten, hoofdletters en leestekens aan het begin tellen niet mee.
- Houd `dt` en `d` gelijk, en ook `year` en `y`, en `grade` en `gr`.
- Vul alleen in wat betrouwbaar gevonden is. Bij twijfel weglaten.
- Gebruik alleen gecontroleerde links, geen zoek-URL's. Zet elke YouTube-link maar één keer bij een stuk.
- Neem een luisterlink alleen over als de titel klopt en ook de componist of een blaasorkest te herkennen is.
- Voeg stukken met een ander nummer niet samen, zoals Peer Gynt suite 1 en 2.
- Verander je de naam van een veld, pas dan ook `index.html` aan en push beide bestanden samen.

Deze YouTube-video's zijn gecontroleerd en horen niet bij het stuk. Voeg ze niet opnieuw toe:

- `x2KzBhlucpg`: "Oasis" van Ham, niet van Eric Ball
- `HYWC5MNfMvI`: "Ballade a trois" van Peter Davis, niet van Meindert Boekel
- `RfQgfmJYOQE`: Hongaarse dans nr. 15 van Brahms, niet "Hungarian Rhapsody" van Hidas
- `0RaacWmiacA`: "De ballade van een muzikant", niet van Meindert Boekel

## Lokaal bekijken

Dubbelklikken op `index.html` werkt niet: de browser laadt `stukken.json` dan niet in.
Start in deze map een kleine webserver en open http://localhost:8791

```
py -m http.server 8791 --bind 127.0.0.1
```
