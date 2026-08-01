# Routenplaner Karlsruhe → Valmeinier — Konzept

*Stand: 2026-08-01*

## Context

Google Maps hat für die Urlaubsfahrt Karlsruhe → Valmeinier plötzlich eine andere als die
erwartete schnellste Route vorgeschlagen, ohne nachvollziehbaren Grund. Gewünscht ist eine
**unabhängige, transparente Zweitmeinung**, mit der sich Routenvarianten bewusst vergleichen
und eigene Kriterien (Schweiz ja/nein, Maut, Pässe) erzwingen lassen.

Die wahrscheinliche Ursache der Beobachtung ist bekannt und relevant für den Zuschnitt:
Es gibt **zwei fast gleich lange Hauptvarianten** (je ~650–700 km), die sich in Fahrzeit nur
wenig unterscheiden. Kleine Verkehrsunterschiede kippen Googles Wahl von einer zur anderen.
Dazu kommt, dass Google nicht nur auf Fahrzeit optimiert, sondern auch auf **ETA-
Zuverlässigkeit** — eine im Mittel etwas langsamere, aber verlässlichere Route kann deshalb
gewinnen.

- **Schweiz-Variante:** A5 → Basel → Bern → Lausanne → Genf → Chambéry. Vignette 40 CHF/Jahr.
- **Frankreich-Variante:** Straßburg/Mulhouse → Besançon → Bourg-en-Bresse → Chambéry
  (A36/A39/A40/A43). Streckenmaut grob 50–60 €.

Beide münden ins Maurienne-Tal. Ausfahrt ist **A43 Sortie 29, Saint-Michel-de-Maurienne**,
dann D1006 durch den Ort und D902 hinauf — ca. 12 km Departementsstraße.
Der Fréjus-Tunnel liegt *hinter* dieser Ausfahrt, ist also nicht Teil der Route — aber der
Italien-Transitverkehr dorthin teilt sich den A43-Talabschnitt und ist die Hauptstauquelle.

**Zielbild:** Ein Planungswerkzeug, das Varianten nebeneinanderstellt — nicht ein Navi.
Die Fahrt selbst wird weiterhin mit Google/Waze (Live-Verkehr) bzw. OsmAnd offline
(Funklöcher im Maurienne-Tal) gefahren.

### Harte Randbedingung: der Zielserver

Hetzner **CPX22 — 2 vCPU, 4 GB RAM, 80 GB Disk**, auf dem bereits **15 Web-Apps** laufen.

Das schließt Self-Hosting einer Routing-Engine auf dieser Maschine aus. Nicht weil es
technisch unmöglich wäre, sondern weil es ein schlechter Nachbar wäre: Valhalla mmap't
seine Kacheln und lebt davon, dass das OS sie im Page-Cache hält — bei 4 GB, die sich
15 Apps teilen, verdrängt jede Routenanfrage deren Caches. Dazu kommt CPU-Konkurrenz auf
2 geteilten vCPUs (eine 700-km-Route ist rechenintensiv) und 15–25 GB Kacheln auf einer
Platte, die schon 15 Apps trägt.

**Konsequenz:** Die unten beschriebene Lösung ist nicht nur der pragmatische erste Schritt,
sondern auf diesem Server die einzig sinnvolle Architektur. Ihr Fußabdruck liegt bei
statischen Dateien plus einem Proxy-Endpoint — das fällt neben 15 Apps nicht auf.

## Entscheidung: keine eigene Routing-Engine

Der ursprüngliche Reflex war „Valhalla auf dem Hetzner-Server hosten". Das ist falsch —
sowohl wegen der Hardware als auch, weil openrouteservice (ORS) genau die benötigten
Features bereits als API-Parameter mitbringt:

| Bedarf | ORS-Parameter |
|---|---|
| „Route ohne Schweiz" | `options.avoid_countries` (Country-IDs, `driving-*`-Profile) |
| Maut / Fähren / Autobahn meiden | `options.avoid_features` |
| Varianten nebeneinander | `alternative_routes` (max. 3 Routen) |
| Höhenprofil (Pässe!) | `elevation: true` |
| Korridor sperren | `options.avoid_polygons` |

Free Tier: **2.500 Requests/Tag, 40.000/Monat** — für private Urlaubsplanung effektiv
unbegrenzt. Auf dem CPX22 läuft damit nur ein statisches Frontend plus ein Key-Proxy.

Self-Hosting bringt funktional **nichts** dazu, kostet aber die Stabilität der anderen
15 Apps.

## Umsetzung

### Komponenten

1. **Frontend:** MapLibre GL JS + OSM-Raster- oder Vector-Tiles.
   Kein Leaflet — MapLibre kann Vector-Tiles und Terrain, was fürs Höhenprofil hilft.
2. **Proxy:** ~20 Zeilen. Server-Route, die den ORS-Request weiterreicht und den API-Key
   serverseitig hält. Funktioniert identisch als Nuxt `server/api/route.ts` oder als
   Laravel-Controller — je nachdem, worin das Ding später leben soll.
3. **Kein eigenes Backend-Datenmodell in v1.** Routen werden nicht persistiert.

### Kernfunktion: der Variantenvergleich

Das ist das eigentliche Feature und der Grund für das ganze Projekt. Statt *einer*
„besten" Route werden **fest definierte Szenarien parallel abgefragt** und tabellarisch
gegenübergestellt:

- `A` — freie Berechnung, keine Einschränkung
- `B` — `avoid_countries: [CH]` → erzwungene Frankreich-Variante
- `C` — `avoid_features: ["tollways"]` → mautfrei (zur Kontrolle, wird lang)
- `D` — erzwungener Wegpunkt Genf bzw. Besançon → erzwungene Schweiz-/Frankreich-Route

Ausgabe pro Variante: **km, reine Fahrzeit, Grenzübertritte, Höhenprofil, Maut-Flag.**
Alle Varianten gleichzeitig auf der Karte in unterschiedlichen Farben.

Genau das kann Google nicht: dort siehst du nie zwei erzwungene Alternativen
mit ihren Kennzahlen nebeneinander.

### Ergänzung mit hohem Nutzen, geringem Aufwand

- **Bison-Futé-Kalender** (Frankreich, farbcodierte Verkehrstage) als statische
  Datenquelle daneben. Für einen Skiurlaub ist die Vorhersage „14.02. ist ein schwarzer
  Samstag" **wertvoller als Live-Verkehr**, weil Wochen vorher geplant wird.
- **Isochronen** (ORS kann das): „Wo bin ich nach 3 h Fahrt?" → Tank- und Mittagsstopp
  planen statt raten.
- **GPX-Export** der gewählten Variante → Import in OsmAnd fürs Auto.

### Kritische Dateien (Neuanlage)

- Frontend-Komponente mit MapLibre-Karte + Varianten-Panel
- Proxy-Route (`server/api/route.*` bzw. `routes/api.php` + Controller)
- Szenario-Definitionen als Konfiguration, nicht hartcodiert im Request
- `.env` für `ORS_API_KEY`

## Ausbaustufe Self-Hosting — nur auf eigener Maschine, nur bei echtem Auslöser

**Nicht auf dem CPX22.** Wenn überhaupt, dann auf einer *zweiten*, dedizierten Instanz der
8-GB-Klasse (die ARM-Linie CAX ist dort preislich am attraktivsten). Auslöser wäre: ORS-
Rate-Limit stört, ORS-Parameter reichen nicht, oder eigene Verkehrsdaten sollen einfließen.
Keiner davon ist derzeit gegeben — dieser Abschnitt ist Referenz für später, keine Aufgabe.

**Dann Valhalla, nicht OSRM und nicht GraphHopper.** Begründung:
OSRM hält den fertigen Graphen komplett im RAM (Faustregel ~5× PBF-Größe; DE+FR sind
~9 GB PBF). GraphHopper ist Java, der Graph liegt im JVM-Heap. Valhalla mmap't gekachelte
Daten von Platte, das OS verwaltet den RAM als LRU-Cache → **Plattenplatz ist der Engpass,
nicht RAM.**

Vorgehen:
1. Geofabrik-Extrakte **DE + FR + CH** (nicht `europe-latest.osm.pbf` — das sind ~30 GB und
   sprengt einen kleinen Server bereits beim Download).
2. Kacheln auf einer **stundenweise gemieteten großen Hetzner-Instanz** bauen
   (CPX51 o.ä., 2–3 h), Tarball per rsync auf den kleinen Server, Instanz löschen.
3. Dort read-only servieren via `ghcr.io/valhalla/valhalla-scripted`.
4. Costing-Optionen gehen bei Valhalla als JSON **zur Query-Zeit** — Gewichtung ändern
   ohne Neubau des Graphen.

**Verkehr ist hier kein Dead End:** Valhalla hat eine dokumentierte Geschwindigkeits-
Hierarchie (Live via `traffic.tar` → Predicted Speeds pro Kante, volle Woche in 5-Min-
Buckets → Freeflow/Constrained → Speed Limit). Speisbar u.a. aus der TomTom-Free-Tier
(2.500 Non-Tile-Requests/Tag, kommerzielle Nutzung erlaubt).

## Explizit nicht im Scope

- **Turn-by-turn-Navigation im Browser.** Im Maurienne-Tal löchrige Netzabdeckung, dazu
  Akku und kein CarPlay/Android Auto. Für die Fahrt: OsmAnd offline + Google/Waze.
- **Live-Verkehr.** Setzt Self-Hosting voraus, also eine eigene Maschine.
- **Routing-Engine auf dem CPX22.** Siehe Randbedingung oben.
- **Eigene Routing-Algorithmen.** Gelöstes Problem, fertige Engines verwenden.
- **Maut-Berechnung in Euro, Hotels, Wetter, PDF-Reiseplan.** Richtiges Fernziel,
  falscher erster Schritt.

## Verifikation

1. **Sanity-Check gegen Referenzen:** Variante A gegen `maps.openrouteservice.org`,
   ViaMichelin und Google (mit Abfahrtszeit „jetzt") vergleichen. Erwartung: ORS und
   ViaMichelin liegen nah beieinander, Google weicht ab — die Abweichung *ist* die
   gesuchte Information.
2. **Variantenzwang prüfen:** Variante B (`avoid_countries: [CH]`) darf keinen
   Schweizer Punkt enthalten — Routen-Geometrie gegen Ländergrenze prüfen.
3. **Zielgenauigkeit:** Die Route muss über A43 Sortie 29 / Saint-Michel-de-Maurienne
   führen und dort auf D1006 → D902 wechseln.
4. **Plausibilität:** Beide Hauptvarianten sollten im Bereich ~650–700 km landen.
   Deutliche Abweichung heißt: Geocoding des Ziels prüfen (Valmeinier 1800 vs.
   Valmeinier Villages sind zwei verschiedene Orte).
5. **GPX-Export** in OsmAnd importieren und gegen die Kartendarstellung prüfen.

## Offene Punkte

- **Nuxt oder Laravel** als Träger? Der Proxy ist in beiden trivial; entscheidend ist,
  wo das Tool langfristig leben soll. Kann beim Start entschieden werden.
- **Eigenständiges Tool oder Modul der geplanten Reise-/Wander-App?** Betrifft nur die
  Ablage, nicht die Architektur.

## Quellen

- [ORS Routing Options](https://giscience.github.io/openrouteservice/api-reference/endpoints/directions/routing-options)
  — `avoid_countries`, `avoid_features`, `avoid_polygons`
- [ORS API Restrictions](https://openrouteservice.org/restrictions/) — Free-Tier-Limits
- [Valhalla Speed Information](https://valhalla.github.io/valhalla/speeds/) — Speed-Hierarchie
- [Valhalla Historical Traffic](https://valhalla.github.io/valhalla/mjolnir/historical_traffic/)
- [OSRM Running Guide](https://github.com/Project-OSRM/osrm-backend/wiki/Running-OSRM) — RAM-Bedarf
- [TomTom Pricing](https://developer.tomtom.com/pricing) — Traffic-API Free Tier
- [Anfahrt Valmeinier](https://www.valmeinier.com/en/pratique/acces-transport/venir-a-valmeinier/)
  — Sortie 29, D1006/D902
- [ADAC Maut Frankreich](https://www.adac.de/reise-freizeit/maut-vignette/frankreich/)
