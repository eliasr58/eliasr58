# Elias Röhrner

Ich baue KI-Workflows, die echte Büroarbeit abnehmen: Belege prüfen, Bestellungen erfassen, Rechnungen nachfassen, Antworten vorbereiten. Mit n8n und Claude, auf einem Server, den ich selbst betreibe.

**Das Prinzip:** Die KI bereitet vor, ein Mensch oder fester Code entscheidet. Nichts geht ungeprüft an Kunden raus.

## Projekte

### [Wissensassistent](https://github.com/eliasr58/n8n-production/tree/main/workflows/wissensassistent) · 206 automatische Tests · 39 von 40 neuen Kontrollfragen richtig, 0 erfunden

[![Wissensassistent in drei Karten: eine echte Antwort der Demo auf eine Frage mit zwei Teilen, mit den Teilfragen für die Suche und je einer Quelle pro Teil; ein Manipulationsversuch, den der Code ohne Sprachmodell absagt; der Weg der Messung bis zum Kontrollsatz 4 mit 39 von 40 neuen Fragen](https://raw.githubusercontent.com/eliasr58/n8n-production/main/workflows/wissensassistent/bild/ergebnis.png)](https://github.com/eliasr58/n8n-production/tree/main/workflows/wissensassistent)

### [Belegabgleich](https://github.com/eliasr58/n8n-production/tree/main/workflows/belegabgleich) · 74 automatische Tests · 16 von 16 Abweichungen gefunden

[![Belegabgleich in drei Schritten: Auftragsbestätigung, Abweichungsliste, Messung an 20 Bestätigungen](https://raw.githubusercontent.com/eliasr58/n8n-production/main/workflows/belegabgleich/bild/ergebnis.png)](https://github.com/eliasr58/n8n-production/tree/main/workflows/belegabgleich)

### [Bestellerfassung](https://github.com/eliasr58/n8n-production/tree/main/workflows/bestellerfassung) · 280 automatische Tests

[![Bestellerfassung in drei Schritten: Bestellung als PDF, Ergebnis als Excel-Datei, Gründe für PRÜFEN](https://raw.githubusercontent.com/eliasr58/n8n-production/main/workflows/bestellerfassung/bild/ergebnis.png)](https://github.com/eliasr58/n8n-production/tree/main/workflows/bestellerfassung)

### [Mahnlauf](https://github.com/eliasr58/n8n-production/tree/main/workflows/mahnlauf) · 225 automatische Tests

[![Mahnlauf in drei Schritten: offene Rechnungen, Erinnerung aus fester Textvorlage, Bericht an den Betrieb](https://raw.githubusercontent.com/eliasr58/n8n-production/main/workflows/mahnlauf/bild/ergebnis.png)](https://github.com/eliasr58/n8n-production/tree/main/workflows/mahnlauf)

### [Bewertungsantworten](https://github.com/eliasr58/n8n-production/tree/main/workflows/bewertungsantworten) · 170 automatische Tests

[![Bewertungsantworten in drei Schritten: neue Bewertungen, Vorschlag der KI, Prüfung im Code](https://raw.githubusercontent.com/eliasr58/n8n-production/main/workflows/bewertungsantworten/bild/ergebnis.png)](https://github.com/eliasr58/n8n-production/tree/main/workflows/bewertungsantworten)

### [Wartungserinnerung](https://github.com/eliasr58/n8n-production/tree/main/workflows/wartungserinnerung) · 160 automatische Tests

[![Wartungserinnerung in drei Schritten: Anlagen der Kunden, Angebot aus fester Textvorlage, Einordnung der Antworten](https://raw.githubusercontent.com/eliasr58/n8n-production/main/workflows/wartungserinnerung/bild/ergebnis.png)](https://github.com/eliasr58/n8n-production/tree/main/workflows/wartungserinnerung)

### Außerdem

- **[Eigener Server](https://github.com/eliasr58/n8n-production#betrieb):** n8n, Datenbank und Website hinter Caddy, mit verschlüsseltem Backup, Löschfristen und Alarm bei Fehlern. Das Kontaktformular von roehrner.eu läuft produktiv darauf.
- **[Kontextleiste](https://github.com/eliasr58/claude-kontextleiste):** Plugin für Claude Code, das live anzeigt, wie voll das Kontextfenster ist.

## Werkzeuge

n8n · Claude (API, Claude Code, MCP) · JavaScript · Python für Skripte · Docker · Postgres · Caddy · Hetzner

[roehrner.eu](https://roehrner.eu)
