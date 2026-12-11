# Danke-Seite (Google-Bewertung + Empfehlung)

Die Seite, die Kunden nach dem Termin per WhatsApp bekommen. Gebaut am 11.12.2026.
Liegt kostenlos auf GitHub Pages und ist unter `https://danke.chris-heger.de/` erreichbar
(Adresse bei IONOS, Datei `CNAME` verbindet sie mit GitHub).

## Was hier liegt

- `index.html` – die ganze Seite (Seite 1 Dank + Google, Seite 2 Empfehlen, Seite 3 für den Freund)
- `bilder/chris.jpg`, `bilder/wappen-sv09.png`
- `video/steuerfrei.mp4` – Video für das Thema Steuerfrei-Prinzip

## Was du ändern kannst

Ganz oben in `index.html` unter `EINSTELLUNGEN`:

- `googleLink` – dein Link zum Google-Bewertungsformular
- `terminTelefon` / `terminFest` – Buchungslinks für Telefontermin und festen Beratungstermin (leer = Rückruf bzw. Termin per WhatsApp anfragen)
- `freigabe` – `garantie` und `verein` schalten Ersparnisgarantie und SV-09-Seite ein (beide an; keine DMF-Freigabe nötig).
  Im CRM gleich halten: `src/components/empfehlungen/bewertungLink.js` (`FREIGABE`).

Die Texte je Thema stehen direkt darunter unter `THEMEN`. Die Themen-Namen müssen
mit denen im CRM (`bewertungLink.js`) gleich bleiben.

## Datenschutz

Name, Thema und Ersparnis stehen nur im Link hinter dem `#`. Das geht nie an den Server.
Die Seite speichert nichts, lädt keine Schriften oder Dienste von Google und setzt keine Cookies.
