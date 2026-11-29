# klar. Website

Quellcode für den gemeinsamen Auftritt der klar. Apps. **klar finance befindet sich in Entwicklung.**

Die Website ist eine statische HTML/CSS-Seite ohne Build-Schritt. Die Farben und Formen kommen aus [klar-design](https://github.com/klar-apps/klar-design), fest auf **v0.1.0**:

- `dist/index.html` – Hauptseite mit `dist/klar-design/app.css`
- `dist/design-original/index.html` – Design-Alternative mit `dist/klar-design/alternativ.css`
- `dist/layout.css` – gemeinsames Layout mit CSS-Variablen aus klar-design
- `dist/klar-design/*.css` – unveränderte Kopien aus dem Tag `v0.1.0`
- `.openai/hosting.json` – Konfiguration der privaten ChatGPT-Sites-Vorschau

Für ein Update die erzeugten CSS-Dateien aus einem **neuen Versionstag** von klar-design erneut nach `dist/klar-design/` kopieren. Diese Kopien nie von Hand ändern oder zur Laufzeit von einem CDN laden. Zum lokalen Anschauen `dist/index.html` im Browser öffnen. Für ein statisches Webhosting den Inhalt von `dist/` in das Webverzeichnis kopieren. Die Website enthält keine Finanzdaten aus der App.
