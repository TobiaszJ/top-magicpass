# Top Magic Pass

Dashboard mit live berechneten OSRM-Fahrzeiten, Startadressen-Cookie, Hover-Details und filterbarer Top 10.

## Dateien

- `index.html` – komplettes Frontend mit Live-Routing, Cookie-Startadresse, Tooltips und Filterlogik
- `data/dashboard-data.json` – statische Magic-Pass-/Wetterdaten und Zielkoordinaten

## Funktion

1. Beim ersten Zugriff wird eine Startadresse über **Photon** geocodiert und lokal als Cookie gespeichert. Später kann sie geändert werden.
2. Fahrzeiten werden live über die **OSRM-Table-API** vom Start zu den Zielkoordinaten berechnet.
3. Die Top 10 wird aus den gefilterten Destinationen neu sortiert. Standardfilter: mind. 1 Anlage/Strecke offen und nur geöffnete Pisten.
4. Details in der Top 10 und in der Gesamtliste erscheinen als Hover-/Fokus-Tooltip; auf Touch-Geräten per Klick.
5. Die Gesamtliste hat eine eigene Suche und keine Rangnummerierung.

## Hinweise

- Magic-Pass-/Wetterdaten werden aus `data/dashboard-data.json` geladen. Für einen gemeinsamen Live-Cache für alle Nutzer wäre ein Backend nötig, da die Magic-Pass-Endpunkte keine CORS-Header senden.
- OSRM und Photon werden clientseitig live abgerufen. Bei einem OSRM-Fehler werden die in der JSON-Datei enthaltenen Fahrzeiten verwendet.
- CSV-Dateien werden nicht mehr verwendet.

## Lokal ansehen

```bash
python3 -m http.server 8000
```

Dann `http://localhost:8000` öffnen. Beim ersten Aufruf muss eine Startadresse eingegeben werden.

## GitHub Pages

Der Workflow `.github/workflows/pages.yml` stellt `index.html` und `data/` über GitHub Pages bereit, wenn eine Änderung auf `main` gemergt wird.
