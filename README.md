# ZeynelVibe – ICS Kalender-Validator & Reparatur

Ein browserbasiertes Tool zum Analysieren, Validieren und Reparieren von iCalendar-Dateien (.ics) nach dem RFC 5545 Standard.

**Besonders nützlich für die Migration von Outlook zu Google Calendar** – exportierte ICS-Dateien aus Outlook enthalten häufig Formatierungsfehler, fehlende Zeitzonen und proprietäre Kategoriefarben, die beim Import in Google Calendar zu Problemen führen. Dieses Tool erkennt und behebt diese Probleme automatisch und überträgt dabei auch die Outlook-Terminfarben korrekt nach Google Calendar.

## Features

- **Dateianalyse & Validierung** – Über 20 Prüfregeln nach RFC 5545 (BOM, Zeilenumbrüche, VCALENDAR-Struktur, UIDs, Datumsformate, RRULE-Regeln u.v.m.)
- **Automatische Reparatur** – Fehlerhafte ICS-Dateien werden automatisch korrigiert (fehlende Pflichtfelder, ungültige Zeilenumbrüche, doppelte Properties etc.)
- **Zeitzonen-Reparatur** – Erkennung und Korrektur fehlender oder ungültiger Zeitzonen-Referenzen (VTIMEZONE/TZID), die häufig bei Outlook-Exporten auftreten
- **Terminfarben-Übertragung** – Outlook-Kategoriefarben werden automatisch auf die 11 Google Calendar-Farben gemappt. Unterstützt deutsche und englische Kategorienamen sowie benutzerdefinierte Farben mittels perceptualem Farbabgleich (Redmean-Algorithmus)
- **Ereignisvorschau** – Tabellarische Darstellung aller Events mit Kategorie, Farbindikator, Zusammenfassung, Start-/Endzeit und UID
- **Google Calendar Import** – OAuth 2.0 Authentifizierung, Kalenderauswahl und Batch-Import mit Fortschrittsanzeige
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
| Zeitzonen | VTIMEZONE-Blöcke, TZID-Referenzen, fehlende Zeitzonen-Definitionen |
| Wiederholung | RRULE-Syntax, FREQ, BYDAY, UNTIL/COUNT-Konflikte |

## Lizenz

Dieses Projekt ist unter der [MIT-Lizenz](LICENSE) lizenziert.
