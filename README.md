# Top Magic Pass ab Steffisburg

Statisches Dashboard mit echten OSRM-Fahrzeiten von **Steffisburg** zu den Magic-Pass-Destinationen sowie Top-10-Karten mit Pisten-, Schnee- und Wetterdaten.

## Dateien

- `index.html` – Dashboard mit Filtern, die die Top 10 aus allen Destinationen neu berechnen, kompakten Karten und 5-Tage-Vorhersage
- `data/dashboard-data.json` – aufbereitete Dashboard-Daten
- `data/drive-times-by-destination.csv` – Fahrzeiten für alle 95 Destinationen
- `data/drive-times-all-targets.csv` – Fahrzeiten für alle 636 offiziellen Lift-/Parkplatz-Ziele

## Methode

1. Startregion mit **Photon / OpenStreetMap** geocodiert: `46.772789149572425, 7.611460720750709`.
2. Zielkoordinaten aus der offiziellen [Magic-Pass-Karte](https://map.magicpass.ch/de/skigebiet) extrahiert.
3. Fahrzeiten mit **OSRM**, Profil `driving`, berechnet. Pro Destination wird der schnellste offizielle Lift-/Parkplatz-Standort verwendet.
4. Status, offene Anlagen, offene Pistenkilometer, Lawinenstufe und Wetter von [Magic Pass](https://www.magicpass.ch/de/json-meteo) übernommen.
5. Zusätzliche Modell-Schneehöhen und Wetterdetails von [Open-Meteo](https://open-meteo.com/).

## Hinweise

- Datenstand: **19.12.2026**.
- OSRM snappt Zielkoordinaten auf das nächste befahrbare Straßennetz.
- Offizielle Schnee- oder Pistenmeldungen, die nicht vorliegen, werden als `k. A.` gekennzeichnet.
- Modell-Schneehöhen sind keine offiziellen Snowreport-Werte.

## Lokal ansehen

```bash
python3 -m http.server 8000
```

Dann `http://localhost:8000` öffnen.

## GitHub Pages

Der Workflow `.github/workflows/pages.yml` stellt `index.html` und `data/` über GitHub Pages bereit, wenn eine Änderung auf `main` gemergt wird. Er kann auch manuell über **Actions → Deploy GitHub Pages → Run workflow** gestartet werden.

Vor dem ersten Deployment ist einmalig unter **Settings → Pages → Build and deployment → Source** die Option **GitHub Actions** auszuwählen. Danach übernimmt der Workflow die Veröffentlichung.
