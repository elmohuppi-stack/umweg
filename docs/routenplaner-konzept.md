# Routenplaner Karlsruhe → Valmeinier — Konzept

*Stand: 2026-08-01*

## Die Empfehlung in drei Zeilen

**Gebaut wird genau eine Sache: ein mobiler Planer als PWA. Keine Navigation.**
Die Streckenführung übernimmt **OsmAnd** (offline, Turn-by-Turn, Android Auto/CarPlay).
Die Brücke zwischen beiden ist der **GPX-Export**.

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
Die Fahrt selbst läuft über OsmAnd.

### Harte Randbedingung: Handy-Nutzung und Funkstille in der Schweiz

Zwei Anforderungen, die die Architektur festlegen:

1. Das Werkzeug muss **auf dem Handy** gut funktionieren — von der Planung bis zur Fahrt.
2. In der Schweiz bleibt das **mobile Internet aus Kostengründen aus** (die Schweiz ist
   nicht im EU-Roaming; Ausnahme: Telekom und congstar behandeln sie wie ein EU-Land —
   **den eigenen Tarif zuerst prüfen**, das kann die Einschränkung ersatzlos aufheben).

Punkt 2 schließt Navigation im Browser aus. Auf der Schweiz-Variante sind das
**rund 250 km von 700** ohne Datenverbindung (Basel–Genf). Eine Web-App ist in dieser Zeit
funktionslos. Offline-Turn-by-Turn im Browser bräuchte Routing-Graph, Kartendaten,
Hintergrund-GPS, Wake-Lock und Sprachausgabe lokal — jedes davon fragil oder unmöglich.

**OsmAnd kann das nativ:** Routenberechnung auf dem Gerät ohne Netz, Folgen importierter
GPX-Tracks mit Sprachansagen, Android Auto/CarPlay (dafür OsmAnd+, ca. 10 €/Jahr oder
~30 € einmalig), Offline-Karten für DE/FR/CH.

### Was aus Punkt 2 für die Routenwahl folgt

| | Schweiz-Variante | Frankreich-Variante |
|---|---|---|
| Kosten | Vignette 40 CHF/Jahr | Maut 50–60 € **pro Fahrt** |
| Datenverbindung | **~250 km blind** | EU-Roaming, durchgehend |
| Live-Verkehr unterwegs | für 35 % der Strecke nicht verfügbar | komplett |

Die Schweiz-Route ist bei mehreren Fahrten pro Jahr günstiger, kostet aber ein Drittel der
Strecke ohne Verkehrsinformation. An einem Ferienwechsel-Samstag ist das ein realer Nachteil.
Die App sollte diese Abwägung sichtbar machen, nicht nur km und Minuten.

### Der Ablauf

**Zu Hause, WLAN — die App:**
1. Varianten vergleichen (frei / ohne Schweiz / mautfrei / erzwungener Weg)
2. Free-Flow **und** verkehrsbereinigt, mit Differenz
3. Variante wählen → GPX exportieren

**Einmalige Vorbereitung, WLAN — OsmAnd:**
4. Offline-Karten DE + FR + CH laden
5. GPX importieren

**Unterwegs:**
6. DE/FR: OsmAnd folgt dem Track, Daten an, App als Zweitmeinung abrufbar
7. CH: Daten aus, OsmAnd läuft unverändert weiter

Das zuletzt berechnete Ergebnis wird lokal gecacht — **der Plan bleibt in der Schweiz
offline lesbar**, nur nicht neu berechenbar.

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

### Warum ein Volume das Problem nicht löst

Plattenplatz ließe sich günstig dazubuchen (50 GB ≈ 3,40 €/Monat), adressiert aber nicht
den bindenden Engpass. Erschwerend: **Hetzner-Volumes sind netzwerkgebundener Speicher,
kein lokales NVMe.**

| | Lokale SSD (CPX22) | Hetzner Volume |
|---|---|---|
| 4K-Read-IOPS | ~39.600 | ~7.500 |
| Durchsatz | ~155 MiB/s | ~29 MiB/s |

Valhalla ist eine mmap-getriebene Random-Read-Last — jeder Zugriff auf eine kalte Kachel
ist ein Page Fault, auf einem Volume also ein Netzwerk-Roundtrip. Hetzner empfiehlt Volumes
ausdrücklich für Backups und Datenaustausch, nicht für I/O-intensive Workloads.

Bei wenigen Routen pro Tag wäre die Latenz verschmerzbar (3 s statt 300 ms stört bei
Urlaubsplanung nicht). Der Preis ist nicht die Latenz, sondern der Page-Cache-Druck auf die
anderen 15 Apps.

| Option | Monatlich | Löst | Urteil |
|---|---|---|---|
| **A — ORS-API, nichts hosten** | 0 € | alles Nötige | **Empfehlung** |
| **B — Volume 50 GB + Valhalla auf CPX22** | +3,40 € | nur Disk | falscher Engpass |
| **C — Enger Regionszuschnitt auf vorhandener Platte** | 0 € | Disk ohne Volume | RAM/CPU bleiben |
| **D — Zweiter Server, CAX21-Klasse (4 vCPU, 8 GB, 80 GB lokales NVMe)** | ~7–9 € | RAM, CPU **und** Disk | sauber, falls Self-Hosting Selbstzweck |

Der Vergleich B↔D ist entscheidend: für etwa den doppelten Preis des Volumes gibt es bei D
doppelten RAM, doppelte CPU und schnelleren lokalen Speicher. Wenn Geld ausgegeben wird,
dann für D — nicht für ein Volume, das nur ein Symptom adressiert.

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

1. **Frontend:** **Mobile-first PWA**, ein einziger Screen. MapLibre GL JS + OSM-Tiles.
   Kein Leaflet — MapLibre kann Vector-Tiles und Terrain, was fürs Höhenprofil hilft.
   Als PWA installierbar; letztes Ergebnis in `localStorage`, damit der Plan offline
   lesbar bleibt.
2. **Proxy:** ~20 Zeilen. Server-Route, die den ORS-Request weiterreicht und den API-Key
   serverseitig hält. Funktioniert identisch als Nuxt `server/api/route.ts` oder als
   Laravel-Controller — je nachdem, worin das Ding später leben soll.
3. **Kein eigenes Backend-Datenmodell in v1.** Kein Login, keine Datenbank.

Der eine Screen enthält: Karte mit allen Varianten farbcodiert, darunter die
Vergleichstabelle (km, Free-Flow-Zeit, Zeit-mit-Verkehr, Differenz, Maut, Grenzen),
je Variante ein „GPX exportieren"-Button.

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
- `.env` für `ORS_API_KEY`, `MAPBOX_TOKEN`, `TOMTOM_KEY`

## Anhang: Der Entscheidungsraum

Begründung der Architekturentscheidung durch Gegenüberstellung aller Alternativen.

### Es sind zwei unabhängige Fragen

Google Maps macht Planung *und* Führung in einer App, deshalb hält man das für ein Problem.
Es sind zwei — und sie sind frei kombinierbar. **Die Offline-Anforderung betrifft nur
Frage 2**, denn geplant wird zu Hause im WLAN.

**Frage 1 — Wo wird die Route gerechnet?**

| | Wo | Braucht Server | Internet nötig | Live-Verkehr | Aufwand |
|---|---|---|---|---|---|
| 1a | Fremd-API (ORS, Mapbox) | nur Proxy | ja | **ja** (Mapbox) | keiner |
| 1b | Eigene Engine (Valhalla) | 2. Server ~8 €/mo | ja | nein, nur mit Zusatzarbeit | hoch |
| 1c | Auf dem Gerät | keiner | **nein** | nein | nur nativ realistisch |

**1b ist nicht offline-fähig.** Ein eigener Server ist genauso weit weg wie ein fremder —
in der Schweiz erreichst du beide nicht. Häufigster Denkfehler bei „selbst hosten macht
mich unabhängig". Echtes Offline gibt es nur bei 1c.

**Frage 2 — Wer führt während der Fahrt?**

| | Womit | Ohne Internet | Android Auto | Aufwand |
|---|---|---|---|---|
| 2a | gar nicht, nur Planung | – | – | keiner |
| 2b | Browser online | **tot** | nein | mittel |
| 2c | Browser offline (PMTiles + WASM) | teilweise | nein | sehr hoch |
| 2d | OsmAnd | **voll** | ja | keiner |
| 2e | eigene native App | voll | mit Mühe | sehr hoch |

### Warum 2c ausscheidet

Offline-Karten im Browser gehen technisch (PMTiles). Zwei harte Blocker:

1. **iOS Safari räumt Browser-Speicher nach 7 Tagen ohne Interaktion**, Limit ~1 GB.
   Trifft exakt den Worst Case: sonntags planen, samstags fahren — Speicher weg,
   Feststellung an der Schweizer Grenze.
2. **Es existiert kein produktionsreifes Valhalla-WASM.** Für einen DE+FR+CH-Graphen im
   Browser gibt es nichts Verwendbares.

### Gesamtoptionen

| | Planung | Führung | Handy | Server | Ohne Internet | Aufwand |
|---|---|---|---|---|---|---|
| **A** | ORS-Website manuell | OsmAnd | 2 Apps | keiner | Führung ✅ | **0** |
| **B** ⭐ | eigene PWA + Fremd-API | OsmAnd | 2 Apps | Proxy | Führung ✅, Plan lesbar | **Wochenende** |
| **C** | eigene PWA + eigene Valhalla | OsmAnd | 2 Apps | +8 €/mo | wie B | + mehrere Abende |
| **D** | eigene PWA | dieselbe PWA | 1 App | Proxy | **komplett tot** | + Wochen |
| **E** | Offline-PWA | dieselbe PWA | 1 App | statisch, groß | unzuverlässig | Monate |
| **F** | eigene native App | dieselbe App | 1 App | optional | ✅ | **Monate** |

- **A** — legitim, kostet null, aber kein Variantenvergleich und nicht reproduzierbar.
- **B** — gewählt. Handoff via GPX; OsmAnd nimmt GPX per Intent entgegen.
- **C** — kostet Geld und Wartung, bringt funktional nichts dazu; verliert sogar Mapbox'
  Verkehrsdaten, die separat nachgebaut werden müssten.
- **D** — scheitert an der Kernanforderung: 250 km Schweiz ohne alles.
- **E** — steht auf zwei Beinen, die beide brechen (siehe oben).
- **F** — bedeutet, OsmAnd nachzubauen. Monate für etwas, das es kostenlos gibt.

### B gegen C — die einzige ernsthafte Abwägung

| | B (Fremd-API) | C (eigene Valhalla) |
|---|---|---|
| Live-Verkehr | ✅ inklusive | ❌ Extraarbeit |
| Offline | ❌ (beide nicht) | ❌ |
| Kosten | 0 € | ~8 €/mo + Wartung |
| Limit | 2.500/Tag ORS, 100k/mo Mapbox | keins |
| Eigene Gewichtung | ORS-Parameter | frei |

C gewinnt nur bei unbegrenzten Requests und beliebiger Gewichtung — für einen Urlaub im
Jahr kein Argument. Wenn C, dann weil Selberhosten Spaß macht. Legitimer Grund, aber
er sollte beim Namen genannt werden.

### Die Kernaussage

> **Offline bekommst du nur, was auf dem Handy liegt. Ein eigener Server ist in der
> Schweiz genauso unerreichbar wie Google.**

Die Trennung von Planung und Führung ist deshalb nicht Bequemlichkeit, sondern zwingend.

## Live-Verkehr — möglich, und ohne Self-Hosting

Frühere Fassungen dieses Dokuments behaupteten, Live-Verkehr setze Self-Hosting voraus.
**Das ist falsch.** Verkehrsdaten *in den eigenen Routing-Graphen einspeisen* braucht eine
eigene Engine. Verkehrsdaten *als Vergleichsschicht über fertig berechnete Routen* braucht
gar nichts — und das ist der gesuchte Anwendungsfall.

### Der Denkfehler, den man hier macht

Man nimmt an, verkehrsbewusstes Routing brauche Live-Geschwindigkeiten für *jede Kante* in
DE+FR+CH. Das ist auf keinem Free Tier machbar. Aber es wird auch nicht gebraucht:
Es geht um **eine Strecke, nicht um ein Netz.**

**Korridor-Sampling:**

1. Varianten free-flow berechnen (ORS, mit den erzwungenen Constraints von oben)
2. Geometrie jeder Variante alle ~5 km abtasten
3. An diesen Punkten Live-Verkehr abfragen
4. Varianten scoren und gegenüberstellen

Rechnung: 700 km ÷ 5 km = 140 Punkte, × 4 Varianten = **560 Requests**. Bei TomTom
(2.500/Tag frei) läuft das viermal täglich kostenlos.

### Datenquellen

| Quelle | Kosten | Abdeckung | Was es liefert |
|---|---|---|---|
| **Mapbox Directions `driving-traffic`** | 100.000 Req/Monat frei | DE/FR/CH | Fertige verkehrsbereinigte ETA — einfachster Weg |
| **TomTom Flow Segment Data** | 2.500/Tag frei | DE/FR/CH | Pro Punkt: `currentSpeed` vs `freeFlowSpeed`, `currentTravelTime` vs `freeFlowTravelTime`, `roadClosure`, `confidence` |
| **Autobahn GmbH API** | frei, offiziell, **kein API-Key** | nur DE-Autobahnen | `/roadworks`, `/closure`, `/warning` je Autobahn |
| **Bison Futé** | frei | FR | Prognosekalender, Wochen im Voraus |
| **Google Routes API** | Free Tier | alles | Googles eigene Daten zum Gegencheck |

### Das Zielbild

**ORS (free-flow)** und **Mapbox (verkehrsbereinigt)** auf *denselben erzwungenen Varianten*
laufen lassen. Die Differenz zwischen beiden ist exakt die Information, die Google verweigert:

> Free-Flow: Schweiz-Variante, 6 h 40.
> Mit Verkehr: Frankreich-Variante, 7 h 05 — Schweiz-Route wäre 7 h 50.
> Verursacher: 18 km zäh zwischen Genf und Annecy.

Das ist der eigentliche Zweck des Projekts. Es funktioniert vollständig ohne Self-Hosting,
ohne Volume und ohne zusätzliche Last auf dem CPX22.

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

- **Turn-by-turn-Navigation im Browser.** Scheitert an der Funkstille in der Schweiz
  (~250 km), dazu Akku, Wake-Lock und kein CarPlay/Android Auto. Für die Fahrt: OsmAnd.
- **Verkehrsdaten im eigenen Routing-Graphen.** Setzt Self-Hosting voraus. Der Vergleich
  free-flow ↔ verkehrsbereinigt ist davon *nicht* betroffen und ist im Scope — siehe oben.
- **Routing-Engine auf dem CPX22.** Siehe Randbedingung oben.
- **Volume für Routing-Kacheln.** Falscher Engpass, falsches Speichermedium.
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
- [TomTom Flow Segment Data](https://developer.tomtom.com/traffic-api/documentation/tomtom-maps/traffic-flow/flow-segment-data)
  — `currentSpeed`/`freeFlowSpeed` je Punkt
- [Mapbox Directions API](https://docs.mapbox.com/api/navigation/directions/) — `driving-traffic`-Profil
- [Mapbox Pricing](https://docs.mapbox.com/accounts/guides/pricing/) — 100k Directions-Requests/Monat frei
- [Autobahn GmbH API](https://github.com/bundesAPI/autobahn-api) — offiziell, kostenlos, ohne Key
- [Hetzner Cloud Benchmarks](https://betterstack.com/community/guides/web-servers/hetzner-cloud-review/)
  — lokale SSD vs. Volume, IOPS
- [Anfahrt Valmeinier](https://www.valmeinier.com/en/pratique/acces-transport/venir-a-valmeinier/)
  — Sortie 29, D1006/D902
- [ADAC Maut Frankreich](https://www.adac.de/reise-freizeit/maut-vignette/frankreich/)
- [OsmAnd — Navigate by Track](https://osmand.net/docs/user/navigation/setup/gpx-navigation/)
  — GPX-Folgen offline mit Sprachansagen
- [Telekom Roaming](https://www.telekom.com/de/konzern/details/surfen-und-telefonieren-im-ausland-1003022)
  — Schweiz wird wie EU-Land behandelt (Tarif prüfen!)
