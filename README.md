# ZeynelVibe – ICS Kalender-Validator & Reparatur

Ein browserbasiertes Tool zum Analysieren, Validieren und Reparieren von iCalendar-Dateien (.ics) nach dem RFC 5545 Standard.

## Features

- **Dateianalyse & Validierung** – Über 20 Prüfregeln nach RFC 5545 (BOM, Zeilenumbrüche, VCALENDAR-Struktur, UIDs, Datumsformate, RRULE-Regeln u.v.m.)
- **Automatische Reparatur** – Fehlerhafte ICS-Dateien werden automatisch korrigiert (fehlende Pflichtfelder, ungültige Zeilenumbrüche, doppelte Properties etc.)
- **Ereignisvorschau** – Tabellarische Darstellung aller Events mit Kategorie, Zusammenfassung, Start-/Endzeit und UID
- **Google Calendar Import** – OAuth 2.0 Authentifizierung, Kalenderauswahl und Batch-Import mit Fortschrittsanzeige
- **Intelligente Farbzuordnung** – Outlook-Kategoriefarben werden automatisch auf Google Calendar-Farben gemappt (perceptualer Farbabgleich)
- **Drag & Drop** – Einfacher Datei-Upload per Drag & Drop
- **Dark Mode** – Automatische Anpassung an Systemeinstellungen
- **100% clientseitig** – Keine Serverkomponente, läuft vollständig im Browser

## Tech Stack

- HTML5 / CSS3 / Vanilla JavaScript (ES6+)
- Google Calendar API v3 & Google Identity Services
- SQL.js (SQLite im Browser für Import-Logging)

## Verwendung

Keine Installation erforderlich – einfach `ics-validator.html` im Browser öffnen.

1. ICS-Datei per Drag & Drop oder Dateiauswahl hochladen
2. Validierungsergebnisse prüfen (Fehler, Warnungen, Hinweise)
3. Gewünschte Reparaturen auswählen und anwenden
4. Reparierte Datei herunterladen oder direkt in Google Calendar importieren

## Unterstützte Prüfungen

| Kategorie | Prüfung |
|-----------|---------|
| Struktur | BOM, Zeilenumbrüche (CRLF), VCALENDAR-Wrapper, VERSION, PRODID |
| Events | UID (Pflicht & Eindeutigkeit), DTSTAMP, DTSTART/DTEND, Datumsreihenfolge |
| Properties | Duplikate, Zeilenlänge, Leerzeilen, Encoding, Unfolding |
| Wiederholung | RRULE-Syntax, FREQ, BYDAY, UNTIL/COUNT-Konflikte |

## Lizenz

Dieses Projekt ist unter der [MIT-Lizenz](LICENSE) lizenziert.
