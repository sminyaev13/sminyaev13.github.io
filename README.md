# SYNRIVO Webseite

Statische Webseite der App SYNRIVO, gehostet über GitHub Pages (Branch `main`, Wurzelverzeichnis).

| Pfad | Inhalt |
|---|---|
| `index.html` | Startseite |
| `datenschutz/` | Datenschutzerklärung |
| `assets/site.css` | Gestaltung (Farben und Radien aus dem App-Designsystem) |
| `assets/screens/` | App-Screenshots als WebP (590 × 1278) |
| `assets/fonts/` | Roboto, lokal eingebunden (keine Verbindung zu Google Fonts) |

Alle Links sind relativ. Dadurch funktioniert die Seite unter `sminyaev13.github.io` und später unter
einer eigenen Domain ohne Änderungen.

## Eigene Domain nachrüsten (z. B. synrivo.de)

1. Beim Anbieter (z. B. INWX) DNS-Einträge setzen:
   - Apex `synrivo.de`: A-Einträge auf `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
     `185.199.111.153` (und AAAA auf `2606:50c0:8000::153` bis `2606:50c0:8003::153`)
   - `www`: CNAME auf `sminyaev13.github.io`
2. Im Repo unter Settings › Pages die Custom Domain eintragen. GitHub legt dabei die Datei `CNAME` an.
3. „Enforce HTTPS“ aktivieren, sobald das Zertifikat bereit ist.
4. Empfohlen: Domain unter Settings › Pages des Kontos verifizieren (Schutz vor Übernahme).

Quelle: GitHub-Dokumentation „Managing a custom domain for your GitHub Pages site“.

## Vor dem offiziellen Start

- `<meta name="robots" content="noindex">` in `index.html` entfernen, damit Suchmaschinen die Seite aufnehmen.
