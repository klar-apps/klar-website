# Arbeitsregeln für die klar. Website

## Projekt

Dies ist die öffentliche, statische Website der klar. App-Familie. `dist/index.html` ist die Hauptseite. `dist/design-original/index.html` bewahrt den ersten visuellen Entwurf als Alternative. Die App klar finance wird separat entwickelt und ist noch nicht veröffentlicht.

## Datenschutz

- Keine Analytics, Tracker, Pixel, Cookies zur Besuchermessung oder eingebetteten Drittanbieter-Skripte einbauen.
- Keine extern geladenen Schriftarten, Bilder oder anderen Ressourcen einführen, ohne deren Datenschutzwirkung zu prüfen und ausdrücklich abzustimmen.
- Keine Finanzdaten, echten Kontoauszüge, Policen, Sicherungen, Zugangsdaten oder Schlüssel in dieses Repository übernehmen.
- Aussagen über App-Funktionen, Plattformen und Verfügbarkeit nur aus dem aktuellen App-Stand ableiten. Geplantes und Ungeprüftes als solches kennzeichnen.

## Gestaltung und Inhalt

- Die Hauptseite verwendet Farben und Formen aus `klar-apps/klar-design`, derzeit Tag `v0.1.0`. `dist/klar-design/app.css` und `dist/klar-design/alternativ.css` sind unveränderte Kopien der erzeugten CSS-Dateien aus diesem Tag. Für ein Update nur Dateien aus einem neuen Tag kopieren; die Kopien nie von Hand ändern. `dist/layout.css` verwendet die Variablen für die Hauptseite.
- `dist/design-original/index.html` ist ein eigenständiges Archiv des ersten Entwurfs mit eigenem `<style>`. Es lädt weder `dist/layout.css` noch `dist/klar-design/alternativ.css`. `dist/themes/original.css` bewahrt dessen Originaltöne als Referenz, bis sie in `klar-design` abgebildet sind. Die Archivseite und diese Referenz erhalten.
- Texte auf Deutsch für die Schweiz schreiben. „Deine Einkäufe“ ist der übergreifende Begriff; Kassenbons sind ein mögliches Detail darunter.
- Die Website bleibt ohne Build-Schritt als statisches HTML/CSS nutzbar. Änderungen sollen auf kleinen und grossen Bildschirmen lesbar sein.

## Veröffentlichung

- Das öffentliche GitHub-Repository enthält den Website-Quellcode. Eine Domain oder Hosting-Einstellung ist davon getrennt.
- Vor einer öffentlichen Veröffentlichung prüfen, dass der Entwicklungsstand von klar finance korrekt beschrieben ist und keine internen Informationen in den Dateien stehen.
