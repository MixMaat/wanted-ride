# Grand Theft Bike VI

Een neon-achtervolgingsspel voor fietstrainers (Kickr Core 2, Zwift Ride) via Web Bluetooth (FTMS).

**Speel:** open de GitHub Pages-link in Chrome (Android of desktop).

## Bediening
- **Trainer:** koppel je trainer via Instellingen (Bluetooth) vóór je een spel start.
- **Start / Stop:** tik op ▶ Start om een spel te starten, en op ⏹ Stop om het af te breken. Daarna zie je een samenvatting die je kunt delen via WhatsApp of Strava.
- **Power-up:** de ⚡-knop, of de spatiebalk tijdens een spel.
- **Schakelen:** de ▲ en ▼ knoppen, of de toetsen `.` en `,` tijdens een spel.
- **Zonder trainer:** er is geen vermogen, dus de spelwereld beweegt niet.

## Regels (Vluchten)
- Sterren volgen je vermogen in % van je FTP, bij de drempels 55, 75, 90, 105 en 120%.
- Elke twee stappen komt er een ster bij.
- Cadans tussen 85 en 105 rpm laat de politie achterblijven. Onder 70 rpm komen ze dichterbij.
- 110+ rpm vult de sprint-meter; een explosie verwijdert een ster.
- Wegversperring: trap 3 van de 4 seconden op 100+ rpm om erdoor te komen.

## Eigen routes
- Maak een route met segmenten (lengte in meters en helling tussen −20% en +20%), of importeer een GPX-route en bewerk die.
- Verandert de lengte of helling van de segmenten van een GPX-route, dan verdwijnen het spoor en de kaart. Naam en omschrijving mag je altijd wijzigen.
- Het spoor en de kaart werken alleen als de GPX-route coördinaten had. De kaart heeft internet nodig voor de straten; zonder internet toont hij alleen het spoor.

## Back-up
Via Instellingen exporteer je al je profielen, routes en historie als JSON-bestand. Terugzetten vervangt de huidige gegevens door de back-up.

## Lokaal draaien
Open `index.html` via een HTTPS-adres of localhost. Web Bluetooth werkt niet via `file://`.
