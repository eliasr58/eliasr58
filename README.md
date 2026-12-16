# Elias Röhrner

Ich baue KI-Workflows, die echte Büroarbeit abnehmen: Belege prüfen, Bestellungen erfassen, Rechnungen nachfassen, Antworten vorbereiten. Mit n8n und Claude, auf einem Server, den ich selbst betreibe.

**Das Prinzip:** Die KI bereitet vor, ein Mensch oder fester Code entscheidet. Nichts geht ungeprüft an Kunden raus.

I build AI workflows for office work with n8n and Claude, from a knowledge assistant with RAG on pgvector to order checks and dunning runs, and I run the server they live on. Everything shown here is measured and tested, and every number comes from those measurements.

[kontakt@roehrner.eu](mailto:kontakt@roehrner.eu) · [LinkedIn](https://www.linkedin.com/in/elias-roehrner/) · [roehrner.eu](https://roehrner.eu)

## Projekte

### [Wissensassistent](https://github.com/eliasr58/n8n-production/tree/main/workflows/wissensassistent) · 207 automatische Tests · 39 von 40 neuen Kontrollfragen richtig, 0 erfunden

Beantwortet Fragen nur aus den Unterlagen des Betriebs, mit Quelle und zitierter Stelle zu jeder Aussage; jede Abteilung sieht nur ihre eigenen Dokumente.

[![Wissensassistent in drei Karten: eine echte Antwort der Demo auf eine Frage mit zwei Teilen, mit den Teilfragen für die Suche und je einer Quelle pro Teil; ein Manipulationsversuch, den der Code ohne Sprachmodell absagt; der Weg der Messung bis zum Kontrollsatz 4 mit 39 von 40 neuen Fragen](https://raw.githubusercontent.com/eliasr58/n8n-production/main/workflows/wissensassistent/bild/ergebnis.png)](https://github.com/eliasr58/n8n-production/tree/main/workflows/wissensassistent)

### [Belegabgleich](https://github.com/eliasr58/n8n-production/tree/main/workflows/belegabgleich) · 74 automatische Tests · 16 von 16 Abweichungen gefunden

Prüft Auftragsbestätigungen (PDF oder Scan) gegen den Bestell-Export und liefert eine Abweichungsliste.

[![Belegabgleich in drei Schritten: Auftragsbestätigung, Abweichungsliste, Messung an 20 Bestätigungen](https://raw.githubusercontent.com/eliasr58/n8n-production/main/workflows/belegabgleich/bild/ergebnis.png)](https://github.com/eliasr58/n8n-production/tree/main/workflows/belegabgleich)

### [Bestellerfassung](https://github.com/eliasr58/n8n-production/tree/main/workflows/bestellerfassung) · 280 automatische Tests

Liest Bestellungen aus PDF oder Scan, prüft jede Position gegen die Artikelliste und gibt das Ergebnis dorthin, wo der Betrieb es braucht.

[![Bestellerfassung in drei Schritten: Bestellung als PDF, Ergebnis als Excel-Datei, Gründe für PRÜFEN](https://raw.githubusercontent.com/eliasr58/n8n-production/main/workflows/bestellerfassung/bild/ergebnis.png)](https://github.com/eliasr58/n8n-production/tree/main/workflows/bestellerfassung)

### Weitere Workflows

- **[Mahnlauf](https://github.com/eliasr58/n8n-production/tree/main/workflows/mahnlauf):** Gleicht offene Rechnungen mit dem Kontoauszug ab und mahnt stufenweise, erst nach Freigabe. 225 automatische Tests.
- **[Wartungserinnerung](https://github.com/eliasr58/n8n-production/tree/main/workflows/wartungserinnerung):** Schreibt Kunden vor der fälligen Wartung an, Claude ordnet die Antworten ein. 160 automatische Tests.
- **[Bewertungsantworten](https://github.com/eliasr58/n8n-production/tree/main/workflows/bewertungsantworten):** Claude entwirft Antworten auf Online-Bewertungen, Code prüft, veröffentlicht wird nur Freigegebenes. 170 automatische Tests.

### Außerdem

- **[Eigener Server](https://github.com/eliasr58/n8n-production#betrieb):** n8n, Datenbank und Website hinter Caddy, mit verschlüsseltem Backup, Löschfristen und Alarm bei Fehlern. Das Kontaktformular von roehrner.eu läuft produktiv darauf.
- **[Kontextleiste](https://github.com/eliasr58/claude-kontextleiste):** Plugin für Claude Code, das live anzeigt, wie voll das Kontextfenster ist.

## Werkzeuge

n8n · Claude (API, Claude Code, MCP) · JavaScript · Python für Skripte · Docker · Postgres · Caddy · Hetzner

[roehrner.eu](https://roehrner.eu)
