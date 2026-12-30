# StromCockpit

Eine einfache, mobile Web-App zur manuellen Erfassung von Stromzählerständen.

## Veröffentlichung mit GitHub Pages
1. Repository auf GitHub öffnen.
2. Die Dateien `index.html` und `manifest.json` in das Hauptverzeichnis hochladen.
3. Unter **Settings → Pages** die Veröffentlichung über den Branch `main` und den Ordner `/ (root)` aktivieren.
4. Die angezeigte GitHub-Pages-Adresse auf dem iPhone in Safari öffnen.
5. In Safari auf **Teilen → Zum Home-Bildschirm** tippen.

## Funktionen
- Monatliche manuelle Zählerstandserfassung
- Verbrauchsdifferenz zwischen zwei Ablesungen
- Tarifhistorie mit Gültigkeitsdatum (Arbeitspreis und Grundgebühr)
- Erfassung von Abschlagszahlungen
- Abrechnungsjahr jeweils 1. Mai bis 30. April
- CSV-Export und JSON-Backup/Wiederherstellung
- Lokale Speicherung im Browser (localStorage)

## Wichtige Hinweise
- Die Daten bleiben auf dem jeweiligen Gerät und im jeweiligen Browser. Sie werden nicht automatisch zwischen Geräten synchronisiert.
- Regelmäßig ein JSON-Backup herunterladen.
- Die Kostenberechnung ist eine Näherung: Verbrauch zwischen zwei Ablesungen wird zeitanteilig auf gültige Tarife verteilt. Die Grundgebühr wird anhand der Tage anteilig berechnet.
- Die App ist ein erster funktionsfähiger Stand. Vor Nutzung für eine verbindliche Abrechnung bitte Werte mit der Rechnung des Stromanbieters abgleichen.
