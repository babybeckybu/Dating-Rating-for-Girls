# BECKY’S DATING MATRIX

Persönliches Entscheidungstool zur strukturierten Bewertung von Dating-Kontakten.
React · TypeScript · Tailwind CSS 4 · Lucide Icons · LocalStorage. Keine Server, keine externen Datenbanken.

## 1. Lokal starten

Voraussetzung: [Node.js](https://nodejs.org) ab Version 18 (LTS empfohlen).

```bash
cd beckys-dating-matrix
npm install      # einmalig
npm run dev      # Entwicklungsserver starten
```

## 2. Im Browser öffnen

Nach `npm run dev` zeigt das Terminal eine Adresse, meist **http://localhost:5173** – im Browser öffnen.
Mit `npm run dev -- --host` ist die App auch vom Handy im selben WLAN erreichbar (die angezeigte „Network“-Adresse).

## 3. Daten sichern

- Alles wird automatisch im **LocalStorage des Browsers** gespeichert (Schlüssel `beckys-dating-matrix:v1`).
- Die Daten gelten nur für diesen Browser auf diesem Gerät und gehen verloren, wenn du die Browserdaten löschst.
- **Backup:** Einstellungen → Backup → „JSON exportieren“. Die Datei an einem sicheren Ort ablegen.
- **Wiederherstellen:** Einstellungen → Backup → „JSON importieren“ (ersetzt den aktuellen Stand).
- Falls ein Download blockiert ist: „JSON anzeigen / kopieren“ und den Text z. B. in einer Notiz speichern.

## 4. Online veröffentlichen und aufs Handy holen (kostenlos)

```bash
npm run build:single   # erzeugt dist-single/ mit 6 Dateien
```

Diese 6 Dateien (index.html, manifest.webmanifest, sw.js, 3 Icons) kostenlos bei **GitHub Pages** hosten:

1. Konto auf github.com anlegen.
2. Neues Repository anlegen (z. B. `dating-matrix`), **Public**, „Add a README file“ ankreuzen.
3. „Add file“ → „Upload files“ → die 6 Dateien auswählen → „Commit changes“.
4. Settings → Pages → Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)` → Save.
5. Nach 1–2 Minuten ist die App unter `https://DEINNAME.github.io/dating-matrix/` erreichbar.
6. Auf dem Handy öffnen → „Zum Home-Bildschirm“ (iPhone: Safari → Teilen; Android: Chrome → ⋮).

Die App funktioniert danach auch offline. Öffentlich ist nur der App-Code – deine Einträge bleiben im Browser deines Handys.
Updates: neue Dateien genauso hochladen (alte werden ersetzt).

Andere kostenlose Hoster für den Ordner `dist/` aus `npm run build`: Cloudflare Pages, Vercel, Netlify.

## Bewertungslogik (Kurzfassung)

| Regel | Umsetzung |
|---|---|
| Hard Filter | Erfüllt / Nicht erfüllt / Unbekannt – keine Punkte |
| KO | Ein „Nicht erfüllt“ → Status **KO** (rot), überschreibt jeden Score |
| Unbekannt ≠ 0 | Unbewertete Kriterien fließen nicht in die Prozentwerte ein |
| Kategorie-% | erreichte Punkte ÷ (bewertete Kriterien × 5) |
| Gesamt | gewichteter Schnitt der Kategorien mit Bewertungen (Standard 30 / 25 / 45, renormiert) |
| Ampel | Grün ≥ 80 %, Gelb ≥ 60 %, Rot < 60 % |
| Kategorie < 60 % | Grün ausgeschlossen (höchstens Gelb) |
| Abdeckung < 80 % | Status **VORLÄUFIG** mit angezeigter Tendenz |
| Wichtige Hard Filter unbekannt | Kein endgültiges Grün → VORLÄUFIG; Gelb/Rot werden nicht verschlechtert |

Alle Schwellenwerte, Gewichte und Kriterien sind in den Einstellungen anpassbar.
Tests der Logik: `npm test`.

## Projektstruktur

```
src/
  lib/types.ts       Datenmodell
  lib/defaults.ts    Standardkriterien, Gewichte, Texte
  lib/scoring.ts     Score-, KO- und Empfehlungslogik
  lib/scoring.test.ts
  lib/storage.ts     LocalStorage, Import/Export
  lib/store.ts       App-State mit Autosave
  lib/demo.ts        Demo-Kandidaten (als DEMO markiert)
  components/        Dashboard, Profil, Bewertung, Journal, Vergleich, Einstellungen
```
