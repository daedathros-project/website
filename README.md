# website
Daedathros public website

Statische Website (reines HTML/CSS/JS, kein Build-Schritt) zur Dokumentation und Präsentation des Projekts Daedathros.

## Struktur

```
index.html           Startseite / Präsentation
dokumentation.html   Technische Doku (Plattform, Messaufbau, Teilprojekte A/B/C, Budget, Quellen)
logbuch.html         Fortschritt & Meilensteine (Vorlage für neue Einträge im HTML-Kommentar)
team.html            Teammitglieder & Kontakt
assets/css/style.css Farben, Layout, Komponenten
assets/js/main.js    Mobile Navigation
assets/img/          Logo, Bilder
```

## Lokal ansehen

`index.html` im Browser öffnen, oder:

```bash
python3 -m http.server 8000
```

Gestrichelte Kästen mit „TODO“ (`<div class="placeholder">`) markieren Stellen, die noch befüllt werden müssen.

Hosting z.B. über GitHub Pages (Settings → Pages → Branch `main`, Ordner `/`).
