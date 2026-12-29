# R-Design Home 0.2.0 – XC60 Launcher-Lab

Private experimentelle Homebrew-App, vorgesehen für Volvo Sensus / IHU 3.2.
Keine offizielle Volvo-App. Erstellt für den XC60 B4 AWD R-Design (2021).
Die UI ist ein eigenständiges, R-Design-inspiriertes Design. Das
Fahrzeugbild ist KI-generiert und kein exaktes Foto des individuellen Fahrzeugs.

## Umfang dieser Version
- Hochformat mit Tankstand, Restreichweite und Momentanverbrauch (l/100 km).
- 3D-artige Fahrzeugdarstellung mit Touch-Zugriffen auf Kamera, Licht,
  Verriegelung, Klima und Heckklappe.
- Kompakte Wetterkachel mit Tagesvorschau.
- Sportliche Doppelanzeige: Tacho (km/h, Skala 0–240) und Drehzahlmesser
  (U/min, Skala 0–6000). Beide bleiben ohne bestätigte Daten leer.
  Demo zeigt 112 km/h und 2150 U/min. Die Skalen sind Designentscheidungen,
  keine Herstellerangaben; das originale Kombiinstrument bleibt maßgeblich.
  Maps, Spotify und DAB entfallen auf Wunsch zugunsten der Instrumente.
- Ein Tap auf "Demo AUS" zeigt ausdrücklich gekennzeichnete **fiktive**
  Werte und Wetter; ein weiterer Tap schaltet zurück. Beim Verlassen
  der App wird der Demo-Modus zurückgesetzt, sofern die HMI den
  Layoutwechsel meldet.
- Alle sechs Kacheln öffnen eine Detailansicht mit dem aktuellen
  Verbindungsstatus. Sie öffnen noch **keine** anderen Apps und
  senden **keine** Fahrzeugbefehle.
- Vollbild-Anforderung über die vorhandene HMI-Schnittstelle; keine
  Umleitung der physischen Home-Taste, kein Autostart, kein Austausch
  der originalen Systemoberfläche. Keine OBD-, CAN- oder Internetzugriffe,
  keine Hintergrunddienste.

## Update 0.1.0 → 0.2.0
Die Paket-ID bleibt E8, der Versionscode steigt auf 200. Der Store-Index
enthält auch die vorige Version. Wer das Repo schon im Homebrew Store
hinterlegt hat, muss es nicht neu hinzufügen: Repo im eigenen GitHub
aktualisieren und Store aktualisieren. Nicht in ein anderes App-Paket
mit derselben ID installieren.

## Store-Repository bereitstellen
1. Auf github.com/new ein neues öffentliches Repository (z.B.
   `spa-rdesign-home`) anlegen, oder das Paket mit repo-tool in das
   vorhandene persönliche Repository aufnehmen (siehe unten).
2. Dieses **äußere** ZIP entpacken. Den Inhalt hochladen, nicht das ZIP
   selbst. Die Dateien `spappstore.json` und `packages/` müssen im
   Hauptverzeichnis liegen. Das kompakte App-Paket in `packages/`
   **nicht** entpacken.
3. Im Sensus-Homebrew Store unter Repositories → Add repository
   `GITHUB-BENUTZERNAME/spa-rdesign-home` eingeben, Repo aktivieren
   und R-Design Home auswählen.
4. Vor der Installation kontrollieren: Store zeigt IHU 3.2 als
   kompatibel. Paket-ID 0x000000E8 darf noch keiner fremden App gehören.
   Bei Kollision oder einem unerwarteten Update einer anderen App
   nicht installieren. Die ID ist nur gegenüber dem vorliegenden
   offiziellen Standardrepo und unserem G-Meter (E7) geprüft;
   andere/private/neue Repositories sind nicht vollständig geprüft.
5. Nur im Stand testen: App im Sensus-Appmenü öffnen, Vollbild anfragen,
   Demo umschalten, Kacheln antippen, zurück zum Dashboard,
   physische Home-Taste testen. Der Store-Index ist nicht automatisch
   auffindbar (discoverable=false); ein öffentliches GitHub-Repo bleibt
   weiterhin öffentlich.
6. Bei Fehler nicht erneut starten. In Homebrew unter Installed deinstallieren,
   sofern das System normal bedienbar bleibt. Bei anhaltenden Fehlern
   qualifizierte Hilfe einholen. Kein Firmware-Flash und keine Rescue-VBF.

### Mit dem vorhandenen privaten Repository zusammenführen
Nicht den vorhandenen Index überschreiben. Zuerst eindeutige Paket-ID
prüfen. Die portable Source-App kann lokal gebaut werden, dann vom
Verzeichnis dieses Archivs aus:
```bash
python src/build.py
python src/tools/repo-tool.py add /pfad/zum/eigenen-repo src/build/pkg \
  --version 0.2.0 --author "SPA R-Design Lab" \
  --summary "R-Design Home – Offline-Demo" --ihu 3.2
python src/tools/repo-tool.py check /pfad/zum/eigenen-repo
```
Erst dann Index und Paket in das eigene GitHub-Repository übernehmen.
Das Archiv wurde nicht auf GitHub veröffentlicht.

## Technische Prüfungen
- ARM/Windows CE 7 natives Programm kompiliert (Zig); PE-Import-,
  Relokations- und ARM-Prüfung beim Build bestanden.
- repo-tool check: lokaler Store-Index, Paket und SHA-256 bestanden.
- QML-Modell unter Qt 5.15 geladen; Demo, Routing, Dialoge,
  Layoutwechsel und Reset geprüft.
- Qt 6 Desktop-Render und Touch-Test: alle sechs Kacheln, Instrumente ohne/mit Demo-Werten, Demo,
  Zurück und Collapse-Reset geprüft. Datei R-Design-Home-Vorschau.png
  ist die gerenderte App im Demo-Modus. Kein Test nativer HMI-Funktionen
  in diesem Desktop-Render. Qt 5 QQuickView war in der Desktop-Umgebung
  nicht renderbar; es wurde stattdessen der Qt5-Modelltest und der
  Qt6-Render verwendet.
- Originales Sensus Qt 5.1, tatsächliche Installation im Homebrew Store,
  Vollbild und Verhalten im Fahrzeug nicht geprüft.
- Keine bestätigten Leseschnittstellen zu Tankstand, Restkilometern,
  Momentanverbrauch, Geschwindigkeit, Motordrehzahl oder Original-Apps, daher keine erfundenen Datenquellen.

## Build
Python 3, ziglang==0.17.1, Pillow.
`python src/build.py` baut die App und generiert das Store-Paket.
Optional: `python src/test_model.py` (PyQt5) und `python src/test_ui.py`
(PySide6-Essentials). Versionen in app.conf und build.py bei Updates
erhöhen. Grafik wird als statisches Bild eingebunden.

Die HMI-Brücke, Qt-Deklarationen, Build- und Repo-Werkzeuge basieren auf
[SPAppstore](https://github.com/aaayd/SPAppstore) (aaayd, PolyForm
Noncommercial 1.0.0, siehe LICENSE.md), adaptiert für diese App.
OpenIHU-SDK unter MIT-Lizenz (src/ihu/openihu/LICENSE).
Private, nichtkommerzielle Nutzung.
