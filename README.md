# Fahrtenbuch – eigenständige App (ohne Claude)

Dienstfahrten eintragen, km automatisch berechnen lassen und am Monatsende die
Fahrtkostenabrechnung als PDF erstellen. Die App läuft im Browser, lässt sich
auf den Startbildschirm legen und funktioniert auch offline (außer der km-Berechnung).

Alle Fahrten bleiben **nur auf deinem Handy**. In diesem Ordner stehen keine
persönlichen Daten.

## 1. App online stellen (einmalig, ca. 10 Minuten, kostenlos)

1. ZIP-Datei in der **Dateien-App** antippen, dann wird sie entpackt.
2. Auf **github.com** ein kostenloses Konto anlegen und anmelden.
3. Oben rechts **„+“ → „New repository“**.
   Name: `fahrtenbuch`, **Public** auswählen, dann **„Create repository“**.
4. Im neuen Repository **„uploading an existing file“** antippen (oder „Add file“ → „Upload files“).
   **Alle Dateien** aus dem entpackten Ordner auswählen und hochladen, dann **„Commit changes“**.
5. **Settings → Pages**. Unter „Branch“ **`main`** und **`/ (root)`** wählen, dann **„Save“**.
6. 1–2 Minuten warten. Die App liegt dann unter
   `https://DEIN-NAME.github.io/fahrtenbuch/`

## 2. Auf den Startbildschirm legen

Die Adresse in **Safari** öffnen → **Teilen** (Quadrat mit Pfeil) →
**„Zum Home-Bildschirm“** → **„Hinzufügen“**.

## 3. TomTom-Schlüssel für automatische km (einmalig, kostenlos)

1. Auf **developer.tomtom.com** registrieren. Das ist kostenlos und braucht keine Kreditkarte.
2. Im **Dashboard** unter **„Keys“** den vorhandenen Schlüssel kopieren.
3. In der App → **Einstellungen** → Schlüssel einfügen → **„Schlüssel testen“**.

Ohne Schlüssel funktioniert alles andere trotzdem. Die km trägst du dann selbst ein.

## 4. Bisherige Fahrten übernehmen

In der alten Claude-Version: **Archiv → „Als Excel sichern“**.
In der neuen App: **Archiv → „Sicherung wiederherstellen“** → Datei wählen.
Doppelte Fahrten werden automatisch übersprungen.

## Datenschutz

- **App-PIN:** Einstellungen → „PIN festlegen“. Die App fragt beim Öffnen und
  nach mehr als 1 Minute im Hintergrund danach. Nach 5 Fehlversuchen kommt eine Wartezeit.
  Die PIN wird nur verschlüsselt (als Hash) gespeichert.
  **PIN vergessen:** Die App lässt sich nur zurücksetzen. Dabei werden alle Fahrten gelöscht.
  Danach holst du sie über die Excel-Sicherung zurück.
- **Unterschrift:** Einstellungen → „Unterschrift hinzufügen“. Sie wird nur auf dem Handy
  gespeichert und automatisch ins PDF eingesetzt (abschaltbar). Sie ist nicht Teil der
  Excel-Sicherung und muss auf einem neuen Handy neu hinterlegt werden.
- **Standort als Start:** Ortsknopf neben dem Startfeld. Die App fragt den Standort nur ab,
  um das Startfeld auszufüllen, und speichert ihn nicht. Zuerst sucht sie unter schon benutzten
  Adressen in der Nähe (ohne Internet). Nur sonst fragt sie TomTom, im Datenschutz-Modus mit
  einer auf ca. 100 m gerundeten Position.
- **Hausnummern nicht an TomTom:** In den Einstellungen standardmäßig an.
  TomTom bekommt nur Straße und Ort. Fahrtenbuch und PDF behalten die volle Adresse.

## Wichtig

- **Einmal im Monat „Als Excel sichern“.** Die Daten liegen nur auf dem Handy.
  Wird die App gelöscht oder das Handy getauscht, holst du sie so zurück.
- **Updates:** Neue Dateien bei GitHub hochladen und vorhandene ersetzen.
  Deine Fahrten bleiben dabei erhalten.

## Quellen

Straßendaten: © OpenStreetMap-Mitwirkende (ODbL), aufbereitet von OpenPLZ API.
Routen: TomTom. Bibliotheken: jsPDF, jsPDF-AutoTable (MIT), SheetJS (Apache-2.0).
