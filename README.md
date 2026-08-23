# Lina Werzowa — Portfolio

Statische Website (reines HTML/CSS/JS, keine Build-Tools nötig).

## Struktur
- `index.html` — Startseite
- `grafik-und-web.html`, `malerei.html`, `aquarell-studio.html`, `gallerie.html`, `kreativ-studio.html` — Werke
- `about.html` — Über mich
- `blog.html` — Blog & Papers (Platzhalter, Texte folgen)
- `contact.html` — Kontakt
- `style.css` / `main.js` — gemeinsames Styling & Menü
- `assets/` — alle Bilder, sortiert nach Kategorie

## Lokal ansehen
Einfach `index.html` im Browser öffnen, oder z. B.:
```
python3 -m http.server 8000
```
und dann `http://localhost:8000` aufrufen.

## Auf GitHub veröffentlichen (GitHub Pages)

1. Neues Repository auf github.com anlegen, z. B. `lina-portfolio`.
2. Diesen ganzen Ordnerinhalt hochladen:
   - Entweder per Drag & Drop im Browser ("uploading an existing file"),
   - oder per Git:
     ```
     git init
     git remote add origin <deine-repo-url>
     git add .
     git commit -m "Initial commit"
     git branch -M main
     git push -u origin main
     ```
3. Im Repository: **Settings → Pages → Source**: Branch `main`, Ordner `/ (root)` auswählen, Speichern.
4. Nach ein paar Minuten ist die Seite unter
   `https://DEINUSERNAME.github.io/lina-portfolio` erreichbar.

## Nächste Schritte
- E-Mail-Adresse in `index.html`, `contact.html` und im Footer aller Seiten
  prüfen/anpassen (aktuell `linawerz@mc.com`).
- Weitere Aquarelle in `aquarell-studio.html` ergänzen, sobald vorhanden.
- Kreativ-Studio-Projekte (Case Studies) nachtragen.
- Blog-/Paper-Texte einfügen, sobald geschrieben.
